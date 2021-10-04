### 시큐리티 관련 헤더 추가하는 필터: HeaderWriterFilter

- 응답 헤더에 시큐리티 관련 헤더를 추가해주는 필터
  - XContentTypeOptionsHeaderWriter: 마임 타입 스니핑 방어.
  - XXssProtectionHeaderWriter: 브라우저에 내장된 XSS 필터 적용. `=>모든 것을 다 방어하지는 못함. LUXY XSS 등을 추가해야함.`
  - CacheControlHeadersWriter: 캐시 히스토리 취약점 방어.
  - HstsHeaderWriter: HTTPS로만 소통하도록 강제.
  - XFrameOptionsHeaderWriter: clickjacking 방어.

```
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Content-Language: en-US
Content-Type: text/html;charset=UTF-8
Date: Sun, 04 Aug 2019 16:25:10 GMT
Expires: 0
Pragma: no-cache
Transfer-Encoding: chunked
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
```
- WebAsyncManagerIntegrationFilter 
  - SeucrityContextPersistenceFilter 
    - HeadWriterFilter

#### 참고
- X-Content-Type-Options:
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options
- Cache-Control:
  - https://www.owasp.org/index.php/Testing_for_Browser_cache_weakness_(OTG-AUTHN-006)
- X-XSS-Protection
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection
  - https://github.com/naver/lucy-xss-filter
- HSTS `=> 설명이 잘 되어 있으므로 참조할 것`
  - https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html
X-Frame-Options
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options
- https://cyberx.tistory.com/171
