### AccessDecisionManager 2부

- AccessDecisionManager 또는 Voter(AccessDecisionVoter)를 커스터마이징 하는 방법

- 계층형 ROLE 설정하기
  - AccessDesicionMamager를 커스터 마이징 하기
  ```java
  @Configuration
  @EnableWebSecurity // 빼도 된다. 스프링 부트 자동 설정이 알아서 추가해준다.
  @Order(Ordered.LOWEST_PRECEDENCE - 100)
  public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    AccountService accountService;

    public AccessDecisionManager accessDecisionManager() {
        RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
        roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER");

        DefaultWebSecurityExpressionHandler handler = new DefaultWebSecurityExpressionHandler();
        handler.setRoleHierarchy(roleHierarchy);

        WebExpressionVoter webExpressionVoter = new WebExpressionVoter();
        webExpressionVoter.setExpressionHandler(handler);

        List<AccessDecisionVoter<? extends Object>> voters = Arrays.asList(webExpressionVoter);
        return new AffirmativeBased(voters);
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .mvcMatchers("/", "/info", "/account/**").permitAll()
                .mvcMatchers("/admin").hasRole("ADMIN")
                .mvcMatchers("/user").hasRole("USER")
                .anyRequest().authenticated()
                .accessDecisionManager(accessDecisionManager())
                .and()
            .formLogin()
                .and()
            .httpBasic();
    }
  ```

  - ExpressionHandler를 커스터 마이징하기 `=>기본설정 부분은 제외하고 필요한 부분만 커스터마이징한다.`
  ```java
  @Configuration
  @EnableWebSecurity
  public class SecurityConfig extends WebSecurityConfigurerAdapter {

      public SecurityExpressionHandler expressionHandler() {
          RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
          roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER");

          DefaultWebSecurityExpressionHandler handler = new DefaultWebSecurityExpressionHandler();
          handler.setRoleHierarchy(roleHierarchy);

          return handler;
      }

      @Override
      protected void configure(HttpSecurity http) throws Exception {
          http.authorizeRequests()
                  .mvcMatchers("/", "/info", "/account/**").permitAll()
                  .mvcMatchers("/admin").hasRole("ADMIN")
                  .mvcMatchers("/user").hasRole("USER")
                  .anyRequest().authenticated()
                  .expressionHandler(expressionHandler());
          http.formLogin();
          http.httpBasic();
      }

  }
  ```
