```http
Server-Timing: Exec;dur=30
```
- [Server Timing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Server-Timing) API
- [duration](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceServerTiming/duration) 단위는 ms
- 크롬 브라우저에서는 첫 패킷을 받기 까지의 시간을 기본적으로 제공함
- Server-Timing 헤더에 구간별 소요시간을 프론트까지 제공할 수 있음

```java
@ControllerAdvice
public class ServerTimingAdvice implements ResponseBodyAdvice<Object> {
    @Override
    public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {
        return true;
    }

    @Override
    public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> selectedConverterType, ServerHttpRequest request, ServerHttpResponse response) {
        ServletServerHttpRequest servletServerRequest = (ServletServerHttpRequest) request;
        Object startTime = servletServerRequest.getServletRequest().getAttribute(ServerTimingInterceptor.START);
        if (startTime == null) {
            return body;
        }
        long timeElapsed = System.currentTimeMillis() - (long) startTime;
        response.getHeaders().add(HttpHeaders.SERVER_TIMING, "Exec;dur=" + timeElapsed);
        return body;
    }
}

@Component
public class ServerTimingInterceptor implements HandlerInterceptor {
    public static final String START = "SERVER_TIMING_START";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        request.setAttribute(START, System.currentTimeMillis());
        return true;
    }
}
```

