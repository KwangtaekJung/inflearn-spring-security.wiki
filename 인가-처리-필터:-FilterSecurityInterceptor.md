### 인가 처리 필터: FilterSecurityInterceptor
- https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#filter-security-interceptor

- HTTP 리소스 시큐리티 처리를 담당하는 필터. AccessDecisionManager를 사용하여 인가를 처리한다.

- HTTP 리로스 시큐리티 설정
```java
        http.authorizeRequests()
                .mvcMatchers("/", "/info", "/account/**", "/signup").permitAll()
                .mvcMatchers("/admin").hasAuthority("ROLE_ADMIN")
                .mvcMatchers("/user").hasRole("USER") //hoaRole을 사용하면 "ROLE_" prefix는 생략할 수 있다.
                .anyRequest().authenticated()
//              .anyRequest().fullyAuthenticated()  //rememberMe 기반으로 접근을 허용한 경우라도 재인증을 요청할 경우
//              .anyRequest().anonymous()  //특수한 형태로 익명 사용자에게만 접근을 허용할 수도 있다.
                .expressionHandler(expressionHandler());
```

- 
