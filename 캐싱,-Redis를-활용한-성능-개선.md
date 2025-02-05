콘서트 예약 서비스는 많은 사용자가 동시에 좌석을 조회하고 예약을 시도하기 때문에 DB에 높은 부하가 발생할 가능성이 높습니다. 이로 인해 DB의 응답 속도가 느려지거나 시스템 전체의 성능이 저하 될 위험이 있습니다.

이러한 문제를 해결하기 위해 캐싱과 Redis를 활용하여 자주 조회되는 데이터를 캐시에 저장하고, 데이터베이스 요청을 최소화하고자 합니다. 적절한 캐싱 전략과 Redis의 다양한 자료구조를 적용하면 응답 속도를 단축하고 시스템 부하를 줄일 수 있습니다.

캐시 개념과 Redis의 활용 방안을 정리하고, 캐싱 및 Redis 로직 이관이 필요한 기능을 분석한 후 성능 테스트를 통해 개선 효과를 검증하고자 합니다.

# 개요
## ◾️ 성능 개선의 필요성
현재 구현된 기능들은 모두 DB를 사용하고 있지만 사용자가 많아질수록 DB 시스템을 확장할 필요성이 커지게 됩니다. 하지만 DB 확장은 추가적인 서버를 구성하고, 데이터 분할 및 복제를 통해 어렵게 확장해야하기 때문에 비용이 증가하고, 운영 및 유지관리 측면에서 복잡성이 커지게 됩니다.

따라서 DB 부하를 최소화하여 확장 필요성을 줄이는 것이 중요합니다.

# 캐시(Cache) 개념 및 전략
DB에서 데이터를 가져올 때 발생하는 데이터 부하를 해결하기 위해 주로 캐싱 기술이 사용됩니다. 자주 사용되는 데이터를 빠른 저장 공간인 캐시에 미리 저장해 두면, 반복적인 데이터 요청 시 DB에 직접 접근하지 않고 캐시에서 바로 데이터를 가져와 응답 속도를 크게 향상시킬 수 있습니다.

