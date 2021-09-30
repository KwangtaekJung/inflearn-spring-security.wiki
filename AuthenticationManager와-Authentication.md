### AuthenticationManager와 Authentication
- SecurityContextHolder는 Authentication을 담고 있을 뿐이고 인증을 수행하지는 않는다.
- 실제 스프링 시큐리티에서 인증(Authentication)은 AuthenticationManager가 한다.  
  - 구현체는 ProviderManager

`Authentication authenticate(Authentication authentication) throws AuthenticationException;`
  - 인자로 받은 Authentication이 유효한 인증인지 확인하고 Authentication 객체를 리턴한다.
  - 인증을 확인하는 과정에서 비활성 계정, 잘못된 비번, 잠긴 계정 등의 에러를 던질 수 있다.

- 인자로 받은 Authentication
  - 사용자가 입력한 인증에 필요한 정보(username, password)로 만든 객체. (폼 인증인 경우)
  - Authentication
    - Principal: “keesun”
    - Credentials: “123”

- 유효한 인증인지 확인
  - 사용자가 입력한 password가 UserDetailsService를 통해 읽어온 UserDetails 객체에 들어있는 password와 일치하는지 확인 `=> retrieveUser()에서 수행됨. 이때 우리가 만든 DetailsService의 구현체(AccountService)를 사용함.`
  - 해당 사용자 계정이 잠겨 있진 않은지, 비활성 계정은 아닌지 등 확인 `=> preAuthenticationChecks.check(user);`

- Authentication 객체를 리턴
  - Authentication `=> UsernamePasswordAuthenticationToken 타입임.`
    - Principal: UserDetailsService에서 리턴한 그 객체 (User)
    - Credentials: 
    - GrantedAuthorities
