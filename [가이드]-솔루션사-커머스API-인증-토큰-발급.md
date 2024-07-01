## 커머스API 인증 토큰 유형

커머스API를 호출하려면 먼저 인증 토큰 발급 요청 API를 호출하여 인증 토큰을 발급받아야 합니다. 이때 인증 토큰 유형(type)에 따라 발급받는 인증 토큰의 리소스 권한이 결정됩니다.

인증 토큰 유형 | 권한 | 사용 가능 API 예시
-- | -- | --
`SELF` | 솔루션사 시스템 전용 API | ▸ JWE 해석 API<br> ▸ 사용 승인 API<br> ▸ 사용 해지 승인 API
`SELLER` | 솔루션을 사용하는 판매자의 스마트스토어 데이터에 접근하여 명령을 수행하는 API | ▸ 상품 관리 관련 API<br> ▸ 주문 수집/처리 관련 API<br> ▸ 판매자 주소록 관련 API

## 인증 토큰 유효 시간

- 기본 유효 시간: 180분
- 유효 시간 만료 시 해당 인증 토큰으로는 API 호출 불가
- 남은 유효 시간이 30분 미만인 경우 새 인증 토큰 발급 가능
  - 기존 인증 토큰은 유효 시간 만료 이전까지 사용 가능
- `SELLER` 유형 인증 토큰은 판매자(account_id)별로 별도 유효 시간 산정

## 인증 토큰 발급 요청 API 호출 URL 예시
- 호출 API: [인증] 인증 토큰 발급 요청 (`POST /v1/oauth2/token`)
```plain
POST /external/v1/oauth2/token HTTP/1.1
Host: api.commerce.naver.com
Content-Type: application/x-www-form-urlencoded
```

인증 토큰 유형 | Request body (POST Payload)
-- | --
`SELF` | client_id={{솔루션 애플리케이션 ID}}&timestamp={{api_timestamp}}&client_secret_sign={{api_signature}}&grant_type=client_credentials&type=SELF
`SELLER` | client_id={{솔루션 애플리케이션 ID}}&timestamp={{api_timestamp}}&client_secret_sign={{api_signature}}&grant_type=client_credentials&type=SELLER&account_id={{판매자 UID}}

---

_(마지막 변경일: 2024년 7월 1일)_