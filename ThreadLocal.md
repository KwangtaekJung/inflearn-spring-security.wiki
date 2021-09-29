### ThreadLocal
- Java.lang 패키지에서 제공하는 쓰레드 범위 변수. 즉, 쓰레드 수준의 데이터 저장소.
  - 일반적으로는 직접 ThreadLocal을 사용하지는 않음.
  - 같은 쓰레드 내에서만 공유.
  - 따라서 같은 쓰레드라면 해당 데이터를 메소드 매개변수로 넘겨줄 필요 없음.
  - SecurityContextHolder의 기본 전략.
    - 스프링 시큐리티가 알아서, 인증된 객체를 SecurityContextHolder로 감싸서 ThreadLocal에 넣어준다.

```java
public class AccountContext {

    private static final ThreadLocal<Account> ACCOUNT_THREAD_LOCAL
            = new ThreadLocal<>();

    public static void setAccount(Account account) {
        ACCOUNT_THREAD_LOCAL.set(account);
    }

    public static Account getAccount() {
        return ACCOUNT_THREAD_LOCAL.get();
    }

}
```
