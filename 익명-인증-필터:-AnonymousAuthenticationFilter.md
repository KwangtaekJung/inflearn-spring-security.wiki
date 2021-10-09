### 익명 인증 필터: AnonymousAuthenticationFilter
- https://docs.spring.io/spring-security/site/docs/5.1.5.RELEASE/reference/htmlsingle/#anonymous

- 현재 SecurityContext에 Authentication이 null이면 “익명 Authentication”을 만들어 넣어주고, null이 아니면 아무일도 하지 않는다.
  - 이 후에는 사용자가 인증되었는지 여부를 판단하는 것이 아니라 익명 사용자인지 판단하면 된다. => null object pattern의 개념임

- 기본으로 만들어 사용할 “익명 Authentication” 객체를 설정할 수 있다.
```java
http.anonymous()
        .principal()
        .authorities()
        .key()
```

- 참고
  - null object pattern
    - 코드에서 null을 체크하는 것이 아니라 null을 대변하는 객체를 만들어서 사용하는 패턴
    - https://en.wikipedia.org/wiki/Null_object_pattern
