## 배경

### 문제

BookBridge 프로젝트를 개발하면서 가장 크게 고민했던 부분은 **도메인 간의 의존성을 어떻게 관리할 것인가**였습니다.

전통적인 계층형 아키텍처(Layered Architecture)로 개발하다 보면 자연스럽게 다음과 같은 상황이 발생합니다.

```java
// 전통적인 방식: Service 간 직접 의존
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

**이 방식의 문제점**

PostService가 MemberService, FileService를 직접 의존하면 Post 도메인이 다른 도메인에 강하게 결합됩니다. 구체 클래스에 의존하므로 DIP(의존성 역전 원칙)를 위반하게 됩니다.

MemberService 변경 시 PostService도 수정해야 하고, 도메인이 많아질수록 의존성 그래프가 복잡해져 리팩토링이 점점 어려워집니다. 또한 순환 참조 발생 가능성도 있습니다(Post → Member, Member → Post).

---

## 적용

위와 같은 문제를 해결하기 위해 헥사고날 아키텍처를 적용했습니다.

**1) Port-Adapter를 통한 의존성 역전**

<img width="700" alt="헥사고날 아키텍처" src="https://github.com/user-attachments/assets/26a9c960-79b5-4412-98d9-40e9f25336cb" style="display: block;" />

헥사고날 아키텍처는 Port-Adapter 패턴을 규칙으로 강제합니다. 의존 흐름은 내부로만 향하고, 응용 계층이 다른 도메인이나 기술에 의존하지 않습니다. 도메인 내부에 outbound port interface를 작성하여 사용하고, 구현체는 integration/infrastructure 계층에 위치합니다.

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

이를 통해 도메인 간 강결합을 제거하고, 구체 클래스가 아닌 인터페이스에 의존하도록 만들어 DIP를 준수하며, 순환 참조를 방지할 수 있습니다.

**2) 도메인 경계 분리**

<img width="800" alt="Aggregate 경계" src="https://github.com/user-attachments/assets/21f096dd-4c93-493c-8c13-5aa2d9440c0c" style="display: block;" />

각 도메인의 경계를 명확히 분리하고, 도메인을 대표하는 Aggregate Root를 지정했습니다. 같은 경계 내에 속하는 Aggregate들의 생명주기는 Root와 함께 관리되기 때문에 데이터 일관성을 보장하고 트랜잭션 경계를 명확하게 만들 수 있습니다. 외부에서는 Aggregate Root를 통해 접근하여 원하는 동작을 수행하게 되어, 도메인의 상태 변경이 Root에 정의된 비즈니스 규칙에 따라 일관되게 처리됩니다.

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
- 변환 로직 작성 비용이 크다고 생각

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

아키텍처 규칙을 잘 세우고 문서화 하더라도 개발자가 실수로 규칙을 위반할 수 있다고 생각합니다. 따라서, 빌드 작업 시 아키텍처 위반 사항을 검증하기 위해 Archunit 라이브러리를 도입했습니다.

ArchUnit은 Java 아키텍처 규칙을 단위 테스트처럼 자동으로 검증하는 라이브러리입니다. 작성해놓은 테스트를 통해 규칙을 위반하면 빌드가 실패하고 어떤 문제가 발생했는지 알 수 있습니다.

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

이전 프로젝트에서 하나의 서비스가 여러 도메인을 직접 의존하다 보니, 로직이 변경될 때마다 연관된 여러 곳이 동시에 수정되는 경우도 빈번했습니다. 이런 경험 때문에 이번 프로젝트에서는 도메인 간 강결합을 제거하고 의존성 방향을 제어하는 것을 가장 중요하게 생각했습니다.

Port Adapter 패턴을 적용하여, 서비스는 outbound port만 의존하고 Integration 계층에서 실제 의존성을 부여하는 구조로 만들었습니다. 15개의 Integration Adapter가 도메인 간 중재자 역할을 하면서, 한 도메인의 코드 수정이 다른 도메인에 영향을 주지 않게 되었습니다.

아키텍처의 모든 규칙을 준수하지는 않았지만, 개발 생산성과 편의성을 고려하며 적절한 타협점을 찾는 경험을 쌓을 수 있었습니다. 정답이라 할 수는 없겠지만, 프로젝트에 맞는 컨벤션, 아키텍처를 고민하고 적용해보는 의미있는 과정이었습니다.
