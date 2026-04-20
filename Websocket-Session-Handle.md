- WebSocketMessageBrokerConfigurer.configureWebSocketTransport 
  -> WebSocketTransportRegistration.addDecoratorFactory 
  -> WebSocketHandlerDecoratorFactory.decorator
- SubProtocolWebSocketHandler X

https://docs.spring.io/spring-framework/reference/web/websocket/stomp/authentication-token-based.html

<img width="760" height="170" alt="image" src="https://github.com/user-attachments/assets/4258660b-3ba8-48b4-8ed8-61d95e32a1bd" />

```java
package com.xxx.websocket.interceptor;

import com.xxx.bean.User;
import com.xxx.service.JwtTokenService;
import com.xxx.websocket.bean.UserPrincipal;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.springframework.messaging.Message;
import org.springframework.messaging.MessageChannel;
import org.springframework.messaging.MessageDeliveryException;
import org.springframework.messaging.simp.stomp.StompCommand;
import org.springframework.messaging.simp.stomp.StompHeaderAccessor;
import org.springframework.messaging.support.ChannelInterceptor;
import org.springframework.messaging.support.MessageHeaderAccessor;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.Optional;


/**
 * WebSocket 연결 시 JWT 토큰을 검증하고 사용자 정보를 Principal로 주입하는 인터셉터
 */
@Slf4j
@Component
@RequiredArgsConstructor
public class WebSocketAuthInterceptor implements ChannelInterceptor {

    private final JwtTokenService jwtTokenService;

    private static final String HEADER_AUTH = "Authorization";
    private static final String TOKEN_PREFIX = "Bearer ";

    @Override
    @SuppressWarnings("unchecked")
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        StompHeaderAccessor accessor = MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);

        if (accessor != null && StompCommand.CONNECT.equals(accessor.getCommand())) {
            Map<String, List<String>> nativeHeaders = (Map<String, List<String>>) message.getHeaders().get("nativeHeaders");
            
            try {
                String token = resolveToken(nativeHeaders)
                    .orElseThrow(() -> new MessageDeliveryException("Authentication failed. Invalid token."));

                User user = jwtTokenService.getUser(token);
                if (user == null) {
                    throw new MessageDeliveryException("Authentication failed. User account not found.");
                }

                log.info("[WebSocket] CONNECT - session: {}, user: {}", accessor.getSessionId(), user.getId());
                accessor.setUser(new UserPrincipal(user));
            } catch (Exception e) {
                log.warn("[WebSocket] Authentication failed in CONNECT: {}", e.getMessage());
            }
        }
        return message;
    }

    /**
     * 헤더에서 Bearer 토큰을 추출합니다.
     *
     * @param headers Native 헤더 맵
     * @return 추출된 토큰 (Optional)
     */
    private Optional<String> resolveToken(Map<String, List<String>> headers) {
        return Optional.ofNullable(headers)
            .map(h -> h.get(HEADER_AUTH))
            .filter(auth -> !auth.isEmpty())
            .map(auth -> auth.get(0))
            .map(token -> StringUtils.removeStart(token, TOKEN_PREFIX))
            .map(token -> StringUtils.stripEnd(token, ";"))
            .filter(token -> StringUtils.isNotBlank(token) && !"null".equalsIgnoreCase(token));
    }
}
```

- StompEndpointRegistry 에 등록하는 HandshakeInterceptor 는 쿠키로 보내야만 인증이 가능
- ChannelRegistration 에 등록하는 ChannelInterceptor 는 STOMP의 CONNECT 프레임이 전송되는 시점에 동작