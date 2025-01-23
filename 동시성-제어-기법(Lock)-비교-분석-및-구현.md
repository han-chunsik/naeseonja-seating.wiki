콘서트 예약 서비스의 중요한 과제 중 하나는 다수의 요청이 동시에 들어오는 상황에서도 안정성과 데이터를 유지하는 것입니다.   
동시성 문제는 여러 요청이 동시에 처리되는 과정에서 병목현상을 유발하거나, 예상하지 못한 데이터를 응답받게 되어 시스템 안정성을 저하시킬 가능성이 있습니다. 이러한 문제를 해결하기위해 다양한 동시성 제어 기법 중 Lock을 비교하고, 이를 서비스에 적용하고자 합니다.

# ◾️ 동시성 문제란 무엇인가?
동시성 문제는 여러 작업이 동시에 실행될 때, 서로 간섭하거나 경쟁하면서 발생하는 문제를 말합니다. 멀티스레드 환경에서는 자원의 동시 접근을 제대로 관리하지 못하면 다음과 같은 문제가 자주 발생합니다.

## ▪️ 동기화 문제
### _1. Race Condition_
여러 프로세스나 트랜잭션이 동시에 공유 자원에 접근할 때, 자원에 대한 접근 순서나 타이밍에 따라 예상치 못한 결과가 발생하는 상황을 말합니다.  
락을 사용하지 않거나 부적절하게 사용할 때 주로 발생합니다

|Time|Transaction 1| Transaction 2|설명|
|---|-------------|--------------|---|
|_t1_|`읽기` A = 100  |`읽기` A = 100   |두 트랜잭션이 동시에 A 값을 읽음 (Race Condition 발생)|
|_t2_|-            |`쓰기` A = A * 2   |트랜잭션2가 A에 2를 곱해 A는 200이 됨|
|_t3_|`쓰기` A = A + 10   |-           |예상 결과는 210이여야하지만 실제 결과는 110이 될 수 있음|

### _2. Deadlock_
- 두 개 이상의 프로세스나 스레드가 서로 상대방이 점유한 자원을 기다리며 무한 대기 상태에 빠지는 상황을 말합니다. 락을 사용할 때 발생합니다.

|Time|Transaction 1| Transaction 2|설명|
|---|-------------|--------------|---|
|_t1_|`읽기` A = 100 (lock) |`읽기` B = 100 (lock) |트랜잭션 1이 A를 읽고, 트랜잭션 2는 B를 읽음|
|_t2_|`쓰기` A = A + 10|`쓰기` B = B + 10|트랜잭션 1은 A+10, 트랜잭션 2는 B+10 시도|
|_t3_|`쓰기` B = B + 10|`쓰기` A = A + 10|트랜잭션 1은 B를 기다리고 트랜잭션 2는 A를 기다림 (Deadlock 발생)|

## ▪️ 데이터 일관성 문제
DB 트랜잭션에서 적절한 격리 수준을 설정하지 않으면, 아직 커밋되지 않은 데이터를 다른 트랜잭션이 읽거나, 트랜잭션 도중 데이터가 예상과 다르게 변경될 수 있습니다.
### _1. Dirty Read_
트랜잭션이 아직 커밋되지 않은 데이터를 읽는 문제를 말합니다.

|Time|Transaction 1| Transaction 2|설명|
|---|-------------|--------------|---|
|_t1_|`쓰기` A = 100 |`읽기` A = 100|트랜잭션 1이 A를 100으로 설정하고 커밋하지 않은 상태에서, 트랜잭션 2가 A를 읽음 (Dirty Read 발생)|
|_t2_|`커밋` A = 100 |-|트랜잭션 1이 커밋|
|_t3_|`롤백` A = 0 |-|트랜잭션 1이 롤백되며 A 값이 원래 상태로 돌아감|
|_t4_|-|-|트랜잭션 1이 롤백되어 A 값이 변경되었으나, 트랜잭션 2는 계속 잘못된 값(100)에 의존|

### _2. Non-repeatable Read_
같은 트랜잭션 내에서 동일한 데이터를 두 번 읽을 때, 첫 번째 읽은 값과 두 번째 읽은 값이 다른 문제를 말합니다.

|Time|Transaction 1| Transaction 2|설명|
|---|-------------|--------------|---|
|_t1_|`읽기` A = 300 |`쓰기` A = 100|트랜잭션 1이 A를 300으로 읽고, 트랜잭션 2가 A를 100으로 갱신|
|_t2_|`읽기` A = 100 |-|트랜잭션 1이 다시 A를 읽었을 때, 값이 바뀌어 100을 읽음(Non-repeatable Read 발생)|

### _3. Phantom Read_ 
트랜잭션이 데이터를 읽은 후, 다른 트랜잭션이 데이터를 삽입하거나 삭제하여 원래 트랜잭션이 예상하지 못한 결과를 가져오는 문제를 말합니다.

|Time|Transaction 1| Transaction 2|설명|
|---|-------------|--------------|---|
|_t1_|`읽기` SELECT * FROM table WHERE A > 100|`쓰기` INSERT INTO table (A, B) VALUES (150, 'new') |트랜잭션 1이 A 값이 100보다 큰 모든 데이터를 읽음|
|_t2_|-|`커밋`|트랜잭션 2가 새로운 데이터를 삽입 (A=150, B='new')|
|_t3_|`읽기` SELECT * FROM table WHERE A > 100|-|트랜잭션 1이 다시 같은 쿼리를 실행할 때, 추가된 데이터((A=150, B='new'))가 포함되어 예기치 않은 결과 발생(Phantom Read 발생)|

<br/>

# ◾️ 콘서트 예약 서비스의 주요 동시성 시나리오
콘서트 예약 서비스는 크게 두 가지 기능에서 동시성 문제가 발생할 가능성이 있습니다.

**포인트 충전/사용 기능**에서는 여러 사용자가 동시에 포인트를 충전하거나 사용할 수 있는 상황이 발생할 수 있습니다. 이로 인해 데이터 정합성 문제와 동시성 이슈가 발생할 수 있으며, 동일한 사용자의 포인트를 동시에 충전/사용하려고 할 때 충돌이 발생할 수 있습니다.

**좌석 선점 기능**에서는 사용자가 동시에 좌석을 선택하려고 할 때 동시성 문제가 발생할 수 있습니다. 이 경우, 특정 좌석에 대한 예약 요청 동시에 들어올 수 있으며, 이로 인해 예약 상태가 일관되지 않거나 중복 예약이 발생할 수 있습니다.

이러한 기능들은 데이터 정합성 문제와 동시성 이슈 등 다양한 문제가 발생할 수 있는 가능성이 큽니다. 


## ▪️ _1. 포인트 충전_

| Time  | Transaction 1             | Transaction 2             | 설명                                                 |
|-------|---------------------------|---------------------------|------------------------------------------------------|
| _t1_  | `읽기` 잔액 = 100            | `읽기` 잔액 = 100            | 두 사용자가 동시에 동일 계정의 잔액을 읽음 |
| _t2_  | -                         | `충전` 요청 +50             |트랜잭션 2가 잔액에 50을 충전해 예상 잔액은 150이 됨 |
| _t3_  | `충전` 요청 +30             | -                         | 트랜잭션 1이 잔액에 30을 충전해 예상 잔액은 130이 됨 |
| _t4_  | `쓰기` 잔액 = 130            | `쓰기` 잔액 = 150            | 예상 결과는 280이여야 하지만 실제 결과는 130이나 150이 됨 |

## ▪️ _2. 좌석 선점_

| Time  | Transaction 1             | Transaction 2             | 설명                                                 |
|-------|---------------------------|---------------------------|------------------------------------------------------|
| _t1_  | 읽기 좌석 상태 = "Available" | 읽기 좌석 상태 = "Available" | 두 사용자가 동일 좌석 상태를 동시에 읽음|
| _t2_  | -                         | 선점 좌석 상태 = "Hold"     | 트랜잭션 2가 좌석을 임시 예약해 "Hold" 상태로 변경 |
| _t3_  | 선점 좌석 상태 = "Hold" | -                              | 트랜잭션 1도 동일 좌석을 임시 예약해 "Hold" 상태로 덮어씌움 |
| _t4_  | -                         | -                         | 두 사용자 모두 좌석 예약에 성공했다고 판단하며, 동일 좌석이 중복 임시 예약됨 |

