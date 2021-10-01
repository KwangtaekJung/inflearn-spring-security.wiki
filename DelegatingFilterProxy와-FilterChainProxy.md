### DelegatingFilterProxy와 FilterChainProxy
- 서블릿 컨테이너(톰캣) > 서블릿 스펙을 지원 > 필터라는 개념이 있음.
  - 서블릿 필터
    - 어떤 요청의 앞뒤에서 특정 처리 로직을 넣을 수 있는 인터셉터의 개념
    - 필터의 구현체 중 하나가 DelegatiingFilterProxy > 자기가 직접 처리하지 않고 다른 스프링 빈에게 위임하는 필터

- DelegatingFilterProxy
  - 일반적인 서블릿 필터.
  - 서블릿 필터 처리를 스프링에 들어있는 빈으로 위임하고 싶을 때 사용하는 서블릿 필터.
  - 타겟 빈 이름을 설정한다.
  - 스프링 부트 없이 스프링 시큐리티 설정할 때는 AbstractSecurityWebApplicationInitializer를 사용해서 등록.
  - 스프링 부트를 사용할 때는 자동으로 등록 된다. (SecurityFilterAutoConfiguration)

- FilterChainProxy
  - 보통 “springSecurityFilterChain” 이라는 이름의 빈으로 등록된다.

![image](https://user-images.githubusercontent.com/78452555/135695116-9d46373f-3f39-4c39-95fc-79e850b02b80.png)

