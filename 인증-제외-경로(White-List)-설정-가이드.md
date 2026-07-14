# White List 설정

로그인이나 토큰 인증 없이 접근 가능한 API 경로를 설정하는 방법입니다. Swagger UI, 헬스 체크, 이메일 인증 등 인증이 필요 없는 공개 경로를 추가할 때 수정합니다.

---

## 파일 위치

```
DGU_AI_LAB.admin_be.global.auth.SecurityWhitelist
```

---

## 설정 방법

`UNPROTECTED_PATHS` 리스트에 경로 문자열을 추가합니다.

- 단일 경로: `/api/auth/login`처럼 정확한 경로를 입력합니다.
- 하위 경로 전체: `/swagger-ui/**`처럼 `/**`로 와일드카드를 사용합니다.

```java
public class SecurityWhitelist {

    public static final List<String> UNPROTECTED_PATHS = List.of(
            "/", "/swagger-ui/**", "/swagger/**", "/v3/api-docs/**",
            "/api/auth/token/**", "/api/auth/users/password/**",
            "/api/auth/login", "/api/auth/register", "/api/auth/reissue",
            "/api/auth/email/**",
            "/auth/callback/**",
            "/actuator/health", "/actuator/info",
            "/api/requests/config/**", // 개발 완료 이후 IP 제한 필요
            "/api/internal/**",        // 인프라 내부망 전용 — 운영 시 네트워크 레벨 IP 제한 필요
            "/api/monitoring/**"       // 공개 모니터링 지표 (인증 불필요)
    );
}
```

---

## 주의사항

개인정보를 다루거나 관리자 기능이 포함된 경로는 절대 추가하지 않습니다.

개발 중 임시로 허용한 경로(`/api/requests/config/**`, `/api/internal/**`)는 현재 주석에 명시된 대로 운영 환경에서 네트워크 레벨 IP 제한이 필요합니다. 화이트리스트 추가 시 반드시 팀과 공유하고 PR에 이유를 남깁니다.