<br/>

# ◾️ 문제 해결 방안
락은 동시성 제어를 위한 기법 중 하나로, 자주 사용되는 3가지 방법은 각각 다른 특징과 장단점을 가지고 있습니다.  

## ▪️ DB Lock
DB Lock은 데이터베이스 자체에서 데이터를 보호하기 위한 방법입니다.
### _1. Optimistic Lock(낙관적 락)_
낙관적 락은 데이터 충돌이 드물다고 가정하며, 데이터를 수정할 때 충돌 여부를 검증하는 방식입니다. 보통 버전 번호나 타임스탬프를 사용해 데이터의 변경 전후를 비교합니다.

| Time  | Transaction 1                                       | Transaction 2                               |
|-------|-----------------------------------------------------|---------------------------------------------|
| _t1_  | `트랜잭션 시작`                                         | -                                           |
| _t2_  | `읽기` A = 50 (버전1)                                  | `트랜잭션 시작`                                  |
| _t3_  | `쓰기` A = 100 (버전1)                                 |  `읽기` A = 50 (버전1)                        |
| _t4_  | -                                                   | `쓰기` A = 100 (버전1)                         |
| _t5_  | 커밋 시도, 버전 정보 일치하므로 `커밋` (버전 +1)               | -                                         |
| _t6_  | -                                                   | 커밋 시도, 버전 정보 불일치로 (1 != 2)  `롤백`      |

### 사용 사례
- **자주 변경되지 않는 데이터**: 게시판 글 조회, 상품 정보 조회 등
- **충돌 발생 시 재시도 가능한 상황**: 결제 시스템에서 재고 확인 후 실제 결제 진행

### 장점
- **높은 성능**: 락을 걸지 않고 데이터를 읽기 때문에 성능이 좋습니다.
- **확장성**: 분산 환경에서도 쉽게 적용 가능합니다.

### 단점
- **충돌 발생 시 재시도 필요**: 충돌이 발생하면 트랜잭션을 다시 시도해야 합니다.
- **데이터 일관성 문제 발생 가능성**: 충돌이 빈번하게 발생하는 경우 데이터 일관성을 보장하기 어려울 수 있습니다.

### _2. Pessimistic Lock(비관적 락)_  
비관적 락은 데이터에 대한 충돌이 자주 발생한다고 가정하고, 데이터에 락을 걸어 다른 트랜잭션의 접근을 차단합니다.

| Time  | Transaction 1                      | Transaction 2                 |
|-------|------------------------------------|-------------------------------|
| _t1_  | `트랜잭션 시작`                     | -                             |
| _t2_  | `읽기` A = 50 (락 설정)              | `트랜잭션 시작`                |
| _t3_  | `쓰기` A = 100                      | `대기` (A에 락이 걸려 있음)     |
| _t4_  | `커밋` (락 해제)                    | -                             |
| _t5_  | -                                  | `읽기` A = 100 (락 설정)       |
| _t6_  | -                                  | `쓰기` A = 150                |
| _t7_  | -                                  | `커밋` (락 해제)              |

### 사용 사례
- **자주 변경되는 데이터**: 은행 계좌 이체, 재고 관리 등
- **데이터 일관성이 매우 중요한 경우**: 금융 시스템

### 장점
- **데이터 일관성 보장**: 락을 걸어 다른 트랜잭션의 접근을 막기 때문에 데이터 일관성을 보장합니다.   

### 단점
- **낮은 성능**: 락을 걸기 때문에 성능이 저하될 수 있습니다.
- **데드락 발생 가능성**: 여러 트랜잭션이 서로 락을 기다리는 상황이 발생할 수 있습니다.
- **확장성 문제**: 분산 환경에서 락 관리가 복잡해질 수 있습니다.

## ▪️ Distributed Lock(분산 락)
분산 환경에서는 데이터베이스 수준의 락만으로는 충분하지 않을 때가 있습니다. 이를 해결하기 위해 분산 락이 필요하며, 대표적으로 Redis를 활용한 방식이 있습니다.  

> **_Q. 왜 Redis인가?_**  
> A. Redis는 높은 처리 속도를 자랑하는 인메모리 데이터베이스로, 데이터 처리를 메모리에서 직접 수행하기 때문에 디스크 기반 DB에 비해 훨씬 빠른 읽기/쓰기 속도를 제공합니다. 단순한 키-값 구조를 기반으로 효율적인 분산 락 관리가 가능하며, 특히 Redlock 알고리즘을 활용하면 강력한 락 일관성을 보장합니다. 또한 락 해제 실패 시 TTL(Time-To-Live) 설정으로 자동 해제가 가능해 안정성을 제공합니다.  

Redis를 이용한 동시성 제어 방식은 다음과 같습니다.

- **Simple Lock** : key 선점에 의한 lock 획득 실패 시 이후 로직을 수행하지 않음

| Time  | Request 1                                   | Request 2                             |
|-------|-------------------------------------------------|-------------------------------------------|
| _t1_  | `SETNX lock:A` (값 설정)                        | -                                         |
| _t3_  | `트랜잭션 시작`                                    | `SETNX lock:A` (값 설정 실패)                             |
| _t4_  | `읽기` A = 50 (값 읽음)                           | `요청 실패`                |
| _t5_  | `쓰기` A = 100 (값 업데이트)                      | -                                         |
| _t6_  | `커밋`                   | -                                         |
| _t7_  | `DEL lock:A` (값 삭제)              | -                                         |

- **Spin Lock** : lock 획득 실패 시, 일정 시간/횟수 동안 Lock 획득을 재시도

| Time  | Request 1                                   | Request 2                             |
|-------|---------------------------------------------|---------------------------------------|
| _t1_  | `SETNX lock:A` (값 설정)                      | -                                     |
| _t2_  | `트랜잭션 시작`                                | `SETNX lock:A` (값 설정 실패)           |
| _t3_  | `읽기` A = 50 (값 읽음)                       | `대기` 재시도 횟수 1                     |
| _t4_  | `쓰기` A = 100 (값 업데이트)                  | `SETNX lock:A` (값 설정 실패)           |
| _t5_  | `커밋`                                        | `대기` 재시도 횟수 2                    | 
| _t6_  | `DEL lock:A` (값 삭제)                        | `SETNX lock:A` (값 설정)           |
| _t7_  | -                                           | `트랜잭션 시작`                         |
| _t8_  | -                                           | `읽기` A = 100 (값 읽음)                |
| _t9_ | -                                           | `쓰기` A = 150 (값 업데이트)            |
| _t10_ | -                                           | `커밋`                                   |
| _t11_ | -                                           | `DEL lock:A` (값 삭제)                  | 

- **Pub/Sub** : redis pub/sub 구독 기능을 이용해 lock 을 제어

| Time  | Request 1                                   | Request 2                             |
|-------|------------------------------------------------|--------------------------------------------|
| _t1_  | `SETNX lock:A` (값 설정)                         | -                                          |
| _t3_  | `트랜잭션 시작`                                   | `PUBSUB로 lock:A` 구독 시작                   |
| _t4_  | `읽기` A = 50 (값 읽음)                          | `PUBSUB 메시지 수신` (락 획득 시도)            |
| _t5_  | `쓰기` A = 100 (값 업데이트)                     | 락 획득 실패 (시간 초과, 예외 발생)          |
| _t6_  | `커밋`                                           | -                                          |
| _t7_  | `DEL lock:A` (값 삭제)                           | -                                          |
| _t8_  | -                                              | `PUBSUB 메시지 수신` (락 획득 시도 재시도)    |
| _t10_ | -                                              | `트랜잭션 시작`                              |
| _t11_ | -                                              | `읽기` A = 100 (값 읽음)                     |
| _t12_ | -                                              | `쓰기` A = 150 (값 업데이트)                 |
| _t13_ | -                                              | `커밋`                                        |
| _t14_ | -                                              | `DEL lock:A` (값 삭제)    |


