## 들어가며

bob는 중고 책 거래 플랫폼으로, 실시간 알림과 채팅이 핵심 기능입니다. 거래 요청이 들어오면 판매자는 알림을 받아 확인하고,<br>원활한 거래를 위해 채팅으로 협의를 진행할 수 있습니다.

이번 글에서는 실시간 기능을 구현하기 위해 Server-Sent Event(이하 SSE)를 활용한 이유와 멀티 인스턴스 환경에서 서버 간<br>메시지를 동기화한 방법을 소개하려고 합니다.

## SSE를 선택한 이유

실시간 통신을 위해서는 대표적으로 Polling, SSE, WebSocket 3가지 방법이 있습니다. 이 중 SSE와 WebSocket 사이에서<br>고민했습니다.

### 1. 구현 복잡도

| 특성         | Polling                | SSE                    | WebSocket             |
|------------|------------------------|------------------------|-----------------------|
| **통신 방향**  | 단방향 (Client -> Server) | 단방향 (Server -> Client) | 양방향                   |
| **프로토콜**   | HTTP                   | HTTP                   | 별도 프로토콜 (ws/wss)      |
| **재연결**    | 매번 새 연결                | 브라우저 자동 재연결 지원         | 직접 구현 필요              |
| **효율성**    | 🔴 낮음                  | 🟢 높음                  | 🟢 높음                 |
| **구현 난이도** | 낮음                     | 낮음 (기존 HTTP 활용)        | 높음 (Handshake, 세션 관리) |

이전 프로젝트에서 WebSocket을 사용한 경험이 있습니다. HTTP/S, WS/S 2가지 프로토콜을 운영하고 연결, 예외, 세션 관리를<br>위한 여러 핸들러를 구현하며 느낀 점은 개발 비용이 높다는 것이었습니다.

이런 경험 때문에 BookBridge에서는 HTTP 기반의 SSE를 고려하게 되었습니다. 기존 REST API와 동일한 프로토콜을 사용하고<br>일반 REST Controller에서 구독을 처리할 수 있어 개발 복잡도를 크게 줄일 수 있었습니다.

특히 알림 기능은 거래 요청이나 상태 변경을 서버에서 클라이언트로 전달하는 단방향 통신이라 SSE가 더 적합했습니다.

### 2. 채팅 전략: 전송과 수신의 분리

채팅은 양방향 통신이지만, 이를 '메시지 전송'과 '메시지 수신'으로 분리하여 각각 REST API와 SSE로 구현했습니다.

<img width="800" height="365" alt="chat_chart" src="https://github.com/user-attachments/assets/4918d6b3-e1a8-4e79-9be7-c82f7dacf1c3" style="display: block;" />

<!--
```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','messageLabelColor':'#000'}}}%%
sequenceDiagram
    participant A as 사용자 A
    participant API as REST API
    participant DB as Database
    participant Redis as Redis Message Container
    participant Sub as Redis Subscriber
    participant SSE as SSE Stream
    participant B as 사용자 B

    rect rgb(240, 248, 255)
    Note over A,DB: 메시지 전송 (REST API)
    A->>API: POST /messages
    API->>DB: 메시지 저장
    API->>A: 200 OK
    end

    rect rgb(255, 248, 240)
    Note over DB,B: 메시지 수신 (SSE)
    DB->>Redis: 이벤트 발행 (chat topic)
    Redis->>Sub: Broadcast
    Sub->>SSE: 연결 확인 후 전송
    SSE->>B: 실시간 메시지 수신
    end
```
-->

**메시지 전송 (Client → Server):**

- 사용자가 메시지를 보내는 행위는 서버에 데이터를 저장해달라는 요청

- 이를 **REST API**로 처리하여 기존에 구축된 인증, 유효성 검증, 예외 처리를 별도 수정 없이 그대로 활용

**메시지 수신 (Server → Client):**

- 상대방이 보낸 메시지를 받는 행위는 서버로부터 데이터를 전달받는 이벤트

- **SSE**를 적용하여 서버에서 클라이언트로 실시간 푸시

이처럼 전송과 수신을 분리함으로써 WebSocket 기반의 채팅이 아닌 기존 REST API, SSE 컴포넌트를 재사용할 수 있었습니다.<br>
알림과 채팅이 동일한 기술 스택을 공유하여 시스템 구조의 일관성과 유지보수 효율성을 확보할 수 있다고 판단했습니다.

## 멀티 인스턴스 환경 구성

### 문제 예상

Nginx 로드밸런서를 통해 트래픽을 여러 서버 인스턴스에 분산하고 있습니다.<br>
SSE 연결은 특정 서버의 메모리에만 저장되기 때문에 멀티 인스턴스 환경에서는 문제가 발생할 수 있습니다.

<img width="600" height="245" alt="fail_scenario" src="https://github.com/user-attachments/assets/489786c3-dbbb-4647-9322-bb373342d94e" />


### 메시지 전달 방식 비교 및 선택

**1. 세션이 연결된 서버의 API 호출**

이벤트 발생 시 사용자의 SSE 연결 정보를 세션 저장소에서 조회하고, 해당 서버로 직접 HTTP 요청을 보내는 방식입니다.

<img width="312" height="420" alt="session" src="https://github.com/user-attachments/assets/72e0b631-9e52-4af5-a90a-1a377e32219d" />

**장점:**
- 정확한 타겟팅 (연결된 서버로만 전송)
- 네트워크 트래픽 최소화

