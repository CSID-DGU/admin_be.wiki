# Getting Started

로컬 개발 환경을 설정하는 순서입니다.

---

## 1. 기술 스택

- **IDE**: IntelliJ (학생 계정이라면 Ultimate 사용 권장)
- **Java**: 17
- **Framework**: Spring Boot

---

## 2. application.yml 준비

보안상 설정 파일은 레포지토리에 포함되어 있지 않습니다.

1. [Notion > BE 페이지 > application.yml](https://www.notion.so/application-yml-229c7692a26380fa995dcccc41375542?source=copy_link)에 접속합니다.
2. 내용을 전체 복사합니다.
3. `src/main/resources/application.yml` 파일을 새로 생성하고 붙여넣습니다.

`application.yml`을 수정할 경우 반드시 Notion 페이지도 함께 업데이트하고, PR에도 변경 사항을 명시합니다.

---

## 3. 로컬 DB 설정

MySQL에서 `web-admin` 데이터베이스를 생성합니다.

```sql
CREATE DATABASE `web-admin`;
```

`application.yml`의 local 프로파일에서 username, password, 포트가 로컬 환경과 일치하는지 확인합니다.

```yml
spring:
  config:
    activate:
      on-profile: local
  datasource:
    url: jdbc:mysql://localhost:3307/web_admin?serverTimezone=Asia/Seoul&useSSL=false&allowPublicKeyRetrieval=true
    username: root
    password: toni1234
```

`spring.profiles.active`가 `local`로 설정되어 있는지 확인합니다.

<img width="398" height="152" alt="스크린샷 2026-02-04 오후 6 18 46" src="https://github.com/user-attachments/assets/e171da1f-fbbf-456d-985c-c22fc49c1a97" />

---

## 4. 의존성 로드

IntelliJ 우측 Gradle 탭에서 Reload All Gradle Projects를 실행합니다.

---

## 5. 인코딩 설정 (한글 깨짐 방지)

Settings → Editor → File Encodings에서 아래와 같이 설정합니다.

```
Default encoding: UTF-8
Transparent native-to-ascii conversion: ✅
```

---

## 6. 실행 확인

`src/main/java/.../AdminBeApplication.java`를 실행합니다. 콘솔에 오류 없이 로그가 올라오면 정상입니다.

Mac OS에서 `MacOSDnsServerAddressStreamProvider` 관련 netty 경고는 무시해도 됩니다.

---

## 7. Swagger 확인

`http://localhost:8080/swagger`에 접속해 API 문서가 보이는지 확인합니다. 포트를 변경했다면 해당 포트로 접속합니다.

---

## 문제 해결

- **한글이 이미 깨진 경우**: 5번 설정을 완료한 뒤, 깨진 파일의 내용을 GitHub에서 다시 복사해 붙여넣습니다.
- **DB 연결 오류**: `web-admin` 스키마 존재 여부와 비밀번호를 확인합니다. 동일 포트에서 다른 DB가 실행 중인지도 확인합니다.
- **기타**: 선배 개발자 또는 팀원에게 문의합니다.