| 종류         | 특징                                                | 장점                                      | 단점    |
|--------------|-----------------------------------------------------|------------------------------------------|----------|
| **SimpleLock** | 락을 설정하고 해제하는 간단한 락 방식                      | - 간단하고 직관적 <br/> - 사용이 쉽고 구현 간단  | - 경쟁 상태에서 성능 저하 |
| **SpinLock**   | 락을 획득할 때, 대기 중인 쓰레드가 계속해서 반복해서 시도  | - 락 획득이 빠를 수 있음 <br/> - 단기적인 락 획득에서 유리 | - CPU 자원을 낭비 (스핀으로 대기) <br/> - 장기 대기 시 성능 저하       |
| **Pub/Sub**    | 메시지를 발행하고 구독하는 방식으로 락을 구독               | - 비동기적이며 분산 시스템에 적합    | - 시간 초과 시 락 획득 실패 가능 <br/> - 락을 획득하기 위한 시간 제한 필요       |

### 사용 사례
- **분산 환경에서의 동시 접근 제어**: 여러 서버에서 동일한 자원에 대한 접근을 제어해야 할 때

### 장점
- **높은 성능**: Redis의 빠른 처리 속도를 활용하여 효율적인 락 관리가 가능합니다.
- **확장성**: Redis 클러스터를 이용하여 시스템 확장이 용이합니다.

### 단점
- **네트워크 지연**: Redis 서버와의 통신 지연이 발생할 수 있습니다.
- **단일 장애점**: Redis 서버에 장애가 발생하면 시스템 전체에 영향을 미칠 수 있습니다.  

---

## ▪️ 락 선택 기준
위와 같은 특징들을 바탕으로, 각 락의 적합한 경우는 다음과 같습니다.
- 자주 변경되지 않는 데이터, 높은 성능이 필요한 경우: 낙관적 락
- 자주 변경되는 데이터, 데이터 일관성이 중요한 경우: 비관적 락
- 분산 환경에서의 동시 접근 제어: 분산 락 (Redis)

<br/>
   
> **_Q. 비관적 락이 분산 환경에서 한계를 가지는 이유는 무엇일까요?_**     
> A. 분산 환경에서는 락을 여러 시스템 간에 공유하기 어려워, 락 상태 동기화 문제가 발생할 수 있습니다.     
>      
> **_Q.  낙관적 락이 비관적 락보다 성능이 좋은 이유는 무엇일까요?_**     
> A. 락을 사용하지 않고 충돌 가능성이 있을 때만 락을 적용하므로, 불필요한 락 획득이 없습니다.    
>     
> **_Q. 락을 외부에서 관리하면 어떤 이점이 있을까요?_**     
> A. 분산 시스템 간 락을 일관되게 관리할 수 있어, 시스템 복잡도를 줄일 수 있습니다.    
>    
> **_Q. 충돌 가능성이 낮다는 것은 무엇일까요?_**    
> A. 충돌 가능성이 낮다는 것은 데이터가 동시에 변경될 가능성이 적거나, 충돌이 발생하더라도 이를 쉽게 처리할 수 있는 시스템 설계가 이루어졌다는 의미 입니다.   

<br/>

## ▪️ 어떤 락이 적합할까?
포인트 충전/사용과 좌석 선점 기능의 특성을 고려하여 각 기능에 적합한 락을 아래와 같이 정리하였습니다.

### 1. 포인트 충전/사용 기능
동일 사용자의 잔액 데이터를 빈번하게 갱신해야 하는 특성을 가집니다. 충전이나 사용 요청이 잦고, 이러한 요청이 동시에 처리될 경우 데이터 정합성 문제가 발생할 가능성이 큽니다.
- 데이터를 변경하는 동안 다른 트랜잭션이 접근하지 못하도록 막는 **비관적 락**이 적합합니다. 이를통해 데이터 충돌을 방지하고 잔액 계산 과정에서 발생할 수 있는 오류를 예방할 수 있습니다.

### 2. 좌석 선점 기능  
동시에 여러 사용자가 동일 좌석을 선점하려는 경쟁 상황이 자주 발생합니다. 하지만 한번 상태가 변경되면 데이터 변경 빈도는 낮은 편입니다.
- 충돌 가능성이 낮고, 데이터 변경이 빈번하지 않은 특성을 고려할 때 **낙관적 락**이 적합합니다. 충분한 방어 로직을 구현해 두었다면, 데이터 충돌 가능성이 적은 경우 성능을 높일 수 있는 효율적인 방법이라고 생각합니다.

<br/>

# ◾️ 구현 및 적용
> **테스트 환경** 
> - Java17 / Spring Boot 3.4.1
> - Mysql / Hibernate / redis  

> **동시성 통합 테스트 시나리오**  
> **_1. 포인트 충전:_** 
> - 동일한 사용자 충전이 2번 이상 발생할 경우 데이터 정합성 확인  
>  
> **_2. 좌석 선점:_** 
> - 100명의 사용자가 좌석 예약 요청 시 50개 예약이 성공한다.(한 좌석에 2명 씩 요청)  
> - 하나의 좌석에 5명이 좌석 예약 요청 1개의 예약이 성공한다.

## ▪️ Optimistic Lock(낙관적 락)
> **동시성 통합 테스트 성공 여부**   
> 포인트 충전: ✅ (재시도 로직 추가 시 성공)  
> 좌석 선점: ✅ 

- JPA Entity 에 version 필드 추가 `@Version` 어노테이션 활용
- JPA의 `@Lock` 어노테이션 활용
- LockModeType: `OPTIMISTIC` 사용 

### 1. 각 JPA Entity에 version 필드 추가
```java
...
    @Version
    private Long version;
...
```
> 버전 컬럼 추가 쿼리: `ALTER TABLE table ADD COLUMN version BIGINT DEFAULT 0;`

### 2. 포인트 충전 및 사용 전 사용자의 기존 잔액을 조회하는 쿼리에 낙관적 락 적용
```java
package kr.hhplus.be.server.balance.domain.repository;

import jakarta.persistence.LockModeType;
import kr.hhplus.be.server.balance.domain.model.Balance;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface BalanceRepository extends JpaRepository<Balance, Long> {
    @Lock(LockModeType.OPTIMISTIC)
    @Query("SELECT b FROM Balance b WHERE b.userId = :userId")
    Optional<Balance> findFirstByUserIdWithLock(@Param("userId") Long userId);
}
```    

현재 설계한 시스템에서는 동시 사용자에 대한 중복 충전/사용 요청을 허용하고 있기 때문에, 이러한 중복 요청으로 인해 실패하지 않도록 재시도 로직을 추가해야 합니다. 이를 해결하기 위해 Spring에서는 spring-retry 라이브러리의 `@Retryable` 어노테이션을 활용할 수 있습니다. 이 어노테이션을 사용하면 간편하게 재시도 로직을 적용할 수 있습니다.  
<br/>
하지만. `@Retryable`을 활용한 재시도 방식은 요청의 순서를 보장하지 않기 때문에, 순서 보장을 위한 추가적인 방안이 필요합니다. 이 경우, 낙관적 락을 사용하는 방식은 다른 트랜잭션이 개입할 가능성을 고려하지 않기 때문에, 이 요구 사항에서는 낙관적 락을 사용하는 것이 적합하지 않다는 점을 확인할 수 있습니다.  

**spring-retry `@Retryable` 활용하여 재시도 적용하기**  
1. 의존성 추가
```java
# build.gradle.kts
...
dependencies {
	implementation("org.springframework.retry:spring-retry")
	implementation("org.springframework:spring-aspects")
}
...
```

2. 활성화
```java
# ServerApplication.java
...
@EnableRetry
public class ServerApplication {

	public static void main(String[] args) {
		SpringApplication.run(ServerApplication.class, args);
	}

}
...
```

3. 적용
```java
...
    @Transactional
    @Retryable(
            retryFor = {ObjectOptimisticLockingFailureException.class},  // 재시도를 시도할 예외 유형
            maxAttempts = 10, // 최대 재시도 횟수
            backoff = @Backoff(100) // 재시도 시마다 100ms의 대기 시간
    )
    public BalanceChargeResult chargeBalance(long userId, long amount) {
...
```

