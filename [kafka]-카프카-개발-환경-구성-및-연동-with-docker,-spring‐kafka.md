## docker compose로 카프카 컨테이너 띄우기
```yaml
services:
  kafka:
    image: docker.io/bitnami/kafka:3.8
    ports:
      - "9092:9092"
    volumes:
      - "./kafka_data:/bitnami"
    environment:
      - KAFKA_CFG_NODE_ID=0 # Kafka 노드 ID 설정
      - KAFKA_CFG_PROCESS_ROLES=controller,broker # Kafka 프로세스 역할 설정 (컨트롤러와 브로커 역할)
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka:9093 # 컨트롤러 쿼럼 투표자 설정
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 # Kafka가 사용할 리스너 주소 설정
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://:9092 # 외부에서 접속할 때 사용할 Kafka 리스너 주소
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT # 리스너에 대한 보안 프로토콜 매핑
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER # 컨트롤러 리스너 이름 설정
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT # 브로커 간 리스너 이름 설정
      - KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=1 # 오프셋 토픽의 복제 계수 설정
      - KAFKA_CFG_TRANSACTION_STATE_LOG_MIN_ISR=1 # 트랜잭션 상태 로그에서 최소 ISR(동기화된 복제본 수) 설정
      - KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 # 트랜잭션 상태 로그 복제 계수 설정
      - KAFKA_CFG_MIN_INSYNC_REPLICAS=1 # 최소 동기화된 복제본 수 설정
volumes:
  kafka_data:
    driver: local
```
```

```

## kafka 연동
kafka와 연동하기위해서는 주로 두개의 라이브러리가 사용된다.  
- kafka-client: Kafka와 직접 통신하는 기본 라이브러리. 설정과 코드 관리가 복잡하고, 세밀한 제어가 필요할 때 유용
- spring-kafka: Kafka와 Spring 통합 라이브러리. Spring Boot와 쉽게 통합되어 설정이 간단하고, Kafka 작업을 추상화하여 관리가 용이

Spring Boot에서 spring-kafka를 사용하는 이유. 
- 자동 설정: Kafka 설정을 자동으로 처리해 줌
- 통합 관리: Spring의 트랜잭션, 오류 처리 등과 연동 가능
- 간편한 사용: 설정과 코드 작성이 간단하고 직관적

위와같은 이유로 이번 프로젝트에서는 spring-kafka를 활용하여 연동 및 구현을 진행하고자 한다.