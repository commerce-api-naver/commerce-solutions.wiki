이 문서는 JWE 해석 API가 반환하는 정보가 커머스솔루션 플랫폼 정책에서 어떻게 해석되는지, 서비스와 어떻게 연결되어 있는지 설명하는 문서입니다.

파라미터의 각 스킴별 자세한 해석은 API 문서를 참고하세요.

파라미터명 | 의미 | 비고
-- | -- | --
roleGroupType | 인증한 회원이 선택한 판매자 스토어에 보유한 매니저 권한 | - 매니저 권한 도움말 보기: [매니저별 권한이 어떻게 되나요?](https://help.sell.smartstore.naver.com/faq/content.help?faqId=3734) <br> - 매니저 권한 분류 <br>&emsp;- REPRESENT(통합 매니저):  커머스솔루션 사용 신청 가능 <br>&emsp;- MANAGER_GROUP(그룹 매니저):  커머스솔루션 사용 신청 가능 <br>&emsp;- ACCOUNT(주 매니저):  ACCOUNT (주 매니저) → roleGroupDetailType 값이 **없는** 경우에만 커머스솔루션 사용 신청 가능 <br>&emsp;- ACCOUNT_SUB(부매니저)
roleGroupDetailType | 인증한 회원이 선택한 판매자 스토어에 보유한 매니저 세부 권한 | - 매니저 세부 권한 분류 <br>&emsp;- INFLUENCER(인플루언서) <br>&emsp;- AGENCY(대행사)
channelName | 스토어명(대표 채널명) | 스토어에 여러 개의 채널이 매핑된 경우 대표 채널명이 반환됩니다.
representImageUrl | 스토어 프로필 이미지 URL | 판매자가 스토어에 설정한 대표 이미지를 의미합니다.
accountUid | 판매자 계정 UID | 판매자 계정 UID로, 스토어 매핑을 위한 키값이 됩니다.
representType | 판매자 유형 | 국내판매자/해외판매자개인판매자/개인사업자/법인사업자
actionGrade | 판매자 등급 | - 판매자 등급 산정 기준 도움말 보기: [판매자 등급 산정 기준이 어떻게 되나요?](https://help.sell.smartstore.naver.com/faq/content.help?faqId=4360)<br> - 판매자 등급 파라미터 의미<br>&emsp;- ZERO: 플래티넘(Code: 00)<br>&emsp;- FIRST: 프리미엄(Code: 01)<br>&emsp;- SECOND: 빅파워(Code: 02)<br>&emsp;- THIRD: 파워(Code: 03)<br>&emsp;- FOURTH: 새싹(Code: 04)<br>&emsp;- FIFTH: 씨앗(Code: 05)
accountAuthentication | 커머스API 호출 가능 여부<br>(판매자 인증 true/false/null) | - 사용자 스토어 커머스API 호출 가능 여부를 제공합니다.<br>- 값이 "true"라면, 해당 'accountUid'로 커머스API 호출이 가능함을 의미합니다. (솔루션을 이미 사용중으로 지금 바로 해당 스토어의 커머스API 호출이 가능)<br>- 값이 "false또는 null(값 없음)"이라면, 판매자가 솔루션을 사용하지 않고 있기 때문에 해당 'accountUid'로 커머스API 호출이 불가능함을 의미합니다.
approveSubscriptionYn | 솔루션 사용 가능 여부<br>(true/false) | - true: 조회에 사용한 판매자 인증 JWE로 솔루션 사용 승인 API를 통해 판매자 인증을 진행할 수 있음을 의미합니다.<br> - false: 이미 사용중이거나 사용할 수 없는 판매자 유형이거나 그 밖의 이유로 판매자 인증에는 사용할 수 없음을 의미합니다.
impossibleReason | 대표 사용 불가 사유 | 솔루션 사용 가능 여부가 N일 때 대표 사용 불가 사유가 추가로 반환됩니다.
status | 솔루션 사용 상태 | [[가이드] 커머스솔루션의 상태](https://github.com/commerce-api-naver/commerce-solutions/wiki/%5B%EA%B0%80%EC%9D%B4%EB%93%9C%5D-%EC%BB%A4%EB%A8%B8%EC%8A%A4%EC%86%94%EB%A3%A8%EC%85%98%EC%9D%98-%EC%83%81%ED%83%9C-%EC%A0%95%EB%B3%B4#%ED%8C%90%EB%A7%A4%EC%9E%90%EC%9D%98-%EC%86%94%EB%A3%A8%EC%85%98-%EA%B5%AC%EB%8F%85-%EC%83%81%ED%83%9C) 관련 정보를 참고합니다.
round | 솔루션 사용 회차 정보 | 솔루션 사용 상태가 사용 중일 때 추가로 반환됩니다.
planId | 솔루션 사용 요금제 ID | 솔루션 사용 상태가 사용 중일 때 추가로 반환됩니다.
solutionId | 솔루션 ID | 판매자 인증을 진행한 솔루션 ID입니다.

---

_(마지막 변경일: 2024년 7월 1일)_