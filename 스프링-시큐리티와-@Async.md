### 스프링 시큐리티와 @Async
- @Async를 사용한 서비스를 호출하는 경우
  - 쓰레드가 다르기 때문에 SecurityContext를 공유받지 못한다.
```java
SecurityContextHolder.setStrategyName(SecurityContextHolder.MODE_INHERITABLETHREADLOCAL);
```
  - SecurityContext를 자식 쓰레드에도 공유하는 전략.
  - @Async를 처리하는 쓰레드에서도 SecurityContext를 공유받을 수 있다.

- 참고
  - https://docs.oracle.com/javase/7/docs/api/java/lang/InheritableThreadLocal.html
