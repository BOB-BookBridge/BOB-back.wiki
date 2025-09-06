
## 1. Presigned URL 이란?
Presigned URL은 서버가 S3 객체에 대한 **임시 접근 권한이 포함된 URL** 입니다.  
- 클라이언트는 이 URL을 사용해 서버를 거치지 않고 S3에 접근하고 허가받은 작업(GET, PUT, ...)을 수행할 수 있습니다.
- URL에는 서명, 발급 시간, 유효 시간 등이 포함됩니다.

```
https://domain.s3.region.amazonaws.com/bucket-name/key.type
?X-Amz-Algorithm=AWS4-HMAC-SHA256
&X-Amz-Date=20250624T084438Z
&X-Amz-SignedHeaders=content-type%3Bhost
&X-Amz-Credential=AKIA4I46M23YIXVJKTZF%2F20250624%2Fregion%2Fs3%2Faws4_request
&X-Amz-Expires=60
&X-Amz-Signature=1c995870e1dd2e4526351cb58ae208226f17ce80eaea72246d48bffe0e938e41
```

## 2. 도입 배경
서버가 파일을 받고 s3에 업로드 하게 되면 `클라이언트` -> `서버` -> `S3` 순서로 두 번의 파일 교환이 이루어져 불필요한 네트워크 트래픽이 발생합니다.

또한, 업로드 과정에서 서버 메모리 점유 및 디스크 I/O가 발생하며 이는 파일의 크기가 커질수록 더 많은 자원을 사용하게 되는 문제가 있었습니다.

따라서, 불필요한 네트워크 비용을 줄이고 자원 사용을 최소화하기 위해 서버는 S3로부터 **Presigned URL** 발급 역할만을 수행하고, 클라이언트가 파일 업로드를 수행하도록 기능을 구성했습니다.

## 3. 시퀀스 다이어그램
```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant S3 as AWS S3
    participant DB as DB

    %% (1)
    # Note over C,S: (1) Presigned URL 발급
    C->>S: (1) POST /files/urls { domain, contentType }

    %% (2)
    # Note over S,S3: (2) File Name 생성, Content-Type 검증, S3 Key 규칙 적용
    S->>S3: (2) Create Presigned URL
    S->>DB: (2) INSERT files.(type={domain}, name, reference_id=null)
    S-->>C: (2) Presigned URL + sequence 반환

    %% (3)
    # Note over C,S3: (3) 클라이언트가 S3로 직접 업로드
    C->>S3: (3) PUT object

    %% (4)
    # Note over C,S: (4) 업로드 결과 통지
    C->>S: (4) POST /files { domain, fileNames }

    %% (5)
    # Note over S,DB: (5) 도메인-파일 매핑
    S->>DB: (5) UPDATE files.reference_id
    S-->>C: (5) 200 OK
```
1. client: `(1) contentType`, `(2) domain(POST, CHAT)` 전송
2. server: UUID 파일명 생성 → Content-Type 검증 → Presigned URL 생성 → file 테이블에 임시 row INSERT → URL, sequence 반환
3. client: S3 업로드
4. client: 실제 업로드 된 `fileNames` 를 서버에 전달
5. server: `fileNames` 기반 reference_id 매핑 및 `200` 반환

* 임시 파일 데이터 : `name`=`fileName`, `domain`=`(2)`, `reference_id`=`null`
> 2 단계에서 임시로 생성된 row는 도메인에 참조되지 않을 경우 `FileCleanupScheduler` 를 통해 주기적으로 삭제됩니다.