**단점:**
- 모든 이벤트마다 세션 저장소 조회 오버헤드
- 연결/해제 시 서버 간 동기화 로직 필요
- 서버 간 HTTP 통신 구현 필요
- 타겟 서버 장애 시 처리 복잡

---

**2. 모든 서버에 메시지 전달**

메시지 발행자와 소비자 사이에 브로커를 두는 방식입니다.<br>
브로커는 모든 서버에 이벤트를 전파하고, 각 서버가 자신의 메모리를 확인하는 방식입니다.

<img width="233" height="542" alt="broker" src="https://github.com/user-attachments/assets/53d7a15d-fce6-4370-87b5-1e99f54f0f15" />


**장점:**
- 세션 저장소 조회 불필요 (로컬 메모리만 확인)
- 서버 간 HTTP 통신 불필요
- 연결 정보 동기화 문제 없음
- 구조 단순

**단점:**
- 모든 서버가 메시지 수신 (불필요한 네트워크 트래픽)

위 2가지 방법 중 2번 **브로드캐스트** 방식을 선택했습니다.

---

**선택 이유**:
- 안정성 : 각 서버가 독립적으로 동작하여, 세션 저장소 장애나 서버 간 통신 실패로 인한 장애 지점이 없습니다.
- 장애 격리 : 메시지 처리 실패 시 다른 서버에 영향을 주지 않습니다. 각 서버는 자신과 연결된 클라이언트만 책임집니다.
- 구조의 단순함 : 세션 저장소 동기화, 서버 간 HTTP 통신 등 추가 레이어가 필요 없어 코드 복잡도가 낮습니다.

모든 서버가 메시지를 수신하므로 네트워크 트래픽이 증가하지만, 네트워크 비용보다 시스템의 단순함과 안정성 면에서 얻는<br> 이익이 더 많다고 생각했습니다.

## 핵심 구현

### Redis Pub/Sub

서버 간 메시지 동기화를 위해 Redis Pub/Sub을 메시지 브로커로 사용했습니다. 이벤트가 발생하면 Redis 채널로 발행하고,<br>모든 서버가 구독하여 메시지를 수신합니다.

Redis Pub/Sub은 메시지 보관 기능이 없어 Subscriber 다운 시 메시지가 유실될 수 있지만, 중요 이벤트는 DB에 저장하여<br> 로그인 시 조회 가능하도록 보완했습니다.

```java
public class RedisPublisher {

  private final RedisTemplate<String, Object> redisTemplate;

  public void publish(RedisRecord message) {
    // publish redis message
  }
}
```

```java
public class RedisSubscriber implements MessageListener {

  private final EmitterManager emitterManager;
  private final ObjectMapper objectMapper;

  @Override
  public void onMessage(Message message, byte[] pattern) {
    try {
      // process redis message
    } catch (Exception e) {
      // Failed to process Redis message
    }
  }

  /* 중략 */
}
```

---

### 브로드캐스트 구현

브로드캐스트 방식을 구현하기 위해 클라이언트에게 메시지 전송 시 먼저 연결이 확인된 후 전송했습니다.

**Redis Subscriber:**
```java
private void notify(EmitterType type, T key, EmitEventType eventType, Object payload) {
    if (!emitterManager.isExistConnection(type, key)) // 해당 서버에 클라이언트와의 연결이 없으면 무시
        return

    emitterManager.sendEvent(type, key, eventType, payload);
}
```

**Heartbeat:**

SSE는 클라이언트가 연결을 끊어도 서버가 즉시 인지하지 못합니다.<br>

따라서, 주기적으로 더미 데이터를 전송하여 죽은 연결을 감지하고 제거하도록 했습니다.

```java
@Scheduled(fixedRate = time) // 일정 시간 스케줄
private  void sendHeartbeatToRepository(EmitterRepository repository) {
    repository.findAll().forEach((key, emitter) -> {
        try {
            emitter.send(SseEmitter.event().name(HEARTBEAT.name()).data("ping"));
        } catch (Exception e) {
            // 전송 실패 시 제거
            removeEmitter(emitter, key, repository);
        }
    });
}
```

## 마무리

실시간 기능을 구현하기 위해 Server-Sent Event 사용과 브로드캐스트 메시지 전달 방식을 선택했습니다. 트래픽 규모와 요구<br>사항을 고려한 결과, 단순하고 안정적인 구조가 더 적합하다고 판단했습니다.

현재 구조는 메시지 유실 가능성 등 개선의 여지가 있지만, 충분히 동작하며 확장에 용이하다고 생각합니다.

## 마무리
이번 구현을 통해 다음을 달성했습니다:
- 알림과 채팅을 단일 SSE 인프라로 통합
- 멀티 인스턴스 환경에서 안정적인 메시지 전달
- WebSocket 대비 낮은 구현 복잡도

현재 구조는 메시지 유실 가능성 등 개선의 여지가 있지만, 충분히 동작하며 확장에 용이하다고 생각합니다.

## 마무리
이번 구현을 통해 다음을 달성했습니다:
- 알림과 채팅을 단일 SSE 인프라로 통합
- 멀티 인스턴스 환경에서 안정적인 메시지 전달
- WebSocket 대비 낮은 구현 복잡도

트래픽 규모와 요구사항을 고려한 결과, 단순하고 안정적인 구조가 더 적합하다고 판단했습니다.<br>

현재 구조는 메시지 유실 가능성 등 개선의 여지가 있지만, 충분히 동작하며 확장에 용이하다고 생각합니다.