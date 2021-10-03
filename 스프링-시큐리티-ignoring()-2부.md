### 스프링 시큐리티 ignoring() 2부
```java
http.authorizeRequests()
.requestMatchers(PathRequest.toStaticResources().atCommonLocations()).permitAll()
```

이런 설정으로도 같은 결과를 볼 수는 있지만 스프링 시큐리티 필터가 적용된다는 차이가 있다.  
- 동적 리소스는 http.authorizeRequests()에서 처리하는 것을 권장합니다.  
  - 루트 페이지의 경우는 permitAll이지만,  
    ingore에서 처리하기보다는 인증을 과정을 거치게 해서 이미 인증을 한 사용자의 특정 정보를 보여줄 수도 있다.  
    페이지 접속은 다 허용하지만 인증한 경우와 안 한 경우 보여주는 정보를 다르게 할 수도 있으므로 인증 절차를 거쳐서 해당 정보들을 획득할 수 있게 한다.
- 정적 리소스는 WebSecurity.ignore()를 권장하며 예외적인 정적 자원 (인증이 필요한 정적 자원이 있는 경우)는 http.authorizeRequests()를 사용할 수 있습니다.  

```java
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .mvcMatchers("/", "/info", "/account/**").permitAll()
                .mvcMatchers("/admin").hasRole("ADMIN")
                .mvcMatchers("/user").hasRole("USER")
//                .requestMatchers(PathRequest.toStaticResources().atCommonLocations()).permitAll() // 위에서 ignore 설정한 것과 효과는 같지만...
                .anyRequest().authenticated()
                .accessDecisionManager(accessDecisionManager())
                .and()
            .formLogin()
                .and()
            .httpBasic();
    }
```