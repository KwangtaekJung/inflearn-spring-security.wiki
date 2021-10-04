### 로그아웃 처리 필터: LogoutFilter

여러 LogoutHandler를 사용하여 로그아웃 시 필요한 처리를 하며 이후에는 LogoutSuccessHandler를 사용하여 로그아웃 후처리를 한다.

- 로그아웃 페이지를 보여주는 것은 DefaultLogoutPageGeneratingFilter 이다.
  - Logout을 클릭하면 LogoutHandler에서 처리된다.

- LogoutHandler (기본적을 아래 2개의 핸들러가 설정됨.)
  - CsrfLogoutHandler
  - SecurityContextLogoutHandler

- LogoutSuccessHandler
  - SimplUrlLogoutSuccessHandler

- 로그아웃 필터 설정
```java
http.logout()
        .logoutUrl("/logout")
        .logoutSuccessUrl("/")  //기본적으로는 /login 페이지로 간다.
        .logoutRequestMatcher()
        .invalidateHttpSession(true)
        .deleteCookies()
        .addLogoutHandler()
        .logoutSuccessHandler();
```

- WebAsyncManagerIntegrationFilter
- SecurityContextPersistenceFilter
- HeaderWRiterFilter
- CsrfFilter
- LogoutFilter