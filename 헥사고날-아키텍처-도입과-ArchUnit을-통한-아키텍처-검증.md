## 배경

프로젝트를 시작할 때 가장 큰 고민은 '도메인 간의 의존성을 어떻게 제어할 것인가'였습니다. 일반적인 계층형 아키텍처는 직관적이고 빠르다는 장점이 있지만, 프로젝트 규모가 커질수록 서비스 간의 경계가 모호해지는 문제가 있었습니다.

특히 별도의 제약이 없으면 상위 계층이 하위 계층을, 혹은 서비스가 다른 도메인의 서비스를 직접 참조하게 됩니다. 이 과정에서 도메인 로직이 섞이고 의존성 방향이 복잡하게 얽히면서 다음과 같은 코드가 자연스럽게 발생하곤 했습니다.

```java
@Service
@RequiredArgsConstructor
public class PostService {
    private final PostRepository postRepository;
    private final MemberService memberService;     // Member 도메인 직접 의존
    private final FileService fileService;         // File 도메인 직접 의존
    
    public PostDetail getPostDetail(Long postId) {
        Post post = postRepository.findById(postId);
        
        // 다른 도메인의 Service를 직접 호출
        Member member = memberService.find(post.getMemberId());
        List<File> files = fileService.findByReferenceId(postId);
        
        return new PostDetail(post, member, files);
    }
}
```

**[문제점]**

1. 강한 결합
    - 특정 서비스가 다른 서비스의 구체적인 구현에 직접 의존
    - 의존 대상의 로직이나 시그니처가 변하면 이를 참조하는 서비스의 수정
    - 도메인이 늘어날수록 의존 관계가 얽혀 리팩토링이 비용 증가

2. 비즈니스 로직의 파편화
    - 도메인 핵심 규칙이 엔티티에 응집되지 못하고 여러 서비스 계층에 분산
    - 로직이 흩어져 있어 특정 비즈니스 기능을 추적하고 파악하는 데 많은 비용 발생

---

## 적용

위와 같은 문제를 해결하기 위해 헥사고날 아키텍처를 적용했습니다.

**1) Port-Adapter를 통한 의존성 역전**

<img width="700" alt="헥사고날 아키텍처" src="https://github.com/user-attachments/assets/26a9c960-79b5-4412-98d9-40e9f25336cb" style="display: block;" />

헥사고날 아키텍처는 `Port-Adapter` 패턴을 규칙으로 강제합니다. 도메인 내부에 outbound port interface를 작성하여 사용하고, 구현체는 integration/infrastructure 계층에 위치합니다.

의존 흐름은 내부로만 향하고, 서비스(응용) 계층이 다른 도메인이나 기술에 의존하지 않고 오직 내부의 outbound port만을 의존하게 됩니다. 

```java
// Application은 반드시 Port(인터페이스)에만 의존
@Service
public class PostQueryService implements PostReader {
    private final PostMemberPort postMemberPort;  // 인터페이스
    private final PostBookPort postBookPort;      // 인터페이스
}

// 구현체는 Integration/Infrastructure 계층에 위치
@Component
public class PostMemberAdapter implements PostMemberPort {
    private final MemberReader memberReader;

    public PostMember read(UUID memberId) {
        // member 조회, PostMember 변환 후 반환
    }
}
```

이를 통해 도메인 간 강결합을 제거하고, 구체 클래스가 아닌 인터페이스에 의존하개 만들어 DIP를 준수하도록 아키텍처가 강제합니다.

**2) 도메인 경계 분리**

<img width="800" alt="Aggregate 경계" src="https://github.com/user-attachments/assets/21f096dd-4c93-493c-8c13-5aa2d9440c0c" style="display: block;" />

각 도메인의 경계를 명확히 분리하고, 도메인을 대표하는 `Aggregate Root`를 지정했습니다. 같은 경계 내에 속하는 Aggregate들의 생명주기는 Root와 함께 관리되기 때문에 데이터 일관성을 보장하고 트랜잭션 경계를 명확하게 만들 수 있습니다. 외부에서는 `Aggregate Root`를 통해 접근하여 원하는 동작을 수행하게 되어, 도메인의 상태 변경이 Root에 정의된 비즈니스 규칙에 따라 일관되게 처리됩니다.

---

### 규칙 완화

개발 생산성과 편의성을 위해 2가지 규칙을 완화했습니다.

**1) 영속성 모델과 도메인 모델 통합 (JPA Entity = Domain Entity)**

```java
// 순수 헥사고날: 분리
Domain Layer:      Post (순수 도메인)
Infrastructure:    PostJpaEntity (JPA 전용)
변환 필요:         Post ↔ PostJpaEntity

// BookBridge: 통합
@Entity
public class Post {  // 도메인 모델 = 영속성 모델
    // 비즈니스 로직 + JPA 매핑
}
```

**완화한 이유**

- JPA에서 다른 ORM으로 변경할 가능성이 거의 없음
- 프로젝트의 영속성 모델과 도메인 모델의 필드가 동일
  - 변환 로직 작성 비용 발생

**2) 표현 계층에서 도메인 모델 접근 허용**

```java
// BookBridge: 표현 계층에서 Entity 사용 허용
@RestController
public class PostApi {
    @GetMapping("/posts/{postId}")
    public PostResponse getPost(@PathVariable UUID postId) {
        Post post = postReader.read(postId);  // Entity 반환
        return PostResponse.from(post);       // Entity → Response 변환
    }
}
```