> `@Retryable`은 트랜잭션이 롤백되기 전에 재시도를 처리해야 하므로, 트랜잭션보다 먼저 적용되어야 하지만, 기본 order 설정이 트랜잭션보다 우선순위가 높아 먼저 수행되므로, 별도 order 값을 지정하지 않아도 됩니다.  
    
> **_Q. 재시도를 트랜잭션 롤백 전에 처리해야하는 이유는 무엇일까요?_**    
> A. 트랜잭션이 롤백된 후는 이미 실패한 상태에서 재시도가 이루어지므로, 롤백되지 않은 상태에서 작업을 복구하기 위해서 입니다.   
>   
> **_Q. 낙관적 락을 적용할 경우 충돌 오류는 커스텀 에러와 통합하는게 좋을까요?_**  
> A. 일반적으로 서비스 로직에서 해당 오류를 잡아 커스텀 에러로 변환하여 반환합니다.

### 3. 좌석 상태 변경 전 현재 좌석의 상태를 조회하는 쿼리에 낙관적 락 적용
```java
package kr.hhplus.be.server.concert.domain.repository;

import jakarta.persistence.LockModeType;
import kr.hhplus.be.server.concert.domain.model.Seat;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ConcertSeatRepository extends JpaRepository<Seat, Long> {
    @Lock(LockModeType.OPTIMISTIC) 
    @Query("SELECT s FROM Seat s WHERE s.id = :id")
    Optional<Seat> findSeatByIdWithLock(Long id);
}
```

## ▪️ 동시성 제어 흐름 

### _1. 포인트 충전/사용: 같은 사용자의 잔액을 동시에 2번 충전하는 경우_ 

| Time | Transaction 1                                   | Transaction 2                                 |
|------|-------------------------------------------------|-----------------------------------------------|
| _t1_   | `읽기` `findFirstByUserId` 호출(version=0)      | `읽기` `findFirstByUserId` 호출(version=0) |
| _t2_   | 잔액 충전 로직 실행                                | 잔액 충전 로직 실행                           |
| _t3_   | `쓰기` 충전된 잔액을 저장                           | `쓰기` 충전된 잔액을 저장 |
| _t4_   | `쓰기` 충전 히스토리 저장                           | `쓰기` 충전 히스토리 저장               |
| _t5_   | `커밋` 버전 정보 일치하므로 커밋 (버전 +1)              |`커밋` 버전 정보 불일치하므로 에러 발생                       |
| _t6_   | -                                               | `재시도` `읽기` `findFirstByUserId` 호출(version=1)   |
| _t7_   | -                                               | 잔액 충전 로직 실행     |
| _t8_   | -                                               | `쓰기` 충전된 잔액을 저장 |
| _t9_   | -                                               | `쓰기` 충전 히스토리 저장  |
| _t10_  | -                                               | `커밋` 버전 정보 일치하므로 커밋 (버전 +1)|   


### _2. 좌석 선점: 여러 사용자가 하나의 좌석을 동시에 선점하려는 경우_ 

| Time | Transaction 1                                 | Transaction 2                                  |Transaction 3|
|------|-----------------------------------------------|-----------------------------------------------|---|
| _t1_   | `읽기` `findSeatByIdWithLock` 호출,(version=0)| `읽기` `findSeatByIdWithLock` 호출, (version=0)  |-|
| _t2_   | 좌석 비활성화 로직 실행                          | 좌석 비활성화 로직 실행                             |-|
| _t3_   | 좌석 상태 검증 (좌석 상태 == AVAILABLE)      | 좌석 상태 검증 (좌석 상태 == AVAILABLE)                 |-|
| _t4_   | `쓰기` 좌석 상태 = NOT_AVAILABLE            | `쓰기` 좌석 상태 = NOT_AVAILABLE                    |-|
| _t5_   | `커밋` 버전 정보 일치하므로 커밋 (버전 +1)        | `커밋` 버전 정보 불일치 하므로 에러 발생               |-|
|_t6_     | 이후 로직 실행                                  | -                                         |`읽기` `findSeatByIdWithLock` 호출, (version=1)|
|_t7_|-|-|좌석 비활성화 로직 실행|
|_t8_|-|-|좌석 상태 검증 (좌석 상태 == NOT_AVAILABLE)|
|_t9_|-|-|방어 로직에 의해 에러발생|


---

## ▪️ Pessimistic Lock(비관적 락) 
> **동시성 통합 테스트 성공 여부**   
> 포인트 충전: ✅    
> 좌석 선점: ✅     
- JPA의 `@Lock` 어노테이션 활용
- LockModeType: `PESSIMISTIC_READ`, `PESSIMISTIC_WRITE` 사용 

| **구분**               | **PESSIMISTIC_READ**                        | **PESSIMISTIC_WRITE**                      |
|-------------------------|---------------------------------------------|--------------------------------------------|
| **목적**               | 읽기 작업 중 다른 트랜잭션의 변경 방지     | 쓰기 작업 중 다른 트랜잭션의 읽기/쓰기 방지 |
| **락 유형**            | **공유 락 (Shared Lock)**                  | **배타적 락 (Exclusive Lock)**             |
| **다른 트랜잭션 접근** | 읽기만 가능, 쓰기는 불가                    | 읽기와 쓰기 모두 불가                      |

### 1. 포인트 충전 및 사용 전 사용자의 기존 잔액을 조회하는 쿼리에 비관적 락 적용
```java
package kr.hhplus.be.server.balance.domain.repository;

import jakarta.persistence.LockModeType;
import kr.hhplus.be.server.balance.domain.model.Balance;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface BalanceRepository extends JpaRepository<Balance, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT b FROM Balance b WHERE b.userId = :userId")
    Optional<Balance> findFirstByUserIdWithLock(@Param("userId") Long userId);
}
``` 

### 2. 좌석 상태 변경 전 현재 좌석의 상태를 조회하는 쿼리에 비관적 락 적용
```java
package kr.hhplus.be.server.concert.domain.repository;

import jakarta.persistence.LockModeType;
import kr.hhplus.be.server.concert.domain.model.Seat;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ConcertSeatRepository extends JpaRepository<Seat, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE) 
    @Query("SELECT s FROM Seat s WHERE s.id = :id")
    Optional<Seat> findSeatByIdWithLock(Long id);
}
``` 

## ▪️ 동시성 제어 흐름
### _1. 포인트 충전/사용: 같은 사용자의 잔액을 동시에 2번 충전하는 경우_

| Time | Transaction 1                          | Transaction 2                      |
|----------|-----------------------------------------------|-----------------------------------------------|
| _t1_       | `읽기` `findFirstByUserIdWithLock` 호출, 락 획득        | `읽기` `findFirstByUserIdWithLock` 호출, 대기 상태       |
| _t2_       | 잔액 충전 로직 실행       | `대기` (트랜잭션 A의 락 해제 대기)                |
| _t3_       | `쓰기` 충전된 잔액을 저장   | `대기` (트랜잭션 A의 락 해제 대기)                |
| _t4_       | `쓰기`충전 히스토리 저장 | `대기` (트랜잭션 A의 락 해제 대기)                |
| _t5_       | `커밋` 락 해제               | `읽기` findFirstByUserIdWithLock 호출, 락 획득      |
| _t6_       | -                                             | 잔액 충전 로직 실행      |
| _t7_       | -                                             | `쓰기` 충전된 잔액을 저장    |
| _t8_       | -                                             | `쓰기`충전 히스토리 저장 |
| _t9_       | -                                             | `커밋` 락 해제              |

### _2. 좌석 선점: 여러 사용자가 하나의 좌석을 동시에 선점하려는 경우_  

| Time | Transaction 1                                 | Transaction 2                                  |
|------|-----------------------------------------------|-----------------------------------------------|
| _t1_   | `읽기` `findSeatByIdWithLock` 호출, 락 획득     | `읽기` `findSeatByIdWithLock` 호출, 대기 상태    |
| _t2_   | 좌석 비활성화 로직 실행                          | `대기` (트랜잭션 1의 락 해제 대기)               |
| _t3_   | 좌석 상태 검증 (좌석 상태 == AVAILABLE)      | `대기` (트랜잭션 1의 락 해제 대기)               |
| _t4_   | `쓰기` 좌석 상태 = NOT_AVAILABLE            | `대기` (트랜잭션 1의 락 해제 대기)               |
| _t5_   | `커밋` 락 해제                                   | `읽기` `findSeatByIdWithLock` 호출, 락 획득      |
|_t6_     | 이후 로직 실행                                  | 좌석 비활성화 로직 실행|
| _t7_   | -                                   | 좌석 상태 검증 (좌석 상태 == NOT_AVAILABLE)        |
| _t8_  | -                                             | 예약 불가 메시지 반환 (`ConcertException`)     |
| _t9_   | -                                             | `종료` 락 해제                                 |

