# CORS 문제 해결하기

## 1. 'Access-Control-Allow-Origin' 헤더 Credential Issue

CORS처리했다고 생각했는데 로그인기능을 구현하고, 인터셉터를 적용하니 다음과 같이 CORS에러가 났다.

[![img](https://raw.githubusercontent.com/kses1010/img/master/cors.png)](https://raw.githubusercontent.com/kses1010/img/master/cors.png)

해결법은 nginx설정파일에서 하거나 java코드에서 정할 수 있다.

### Java코드에서 해결하기

```java
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        long MAX_AGE_SECS = 3600;
        registry.addMapping("/**")
                .allowedOrigins("*")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(MAX_AGE_SECS);
    }
```



## 2. 'Access-Control-Allow-Origin' 헤더 Issue

로그인 후 쿠키를 받은다음에 초기화면을 출력은 잘 되었다. 

그러나, 카드 추가, 삭제, 업데이트, 이동을 하려니 다음과 같이 에러가 났다.  

Access-Control-Allow-Origin 헤더가 없다고 뜬 것.

![](https://raw.githubusercontent.com/kses1010/img/master/cors1.png)

해결법은 Java코드에서 FIlter설정을 하면 된다.

### Java코드에서 해결하기

```java
import java.io.IOException;
import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;


@Component
public class SimpleCorsFilter implements Filter {

    private final Logger log = LoggerFactory.getLogger(SimpleCorsFilter.class);

    public SimpleCorsFilter() {
        log.info("SimpleCORSFilter init");
    }

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) res;
        response.setHeader("Access-Control-Allow-Origin", request.getHeader("Origin"));
        response.setHeader("Access-Control-Allow-Credentials", "true");
        response.setHeader("Access-Control-Allow-Methods", "POST, GET, OPTIONS, DELETE, PUT, PATCH");
        response.setHeader("Access-Control-Max-Age", "3600");
        response.setHeader("Access-Control-Allow-Headers", "Content-Type, Accept, X-Requested-With, remember-me");
        chain.doFilter(req, res);
    }

    @Override
    public void init(FilterConfig filterConfig) {
    }

    @Override
    public void destroy() {
    }

}

```



## 3. CORS preflight Issue

제대로 된걸까라고 생각했으나, 어림도 없지. 또 다시 CORS 에러가 발생했다.

```javascript
Access to fetch at '주소' from origin 'http://127.0.0.1:5500' has been blocked by CORS policy: 
Response to preflight request doesn't pass access control check: It does not have HTTP ok status.
```

구글링을 해보니 CORS 시 browser에서 API를 받는 서버가 요청을 받을 수 있는지 `OPTIONS` 메소드를 통해 먼저 서버에 호출한다고 한다. 그런데 해당 요청을 보낼 때 request header에 실어보낸 JWT를 받지 못하여 다음과 같은 문제가  발생하였다.

해결법은 JWT를 체크하는 부분에서 request method가 `OPTIONS` 일 경우 JWT를 체크하지 않도록 설정하면 된다.

```java
public class LoginInterceptor extends HandlerInterceptorAdapter {

    private Logger logger = LoggerFactory.getLogger(LoginInterceptor.class);

    @Autowired
    private TodoService todoService;

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        logger.info("preHandle Interceptor");
        logger.info("method : {}", request.getMethod());
        logger.info("method type : {}", request.getMethod().getClass());

        if (request.getMethod().equals("OPTIONS")) {
            logger.info("options 메서드는 통과");
            return true;
        }
        여기 밑으로 JWT체크확인하는 코드
```

### 마지막말

CORS문제는 가지각색의 원인으로 발생한다. CORS문제는 API테스트 `POSTMAN`으로는 해당 API가 잘 동작하는지 알 수 없기 때문에 해결하는데 가장 시간이 오래걸렸다. 실제 브라우저에선 동작이 안될 수 있기 때문에 프론트와 많은 의사소통이 필요하다. 프론트와 사이좋게 이야기하여 꼭 해결하도록 하자.

ps. CORS 테스트용으로 fetch api를 한번 배우는 것도 나쁘지 않을 듯. 



출처

- [인증처리관련삽질](https://www.popit.kr/cors-preflight-%EC%9D%B8%EC%A6%9D-%EC%B2%98%EB%A6%AC-%EA%B4%80%EB%A0%A8-%EC%82%BD%EC%A7%88/)

- https://velog.io/@ojwman/spring-boot-cors-header-preflight
- MDN 문서
  - [교차 출처 리소스 공유 (CORS)](https://developer.mozilla.org/ko/docs/Web/HTTP/CORS)
  - [Access-Control-Allow-Origin](https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/Access-Control-Allow-Origin)

- 스프링 공식문서
  - [CORS](https://spring.io/guides/gs/rest-service-cors/)

- Jack의 코드(JWT, 인터셉터 담당)