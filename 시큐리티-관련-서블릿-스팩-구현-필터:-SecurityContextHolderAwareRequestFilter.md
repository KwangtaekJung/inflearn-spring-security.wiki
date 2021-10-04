### 시큐리티 관련 서블릿 스팩 구현 필터: SecurityContextHolderAwareRequestFilter

#### 시큐리티 관련 서블릿 API를 구현해주는 필터
- 서블릿 3 스펙을 지원
- 자바 HttpServlet에도 시큐리티 관련 내용이 있음.
- 스프링 시큐리티에서 자바 서블릿의 시큐리티 관련 API를 사용할 수 있도록 지원해줌.
- 직접 사용할 일은 거의 없을 것으로 생각됨.
***
- HttpServletRequest#authenticate(HttpServletResponse)
- HttpServletRequest#login(String, String)
- HttpServletRequest#logout()
- AsyncContext#start(Runnable)

![image](https://user-images.githubusercontent.com/78452555/135933030-293b6c9b-98d3-4149-951a-b4e89b6ddba0.png)


