## 솔루션 사용자 JWT 소개
- 이 문서는 '바로 사용' 형 솔루션의 신규 사용 신청자 또는 기존 사용자의 정보가 담긴 JWT의 구성요소를 설명하고 있습니다.
- JWT는 커머스솔루션마켓 또는 스마트스토어센터 솔루션목록에서 사용자의 [신청하기] 또는 [사용하기] 버튼 선택 시 솔루션 페이지로 이동하며 전달됩니다.
- 안전한 JWT 사용을 위해 토큰 값의 유효성 검증 등 추가 대응 절차가 반드시 반영되어야 합니다. 하단 [JWT 이용 시 주의사항](https://github.com/commerce-api-naver/commerce-solutions/wiki/%5B%EA%B0%80%EC%9D%B4%EB%93%9C%5D-%EC%86%94%EB%A3%A8%EC%85%98-%EC%82%AC%EC%9A%A9%EC%9E%90-JWT-%EA%B5%AC%EC%84%B1%EC%9A%94%EC%86%8C-%EB%B0%8F-%EC%97%B0%EB%8F%99-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD#jwt-%EC%9D%B4%EC%9A%A9-%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD) 영역을 참조하세요.

## JWT 구성 정보
### HEADER
파라미터 명 | 의미 | 비고
-- | -- | --
alg | 알고리즘 | JWT 서명값 생성시 사용한 알고리즘을 표현합니다.JWT 검증 시 대상 알고리즘으로 유효성 검증을 해야 합니다.

### PAYLOAD
파라미터 명 | 의미 | 비고
-- | -- | --
iss | JWT 발급자 | 고정 값으로만 표현됩니다.<br>▸ 값: "merc"
sub | JWT 발급 상세 유형 | 고정 값으로만 표현됩니다.<br>▸ 값: "SELLER_INFO"
iat | JWT 발급 일시 | 생성된 JWT의 생성 일시를 초 단위까지 표현합니다. (UNIX Time 형식)
exp | JWT 만료 일시 | 생성된 JWT의 만료 일시를 초 단위로 표현합니다. (UNIX Time 형식)<br>대상 JWT는 '발급 일시(iat)'서부터 '만료 일시(exp)'까지만 유효합니다.<br>▸ JWT 처리 시점이 대상 JWT의 만료 일시 값 이후 시점인 경우 해당 JWT는 유효하지 않습니다.<br>▸ 통상적인 JWT 토큰 값은 생성 이후 60초간 유효합니다. (단, 사용 특성에 따라 만료 일시는 변동될 수 있습니다.)
solutionId | 솔루션ID | 사용자가 사용하려는 솔루션의 ID를 표현합니다.
accontUid | 스마트스토어 계정 UID | 개별 스토어를 구분하는 용도로 표현합니다.<br>▸ 이 값은 각 스토어 계정별로 고유한 값으로 사용자/스토어 매핑을 위한 키 값으로 활용할 수 있습니다.
roleGroupType | 사용자 '매니저 권한' 유형 | 솔루션을 사용하려는 스마트스토어 내에서 사용자 보유한 '매니저 권한' 유형을 표현합니다.<br>매니저 권한 분류:<br>▸ REPRESENT (통합 매니저)<br>▸ MANAGER_GORUP (그룹 매니저)<br>▸ ACCOUNT (주 매니저)<br>▸ ACCOUNT_SUB (부 매니저) → 커머스솔루션 사용 불가능 <br>매니저 권한 도움말 보기 : [매니저별 권한이 어떻게 되나요?](https://help.sell.smartstore.naver.com/faq/content.help?faqId=3734)
channelName | 스마트스토어 이름 (대표 채널명) | 사용자가 솔루션 사용 대상으로 지정한 스토어의 이름을 표현합니다.<br>대상 스토어 계정이 다수의 전시 채널(스마트스토어/쇼핑윈도)을 보유한 경우 대표 전시 채널로 설정한 1개 이름이 제공됩니다.<br>▸ 도움말 보기: [스마트스토어 판매자 비즈니스-계정-채널 구조 공식 매뉴얼](https://sell.smartstore.naver.com/#/center-notice/detail/100000027)
representImageUrl | 스토어 대표 이미지 URL | 사용자가 솔루션 사용 대상으로 지정한 스토어의 대표 이미지 URL을 표현합니다.<br>스토어 대표 이미지가 설정되지 않은 경우 이 값은 null입니다.
defaultChannelNo | 대표 채널 번호 | 사용자가 솔루션 사용 대상으로 지정한 스토어 계정에 설정한 대표 전시 채널의 채널 번호를 표현합니다.<br>▸ 도움말 보기: [스마트스토어 판매자 비즈니스-계정-채널 구조 공식 매뉴얼](https://sell.smartstore.naver.com/#/center-notice/detail/100000027)
type | 대표 채널 유형 | 사용자가 솔루션 사용 대상으로 지정한 스토어 계정의 대표 전시 채널 유형을 표현합니다.<br>▸ STOREFARM : 스마트스토어 채널 유형<br>▸ WINDOW : 쇼핑윈도 채널 유형
url | 대표 채널 스토어URL | 사용자가 솔루션 사용 대상으로 지정한 스토어 계정의 대표 전시 채널 URL을 표현합니다.
categoryId | 대표 판매 카테고리 | 솔루션 사용 대상 스마트스토어의 대표 판매 카테고리를 표현합니다.<br>이 값은 사용자가 스마트스토어 설정으로 지정한 값입니다.
representType | 판매자 유형 | 사용자의 판매자 유형 구분을 표현합니다.<br>판매자 유형 구분:<br>▸ DOMESTIC_PERSONAL (국내 개인)<br>▸ DOMESTIC_BUSINESS (국내 사업자)<br>▸ OVERSEAS_PERSONAL (해외 개인)<br>▸ OVERSEAS_BUSINESS (해외 사업자)
businessType | 사업자 유형 | 사용자의 사업자 유형을 표현합니다. (판매자 유형이 '국내 사업자'인 경우만 제공)<br>사업자 유형 구분:<br>▸ CORPORATION (법인 사업자)<br>▸ PRIVATE (개인 사업자)<br>▸ SIMPLE (간이 사업자)
businessRegisterationNumber | 사업자 번호 | 사용자의 사업자 번호를 표현합니다. (판매자 유형이 '국내 사업자'인 경우만 제공)
actionGrade | 판매자 등급 | 사용자가 솔루션 사용 대상으로 지정한 스토어의 판매자 등급을 표현합니다.<br>판매자 등급 산정 기준 도움말 보기 : [판매자 등급 산정 기준이 어떻게 되나요?](https://help.sell.smartstore.naver.com/faq/content.help?faqId=4360)<br>판매자 등급 구분:<br>▸ ZERO (플래티넘)<br>▸ FIRST (프리미엄)<br>▸ SECOND (빅파워)<br>▸ THIRD (파워)<br>▸ FOURTH (새싹)<br>▸ FIFTH (씨앗)
serviceSatisfactionGrade | 굿서비스 여부 | 사용자가 솔루션 사용 대상으로 지정한 스토어의 굿서비스 대상 여부를 boolean 값으로 표현합니다.<br>굿서비스 선정 기준 도움말 보기 : [굿서비스 선정 기준을 알고 싶어요.](https://help.sell.smartstore.naver.com/faq/content.help?faqId=4357)
planId | 솔루션 요금제ID | 사용자가 선택하여 이용중인 솔루션의 요금제 ID 값을 표현합니다.<br>대상 사용자의 '솔루션 사용 상태'가 <사용중>일 때에만 제공합니다.<br>▸ <결제실패중> 등과 같이 사용에 준하는 상태일 때에도 제공합니다.
subscriptionId | 솔루션 사용ID | 사용자의 솔루션 사용 라이프 사이클을 구분하는 ID 값을 표현합니다.<br>사용 신청 ~ 해지)이 값은 사용자의 솔루션 사용 신청 시 최초로 생성되며, 해지 이전까지 동일 값으로 계속 유지됩니다.<br>해지 후 재사용을 신청할 경우 이전과는 다른 ID 값으로 제공합니다.
round | 솔루션 현재 사용 회차 정보 | 사용자의 솔루션 이용요금 결제 주기에 따른 현재 회차 정보를 표현합니다.<br>대상 사용자의 '솔루션 사용 상태'가 <사용중>일 때에만 제공합니다.<br>▸ 무료 이용 회차인 경우 이 필드 값은 0으로 제공됩니다.
roundEndDate | 솔루션 현재 사용 회차 종료일 | 사용자의 솔루션 이용요금 결제 주기에 따른 현재 회차의 종료일시를 표현합니다.<br>UNIX Time 형식: 밀리초 단위까지 표현합니다. (13자리)
downgradeTargetRound | 다운그레이드 예정 회차 | 사용자가 사용하는 솔루션 요금제의 다운그레이드 전환 예정 회차를 표현합니다.<br>솔루션 요금제의 다운그레이드를 예약한 경우만 제공합니다.
downgradePlanId | 다운그레이드 예정 요금제ID | 사용자가 사용하는 솔루션 요금제의 다운그레이드 전환 예정 요금제 ID를 표현합니다.<br>솔루션 요금제의 다운그레이드를 예약한 경우만 제공합니다.
status | 솔루션 사용 상태 | 사용자의 솔루션 사용 상태를 표현합니다.<br>▸ 도움말 보기: [[가이드] 커머스솔루션의 상태 관련 정보](https://github.com/commerce-api-naver/commerce-solutions/wiki/%5B%EA%B0%80%EC%9D%B4%EB%93%9C%5D-%EC%BB%A4%EB%A8%B8%EC%8A%A4%EC%86%94%EB%A3%A8%EC%85%98%EC%9D%98-%EC%83%81%ED%83%9C-%EC%A0%95%EB%B3%B4)

## JWT 샘플

### 토큰 값 샘플

```plain
eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJtZXJjIiwic3ViIjoiU0VMTEVSX0lORk8iLCJleHAiOjE3MDQ4NzY1NzAsImlhdCI6MTcwNDg3NjUxMCwic29sdXRpb25JZCI6IlVCc080dGQ1akVibDZ3Zm53WnI2RyIsImFjY291bnRVaWQiOiJ0ZXN0QWNjb3VudFVpZCIsInJvbGVHcm91cFR5cGUiOiJBQ0NPVU5UIiwiY2hhbm5lbE5hbWUiOiLsiqTthqDslrQg7J2066aEIiwiZGVmYXVsdENoYW5uZWxObyI6MTU0OCwidHlwZSI6IldJTkRPVyIsInVybCI6InVybCIsInJlcHJlc2VudEltYWdlVXJsIjoid3d3Lm5hdmVyLmNvbSIsImNhdGVnb3J5SWQiOiJjYXRlZ29yeUlkIiwicmVwcmVzZW50VHlwZSI6IkRPTUVTVElDX0JVU0lORVNTIiwiYnVzaW5lc3NUeXBlIjoiQ09SUE9SQVRJT04iLCJhY3Rpb25HcmFkZSI6IlRISVJEIiwic2VydmljZVNhdGlzZmFjdGlvbkdyYWRlIjpmYWxzZSwicGxhbklkIjoiSlVOSVRfUExBTl9JRF8wMDAiLCJzdWJzY3JpcHRpb25JZCI6InlOa205bkdCU1REV0R0TGJ0OWlDVyIsInJvdW5kIjoxLCJyb3VuZEVuZERhdGUiOjE3MDc0Njg1MTA1NDUsInN0YXR1cyI6IlNVQlNDUklCSU5HIn0.aCG1NS73OSP76jAfDDfIzMA6OAY-R_FItdb4l-I4iJEcobfFzWBnc4DWWtfv8PehpQSr2o_wrnneudKyescHLF263OY35G4VjojuwDKpzjB_Zki61Jdo2D1GU1C4VJ5Wg2KUXnpCfu9yWddOASd4PWNHcDgC3dXFEfRdYhoUOzU_VG9ArPXm1TZZNQTAf7-QwPb9sQ0ESW45_CYcxAEowjOg8P5D2tBxlO2MgmYnhl4BRbalkNUmjJ6rjwM-kSPINuOeiiIs7igikzP2uzDohvW2jiR2ysed4ZxRapbdvAwZo-SaSMWsovsVzyL8OWK8kBXIbyNZV1VJspcJkBB7IQ
```

### 샘플의 디코드 결과

HEADER
```json
{
  "alg": "RS256"
}
```

PAYLOAD
```json
{
  "iss": "merc",
  "sub": "SELLER_INFO",
  "exp": 1704876570,
  "iat": 1704876510,
  "solutionId": "UBsO4td5jEbl6wfnwZr6G",
  "accountUid": "testAccountUid",
  "roleGroupType": "ACCOUNT",
  "channelName": "스토어 이름",
  "defaultChannelNo": 1548,
  "type": "WINDOW",
  "url": "url",
  "representImageUrl": "www.naver.com",
  "categoryId": "categoryId",
  "representType": "DOMESTIC_BUSINESS",
  "businessType": "CORPORATION",
  "actionGrade": "THIRD",
  "serviceSatisfactionGrade": false,
  "planId": "JUNIT_PLAN_ID_000",
  "subscriptionId": "yNkm9nGBSTDWDtLbt9iCW",
  "round": 1,
  "roundEndDate": 1707468510545,
  "status": "SUBSCRIBING"
}
```

## JWT 이용 시 주의사항

**⚠ 중요: JWT 이용 솔루션은 아래 내용을 반드시 포함하여 구현하여야 합니다.**

- 솔루션은 JWT 수신 시 아래 3가지를 검증하여 대상 토큰의 유효성을 검증해야 합니다.
- 아래 3가지 유효성 검증이 모두 유효한 경우에만 대상 토큰 값을 신뢰하여 사용하도록 설계하시기 바랍니다.
- 검증 후 JWT 내 '스마트스토어 계정 UID(accountUid)'을 이용하여 개별 사용자를 구분하는 기준 식별자로 활용할 수 있도록 구현해야합니다.
- 또한, 검증 항목 중 어느 하나라도 검증에 실패한 경우 사용자를 아래 URL로 이동(Redirect)시켜야 합니다.
  - https://solution.smartstore.naver.com/ko/error
### 1. **제공받은 '솔루션 공개키(Public Key)'를 활용하여 토큰 값의 시그니처 검증 후 유효한 경우에만 신뢰해야 합니다.**
- 솔루션 공개키는 솔루션 별로 다른 값을 제공합니다.
- 솔루션 공개키를 이용하여 시그니처 검증에 실패한 경우 커머스솔루션마켓에서 발행한 유효한 토큰이 아닙니다.
### 2. **수신 일시가 'JWT 발급 일시(iat)` 이후이며, 'JWT 만료 일시(exp)' 이전인 경우에만 신뢰해야 합니다.**
- 수신 일시 기준은 솔루션 시스템의 시간을 참조하도록 하며, NTP(Network Time Protocol) 서비스를 활성화하여 수시로 표준시와 동기화하도록 유지해주시기 바랍니다.
- 'JWT 발급 일시(iat)' 이전에 전달된 토큰 값은 유효한 토큰이 아닙니다.
- 'JWT 만료 일시(exp)' 이후에 전달된 토큰 값은 유효한 토큰이 아닙니다.
- 'JWT 발급 일시'와 'JWT 만료 일시'의 시간차는 기본적으로 60초입니다.
### 3. **JWT 내 솔루션 ID가 사용자가 사용하려는 정상적인 솔루션인 경우에만 신뢰해야합니다.**
- 현재 운영중이지 않은 솔루션 ID인 경우 유효한 토큰이 아닙니다.
- 여러 솔루션을 운영중인 경우 JWT 내 솔루션 ID와 사용자가 사용하려는 솔루션이 동일 솔루션인지 검증해야 합니다.

---

_(마지막 변경일: 2024년 7월 1일)_