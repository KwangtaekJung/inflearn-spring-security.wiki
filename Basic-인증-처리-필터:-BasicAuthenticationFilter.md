### Basic 인증 처리 필터: BasicAuthenticationFilter

- Basic 인증이란?
  - https://tools.ietf.org/html/rfc7617
  - 요청 헤더에 username와 password를 실어 보내면 브라우저 또는 서버가 그 값을 읽어서 인증하는 방식.  
    예) Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l (keesun:123 을 BASE 64)  
  - 보통, 브라우저 기반 요청이 클라이언트의 요청을 처리할 때 자주 사용.
  - 보안에 취약하기 때문에 반드시 HTTPS를 사용할 것을 권장.

  - curl을 통한 요청이 Basic 인증으로 처리된다.
```
$ curl http://localhost:8080
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Index</title>
</head>
<body>
    <h1>Hello Spring Security</h1>
</body>
</html>
```
  - 폼인증(UsernamePasswordAuthenticationFilter)과는 달리 Session을 통해 인증된 사용자 정보를 캐싱하고 있지 않기 때문에 매 요청마다 사용자 정보를 넣어서 요청해야 한다.
```
$ curl -u keesun:123 http://localhost:8080/dashboard
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Dashboard</title>
</head>
<body>
    <h1>Hello, keesun</h1>
</body>
</html>
```
```
$ curl http://localhost:8080/dashboard
{"timestamp":"2021-10-04T22:17:54.746+00:00","status":401,"error":"Unauthorized","path":"/dashboard"}
```