---

## ▪️ Distributed Lock(분산 락)  
 
> **동시성 통합 테스트 성공 여부**   
> 포인트 충전: ✅    
> 좌석 선점: ✅     

- `Redisson`을 활용한 분산락 구현  

분산 락을 구현하기 위한 라이브러리로는 **Lettuce**와 **Redisson**이 있습니다. **Lettuce**는 spin lock 방식으로 락을 해제하는 방법을 채택하는데, 이 방식은 락 해제 여부를 주기적으로 확인해야 하므로 시스템에 부하를 줄 수 있습니다. 반면, **Redisson**은 pub-sub 구조를 활용해 락이 해제되었을 때 대기 중인 스레드들에게 실시간으로 이를 알리기 때문에, 부하를 줄이면서도 효율적이고 안정적인 락 관리를 제공합니다.

특히 **Redisson**은 분산 시스템에서 요구되는 다양한 기능들을 내장하고 있어, 복잡한 분산 환경에서도 유용하게 사용될 수 있습니다. 이러한 이유로, **Redisson**을 활용한 분산 락 구현을 통해 효율적인 동시성 제어와 안정성을 확보하고자 했습니다.

> **_Q. 분산락 구현을 AOP로 하는 이유?_**    
> A. 코드 중복을 줄이고, 비즈니스 로직과 락 처리를 분리하기 위함이며, 분산락 획득과 해제 로직을 공통으로 처리하면, 여러 메서드에서 락을 일관되게 사용할 수 있습니다. 서비스 코드는 비즈니스 로직에 집중할 수 있게 되어, 코드의 가독성과 유지보수성이 향상됩니다. 따라서 공통 관심사를 모듈화하여 AOP로 구현하면 비즈니스 로직과의 결합도를 낮추고, 코드의 재사용성을 높일 수 있습니다.   

### 1. Redis 세팅  
- redis docker-compose 파일 작성   
```yaml
services:
  redis:
    image: docker.io/bitnami/redis:7.4
    environment:
      - ALLOW_EMPTY_PASSWORD=yes
      - REDIS_DISABLE_COMMANDS=FLUSHDB,FLUSHALL
    ports:
      - '6379:6379'
    volumes:
      - ./redis_data:/bitnami/redis/data

volumes:
  redis_data:
    driver: local
```  

- application.yml redis 정보 추가
```
# application.yml
...
spring:
  data:
    redis:
      host: localhost
      port: 6379
...
```   

- docker compose run
```
docker-compose -f ./docker-compose-redis.yml up -d
```

### 2. Redisson 분산락 구현  
- 의존성 추가
```java
...
implementation("org.redisson:redisson-spring-boot-starter:3.27.0").  // redisson dependency 안에 spring-data-redis가 포함되어 있음
...
```  

- Redisson Config 작성
```java
package kr.hhplus.be.server.config.redisson;

import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedissonConfig {
    @Value("${spring.data.redis.host}") // application.yml에 작성된 host,port를 주입받음
    private String redisHost;

    @Value("${spring.data.redis.port}")
    private int redisPort;

    private static final String REDISSON_HOST_PREFIX = "redis://";

    @Bean
    public RedissonClient redissonClient() {  // RedissonClient를 Bean으로 등록하여 Spring에서 관리할 수 있게 함
        Config config = new Config();   // Redisson 설정 객체 생성
        config.useSingleServer().setAddress(REDISSON_HOST_PREFIX + redisHost + ":" + redisPort);   // Redis 서버 주소 설정

        return Redisson.create(config);  // Redisson 클라이언트를 생성하여 반환 
    }
}
```   

- `@DistributedLock` 에서 사용할 파라미터 작성  
```java
package kr.hhplus.be.server.common.lock;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.util.concurrent.TimeUnit;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributedLock {

    /**
     * 락의 이름
     */
    String key();

    /**
     * 락의 시간 단위
     */
    TimeUnit timeUnit() default TimeUnit.SECONDS;

    /**
     * 락을 기다리는 시간 (default - 5s)
     * 락 획득을 위해 waitTime 만큼 대기한다
     */
    long waitTime() default 5L;

    /**
     * 락 임대 시간 (default - 3s)
     * 락을 획득한 이후 leaseTime 이 지나면 락을 해제한다
     */
    long leaseTime() default 3L;
}

```  

- DistributedLock 구현  
```java
package kr.hhplus.be.server.common.aop;

import kr.hhplus.be.server.common.lock.DistributedLock;
import kr.hhplus.be.server.common.lock.DistributedLockKeyParser;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Order(Ordered.LOWEST_PRECEDENCE - 1) // 실행 순서 설정, 낮을수록 우선순위가 높으며, 제일 낮은 우선순위보다 한단계 위로 설정
@Aspect // AOP 방식으로 처리될 클래스
@Component
@RequiredArgsConstructor
@Slf4j
public class DistributedLockAop {

    private final RedissonClient redissonClient; // Redisson 클라이언트 객체
    private final DistributedLockKeyParser lockKeyParser; // 락 키를 파싱하기 위한 객체

    @Around("@annotation(distributedLock)") // 메서드 실행 전후 모두 처리 (@Before, @After 등 여러 애노테이션이 있슴)
    public Object handleDistributedLock(ProceedingJoinPoint joinPoint, DistributedLock distributedLock) throws Throwable {
        // 락을 설정할 키와 시간 설정을 가져옴
        String lockKey = lockKeyParser.parseLockKey(joinPoint, distributedLock.key()); 
        TimeUnit timeUnit = distributedLock.timeUnit(); // 락 대기 시간의 단위
        long waitTime = distributedLock.waitTime(); // 락을 얻기 위한 최대 대기 시간
        long leaseTime = distributedLock.leaseTime(); // 락을 유지할 시간

        // Redisson을 통해 분산 락을 획득
        RLock lock = redissonClient.getFairLock(lockKey);  // 공정락(getFairLock) 사용

        // 락 시도
        boolean isLocked = lock.tryLock(waitTime, leaseTime, timeUnit);
        if (!isLocked) {
            throw new IllegalStateException("현재 작업 중이므로 요청을 처리할 수 없습니다."); // 락 획득 실패시 예외 처리
        }

        try {
            return joinPoint.proceed(); // 비즈니스 로직 실행
        } finally {
            // 락이 현재 스레드에서 잡혀 있다면 해제
            if (lock.isLocked() && lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}

```  

- 메서드 파라미터를 가져와 key값을 만들기 위해 `SpEL` 파서 구현 
```java
package kr.hhplus.be.server.common.lock;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.reflect.MethodSignature;
import org.springframework.context.expression.MethodBasedEvaluationContext;
import org.springframework.core.DefaultParameterNameDiscoverer;
import org.springframework.expression.EvaluationContext;
import org.springframework.expression.ExpressionParser;
import org.springframework.expression.spel.standard.SpelExpressionParser;
import org.springframework.stereotype.Component;

import java.lang.reflect.Method;

@Component
public class DistributedLockKeyParser {
    private final ExpressionParser parser = new SpelExpressionParser(); // SpEL(Expression Language) 파서 초기화
    private final DefaultParameterNameDiscoverer parameterNameDiscoverer = new DefaultParameterNameDiscoverer(); 메서드 파라미터 이름을 추출하기 위한 클래스 초기화

    public String parseLockKey(ProceedingJoinPoint joinPoint, String keyExpression) {
        Method method = ((MethodSignature) joinPoint.getSignature()).getMethod(); // joinPoint에서 메서드 객체를 추출
        
        Object[] args = joinPoint.getArgs();  // joinPoint에서 메서드의 인자값들을 추출

        // SpEL 평가를 위한 컨텍스트 생성 (메서드 정보, 인자, 파라미터 이름)
        EvaluationContext context = new MethodBasedEvaluationContext(
                null, // root 객체 (필요하지 않음)
                method,
                args,
                parameterNameDiscoverer
        );

        return parser.parseExpression(keyExpression).getValue(context, String.class);  // keyExpression을 SpEL 파서로 평가하고 결과값을 반환
    }
}
```

