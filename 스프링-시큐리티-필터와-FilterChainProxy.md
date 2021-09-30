### 스프링 시큐리티 Filter와 FilterChainProxy
#### 스프링 시큐리티가 제공하는 필터들
- WebAsyncManagerIntergrationFilter
- SecurityContextPersistenceFilter
- HeaderWriterFilter
- CsrfFilter
- LogoutFilter
- UsernamePasswordAuthenticationFilter
- DefaultLoginPageGeneratingFilter
- DefaultLogoutPageGeneratingFilter
- BasicAuthenticationFilter
- RequestCacheAwareFtiler
- SecurityContextHolderAwareReqeustFilter
- AnonymouseAuthenticationFilter
- SessionManagementFilter
- ExeptionTranslationFilter
- FilterSecurityInterceptor

#### 이 모든 필터는 FilterChainProxy가 호출한다.

![image](https://user-images.githubusercontent.com/78452555/135473488-ccbddc89-6a4c-41af-814b-9085000dcacd.png)