**완화한 이유**

- 테스트 편의성이 높아지고, 표현-응용 계층 간 별도 DTO를 만들지 않아도 됨
- 표현 계층에서 도메인 모델에 접근하면 비즈니스 로직을 호출할 위험이 있지만, 아키텍처 검증 테스트를 통해 조회 관련 메서드 이외 로직을 호출하지 못하도록 강제하면 안전성 보장 가능

---

## 아키텍처 검증

아키텍처 규칙을 잘 세우고 문서화하더라도 개발자가 실수로 규칙을 위반할 수 있다고 생각합니다. 따라서, 빌드 작업 시 아키텍처 위반 사항을 검증하기 위해 `Archunit` 라이브러리를 도입했습니다.

`ArchUnit`은 Java 아키텍처 규칙을 단위 테스트처럼 자동으로 검증하는 라이브러리입니다. 작성해 놓은 테스트를 통해 규칙을 위반하면 빌드가 실패하고 어떤 문제가 발생했는지 알 수 있습니다.

### 핵심 규칙

BookBridge는 12개의 ArchUnit 규칙으로 아키텍처를 강제합니다. 대표적인 규칙은 다음과 같습니다.

**규칙 1: Adapter는 Service 구현체가 아닌 Port를 의존**
```java
@ArchTest
public static final ArchRule adapter_should_not_depend_on_service =
    noClasses().that().resideInAPackage("..core.adapter..")
        .should().dependOnClassesThat().haveNameMatching(".*(Service)$")
        .because("Adapter는 Service 구현체가 아닌 Inbound Port에 의존");
```

**규칙 2: Application은 외부 계층에 의존 금지**
```java
@ArchTest
public static final ArchRule application_should_not_depend_on_outer_layers =
    noClasses().that().resideInAPackage("..core.application..")
        .should().dependOnClassesThat()
        .resideInAnyPackage("..adapter..", "..infrastructure..", "..integration..");
```

**규칙 3: Adapter는 Domain Entity의 Getter만 호출**
```java
@ArchTest
public static final ArchRule adapter_should_only_call_getters =
    noClasses().that().resideInAPackage("..core.adapter..")
        .should().callCodeUnitWhere(callToDomainBusinessLogicMethod())
        .because("비즈니스 로직은 Application에서만 실행");
```

만약 규칙 3을 위반하게 되면 다음과 같은 에러 메시지가 출력됩니다.

```
Architecture Violation
Rule 'Adapter는 Domain Entity의 Getter만 호출'

Violation: PostApi calls Post.updateTitle()
           (PostApi.java:25)

Fix: Business logic should be in Application layer
```

---

### 마무리
**[헥사고날 아키텍처를 적용하며 얻은 이점]**

프로젝트를 시작할 때만 해도 헥사고날 아키텍처를 도입하는 가장 큰 목표는 '도메인 간 의존성 관리'였습니다. 이전 프로젝트에서 하나의 서비스가 여러 도메인을 직접 의존하다 보니, 로직 하나를 변경할 때 연관된 여러 곳을 동시에 수정해야 하는 문제가 발생했던 경험 때문입니다.

이를 해결하기 위해 `Port-Adapter` 패턴을 적용하여 서비스는 `Outbound Port`에만 의존하게 하고, `Integration` 계층이 도메인 간 중재자 역할을 하도록 구성했습니다. 덕분에 특정 도메인의 코드 수정이 다른 도메인에 예기치 않은 영향을 주지 않는 구조를 만들 수 있었습니다.

**[느낀 점]**

프로젝트를 진행하며 코드 볼륨이 늘어날수록, 아키텍처란 단순히 의존성을 관리하는 기술이 아닌 **'유지보수성을 높이기 위한 수단'**이라는 것을 느꼈습니다.

도메인이 몇 개 없던 프로젝트 초기에는 구조를 잡기 위해 작성해야 하는 코드들이 번거롭게 느껴져 오히려 생산성이 떨어지는 듯했습니다. 하지만 도메인의 개수가 점차 늘어나고 관리해야 할 로직이 복잡해지는 시점이 오자, 아키텍처를 미리 적용하길 정말 잘했다고 생각했습니다.

과거에는 새로운 기능을 개발할 때 다음과 같은 질문을 반복하곤 했습니다.
- "이 도메인과 저 도메인은 어떤 방식으로 협력하게 만들어야 하지?"
- "예전에 구현했던 비슷한 기능이 있었는데, 그 코드가 대체 어디에 있지?"

헥사고날 아키텍처는 코드가 어디에 위치해야 하고 어떻게 상호작용을 해야 하는지에 대한 명확한 규칙을 제공해 주었습니다. 덕분에 설계에 고민하는 시간이 크게 줄었고, 코드를 파악하고 수정하는 비용 또한 낮아졌습니다.

헥사고날 아키텍처의 모든 규칙을 100% 준수했다 할 수는 없지만, 프로젝트 상황에 맞는 컨벤션과 아키텍처를 고민하고 적용해 본 의미 있는 과정이었습니다.
개발 생산성을 위해 적절한 타협점을 찾았고, 이에 따라 발생할 수 있는 부작용은 `ArchUnit`을 통한 아키텍처 검증으로 안전하게 방어했습니다.