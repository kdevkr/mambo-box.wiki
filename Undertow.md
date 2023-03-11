#### build.gradle

```gradle
plugins {
    id 'java'
}

group 'org.example'
version '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

dependencies {
    implementation 'io.undertow:undertow-core:2.3.4.Final'
    implementation 'io.undertow:undertow-servlet:2.3.4.Final'
    implementation 'io.undertow:undertow-examples:2.3.4.Final'

    implementation 'jakarta.servlet:jakarta.servlet-api:6.0.0'
    implementation 'com.google.guava:guava:31.1-jre'
    implementation 'commons-validator:commons-validator:1.7'
    implementation 'commons-net:commons-net:3.9.0'

    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.8.1'
    testImplementation 'org.junit.jupiter:junit-jupiter-params:5.8.1'
    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.8.1'
}

test {
    useJUnitPlatform()
}
```

#### Main.java
```java
package org.example;

import io.undertow.Handlers;
import io.undertow.Undertow;
import io.undertow.UndertowLogger;
import io.undertow.util.Headers;
import org.example.util.IpUtil;

import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        Undertow server = Undertow.builder()
                .addHttpListener(8080, "localhost")
                .setHandler(Handlers.path()
                        .addExactPath("/", exchange -> {
                            Optional<String> clientIp = IpUtil.getClientIp(exchange);
                            UndertowLogger.REQUEST_LOGGER.info("clientIp: " + clientIp.orElseThrow());

                            exchange.getResponseHeaders().put(Headers.CONTENT_TYPE, "text/plain");
                            exchange.getResponseSender().send("Hello World");
                        })).build();
        server.start();
    }
}
```

#### IpUtil.java
```java
package org.example.util;

import com.google.common.net.InetAddresses;
import io.undertow.server.HttpServerExchange;
import io.undertow.util.HeaderMap;
import io.undertow.util.HeaderValues;
import jakarta.servlet.http.HttpServletRequest;

import java.util.Arrays;
import java.util.Optional;

public class IpUtil {
    public static final String HTTP_HEADER_XFF = "X-Forwarded-For";

    private IpUtil() {
    }

    public static Optional<String> getClientIp(HttpServerExchange exchange) {
        if (exchange == null) {
            return Optional.empty();
        }

        HeaderMap requestHeaders = exchange.getRequestHeaders();
        HeaderValues xff = requestHeaders.get(HTTP_HEADER_XFF);
        if (xff != null && !xff.isEmpty()) {
            return xff.stream()
                    .map(String::trim)
                    .filter(InetAddresses::isInetAddress)
                    .findFirst();
        }

        return Optional.of(InetAddresses.toAddrString(exchange.getSourceAddress().getAddress()));
    }


}
```