- 적용
> `key` 값을 기준으로 동시성 제어가 수행되기 때문에, 동시성을 보장하고자 하는 데이터들이 동일한 key를 사용할 수 있도록 설정해주는 것이 중요합니다. 행위가 아닌 대상을 작성해야합니다. `❌ activeSeat: 1` `✅ seatId:1`
```java
...
    @DistributedLock(key = "'seatId:' + #seatId") // 
    @Transactional
    public void deactivateSeat(Long seatId) {
        Seat seat = concertSeatRepository.findSeatById(seatId)
                .orElseThrow(() -> new ConcertException(ConcertErrorCode.SEAT_NOT_FOUND, seatId));
        seat.validateSetNotAvailableSeat();
        concertSeatRepository.save(seat);
    }
...
```  

- (Optional) 분산락 적용한 서비스 트랜잭션 전파 방지 (분산락 어노테이션 적용 시 새로운 트랜잭션으로 시작되도록 구현)
> 각 도메인 서비스에 `@Transactional` 어노테이션을 적용 후 해당 서비스를 호출하는 클래스(어플리케이션 서비스)에서도 `@Transactional`을 적용하고 있다면, 도메인 서비스의 트랜잭션이 어플리케이션 서비스의 트랜잭션에 포함되어 롤백 시 락이 해제되지 않아 교착 상태가 발생할 수 있으며, 트랜잭션의 격리 수준에 따라 예기치 않은 결과가 반환될 수 있습니다.  

```java
package kr.hhplus.be.server.common.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Component
public class AopForTransaction {
    // 새로운 트랜잭션을 시작하고, 주어진 joinPoint를 반환
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public Object proceed(final ProceedingJoinPoint joinPoint) throws Throwable {
        return joinPoint.proceed();
    }
}
```

```java
# 분산락 AOP 구현 수정
## 기존
...
// 비즈니스 로직 수행
return joinPoint.proceed();
...

## 변경
...
// 접근 제한자 추가
    private final AopForTransaction aopForTransaction;
...

...
// 새로운 트랜잭션을 시작하여 비즈니스 로직을 수행할 수 있도록 return 변경
return aopForTransaction.proceed(joinPoint);
...
```  

- (Optional) 분산락 어노테이션 설정 시 lock 타입 설정할 수 있도록 수정
> Redisson에서는 여러가지 lock 매커니즘을 제공하는데, 그 중 일반적인 분산 잠금을 제공하는 `getLock` 과 공정한 분산 잠금을 제공하는 `getFairLock` 이 주로 사용되는데, 각 잠금의 특징은 다음과 같습니다.
> - `getLock`: lock 요청 순서가 보장되지 않지만, 성능이 좋습니다. 
> - `getFairLock`: lock 요청 순서가 보장됩니다. 일반 분산락에 비해 성능이 낮습니다.  

```java
# `@DistributedLock` 에서 사용할 파라미터 추가
...
    /**
     * 락의 타입 (default - NORMAL)
     * FAIR: getFairLock
     * NORMAL: getLock
     */
    LockType lockType() default LockType.NORMAL;

    enum LockType {
        FAIR,
        NORMAL
    }
...
```

```java
# 분산락 AOP 구현 수정
## 기존
...
        RLock lock = redissonClient.getFairLock(lockKey);
...
## 변경
...
        RLock lock;
        if (distributedLock.lockType() == DistributedLock.LockType.NORMAL) {
            lock = redissonClient.getLock(lockKey);
        } else {
            lock = redissonClient.getFairLock(lockKey);
        }
...
```  

```java
# 옵션 설정하여 적용
...
    @DistributedLock(key = "'balance:' + #userId", lockType = DistributedLock.LockType.FAIR)
    @Transactional
    public BalanceChargeResult chargeBalance(long userId, long amount) {
        // 비즈니스 로직
    }
...

```
- (Optional) redis 태스트 컨테이너 설정
```java
package kr.hhplus.be.server;

import jakarta.annotation.PreDestroy;
import org.springframework.context.annotation.Configuration;
import org.testcontainers.containers.GenericContainer;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.utility.DockerImageName;

@Configuration
class TestcontainersConfiguration {
	public static final GenericContainer<?> REDIS_CONTAINER;

	static {

	REDIS_CONTAINER = new GenericContainer<>(DockerImageName.parse("bitnami/redis:7.4"))
			.withExposedPorts(6379)
			.withEnv("ALLOW_EMPTY_PASSWORD", "yes")
			.withEnv("REDIS_DISABLE_COMMANDS", "FLUSHDB,FLUSHALL");
        REDIS_CONTAINER.start();


	String redisHost = REDIS_CONTAINER.getHost();
	Integer redisPort = REDIS_CONTAINER.getFirstMappedPort();
        System.setProperty("spring.data.redis.host", redisHost);
        System.setProperty("spring.data.redis.port", redisPort.toString());
}

	@PreDestroy
	public void preDestroy() {
		if (REDIS_CONTAINER.isRunning()) {
			REDIS_CONTAINER.stop();
		}
	}
}
```


## ▪️ 동시성 제어 흐름
### _1. 포인트 충전/사용: 같은 사용자의 잔액을 동시에 2번 충전하는 경우_  
| Time | Request1          | Request2         | 
|------|-------------|---------------------------|
| _t1_ | `getFairLock` Lock 생성  | `getFairLock` Lock 생성       |
| _t2_ | `tryLock` Lock 시도 및 획득 | `tryLock` Lock 시 획득 실패   |
| _t3_ | 트랜잭션 시작            | `대기`              |
| _t4_ | 잔액 충전 로직 실행     | `대기`                  |
| _t5_ | 트랜잭션 종료            | `대기`           |
| _t6_ | `unlock` 락 해제       | `tryLock` Lock 시도 및 획득 |
| _t7_ | -                       | 트랜잭션 시작        |
| _t8_ | -                         | 잔액 충전 로직 실행         |
| _t9_ | -                         | `unlock` 락 해제          |



### _2. 좌석 선점: 여러 사용자가 하나의 좌석을 동시에 선점하려는 경우_  
| Time | Request1          | Request2         | 
|------|-------------|---------------------------|
| _t1_ | `getLock` Lock 생성  | `getLock` Lock 생성       |
| _t2_ | `tryLock` Lock 시도 및 획득 | `tryLock` Lock 시 획득 실패   |
| _t3_ | 트랜잭션 시작            | `대기`              |
| _t4_ | 좌석 선점 로직 실행     | `대기`                  |
| _t5_ | 트랜잭션 종료            | `대기`           |
| _t6_ | `unlock` 락 해제       | `tryLock` Lock 시도 및 획득 |
| _t7_ | -                       | 트랜잭션 시작        |
| _t8_ | -                         | 좌석 선점 로직 실행         |
| _t9_ | -                         | `unlock` 락 해제          |


