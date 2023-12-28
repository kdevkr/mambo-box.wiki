```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.apache.commons:commons-lang3'
}
```

```java
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.time.DurationFormatUtils;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.context.ApplicationListener;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Instant;
import java.util.Map;

@Slf4j
@RestController
@SpringBootApplication
public class SpringBootUptimeApplication implements ApplicationListener<ApplicationReadyEvent> {

    private long startTime;

    public static void main(String[] args) {
        SpringApplication.run(SpringBootUptimeApplication.class, args);
    }

    @Override
    public void onApplicationEvent(ApplicationReadyEvent event) {
        startTime = event.getTimestamp();
    }

    @GetMapping("/uptime")
    public Map<String, Object> uptime() {
        long uptime = System.currentTimeMillis() - startTime;
        String humanReadableUptime = DurationFormatUtils.formatDurationWords(uptime, true, true);
        return Map.of(
                "startTime", Instant.ofEpochMilli(startTime),
                "uptime", uptime,
                "humanReadableUptime", humanReadableUptime);
    }
}
```

```sh
curl -s localhost:8080/uptime
{"startTime":"2023-12-28T13:04:04.197Z","humanReadableUptime":"3 minutes 57 seconds","uptime":237054}
```