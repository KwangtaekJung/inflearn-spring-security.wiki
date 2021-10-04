### CSRF 어택 방지 필터: CsrfFilter
#### CSRF 어택 방지 필터
- 원치 않는 요청을 임의로 만들어서 보내는 것
- 인증된 유저의 계정을 사용해 악의적인 변경 요청을 만들어 보내는 기법.
- https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)
- https://namu.wiki/w/CSRF
- CORS를 사용할 때 특히 주의 해야 함.
  - 타 도메인에서 보내오는 요청을 허용하기 때문에...
  - https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

![image](https://user-images.githubusercontent.com/78452555/135785681-c4a4e33e-cc96-4bf4-b8d9-b7ce40fcb301.png)

- 의도한 사용자만 리소스를 변경할 수 있도록 허용하는 필터
  - CSRF 토큰을 사용하여 방지.
  - 은행이 발급한 토큰이 포함되어 있지 않거나 부정확한 토큰일 경우 제한한다.
  - 공격자 사이트에서 정확한 토큰을 가지고 있기는 거의 불가능하다?? 왜??

![image](https://user-images.githubusercontent.com/78452555/135785752-5fde3f3b-6e4d-4f77-aa9e-eaf2e50c3e2e.png)

- 폼 기반 인증에는 csrf를 거의 반드시 사용해야 하겠지만, Rest API에는 번거로울 수 있따.
  - csrf를 끌 수도 있긴하다.
  ```java
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .mvcMatchers("/", "/info", "/account/**").permitAll()
                .mvcMatchers("/admin").hasRole("ADMIN")
                .mvcMatchers("/user").hasRole("USER")
                .anyRequest().authenticated()
                .accessDecisionManager(accessDecisionManager())
                .and()
            .formLogin()
                .and()
            .httpBasic();

        http.csrf().disable();  //<== 여기

        SecurityContextHolder.setStrategyName(SecurityContextHolder.MODE_INHERITABLETHREADLOCAL);
      }
```