> **_Q.락 해제 시간을 길게 설정하여, 트랜잭션 내부 로직 접근 자체를 제어하는 방법 VS 최초 요청의 트랜잭션 커밋 요청까지 락을 유지하여 이후 요청은 트랜잭션 방어로직으로 방지 중 어떤 방법이 좋을까요_?**  
> A. 락 해제 시간을 길게 설정하는 방법은 트랜잭션의 안정성을 높이지만 성능에 영향을 줄 수 있으며, 트랜잭션이 짧고 경쟁이 적은 환경에서 유리합니다.  
반면에 최초 요청의 트랜잭션 커밋 요청까지 락을 유지하는 방법은 성능 측면에서 더 효율적이지만, 방어 로직 설계가 중요하고 트랜잭션이 길거나 동시성이 높은 환경에서 유리합니다.
>  
> **_Q. Transaction을 각 도메인 서비스에 설정했을때 Appication Service, Domain Service 중 어디에 분산락 어노테이션을 적용하는게 좋을까요?_**  
> A. 비즈니스 로직의 일관성을 보장하고, 해당 도메인에서 필요한 자원에만 락을 걸어 동시성 문제를 해결하기 위해 Domain Service에 분산락을 적용하는 것이 좋습니다.   
반면에 Application Service에 분산 락을 적용하면 락의 범위가 커지게되고, 이로인해 락 범위가 넓어질수록 자원을 기다리는 프로세스가 많아져 성능 저하 및 데드락, 확장성 문제 등 여러 부작용이 발생할 수 있습니다.   
>   
> **_Q. 분산락 `waittime`, `release time` 설정 기준은 무엇일까?_**  
> A.  Waittime: 보통 1초에서 10초 사이로 설정하여, 락을 얻기 위한 대기 시간이 너무 짧거나 길지 않도록 조정합니다. 시간이 중요한 작업에서는 대기 시간을 짧게 설정하고, 긴 작업에선 더 길게 설정할 수 있습니다  
Release Time: 보통 1초에서 5초 정도로 설정하여, 락이 너무 오래 유지되지 않도록 하여 다른 트랜잭션이 리소스를 사용할 수 있도록 합니다. 이 시간은 락을 점유하고 있는 작업이 완료되는 시간을 기준으로 설정해야 합니다.
>  
> **_Q. 트랜잭션보다 먼저 락을 획득하고, 트랜잭션보다 나중에 락을 해제해야하는 이유는 무엇일까요?_**  
> A. 락을 먼저 획득하면 데이터 정합성을 보장할 수 있습니다. 락보다 트랜잭션의 시작이나 해제가 우선 될경우 다음과 같은 동시성 이슈가 발생할 수 있습니다.  
> - 요청1, 요청2 동시 요청
> - 요청1이 A를 10으로 읽음
> - 요청1이 A에 1을 더하고 락 해제 (A는 11)
> - 요청2가 A를 읽음 (여전히 10)
> - 요청2가 A에 1을 더하고 커밋 (DB에 A는 11)  
>  
> 결과: 요청2는 A를 10으로 읽었지만, DB에는 A가 11로 반영(데이터 정합성 이슈 발생)  



<br/>

# ◾️ 검증 및 결론

제한된 리소스 환경에서 각 동시성 요청의 성능 분석을 위해 DB 커넥션 풀을 줄여 성능 테스트를 진행해보았습니다.

> **테스트 환경** 
> - K6 / grafana / Mysql / redis 

## ▪️ 테스트 준비  
> 테스트를 위해 임시로 토큰 검증 로직을 건너띄도록 수정 후 진행  
> 눈에띄는 성능 확인을 위해 동시에 많은 요청이 있을 수 있는 "좌석 선점" 요청 테스트
### _K6 컨테이너 실행_
- docker-compose 작성
```
version: '3.4'

networks:
  k6:
  grafana:

services:
  influxdb:
    image: influxdb:1.8
    networks:
      - k6
      - grafana
    ports:
      - "8086:8086"
    environment:
      - INFLUXDB_DB=k6

  grafana:
    image: grafana/grafana:9.3.8
    networks:
      - grafana
    ports:
      - "3000:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_BASIC_ENABLED=false
    volumes:
      - ./grafana:/etc/grafana/provisioning/

  k6:
    image: grafana/k6:latest
    networks:
      - k6
    ports:
      - "6565:6565"
    environment:
      - K6_OUT=influxdb=http://influxdb:8086/k6
    volumes:
      - ./k6:/scripts
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

- 실행
```
docker-compose -f ./docker-compose-k6.yml up -d
```

### _DB 커넥션 풀 수정(mysql)_  
- `my.cnf` 파일 작성 
```
[mysqld]
max_connections = 10
```
- docker compose 파일 수정
```
...
    volumes:
      - ./data/mysql/:/var/lib/mysql
      - ./mysql/my.cnf:/etc/mysql/conf.d/custom.cnf
...
```  

- mysql 컨테이너 재시작
```
docker-compose up -d
```
- 커넥션 풀 확인
```
SHOW VARIABLES LIKE 'max_connections';
```  

<img width="411" alt="image" src="https://github.com/user-attachments/assets/54afac95-92bc-4a40-8a3f-9aa848cb22bd" />

### _테스트 데이터 추가_
- 콘서트, 콘서트 좌석(50개), 사용자 잔액(100명의 사용자 30000씩) 

### _K6 테스트 실행파일 작성_  
> 100명의 사용자가 30초 동안 동시에 특정 좌석 예약 API에 예약 요청을 보내도록 작성
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
    vus: 100, // 가상 사용자 수
    duration: '30s', // 테스트 지속 시간
};

export default function () {
    const userId = `${__VU}`; // __VU는 현재 가상 사용자 번호
    const seatId = '107'; // 좌석 ID

    // 예약 요청을 보냄
    const url = `http://host.docker.internal:8080/api/v1/reservation/temporary`;
    const payload = JSON.stringify({
        seatId: seatId,
        userId: userId,
    });

    const reservationResponse = http.post(url, payload, {
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `test`, // 발급받은 토큰을 헤더에 포함
        },
    });

    check(reservationResponse, {
        '예약 요청 성공': (r) => r.status === 200,
    });
}