![image](https://github.com/user-attachments/assets/43e37ed0-9b14-45f1-ae5c-f74f633398fd)

## ◾️ 캐시(Cache)? 캐싱(Caching)?
캐시는 주로 **메모리와 같은 고속 저장 장치를 이용해 데이터를 임시로 저장하는 공간**입니다. 이를 통해 자주 사용되는 데이터를 빠르게 접근할 수 있어, 데이터베이스에 대한 부담을 줄이고 응답 속도를 향상시킬 수 있습니다.

캐싱은 반복적으로 요청되는 데이터를 빠른 접근이 가능한 공간에 미리 저장해두어, 이후 데이터 요청 시 원본 데이터 저장소인 **데이터베이스를 직접 조회하지 않고 캐시에서 데이터를 즉시 가져오는 기술**입니다. 이를 통해 데이터 처리 속도가 크게 개선됩니다.

## ◾️ 캐시 전략
캐시는 속도가 빠른 메모리(RAM, Redis, Memcached 등)에 저장되지만, 메모리 용량은 한정적이라 불필요한 데이터를 주기적으로 삭제해주어야 하며, 오래된 데이터로 인해 정합성이 깨질 가능성도 있습니다.

따라서 어떤 데이터를 저장할지, 언제 삭제할지, 어떻게 갱신할지 정하는 캐시 전략을 수립하는 것이 필요합니다.

### ▪️ 읽기 전략(Read)
> 캐시를 언제, 어떻게 저장할까?

### _Cache-aside (Lazy Loading)_
![image](https://github.com/user-attachments/assets/457eb80d-3134-4dbe-8538-2f2c0236f936)

**흐름**
1. 요청이 들어오면 애플리케이션은 캐시에 해당 데이터가 있는지 확인
2. 캐시에 데이터가 있으면 그대로 반환
3. 없으면 DB에서 조회한 후 캐시를 업데이트하고 데이터를 반환

**장점**
- 애플리케이션에서 요청한 데이터만 캐시에 저장
- 애플리케이션 수준에서 처리되므로 구현이 쉬움

**단점**
- 캐시 미스 발생 시 DB 조회 및 캐시 업데이트로 인해 총 세 번의 요청이 발생하여 캐시 미스가 반복된다면, 성능 저하 문제로 이어질 수 있음
  > **캐시 히트(Cache Hit) 상황**
  > - 캐시 조회(요청 1) -> 반환
  >
  > **캐시 미스(Cache Miss) 발생**
  > - 캐시 조회(요청 1) -> DB 조회(요청 2) -> 캐시 갱신(요청 3) -> 반환
- 요청이 있을 때에 캐시를 갱신하므로, DB가 직접 수정될 경우 캐시가 갱신되지 않음

**적합한 경우**


### _Read-through_
![image](https://github.com/user-attachments/assets/696aa752-86cf-4b3b-b552-76a07587e74a)

**흐름**
1. 요청이 들어오면 캐시에서 데이터 조회
2. 캐시에 데이터가 없으면 캐시가 직접 DB에서 데이터를 조회하고 갱신
3. 캐시는 가져온 데이터 반환

**장점**
- 데이터 조회 로직이 캐시에 포함되어있어 애플리케이션 코드가 단순해짐
- 캐시 만료 시 캐시가 한 번만 DB를 조회하기때문에 불필요한 중복 요청 방지

**단점**
- DB 쿼리를 수행하는 Provider를 구현해야하며, 개발 복잡도가 올라감

**적합한 경우**



### ▪ 쓰기 전략(Write)
> 캐시에 데이터를 저장할 때, 원본 데이터(DB)와 어떻게 동기화 할까?

### _Write-through_

![image](https://github.com/user-attachments/assets/ab1ba858-183c-4370-be40-66a6bb1f5fcb)
**흐름**
1. 읽기 쓰기 요청 모두 캐시를 통해 수행 됨
2. 쓰기 요청이 들어오면, 애플리케이션이 캐시 업데이트
3. 캐시는 동기적으로 DB 데이터 저장

**장점**
- 대부분의 데이터가 캐시에 존재하므로 빠르게 조회 가능
- 캐시와 DB가 거의 항상 동기화 된 상태를 유지

**단점**
- 캐시와 DB에 동시에 쓰기 작업을 수행해야하므로 성능 저하 가능성이 있음
- 모든 쓰기 요청이 캐시를 거쳐 DB에 반영되므로, 조회 빈도와 관계없이 모든 데이터가 캐시에 저장되어 불필요한 공간 차지 발생
- 데이터는 쓰기 요청이 발생할 때만 갱신

**적합한 경우**

### _Write-back (Write-behind)_
**흐름**


**장점**


**단점**


**적합한 경우**

### _Write-around_
**흐름**


**장점**


**단점**


**적합한 경우**

### ▪️ 읽기 + 쓰기 전략
> 읽기와 쓰기를 함께 관리하는 방법은?

### _Cache-aside + Write-through_
**흐름**


**장점**


**단점**


**적합한 경우**

### _Cache-aside + Write-back_
**흐름**


**장점**


**단점**


**적합한 경우**

### _Read-through + Write-through_
**흐름**


**장점**


**단점**


**적합한 경우**

# ◾️ 캐시 시스템에서 발생하는 주요 문제와 해결 방법
```
ChatGPT
캐시 시스템에서 발생하는 주요 문제와 해결 방법
1. 캐시 일관성(Cache Consistency) 문제
문제: 원본 데이터(DB)와 캐시 데이터가 일치하지 않는 현상
해결 방법:
Write-Through: 데이터 변경 시 캐시와 DB를 동시에 갱신
Write-Back: 캐시를 먼저 갱신하고, 일정 주기 후에 DB 반영
TTL 설정: 일정 시간이 지나면 자동으로 최신 데이터로 갱신
2. 캐시 무효화(Cache Invalidation) 문제
문제: 오래된 캐시 데이터가 남아있어 최신 데이터로 갱신되지 않는 현상
해결 방법:
수동 삭제(Manual Invalidation): 특정 데이터 변경 시 캐시에서 삭제
TTL(Time-To-Live) 적용: 일정 시간 후 자동 삭제
Lazy Invalidation: 요청이 올 때 최신 데이터를 갱신
3. 캐시 부하(Cache Stampede) 문제
문제: 캐시 만료 시 다수의 요청이 동시에 DB로 몰려 과부하 발생
해결 방법:
랜덤 TTL 적용: 캐시 만료 시간을 분산하여 동시에 만료되는 현상 방지
Mutex Lock 적용: 최초 요청자가 캐시 갱신을 완료할 때까지 다른 요청은 대기
더블 캐싱(Double Caching): 백그라운드에서 미리 캐시 갱신
4. 캐시 관통(Cache Penetration) 문제
문제: 캐시에 없는 데이터(존재하지 않는 키)를 계속 요청하여 DB 부하 증가
해결 방법:
블룸 필터(Bloom Filter) 적용: 존재하지 않는 키를 사전에 필터링
NULL 캐싱: 없는 데이터도 짧은 TTL로 캐싱하여 불필요한 DB 조회 방지
5. 캐시 시스템 장애(Cache System Failure) 문제
문제: 캐시 서버가 다운되면 모든 요청이 DB로 집중되어 서비스 장애 발생
해결 방법:
이중화(Replication) 구성: Redis Sentinel, Cluster 모드 활용
캐시 폴백(Cache Fallback) 적용: 캐시 장애 시 기본 응답 제공
Failover 설정: 장애 감지 시 자동으로 대체 서버로 전환
6. 핫키(Hotkey) 문제
문제: 특정 인기 키(Hotkey)에 트래픽이 집중되어 캐시 부하 증가
해결 방법:
데이터 복제(Replication): 특정 키를 여러 캐시 서버에 분산 저장
Prewarming(사전 로딩): 핫키가 만료되기 전에 미리 캐싱
계층형 캐싱(Layered Caching): L1(메모리 캐시) + L2(디스크 캐시) 활용
```

# ◾️ Redis를 활용
## ▪ Redis vs Memcached
## ▪ Redis 기본 명령어
## ▪ 캐시 저장소로 활용
## ▪ 자료구조 활용

# ◾️ 성능 개선 방안 및 고려사항
## ▪ 개선 대상 식별

### _개선 대상 식별 기준_
> **캐시 및 redis 자료구조 활용 적합 여부에 따른 score**
> - ❌: 0점
> - ✅" 1점

|상태 변경 빈도|조회 빈도|실시간 반영|후속 처리|
|---|---|---|---|
|잦은 변경: ❌<br> 적은 변경: ✅|잦은 조회: ✅ <br>적은 조회: ❌|높은 중요도: ❌<br>낮은 중요도: ✅|필요: ❌<br>불필요: ✅|


### _개선 대상 식별_  

**✅ 대기열 토큰**
- 상태 변경 빈도: 순서가 되었을 때, 활성 상태로 변경되므로 상태 변화는 드뭄
- 조회 빈도: 토큰 발급, 순서 조회 등에서 자주 조회 됨
- 실시간 반영: 순서 조회를 위해 실시간으로 반영되야 함
- 후속 처리: 없음

**사용자 포인트**
- 상태 변경 빈도: 사용 및 충전 시 자주 변경됨
- 조회 빈도: 자주 조회 됨
- 실시간 반영: 실시간 반영 중요함
- 후속 처리: 사용 및 충전 후 데이터 갱신 필요, 후속 처리 있음

**✅ 콘서트 일정**
- 상태 변경 빈도: 예약 가능 좌석이 없거나 날짜가 지난 경우 한 번 변경됨
- 조회 빈도: 자주 조회 됨
- 실시간 반영: 실시간 반영이 중요하지만 상태 변경 빈도는 낮음
- 후속 처리: 후속 처리 없음

**콘서트 좌석**
- 상태 변경 빈도: 임시 예약 및 예약 만료 등으로 자주 변경됨
- 조회 빈도: 자주 조회 됨
- 실시간 반영: 실시간 반영 중요함
- 후속 처리: 임시 예약 및 예약 확정 후 상태 변경  

|데이터|상태 변경 빈도|조회 빈도|즉시 반영|후속 처리|score|
|---|---|---|---|---|---|
|✅ 대기열 토큰|✅|✅|❌|✅|3|
|사용자 포인트|❌|✅|❌|❌|1|
|✅ 콘서트 일정|✅|✅|❌|✅|3|
|콘서트 좌석|❌|✅|❌|❌|1|

## ▪ 개선 방안 설계

### _대기열 토큰_  

> 고려사항: token에 userid를 담아야해서 JWT사용해야겠군 크흠

- 토큰 발급
```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Redis

    Client->>Server: 대기열 토큰 요청
    activate Server
    Server->>Redis: 토큰 발급 `ZADD queue_token 현재시간 token`
    activate Redis
    Redis-->>Server: 토큰 발급 완료 (token)
    deactivate Redis
    Server->>Client: 토큰 발급 응답 (token)
    deactivate Server
```  

- 토큰 순서 조회
```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Redis

    Client->>Server: 토큰 순서 조회 요청
    activate Server
    Server->>Redis: 순서 조회 `ZRANK queue_token token`
    activate Redis
    Redis-->>Server: 토큰 순서 반환
    deactivate Redis
    Server->>Client: 토큰 순서 응답 (score)
    deactivate Server
```

- 토큰 만료

- 토큰 검증

### _콘서트 일정_  
- 콘서트 일정 조회

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Redis
    participant DB
    
    Client->>Server: 콘서트 일정 조회 요청
    activate Server
    Server->>Redis: 캐시에서 일정 조회
    activate Redis
    alt 캐시가 없을 경우
        Server->>DB: 일정 조회
        activate DB
        DB->>Server: 일정 반환
        deactivate DB
        Server->>Redis: 캐시 저장
    end
    Redis->>Server: 일정 반환
    deactivate Redis
    Server->>Client: 일정 응답
    deactivate Server
```

- 콘서트 캐시 갱신

```mermaid
sequenceDiagram
    participant Server
    participant Scheduler
    participant Redis
    participant DB

    Server->>Scheduler: 콘서트 일정 갱신 트리거
    activate Scheduler
    Scheduler->>DB: 새로운 일정 조회
    activate DB
    DB->>Scheduler: 새로운 일정 반환
    deactivate DB    
    Scheduler->>Redis: 갱신된 일정 캐시 저장
    Scheduler->>Server: 결과 반환
    deactivate Scheduler
```


## ▪ 예상 문제 및 해결 전략

# ◾️ 성능 개선 검증
## ▪ 적용 전
### _QPS(가정)_


### _TPS_

## ▪ 적용 후
### _QPS(가정)_
### _TPS_
### _Hit Rate_

# ◾️ 결론


# 참고
- [6 Caching Strategies For System Design Interviews](https://levelup.gitconnected.com/6-caching-strategies-for-system-design-interviews-8cf22193b360)
- [캐시 문제 해결 가이드 - DB 과부하 방지 실전 팁](https://toss.tech/article/25301)
- [What Is Caching Data?](https://www.fortinet.com/resources/cyberglossary/what-is-caching)
- [캐싱](https://hazelcast.com/foundations/caching/caching/)