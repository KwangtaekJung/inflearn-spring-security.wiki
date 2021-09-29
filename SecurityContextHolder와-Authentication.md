## 스프링 시큐리티: 아키텍처
### SecurityContextHolder와 Authentication
https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#core-components  

- SecurityContextHolder
  - SecurityContext 제공, 기본적으로 ThreadLocal을 사용한다.
    - ThreadLocal: 동일 thread에서 공유되는 저장소
- SecuriyContext
  - Authentication 제공.

![image](https://user-images.githubusercontent.com/78452555/134916684-67e788d9-26dc-4ffc-93f2-eac8c152d101.png)

- Authentication
  - Principal과 GrantAuthority 제공.

- Principal
  - “누구"에 해당하는 정보. (현재 인증된 사용자가 누구인가)
  - UserDetailsService에서 리턴한 그 객체.
  - 객체는 UserDetails 타입.
- GrantAuthority: 
  - “ROLE_USER”, “ROLE_ADMIN”등 Principal이 가지고 있는 “권한”을 나타낸다.
  - 인증 이후, 인가 및 권한 확인할 때 이 정보를 참조한다.

- UserDetails
  - 애플리케이션이 가지고 있는 유저 정보와 스프링 시큐리티가 사용하는 Authentication 객체 사이의 어댑터.
- UserDetailsService
  - 유저 정보를 UserDetails 타입으로 가져오는 DAO (Data Access Object) 인터페이스.
  - 구현은 마음대로! (우리는 스프링 데이터 JPA를 사용했습니다.)
