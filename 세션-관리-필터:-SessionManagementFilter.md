### 세션 관리 필터: SessionManagementFilter
- https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#session-mgmt

- 세션 변조 방지 전략 설정: sessionFixation
  - 세션 변조: https://www.owasp.org/index.php/Session_fixation
  - none => 세션 변조 방지를 사용하지 않겠다.
  - newSession => 매번 새로운 세션을 만들겠다.
  - migrateSession (서블릿 3.0- 컨테이너 사용시 기본값) => 기존 세션 정보를 사용한다.
  - changeSessionId (서브릿 3.1+ 컨테이너 사용시 기본값)
    - 세션을 새로 만드는 것이 아니라 SessionId만 변경하는 전략. migrateSession 전략보다 빠르다.
  - https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#nsa-session-management-attributes

- 유효하지 않은 세션을 리다이렉트 시킬 URL 설정
  - invalidSessionUrl

- 동시성 제어: maximumSessions
  - 추가 로그인을 막을지 여부 설정 (기본값, false)
  - https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#nsa-concurrency-control

- 세션 생성 전략: sessionCreationPolicy
  - IF_REQUIRED (기본값) => 필요하면 만든다.
  - NEVER => 스프링 시큐리티에서는 만들지 않는다. 하지만 기본에 만들어진 세션이 있다면 그것을 쓰겠다.
  - STATELESS => 세션이 있어도 스프링 시큐리티에서는 세션을 사용하지 않는다.
  - ALWAYS

```java
        http.sessionManagement()
               .sessionFixation()
                    .changeSessionId()
                    .invalidSessionUrl("/login")
                .maximumSessions(1)
                    .maxSessionsPreventsLogin(false); //추가 로그인을 막지 않고 기존 세션을 만료시킨다. 

        http.sessionManagement()
                        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED);
```

#### 서비스를 제공하는 서버가 여러개 있고 서버 간에 세션을 공유해야 한다면 `Spring Session`을 사용하면 된다.
 - 스프링 클러스터를 쉽게 다룰 수 있다.
