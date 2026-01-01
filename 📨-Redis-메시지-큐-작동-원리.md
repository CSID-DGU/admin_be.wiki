```mermaid
flowchart LR
    subgraph Producer ["📮 생산자 (Scheduler/Service)"]
        A[알림 발생] --> B("DTO 변환")
        B --> C{"Redis<br>넣기"}
    end

    subgraph Broker ["📝 Redis (Message Queue)"]
        direction TB
        D[("Queue (List)")]
        subgraph QueueDetail ["대기열 내부"]
            q1[메시지 1] --- q2[메시지 2] --- q3[메시지 3]
        end
        D -.-> QueueDetail
    end

    subgraph Consumer ["👷 소비자 (Worker)"]
        E{"꺼내기<br>(Pop)"} --> F["Slack API 전송"]
        F --> G{성공?}
        G -- Yes --> H[완료 로그]
        G -- No --> I[에러 처리]
    end

    %% 아래 두 줄을 수정했습니다 (괄호 처리 방식 변경)
    C -- "RPUSH (오른쪽 넣기)" --> D
    D -- "LPOP (왼쪽 꺼내기)" --> E
    
    style Broker fill:#ffebee,stroke:#c62828,stroke-width:2px
    style Producer fill:#e3f2fd,stroke:#1565c0
    style Consumer fill:#e8f5e9,stroke:#2e7d32
```

### 단계별 상세 설명 (비유: 맛집 주방 시스템)

**1단계: 주문 접수 (Producer - Scheduler)**
* 상황: 스케줄러가 "이 계정 삭제됐으니 알림 보내!"라고 요청을 만듭니다.
* 비유: 홀 서빙 직원이 손님에게 주문을 받아서 주문서(Message)를 작성합니다.
* 동작: RedisTemplate을 이용해 알림 내용(누구에게, 무슨 내용을)을 JSON 데이터로 포장합니다.

**2단계: 주문서 꽂기 (Redis Queue - Enqueue)**
* 상황: 작성된 알림 데이터를 Redis의 slack:notification:queue 리스트에 넣습니다.
* 비유: 서빙 직원이 주문서를 주방 앞 행거(Queue)에 순서대로 꽂아둡니다. 직원은 요리가 나올 때까지 기다리지 않고, 바로 다른 일을 하러 갑니다. (비동기 처리)
* 기술: Redis의 RPUSH (Right Push) 명령어를 사용하여 대기열의 맨 뒤에 줄을 세웁니다.

**3단계: 요리 시작 (Consumer - SlackNotificationWorker)**
* 상황: 별도로 돌아가는 SlackNotificationWorker가 1초마다 Redis를 확인합니다. "일감 있나?"
* 비유: 주방장(Worker)이 행거를 보고 있다가, 주문서가 들어오면 맨 앞의 주문서(FIFO)를 낚아채서 요리를 시작합니다.
* 기술: Redis의 LPOP (Left Pop) 명령어를 사용하여 대기열의 맨 앞에서 데이터를 꺼내옵니다.

4단계: 서빙 완료 (Slack API)
* 상황: 꺼내온 데이터를 바탕으로 실제 Slack API를 호출해 메시지를 전송합니다.
* 비유: 주방장이 요리를 완성해서 손님 테이블(Slack)로 내보냅니다.