```  

### _K6 테스트 실행_
> 낙관락, 비관적락, 분산락을 적용한 브런치로 변경해가면서 테스트 진행  
```
docker-compose -f docker-compose-k6.yml run k6 run /scripts/test.js
``` 

### _테스트 결과_

- **분산락**
```
     execution: local
        script: /scripts/test.js
        output: InfluxDBv1 (http://influxdb:8086)

     scenarios: (100.00%) 1 scenario, 100 max VUs, 1m0s max duration (incl. graceful stop):
              * default: 100 looping VUs for 30s (gracefulStop: 30s)


     ✗ 예약 요청 성공
      ↳  0% — ✓ 1 / ✗ 16457

     checks.........................: 0.00%  1 out of 16458
     data_received..................: 3.5 MB 102 kB/s
     data_sent......................: 3.7 MB 107 kB/s
     http_req_blocked...............: avg=75.31ms  min=2.08µs   med=230.45µs max=13.1s    p(90)=357.06µs p(95)=460.57µs
     http_req_connecting............: avg=75.28ms  min=0s       med=210.79µs max=13.1s    p(90)=322.91µs p(95)=416.29µs
     http_req_duration..............: avg=128.81ms min=1.44ms   med=119ms    max=1.1s     p(90)=261.72ms p(95)=359.4ms 
       { expected_response:true }...: avg=254.06ms min=254.06ms med=254.06ms max=254.06ms p(90)=254.06ms p(95)=254.06ms
     http_req_failed................: 99.99% 16457 out of 16458
     http_req_receiving.............: avg=56.92µs  min=16.54µs  med=39.89µs  max=2.12ms   p(90)=106.12µs p(95)=136.41µs
     http_req_sending...............: avg=22.92µs  min=3.79µs   med=14.7µs   max=3.49ms   p(90)=37.59µs  p(95)=62.71µs 
     http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=128.73ms min=1.38ms   med=118.93ms max=1.1s     p(90)=261.64ms p(95)=359.34ms
     http_reqs......................: 16458  478.05475/s
     iteration_duration.............: avg=204.21ms min=1.64ms   med=119.82ms max=13.16s   p(90)=270.75ms p(95)=370.27ms
     iterations.....................: 16458  478.05475/s
     vus............................: 74     min=74             max=100
     vus_max........................: 100    min=100            max=100


running (0m34.4s), 000/100 VUs, 16458 complete and 0 interrupted iterations
default ✓ [======================================] 100 VUs  30s
```

- **낙관적락**
```
     ✗ 예약 요청 성공
      ↳  0% — ✓ 1 / ✗ 16488

     checks.........................: 0.00%  1 out of 16489
     data_received..................: 3.5 MB 88 kB/s
     data_sent......................: 3.7 MB 92 kB/s
     http_req_blocked...............: avg=65.76ms  min=0s       med=228.33µs max=19.53s   p(90)=444.36µs p(95)=608.34µs
     http_req_connecting............: avg=65.74ms  min=0s       med=212.37µs max=19.53s   p(90)=414.39µs p(95)=562.85µs
     http_req_duration..............: avg=59.7ms   min=0s       med=51.76ms  max=687.69ms p(90)=103.9ms  p(95)=129.7ms 
       { expected_response:true }...: avg=202.91ms min=202.91ms med=202.91ms max=202.91ms p(90)=202.91ms p(95)=202.91ms
     http_req_failed................: 99.99% 16488 out of 16489
     http_req_receiving.............: avg=45.15µs  min=0s       med=28.2µs   max=4.58ms   p(90)=90.54µs  p(95)=128.15µs
     http_req_sending...............: avg=19.64µs  min=0s       med=9.79µs   max=4.24ms   p(90)=31.84µs  p(95)=63.6µs  
     http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=59.64ms  min=0s       med=51.7ms   max=687.64ms p(90)=103.85ms p(95)=129.65ms
     http_reqs......................: 16489  413.259248/s
     iteration_duration.............: avg=231.07ms min=1.53ms   med=52.24ms  max=30s      p(90)=105.82ms p(95)=140.67ms
     iterations.....................: 16489  413.259248/s
     vus............................: 58     min=58             max=100
     vus_max........................: 100    min=100            max=100


running (0m39.9s), 000/100 VUs, 16489 complete and 0 interrupted iterations
default ✓ [======================================] 100 VUs  30s
```

- **비관적락**
```
     execution: local
        script: /scripts/test.js
        output: InfluxDBv1 (http://influxdb:8086)

     scenarios: (100.00%) 1 scenario, 100 max VUs, 1m0s max duration (incl. graceful stop):
              * default: 100 looping VUs for 30s (gracefulStop: 30s)


     ✗ 예약 요청 성공
      ↳  0% — ✓ 1 / ✗ 16487

     checks.........................: 0.00%  1 out of 16488
     data_received..................: 3.5 MB 112 kB/s
     data_sent......................: 3.7 MB 117 kB/s
     http_req_blocked...............: avg=119.47ms min=1.5µs    med=252.73µs max=19.51s   p(90)=553.3µs  p(95)=786.96µs
     http_req_connecting............: avg=119.44ms min=0s       med=234.37µs max=19.5s    p(90)=504.79µs p(95)=715.39µs
     http_req_duration..............: avg=68.17ms  min=1.29ms   med=54.99ms  max=701.56ms p(90)=123.99ms p(95)=158.88ms
       { expected_response:true }...: avg=356.18ms min=356.18ms med=356.18ms max=356.18ms p(90)=356.18ms p(95)=356.18ms
     http_req_failed................: 99.99% 16487 out of 16488
     http_req_receiving.............: avg=53.16µs  min=9.99µs   med=30.95µs  max=9.3ms    p(90)=102.32µs p(95)=142.66µs
     http_req_sending...............: avg=32.92µs  min=3.54µs   med=11.62µs  max=5.06ms   p(90)=46.99µs  p(95)=81.32µs 
     http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=68.08ms  min=1.2ms    med=54.91ms  max=701.35ms p(90)=123.85ms p(95)=158.58ms
     http_reqs......................: 16488  524.431941/s
     iteration_duration.............: avg=187.73ms min=1.55ms   med=55.92ms  max=19.56s   p(90)=128.74ms p(95)=168.14ms
     iterations.....................: 16488  524.431941/s
     vus............................: 37     min=37             max=100
     vus_max........................: 100    min=100            max=100


running (0m31.4s), 000/100 VUs, 16488 complete and 0 interrupted iterations
default ✓ [======================================] 100 VUs  30s
```

**1. 요청 소요 시간**  
- 분산락: 평균 128.81ms
- 낙관락: 평균 59.7ms
- 비관락: 평균 68.17ms   

낙관적락은 상대적으로 짧은 응답 시간을 보였고, 비관락도 평균적으로 낙관락보다 느리지만 분산락보다는 빠릅니다.

**2. P90/P95 지연 시간**. 
- 분산락: P90 = 261.72ms, P95 = 359.4ms
- 낙관락: P90 = 103.9ms, P95 = 129.7ms
- 비관락: P90 = 123.99ms, P95 = 158.88ms   

비관락은 낙관락보다는 지연 시간이 길지만, 분산락보다는 짧은 편입니다.

**3. 처리량**
- 분산락: 16458 요청 (478 req/s)
- 낙관락: 16489 요청 (413 req/s)
- 비관락: 16488 요청 (524 req/s)    

비관락은 높은 처리량을 보이지만, 분산락은 상대적으로 낮은 처리량을 보입니다.

**4. 요청 차단 시간**
- 분산락: 평균 75.31ms
- 낙관락: 평균 65.76ms
- 비관락: 평균 119.47ms   

비관락은 가장 긴 차단시간을 기록한 것으로 보아, 락 경합에 더 많이 영향을 받는 것을 알 수 있습니다.  

<br/>
<br/>

동시성 문제를 해결하기 위해 낙관적락, 비관적락, 분산락을 알아보고 테스트해보았습니다.   
  
테스트 환경이 제한적이었지만, 낙관적 락은 일반적인 환경에서 빠른 속도와 높은 처리량을 보여주었지만, 경합이 심해질 경우 성능이 크게 떨어질 수 있어 동시 접근이 빈번한 기능에서는 안정성 보장이 어려운 단점이 있습니다.   
  
비관적락은 높은 처리량을 기록했지만, 차단 시간이 길어지면서 경합 발생 시 성능 저하가 발생할 수 있음을 확인했고, 그로인해 대기 시간이 길어져 시스템 성능에 부정적 영향을 미칠 수 있을 것으로 보입니다.    
  
분산락의 경우 여러 서버로 분산된 환경에서 고려할 수 있는 방법이지만, 성능 테스트 결과 상대적으로 높은 오버헤드와 . 긴지연시간으로 낮은 성능을 보였습니다. 분산락은 시스템 전체에서 락을 동기화하고 관리해야하므로 이러한 오버헤드 발생은 당연한거라고 생각됩니다.  
    
각 락 들의 특징과 성능 테스트 결과를 토대로 선택한 동시성 제어 방법은 **분산락**입니다.  

분산락이 적합하다고 생각한 이유는 실제로 이렇게 많은 요청이 들어오는 서비스의 경우 여러 서버로 구성된 클러스터 환경에서 운영되어, 이 경우 분산환경에서 락을 일관되게 관리하고 자원 경합을 최소화 하는것이 중요하다고 생각되기 때문입니다.  

결론적으로, 분산 시스템에서의 일관성과 안정성을 중요시하여 분산락을 선택하였고, 성능 영향을 줄이기 위해 최적화와 효율적인 락 관리 방안을 고민해보고 적용할 예정입니다.

<br/>

# ◾️ 참고 링크
- [Redisson 공식 가이드](https://redisson.org/docs/data-and-services/locks-and-synchronizers/)  
- [풀필먼트 입고 서비스팀에서 분산락을 사용하는 방법 - Spring Redisson](https://helloworld.kurly.com/blog/distributed-redisson-lock/#2-redis%EC%9D%98-redisson-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%84%A0%EC%A0%95-%EC%9D%B4%EC%9C%A0)  
- [AOP 및 @Retryable를 활용한 낙관적 락 재시도](https://xxeol.tistory.com/57)  
- [redisson trylock 내부로직 살펴보기](https://incheol-jung.gitbook.io/docs/q-and-a/spring/redisson-trylock)  
- [동시성 제어를 위한 Redisson tryLock 메서드의 작동 원리](https://jungguji.github.io/2025/01/09/%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4%EB%A5%BC-%EC%9C%84%ED%95%9C-Redisson-tryLock-%EB%A9%94%EC%84%9C%EB%93%9C%EC%9D%98-%EC%9E%91%EB%8F%99-%EC%9B%90%EB%A6%AC/)  
- [AOP의 기본 개념과 Spring에서의 적용 방법](https://velog.io/@youjung/Spring-AOP)


<br/>

# ◾️ 좀 더 공부해 볼 키워드
- redis 성능 최적화
- redlock
- redis 자료구조
- Zip List, Skip List
- redis 이중화
- 메시지 큐를 사용한 동시성 제어 방법
- Curcuit Breaker
