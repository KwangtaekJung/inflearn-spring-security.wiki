### FilterSecurityInterceptor
- Interceptor도 Filter를 implements한 구현체 중 하나이다.
  ```java
  public class FilterSecurityInterceptor extends AbstractSecurityInterceptor implements Filter {
  ...
  }
  ```
- AccessDecisionManager를 사용하여 Access Control 또는 예외 처리 하는 필터.  
- 대부분의 경우 FilterChainProxy에 제일 마지막 필터로 들어있다.

![image](https://user-images.githubusercontent.com/78452555/135698228-1863ff47-1ca3-4d34-afd6-ade6efe844cb.png)

- AbstractSecurityInterceptor
  ```java
  public abstract class AbstractSecurityInterceptor implements InitializingBean, ApplicationEventPublisherAware, MessageSourceAware {
    ...
    private void attemptAuthorization(Object object, Collection<ConfigAttribute> attributes, Authentication authenticated) {
        try {
            this.accessDecisionManager.decide(authenticated, object, attributes);  // <=== 여기!!
        } catch (AccessDeniedException var5) {
            if (this.logger.isTraceEnabled()) {
                this.logger.trace(LogMessage.format("Failed to authorize %s with attributes %s using %s", object, attributes, this.accessDecisionManager));
            } else if (this.logger.isDebugEnabled()) {
                this.logger.debug(LogMessage.format("Failed to authorize %s with attributes %s", object, attributes));
            }

            this.publishEvent(new AuthorizationFailureEvent(object, attributes, authenticated, var5));
            throw var5;
        }
    }
    ...
  }
  ```