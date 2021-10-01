### AccessDecisionManager 1부
- 지금까지는 인증(Authentication) 관련된 내용이었음.
- 여기서는 Access Control, 인가(Authorization) 에 대한 내용을 다룬다.
  - 이미 인증을 거친 사용자가 서버의 특정 리소스에 접근하고 할 때 (웹 요청, 메서드 콜 등등) 허용 여부를 판단하는 것

- Access Control 결정을 내리는 인터페이스로, 구현체 3가지를 기본으로 제공한다. `=>허용하지 않는 것으로 판단되면 Exception 발생함.`
  - AffirmativeBased: 여러 Voter중에 한명이라도 허용하면 허용. 기본 전략.
  - ConsensusBased: 다수결
  - UnanimousBased: 만장일치

- AccessDecisionVoter
  - 해당 Authentication이 특정한 Object에 접근할 때 필요한 ConfigAttributes를 만족하는지 확인한다.
  - WebExpressionVoter: 웹 시큐리티에서 사용하는 기본 구현체, ROLE_Xxxx가 매치하는지 확인.
  - RoleHierarchyVoter: 계층형 ROLE 지원. ADMIN > MANAGER > USER
  - ...
  - 인증이 되었는지 여부도 허용 판단 조건 중 하나??
