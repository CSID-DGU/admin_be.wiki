# Redis 키 카탈로그

BE가 사용하는 모든 Redis 키를 한 곳에서 관리합니다. 장애 대응, 디버깅, 신규 키 추가 시 참고하세요.

---

## 전체 목록

| 키 패턴 | 타입 | TTL | 용도 |
|---------|------|-----|------|
| `email:verify:{email}` | String | 5분 | 이메일 인증번호 |
| `VERIFIED:{email}` | String | 10분 | 이메일 인증 완료 상태 |
| `RT:{userId}` | String | 7일 | Refresh Token |
| `email:preexpiry:{requestId}:{dayLabel}:{date}` | String | 25시간 | 만료 예고 이메일 중복 방지 |
| `slack:notification:queue` | List | 없음 | Slack 알림 큐 |
| `slack:infra:notification:queue` | List | 없음 | Infra 관련 Slack 알림 큐 |
| `slack:cache:users:list` | String | 1시간 | Slack 사용자 목록 캐시 |

---

## 상세

### `email:verify:{email}`

이메일 인증번호를 저장합니다.

- **저장**: `POST /api/auth/email/send` 호출 시
- **삭제**: 인증 성공 시 명시 삭제, 또는 TTL 만료
- **값**: 숫자 인증번호 문자열

### `VERIFIED:{email}`

이메일 인증이 완료됐음을 나타냅니다. 회원가입 시 이 키가 있어야 가입이 허용됩니다.

- **저장**: 인증번호 일치 확인 후
- **삭제**: 회원가입 완료 시 명시 삭제, 또는 TTL 만료
- **값**: `"true"`

인증 완료(5분) → 회원가입(10분) 두 단계의 TTL 차이는 사용자가 인증 직후 바로 가입 폼을 제출하지 않는 경우를 고려한 것입니다.

### `RT:{userId}`

Refresh Token을 저장합니다. 이 키가 없으면 해당 사용자는 로그아웃 상태입니다.

- **저장**: 로그인 성공 시. 기존 키가 있으면 재사용(덮어쓰지 않음)
- **삭제**: 로그아웃 시 명시 삭제(`DEL`), 또는 TTL 만료
- **값**: RefreshToken JWT 문자열
- **TTL 기준**: `application.yml`의 `jwt.refresh-token-expire-time` (기본 7일)

### `email:preexpiry:{requestId}:{dayLabel}:{date}`

동일 Request에 대해 같은 날 만료 예고 이메일이 중복 발송되는 것을 막습니다.

- **예시 키**: `email:preexpiry:42:7일:2026-07-15`
- **저장**: 만료 예고 이메일 발송 직전 `SETNX`
- **삭제**: TTL 만료 (25시간 — 하루 주기보다 약간 길게 설정)
- **값**: `"sent"`
- **Fail-open**: Redis 장애 시 SETNX 실패 → 발송 진행 (중복보다 누락이 더 나쁨)

### `slack:notification:queue`

Slack 알림 메시지를 담는 FIFO 큐입니다.

- **RPUSH**: 비즈니스 로직에서 알림 발생 시
- **LPOP**: `SlackNotificationWorker`가 1초 간격으로 소비
- **재시도**: 발송 실패 시 RPUSH로 재삽입, 최대 3회. 3회 초과 시 로그만 남기고 폐기
- **값**: `SlackNotificationDTO` (JSON 직렬화)

### `slack:infra:notification:queue`

Infra 관련 Slack 알림 전용 큐입니다. `slack:notification:queue`와 별도로 관리합니다.

- **구조**: `slack:notification:queue`와 동일

### `slack:cache:users:list`

Slack 워크스페이스 멤버 목록을 캐싱합니다. DM 발송 시 이메일 → Slack UserId 변환에 사용됩니다.

- **저장**: Slack API `users.list` 호출 후
- **삭제**: TTL 만료 (1시간)
- **값**: Slack 멤버 목록 (JSON 직렬화)

---

## redis-cli로 키 확인

```bash
# Redis Pod 접속
kubectl exec -it <redis-pod-name> -- redis-cli

# 특정 키 존재 여부 확인
EXISTS RT:42

# 특정 키 값 조회
GET RT:42

# 특정 키 TTL 확인 (초)
TTL RT:42

# 큐 길이 확인
LLEN slack:notification:queue

# 큐 내용 확인 (삭제하지 않고 조회)
LRANGE slack:notification:queue 0 -1

# 만료 예고 관련 키 전체 조회
KEYS email:preexpiry:*

# RT 키 전체 조회
KEYS RT:*

# 모든 키 조회 (운영 환경에서 주의 — 키가 많으면 Redis 블로킹됨)
SCAN 0 MATCH * COUNT 100
```

> `KEYS *` 명령은 Redis를 블로킹합니다. 운영 환경에서는 반드시 `SCAN`을 사용하세요.
