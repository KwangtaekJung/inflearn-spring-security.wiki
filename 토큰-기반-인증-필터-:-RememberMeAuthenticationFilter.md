### 토큰 기반 인증 필터 : RememberMeAuthenticationFilter
- 로그인 유지하기 기능이라고도 할 수 있다.
- 세션이 사라지거나 만료가 되더라도 쿠키 또는 DB를 사용하여 저장된 `토큰 기반으로 인증을 지원하는 필터`

- RememberMe 설정
  - 세션을 삭제해도 로그인을 다시 안해도 되는데, 
  - UsernamePasswordAuthenticationToken이 아닌 RememerMeAuthenticationToken을 사용하여 인증이 된다.
```java
http.rememberMe()
        .userDetailsService(accountService)
        .key("remember-me-sample");
```

- 쿠키 플러그인
  - https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg?hl=en
