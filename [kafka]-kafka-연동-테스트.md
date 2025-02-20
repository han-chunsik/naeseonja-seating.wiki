## Test 컨테이너 설정
- [testcontainer for java - kafka](https://java.testcontainers.org/modules/kafka/)

```java
package kr.hhplus.be.server;

import jakarta.annotation.PreDestroy;
import org.springframework.context.annotation.Configuration;
import org.testcontainers.kafka.KafkaContainer;
import org.testcontainers.utility.DockerImageName;

@Configuration
public class TestcontainersConfiguration {
	public static final KafkaContainer KAFKA_CONTAINER;

	static {
		// Kafka
		KAFKA_CONTAINER = new KafkaContainer("apache/kafka-native:3.8.0");
		KAFKA_CONTAINER.start();
		System.setProperty("spring.kafka.bootstrap-servers", KAFKA_CONTAINER.getBootstrapServers());
	}

	@PreDestroy
	public void preDestroy() {
		if (KAFKA_CONTAINER.isRunning()) {
			KAFKA_CONTAINER.stop();
		}
	}
}

```

### 연동 테스트

```java
package kr.hhplus.be.server.reservation;

import lombok.extern.slf4j.Slf4j;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Testcontainers
@Slf4j
public class KafkaConnectionTest {
    @Autowired
    private KafkaTemplate<String, Object> kafkaTemplate;
    private final CountDownLatch doneSignal = new CountDownLatch(1);

    public List<String> record = new ArrayList<>();

    @KafkaListener(topics = "test", groupId = "concert")
    public void consumer(String message) {
        this.record.add(message);
        doneSignal.countDown();
    }

    @Test
    @DisplayName("Kafka 연동 테스트: 메시지를 보내면, 동일한 메시지를 받는다.")
    public void producer() throws InterruptedException {
        String sendMessage = "데이터 받아라아아~";
        kafkaTemplate.send("test", sendMessage);

        doneSignal.await();

        log.info("내가 받은 데이터는 두둥탁!:::::" + record.get(0));
        assertThat(record).isNotEmpty();
        assertThat(sendMessage).isEqualTo(record.get(0));
    }
}
```

- 실행 결과
<img width="1415" alt="image" src="https://github.com/user-attachments/assets/7ea6ef56-2863-4577-a38f-dfbcee3d81a2" />
