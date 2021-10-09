### Authencation과 SecurityContextHodler
- AuthenticationManager가 인증을 마친 뒤 리턴 받은 Authentication 객체의 행방은?
  - SecurityContextHolder에 넣어서 ThreadLocal에 저장한다.

- UsernamePasswordAuthenticationFilter
  - 폼 인증을 처리하는 시큐리티 필터
  - 인증된 Authentication 객체를 SecurityContextHolder에 넣어주는 필터
  - SecurityContextHolder.getContext().setAuthentication(authentication)

- SecurityContextPersisenceFilter
  - SecurityContext를 HTTP session에 캐시(기본 전략)하여 여러 요청에서 Authentication을 공유하는 필터.
  - SecurityContextRepository를 교체하여 세션을 HTTP session이 아닌 다른 곳에 저장하는 것도 가능하다.

***

- 세션은 클라이언트 별로 서버에 저장되는 정보이다.
  - 세션을 어떻게 생성하고 이용하는지는 서버 구현 나름이다?? 
  - Spring Web MVC에서는 HttpSession을 주입해야 할 때, 내부적으로 Servlet Container에게 Session을 달라고 한다.
    - Session의 생성 자체는 Servlet Container가 한다.
    - 로그인 과정에서 전달된 인증된 User 정보를 session에 저장할 수 있다. 
      -> 수작업으로 로그인 만들기?? 스프링 시큐리티를 사용하면 편리하게 구현할 수 있게 되는 것인가??
  - Spring Security에서는 언제 생성되고 어떻게 이용되는가???
    - Spring Security의 filter 중 어딘가에서 session을 만들고(Servlet Container에 생성 요청) ThreadLocal에 넣을 것 같음. 어디일까?
    - SecurityContext를 Http session에 캐시하는 형태로 이용한다.

***
### 참고 사이트
- [Http Session](https://medium.com/@kwangsoo/http-session-c8869ae182e6)
  -  session이란 서버가 해당 서버(웹)로 접근(request)한 클라이언트(사용자)를 식별하는 방법
- [[JAVA] ThreadLocal](https://velog.io/@skygl/ThreadLocal)
  ```java
  public class SessionThreadLocal {
    private static final ThreadLocal<HttpSession> threadLocal;

    static {
        threadLocal = new ThreadLocal<>();
    }

    public static void set(HttpSession session) {
        threadLocal.set(session);
    }

    public static void unset() {
        threadLocal.remove();
    }

    public static HttpSession get() {
        return threadLocal.get();
    }
  }
  ```
- [HttpSession은 "언제" 만들어질까?](https://soon-devblog.tistory.com/2)
- [Authentication/Authorization 기능 구현(1) - interceptor vs spring security](https://soon-devblog.tistory.com/4?category=1026232)
  - 대부분의 웹 어플리케이션은 Authentication(인증)/Authorization(권한) 기능을 구현하고 있습니다. 
  - 인증된 사용자 정보를 저장하기 위해 Session 혹은 JWT(JSON Web Token)를 이용할 수 있는데, 이 포스트에서는 Session에 저장한다고 가정하겠습니다. 
  - A/A기능을 구현하기 위해서 Spring-security가 정교화되기 전까지는 직접 Session에 접근하여 조작했습니다.
  - Spring-security도 Session을 이용하지만 out-of-box로 구현되어 있어, 정형화된 API를 이용해 A/A를 구현할 수 있습니다. 뿐만 아니라 보안적인 이슈까지도 처리할 수 있습니다. 
- [Authentication/Authorization 기능 구현(2) - interceptor vs spring security](https://soon-devblog.tistory.com/5?category=1026232)
- [JWT(Json Web Token)란?](https://soon-devblog.tistory.com/9?category=1026232)
- [Springboot-Angular-JWT기반 A/A기능 구현(1)](https://soon-devblog.tistory.com/10?category=1026232)
- [Springboot-Angular-JWT기반 A/A기능 구현(2)](https://soon-devblog.tistory.com/12?category=1026232)