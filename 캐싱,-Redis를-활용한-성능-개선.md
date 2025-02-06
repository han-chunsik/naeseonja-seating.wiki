콘서트 예약 서비스는 많은 사용자가 동시에 좌석을 조회하고 예약을 시도하는 특성상 DB에 높은 부하가 발생할 가능성이 큽니다. 이로 인해 DB의 응답 속도가 느려지거나 시스템 전체의 성능이 저하 될 위험이 있습니다.

이러한 문제를 사전에 방지하기 위해, 개발 단계에서부터 부하가 발생할 것으로 예상되는 지점을 파악하고  해결 방안을 적용하는 것이 중요합니다. 그 해결책 중 하나로 캐싱과 Redis를 활용하여 자주 조회되는 데이터를 효율적으로 관리하여 DB 요청을 최소화할 수 있습니다. 적절한 캐싱 전략과 Redis의 다양한 자료구조를 적용하면 시스템의 응답 속도를 현저히 개선하고 전반적인 부하를 줄일 수 있습니다.

이를 적용하기위해 캐시 개념과 Redis의 활용 방안을 정리하고, 캐싱 및 Redis 로직 이관이 필요한 기능을 분석한 후 성능 테스트를 통해 개선 효과를 검증하고자 합니다.

# 개요
## ◾️ 성능 개선의 필요성
현재 구현된 기능들은 모두 DB를 사용하고 있지만 사용자가 많아질수록 DB 시스템을 확장할 필요성이 커지게 됩니다. 하지만 DB 확장은 추가적인 서버를 구성하고, 데이터 분할 및 복제를 통해 어렵게 확장해야하기 때문에 비용이 증가하고, 운영 및 유지관리 측면에서 복잡성이 커지게 됩니다.

따라서 DB 부하를 최소화하여 확장 필요성을 줄이는 것이 중요합니다.

<br>

# 캐시(Cache) 개념 및 전략
DB에서 데이터를 가져올 때 발생하는 데이터 부하를 해결하기 위해 주로 캐싱 기술이 사용됩니다. 자주 사용되는 데이터를 빠른 저장 공간인 캐시에 미리 저장해 두면, 반복적인 데이터 요청 시 DB에 직접 접근하지 않고 캐시에서 바로 데이터를 가져와 응답 속도를 크게 향상시킬 수 있습니다.

![image](https://github.com/user-attachments/assets/43e37ed0-9b14-45f1-ae5c-f74f633398fd)

## ◾️ 캐시(Cache)? 캐싱(Caching)?
캐시는 주로 **메모리와 같은 고속 저장 장치를 이용해 데이터를 임시로 저장하는 공간**입니다. 이를 통해 자주 사용되는 데이터를 빠르게 접근할 수 있어, 데이터베이스에 대한 부담을 줄이고 응답 속도를 향상시킬 수 있습니다.

캐싱은 반복적으로 요청되는 데이터를 빠른 접근이 가능한 공간에 미리 저장해두어, 이후 데이터 요청 시 원본 데이터 저장소인 **데이터베이스를 직접 조회하지 않고 캐시에서 데이터를 즉시 가져오는 기술**입니다. 이를 통해 데이터 처리 속도가 크게 개선됩니다.

> **캐시 히트 (Cache Hit)**: 요청한 데이터가 이미 캐시에 존재할 때    
> **캐시 미스 (Cache Miss)**: 요청한 데이터가 캐시에 없을 때 


# ◾️ 캐시 전략
캐시는 속도가 빠른 메모리(RAM, Redis, Memcached 등)에 저장되지만, 메모리 용량은 한정적이라 불필요한 데이터를 주기적으로 삭제해주어야 하며, 오래된 데이터로 인해 정합성이 깨질 가능성도 있습니다.

따라서 어떤 데이터를 저장할지, 언제 삭제할지, 어떻게 갱신할지 정하는 캐시 전략을 수립하는 것이 필요합니다.

## ▪️ 읽기 전략(Read)
> 캐시를 언제, 어떻게 저장할까?

## _Cache-aside (Lazy Loading)_
![image](https://github.com/user-attachments/assets/457eb80d-3134-4dbe-8538-2f2c0236f936)

**흐름**
1. 요청이 들어오면 애플리케이션은 캐시에 해당 데이터가 있는지 확인
2. 캐시에 데이터가 있으면 그대로 반환
3. 없으면 DB에서 조회한 후 캐시를 업데이트하고 데이터를 반환

**장점**
- 애플리케이션에서 요청한 데이터만 캐시에 저장
- 애플리케이션 수준에서 처리되므로 구현이 쉬움

**단점**
- 요청이 있을 때에 캐시를 갱신하므로, DB가 직접 수정될 경우 캐시가 갱신되지 않음
- 캐시 미스 발생 시 DB 조회 및 캐시 업데이트로 인해 총 세 번의 요청이 발생하여 캐시 미스가 반복된다면, 성능 저하 문제로 이어질 수 있음
  > **캐시 히트(Cache Hit) 상황**: 캐시 조회(요청 1) -> 반환  
  > **캐시 미스(Cache Miss) 발생**: 캐시 조회(요청 1) -> DB 조회(요청 2) -> 캐시 갱신(요청 3) -> 반환

**적합한 경우**
- 데이터가 변경되면 캐시를 명시적으로 갱신하거나 삭제해야 하는 경우

## _Read-through_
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
- 캐시가 없으면 자동으로 데이터를 로드해야 하고, 로딩된 데이터는 캐시에도 저장해야 하는 경우

## ▪ 쓰기 전략(Write)
> 캐시에 데이터를 저장할 때, 원본 데이터(DB)와 어떻게 동기화 할까?

## _Write-through_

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
- 데이터가 캐시와 데이터베이스에 동시에 쓰여야 하는 경우

### _Write-back (Write-behind)_  
![image](https://github.com/user-attachments/assets/5e83d5f0-3889-4bcb-81bd-e912080fa7e6)

**흐름**
1. 읽기 쓰기 요청 모두 캐시를 통해 수행 됨
2. 쓰기 요청이 들어오면, 애플리케이션이 캐시 업데이트
3. 캐시는 비동기적으로 DB 데이터 저장

**장점**
- Write-through 전략에 비해 낮은 쓰기 지연 시간
- 대부분의 데이터가 캐시에 존재하므로 빠르게 조회 가능
- 캐시와 DB는 결국 동기화 됨

**단점**
- 캐시가 DB와의 동기화 전에 다운되면 데이터가 손실될 가능성이 있음
- Cache Aside 및 Write-Through에 비해 구현이 복잡함
- 모든 쓰기 요청이 캐시를 거쳐 DB에 반영되므로, 조회 빈도와 관계없이 모든 데이터가 캐시에 저장되어 불필요한 공간 차지 발생

**적합한 경우**
- 데이터베이스에 바로 저장할 필요 없이, 캐시에서 일정 주기로 데이터를 DB에 반영하는 경우

## _Write-around_
![image](https://github.com/user-attachments/assets/006348ab-4b31-4fed-9cd5-957a99cdb707)

**흐름**
1. 쓰기 요청이 들어오면 DB 데이터 저장
2. DB는 비동기 적으로 캐시 업데이트

**장점**
- DB에 쓰기 후 캐시가 업데이트 되므로 읽기 지연 시간이 낮음
- DB는 항상 최신 상태로 유지 됨
- 캐시가 다운되거나 장애가 발생하더라도 DB에는 데이터가 안전하게 저장됨

**단점**
- 데이터가 DB에 기록되므로 쓰기 지연 시간이 높음
- DB와 캐시 간에 업데이트에 지연이 있으면 캐시된 데이터가 오래된 상태가 될 수 있음

**적합한 경우**
- 데이터가 변경될 때 캐시에 저장할 필요 없이 바로 DB에 쓰고, 캐시는 불필요하게 유지해야 하는 경우

<br>

# ◾️ 캐시 관련 주요 문제와 해결 방법  
캐시는 데이터 접근 속도를 향상시키고 시스템 성능을 개선하는 데 중요한 역할을 합니다. 하지만 캐시를 잘못 설정하거나 관리하지 않으면 여러 가지 문제를 일으킬 수 있습니다.
 
## ▪ Cache Avalanche
```mermaid
sequenceDiagram
    participant Client
    participant Cache
    participant Database

    Client->>Cache: 요청 다수 (대량 데이터 조회)
    Cache-->>Client: 캐시 만료로 응답 없음
    Client->>Database: 대량 요청 발생
    Database-->>Client: 응답 지연 및 시스템 부하 증가
```
### _문제_
- 다수의 캐시 항목이 동시에 만료되면서 데이터 저장소에 과부하가 발생하는 현상

### _원인_
- 동일한 TTL(만료 시간) 설정으로 인해 다량의 캐시 항목이 한 번에 만료됨
- 캐시 서버 장애로 인한 대량의 캐시 미스 발생

### _영향_
- 데이터 저장소에 과부하가 발생하여 응답 속도가 느려지고, 최악의 경우 시스템 장애 발생

### _해결 방법_
- TTL 만료 시간을 일정 범위에서 랜덤하게 설정하여 한 번에 많은 캐시가 만료되는 것을 방지
- 일관된 해싱 (Consistent Hashing): 캐시 항목을 여러 서버에 균등하게 분산하여 특정 서버에 부하가 집중되지 않도록 설계
- 서킷 브레이커 (Circuit Breaker) 적용: 캐시가 과부하 상태일 때 요청을 제한하여 데이터 저장소에 과부하가 가지 않도록 방어

## ▪ Cache Stampede(Thundering Herd)
```mermaid
sequenceDiagram
    participant Client
    participant Cache
    participant Database

    Client->>Cache: 대량의 동시 요청(인기 순위 조회 등)
    Cache-->>Client: 캐시 미스 발생
    Client->>Database: 동일한 키에 대한 대량 요청
    Database-->>Client: 부하 증가 및 성능 저하 발생
```
### _문제_
- 다수의 요청이 동시에 캐시 미스를 발생시키면서 데이터 저장소로 트래픽이 집중되는 현상
### _원인_
- 인기 있는 데이터가 캐시에서 만료되었을 때 여러 클라이언트가 동시에 원본 데이터 저장소에 요청을 보냄
- 특정 서비스 재시작 후 동일한 데이터 요청이 몰리는 경우
### _영향_
- 원본 데이터 저장소에 과부하 발생 → 응답 속도 저하 및 시스템 불안정
- 트래픽 폭증으로 인해 전체 서비스 장애 가능
### _해결 방법_
- 캐시 만료 전에 백그라운드에서 미리 데이터를 갱신하여 캐시 미스를 줄임
- Mutex(락) 적용: 특정 요청이 먼저 캐시를 갱신하도록 하고, 다른 요청은 기존 캐시 데이터를 사용하도록 설정
- 트래픽이 과도할 경우 일부 요청을 차단하여 원본 저장소 보호

## ▪ Cache Penetration
```mermaid
sequenceDiagram
    participant Client
    participant Cache
    participant Database

    Client->>Cache: 존재하지 않는 데이터 요청
    Cache-->>Client: 캐시 미스 발생
    Client->>Database: 요청 전달
    Database-->>Client: 데이터 없음 응답
    Client->>Cache: 반복적인 요청으로 인한 부하 발생
```
### _문제_
- 존재하지 않는 키에 대한 반복적인 요청이 캐시를 우회하고 데이터 저장소에 직접 접근하는 문제
### _원인_
- 요청한 데이터가 캐시에 존재하지 않으며, 데이터 저장소에도 존재하지 않는 경우
- 악의적인 사용자 또는 봇이 무작위 키를 요청하여 시스템 부하를 유발하는 경우
### _영향_
- 캐시가 효과적으로 동작하지 않으며, 데이터 저장소에 불필요한 부하가 발생
- 지속적인 공격이 발생하면 저장소 성능 저하 및 장애 위험 증가
### _해결 방법_
- 가짜 데이터(Placeholder) 저장: 존재하지 않는 데이터를 요청하면 빈 값을 캐시에 저장하여 동일한 요청이 반복되지 않도록 설정
- 블룸 필터(Bloom Filter) 활용: 요청 전에 블룸 필터를 사용하여 해당 데이터가 존재하는지 사전에 확인 → 존재하지 않는 데이터 요청을 차단

## ▪ Hot Key
```mermaid
sequenceDiagram
    participant Client
    participant Cache Node 1
    participant Cache Node 2
    participant Cache Node 3

    Client->>Cache Node 1: 특정 인기 키에 대한 과도한 요청
    Note over Cache Node 1: 단일 노드 부하 증가
    Cache Node 1-->>Client: 응답 지연 또는 장애 발생
```
### _문제_
- 특정 키에 대한 요청이 과도하게 집중되어 캐시 서버 또는 특정 노드에 부하가 집중되는 문제
### _원인_
- 특정 데이터(예: 인기 상품, 실시간 인기 뉴스, 인기 트윗 등)에 대한 과도한 요청 발생
- 특정 이벤트(예: 블랙 프라이데이, 스포츠 경기, 연말 세일 등)로 인해 특정 데이터에 대한 조회가 폭증
### _영향_
- 캐시 노드가 과부하 상태가 되어 응답 속도 저하 및 장애 발생 가능
- 특정 노드가 장애를 일으키면 연쇄적인 성능 저하 발생
### _해결 방법_
- 키 샤딩(Key Sharding) 적용: 핫 키를 여러 개의 키로 분할하여 여러 캐시 노드에 분산  
_예: key12 → key12-1, key12-2, ... key12-N_
- 실시간 트래픽 모니터링: 핫 키를 감지하고, 부하가 증가하면 자동으로 확장 가능하도록 설정
- 로컬 캐시 활용: 애플리케이션 내부에서 핫 키를 캐싱하여 원격 캐시 서버의 부담을 줄임

## ▪ Large Key
```mermaid
sequenceDiagram
    participant Client
    participant Cache
    participant Database

    Client->>Cache: 대형 키 조회 요청
    Cache-->>Client: 대용량 데이터 전송 (네트워크 부하)
    Client->>Cache: 일부 값 변경
    Cache->>Database: 전체 값 저장 (쓰기 부하)
    Note over Database: 업데이트 성능 저하 발생
```
### _문제_
- 캐시에서 특정 키의 데이터 크기가 너무 커서 조회 및 갱신 성능에 영향을 주는 문제
### _원인_
- 한 개의 키에 너무 많은 데이터를 저장하여 네트워크 트래픽 증가
- 대형 데이터가 캐시에서 만료되거나 제거될 때 다시 불러오는 데 시간이 오래 걸림
### _영향_
- 캐시 조회 속도가 느려지고, 네트워크 지연이 발생
- 데이터 갱신 시 전체 데이터를 다시 저장해야 하므로 성능 저하 발생
### _해결 방법_
- 대형 데이터를 여러 개의 작은 키로 분할하여 저장
- 크기를 줄여 네트워크 및 캐시 부하를 낮춤
- 특정 크기 이상의 데이터는 캐시가 아닌 다른 저장소를 활용하도록 설계

<br>

# ◾️ 글로벌 캐시(Redis) 활용  
애플리케이션에서 주로 사용되는 캐시 저장 방식에는 로컬 캐시와 글로벌 캐시가 있습니다. 콘서트 서비스는 분산 환경을 고려해 설계되었기 때문에, 로컬 캐시 대신 글로벌 캐시를 적용할 예정입니다. 글로벌 캐시와 로컬 캐시의 차이점은 다음과 같습니다.

로컬 캐시(Local Cache)는 각 서버나 애플리케이션 인스턴스가 독립적으로 데이터를 저장하는 방식입니다. 다른 서버의 데이터에 접근할 수 없으며, 빠른 속도로 데이터에 접근할 수 있다는 장점이 있지만, 데이터 중복과 일관성 문제를 일으킬 수 있습니다.

글로벌 캐시(Global Cache)는 여러 서버나 애플리케이션 인스턴스가 하나의 중앙 저장소를 공유하는 방식입니다. 모든 서버가 동일한 데이터에 접근할 수 있으며, 데이터 일관성을 유지하고 중복 저장을 방지할 수 있습니다. 그러나 네트워크 통신이 필요하기 때문에 로컬 캐시에 비해 다소 느릴 수 있습니다.

따라서, 분산 환경에서는 여러 서버 간 데이터 일관성을 유지하고 중복을 방지하기 위해 글로벌 캐시가 주로 사용됩니다. 그렇다면 글로벌 캐시로 Redis가 많이 사용되는 이유는 무엇일까요? Redis와 Memcached를 비교하면 다음과 같습니다.

## ▪ Redis vs Memcached  
| 구분        | Redis | Memcached |
|------------|------|-----------|
| **데이터 구조** | 다양한 자료구조 지원 (String, List, Set, Hash, Sorted Set 등) | 단순 Key-Value 저장 (String 타입만 지원) |
| **영속성** | AOF(Append Only File), RDB(Snapshot) 지원 | 영속성 없음 (휘발성) |
| **스레드 모델** | 단일 스레드 (비동기 I/O 활용) | 멀티 스레드 (병렬 처리 강점) |
| **분산 지원** | 클러스터링, 마스터-슬레이브 복제 지원 | 자체 클러스터링 기능 없음 |
| **메모리 관리** | LRU 기반 자동 삭제 및 Expire 기능 지원 | LRU 기반 자동 삭제 지원, Expire 설정 가능 |

> **Redis**: 복잡한 데이터 구조 활용 및 영속성이 필요한 경우 적합  
> **Memcached**: 단순 캐싱 및 고속 읽기 성능이 필요한 경우 유리  

위와같이 Redis는 다양한 데이터 자료 구조와 영속성을 가지고 있어, 분산 기능이 요구되는 환경에서 유리하기 때문에 자주 사용됩니다.

## ▪ Redis 기본 명령어
### _저장_
```
SET key value        # 키에 값 저장
SETNX key value      # 키가 없을 경우에만 값 저장 (분산 락 등에 사용)
MSET key1 value1 key2 value2  # 여러 개의 키-값 저장
```

### _조회_
```
GET key              # 키 값 조회
MGET key1 key2       # 여러 개의 키 값 조회
```

### _업데이트_
```
SET key new_value    # 기존 값 덮어쓰기
GETSET key new_value # 기존 값 반환 후 새 값 저장
```

### _그 외_
```
# 삭제
DEL key              # 특정 키 삭제
EXPIRE key 60        # TTL 설정 (60초 후 자동 삭제)
PERSIST key          # TTL 제거하여 영구 저장
FLUSHALL             # 모든 데이터 삭제 (신중하게 사용)

# 자동 증가 감소
INCR key             # 키 값 1 증가
INCRBY key 5         # 키 값 5 증가
DECR key             # 키 값 1 감소
DECRBY key 3         # 키 값 3 감소

# TTL 
EXPIRE key 60   # 키의 TTL(Time-To-Live) 설정 (60초 후 자동 삭제)
TTL key         # 키의 남은 TTL 확인
```

## ▪ 자료구조 활용  
### _String(문자열)_
- 가장 기본적인 데이터 타입

**활용 예시**
- 캐시: 자주 사용되는 데이터를 메모리에 저장하여 빠르게 접근
- 세션: 사용자 세션 정보 저장
- 카운터: 특정 이벤트 발생 횟수를 세는 경우
```
SET key value        # 키에 값 저장
GET key              # 키 값 조회
DEL key              # 키 삭제
APPEND key "more"    # 기존 문자열에 값 추가
STRLEN key           # 문자열 길이 확인
```

### _List(리스트)_
- 순서가 있는 값들의 컬렉션을 저장하는 자료구조
- 리스트의 양 끝에서 데이터를 추가하거나 제거 가능  

**활용 예시**
- 채팅 메시지: 특정 채팅방의 메시지를 시간 순서대로 저장
- 작업 큐: 처리해야 할 작업 목록을 FIFO(First In First Out) 방식으로 관리
- 뉴스 피드: 최근 게시글을 시간 역순으로 보여주기
```
LPUSH list value     # 왼쪽 삽입
RPUSH list value     # 오른쪽 삽입
LPOP list            # 왼쪽 요소 제거
RPOP list            # 오른쪽 요소 제거
LREM list 1 value    # 리스트에서 특정 값 삭제 (1개 삭제)
LRANGE list 0 -1     # 리스트 전체 조회
LLEN list            # 리스트 길이 확인
```

### _Set(집합)_
- 중복되지 않는 값들의 집합을 저장하는 자료구조
- 순서가 없으며, 유일한 값을 보장

**활용 예시**
- 사용자 관심사: 특정 사용자가 관심 있는 태그나 카테고리 목록 저장
- 방문 기록: 사용자가 방문한 페이지 목록 저장 (중복 제거)
- 추천 시스템: 사용자의 관심사와 유사한 아이템 추천

```
SADD set value       # 값 추가
SREM set value       # 값 제거
SMEMBERS set         # 모든 값 조회
SISMEMBER set value  # 특정 값 포함 여부 확인
SCARD set            # 집합 크기 조회
```

### _Hash(해시)_
- 키와 값의 쌍을 저장하는 자료구조
- 여러 개의 필드와 값을 저장할 수 있어, 객체를 저장하는 데 유용 

**활용 예시**
- 사용자 프로필: 사용자의 이름, 이메일, 나이 등 다양한 정보를 한꺼번에 저장
- 장바구니: 사용자가 선택한 상품 정보 저장
- 세션 데이터: 세션에 다양한 정보를 함께 저장
```
HSET hash field value    # 필드 저장
HGET hash field          # 필드 값 조회
HDEL hash field          # 필드 삭제
HEXISTS hash field       # 필드 존재 여부 확인
HGETALL hash             # 모든 필드 조회
HLEN hash                # 필드 개수 확인
```

### _Sorted Set(정렬된 집합)_
- 각 값에 대해 score가 부여되어, 값들은 자동으로 score 순으로 정렬

**활용 예시**
- 리더보드: 게임 점수, 게시글 좋아요 수 등을 기준으로 순위를 매기는 경우
- 검색 결과: 검색어와의 관련도에 따라 문서를 정렬
- 지리적 위치: 위도와 경도를 이용하여 특정 위치 주변의 데이터 검색
```
ZADD zset score value    # 값 추가 (점수와 함께)
ZREM zset value          # 값 제거
ZRANGE zset 0 -1         # 정렬된 값 조회
ZRANK zset value         # 값의 순위 조회
ZCARD zset              # 집합 크기 확인
ZSCORE zset value       # 특정 값의 점수 확인
```

> **자료구조 선택 기준**  
> - 순서 중요: List  
> - 중복을 허용하지 않고 집합 연산 필요: Set  
> - 우선순위 부여: Sorted set  
> - 단순한 문자열 저장: String  
> - 복합적인 데이터를 하나의 키에 저장: Hash  

<br>

# ◾️ 성능 개선 방안 및 고려사항
캐싱과 redis로 콘서트 서비스의 어떤 부분을 개선할 수 있을까요?

## ▪ 개선 대상 식별
> **캐시 및 redis 자료구조 활용 적합 여부에 따른 score**
> - ❌: 0점
> - ✅" 1점

|상태 변경 빈도|조회 빈도|실시간 반영|후속 처리|
|---|---|---|---|
|잦은 변경: ❌<br> 적은 변경: ✅|잦은 조회: ✅ <br>적은 조회: ❌|높은 중요도: ❌<br>낮은 중요도: ✅|필요: ❌<br>불필요: ✅|
 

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

## _대기열 토큰_  

### 대기열 토큰 DB 부하 분석 
콘서트 예약 시 높은 트래픽을 방지하기 위해 대기열 토큰을 사용하며, 예약 과정에서 발생하는 DB 부하를 예상하면 다음과 같습니다.  

- 토큰 발급 요청: 1회  
- 활성화 전 상태 조회 요청: 1초마다 1회 (총 𝑇초 동안 발생)  
- 활성화 후 추가 요청: 평균 3.5회 (예약 가능 일정 조회, 예약 가능 좌석 조회, 임시 예약, 예약 확정)  
- 동시성 이슈 발생 시 추가 요청: 3𝐶회 (예약 가능 일정 조회, 좌석 조회, 임시 예약)  

$$토큰 1개당 예상 요청 수 = 1 + 𝑇 + 3.5 + 3𝐶$$  

대기 시간(𝑇)이 길어질수록 DB 부하 증가 가능성이 커지며, 동시성 이슈는 분산락으로 해결할 수 있지만, **순서 조회 최적화가 필요**합니다.

### 토큰 활성화 방식 개선  
**기존 방식**: 활성 토큰 최대 개수를 유지하며, 빠진 만큼만 대기 토큰 활성화  
**변경 방식**: 일정 시간마다 일정 인원을 지속적으로 활성화하여 대기열을 순환  

**_기존 방식의 문제점_**  
1. **불규칙한 대기 시간** → 활성 토큰이 빠져야만 새로운 토큰이 활성화되어 예측 불가  
2. **서버 부하 증가** → 대기 시간이 길어질수록 반복적인 순서 조회 요청 발생  
3. **대기열 정체** → 활성 토큰 변동이 적을 경우 신규 활성화 지연  
4. **낮은 사용자 만족도** → 긴 대기 시간이 사용자 경험 악화  

**_기대 효과_**  
1. **예측 가능한 대기 시간** → 사용자 만족도 향상  
2. **서버 부하 감소** → 반복적인 순서 조회 요청 감소  
3. **원활한 대기열 운영** → 신규 활성화 지연 없이 지속적인 순환 유지 

### 구현 방안  
- 빠른 연산이 필요하고, 실시간 데이터 처리 필요
- DB 저장이 불필요하며 영속성이 중요하지 않음  

⇒ DB대신 Redis로 이관, Redis 자료구조 활용하여 빠른 처리 속도 보장

### 시퀀스 다이어그램
- 토큰 검증 ⇒ redis에 해당 토큰이 있는지 확인 = 유효하다 = 존재한다
> `ZSCORE`, `ZRANK`는 **트리 탐색(O(log N))** → 특정 value 조회에 효율적  
> `ZSCAN`은 **모든 데이터를 순회(O(N))** → 특정 value 존재 확인에는 비 효율적  
=>특정 데이터가 있는지 빠르게 확인하려면 `ZSCORE` 또는 `ZRANK` 사용

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Redis

    Client->>Server: 토큰 검증 요청
    activate Server
    Server->>Redis: 토큰 존재 확인 `ZSCORE queue_token {token}`
    activate Redis
    Redis-->>Server: 토큰 존재 여부 응답
    Note right of Server: 존재하면 값 반환, 없으면 nil 반환
    deactivate Redis
    Server->>Client: 토큰 검증 응답
    deactivate Server
```

- 토큰 발급(TTL: 최대 1시간)
> 대기열 토큰은 단순 순번 관리를 위한 토큰으로 가정, 사용자 정보 및 추가 정보가 없다고 가정  
> _~~(Todo)추후 사용자 식별 및 부정행위 방지를 위한 설계 적용~~_
```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Redis

    Client->>Server: 대기열 토큰 요청
    activate Server
    Server->>Redis: 토큰 발급 `ZADD queue_token 현재시간 {token}`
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
		Server->>Redis: 활성화 여부 조회 `HEXISTS active_token token`
		activate Redis
		Redis-->>Server: 토큰 활성화 여부 반환
		deactivate Redis
		alt 활성화 토큰에 해당 토큰이 없는 경우
	    Server->>Redis: 순서 조회 `ZRANK queue_token token`
	    activate Redis
	    Redis-->>Server: 토큰 순서 반환
	    deactivate Redis
	    Server->>Client: 토큰 순서 응답 (score)
	    deactivate Server
    end
```

- 토큰 활성화(스케줄러): N초마다 M개씩 활성화, 기존 토큰 목록에서 제외하면서 활성화  
```
# 토큰 활성화 중 틈이 생기지 않도록 요청을 한꺼번에 처리
MULTI
    ZPOPMIN queue_token 2
    HSET myHash token4 time
    HSET myHash token5 time
EXEC
```

```mermaid
sequenceDiagram
    participant Server
    participant Scheduler
    participant Redis

    Server->>Scheduler: 토큰 활성화 트리거
    activate Scheduler
    Scheduler->>Redis: 토큰 삭제 및 활성화 요청
    activate Redis
    Redis->>Scheduler: 토큰 삭제 및 활성화 완료  
    deactivate Redis
    Scheduler->>Server: 결과 반환
    deactivate Scheduler
```

## _콘서트 일정_  

### 구현 방안 
- 잦은 변경 없음
- 잦은 조회 발생  

⇒ 캐싱 활용

### 캐싱 전략
대기열이 활성된 이후에만 조회가 가능하고, 인기/비인기 콘서트 여부에 따라 조회 빈도에 차이가 있음  
_~~(To-Do)추 후 인기/비인기 콘서트에 따라 TTL이 변경될 수 있도록 구현~~_   
_~~(To Do)추 후 일정 예약가능 좌석이 아예 없어서 해당 일정 예약이 불가해지면 마지막 좌석 예약 시점에 캐싱 만료 이벤트 구현(DB데이터 변경 시 이벤트 발생)~~_ 
- 캐시 저장 조건: 요청이 있을 때만 캐시 저장
- 캐시 갱신 시점: 일정 상태가 변경되면 캐시를 만료시키고, DB에서 새 데이터를 조회하여 갱신  

⇒ Cache-aside 전략 활용


### 시퀀스 다이어그램
- 콘서트 일정 조회(TTL 10분)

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

# ◾️ 성능 개선 검증
## 테스트 환경
- MacOS
- CPU: 11Core
- MEM: 8GB

## 시나리오 
- 1분동안 500명이 토큰발급 -> 순서조회 -> 일정조회 -> 좌석조회 -> 임시예약 진행   
_~~(사용자 수 더 추가하면 mysql CPU 사용률 최대 80% 넘으면서 노트북 힘들어 함 그리고 connection reset by peer남)~~_
- 각 요청 별 1초씩 sleep

## ▪ 개선 전

### K6 테스트 결과
```
     execution: local
        script: /scripts/ReservationTemp.js
        output: InfluxDBv1 (http://influxdb:8086)

     scenarios: (100.00%) 1 scenario, 500 max VUs, 1m30s max duration (incl. graceful stop):
              * default: 500 looping VUs for 1m0s (gracefulStop: 30s)


     ✓ 대기열 토큰 발급 성공
     ✓ 대기열 조회 성공
     ✓ 예약 일정 조회 성공
     ✓ 예약 좌석 조회 성공
     ✗ 임시 예약 성공
      ↳  32% — ✓ 48 / ✗ 102

     checks.........................: 99.76% 43935 out of 44037
     data_received..................: 11 MB  119 kB/s
     data_sent......................: 7.9 MB 87 kB/s
     http_req_blocked...............: avg=165.6µs  min=708ns    med=2.45µs max=65.9ms   p(90)=7.54µs  p(95)=12.71µs 
     http_req_connecting............: avg=144.27µs min=0s       med=0s     max=33.66ms  p(90)=0s      p(95)=0s      
     http_req_duration..............: avg=23.85ms  min=805.62µs med=5.06ms max=911.23ms p(90)=34.57ms p(95)=95.66ms 
       { expected_response:true }...: avg=23.82ms  min=805.62µs med=5.05ms max=911.23ms p(90)=34.56ms p(95)=94.95ms 
     http_req_failed................: 0.23%  102 out of 44037
     http_req_receiving.............: avg=43.92µs  min=4.41µs   med=22.5µs max=137.97ms p(90)=76.55µs p(95)=109.88µs
     http_req_sending...............: avg=71.93µs  min=1.79µs   med=7.45µs max=104.21ms p(90)=23.87µs p(95)=40.17µs 
     http_req_tls_handshaking.......: avg=0s       min=0s       med=0s     max=0s       p(90)=0s      p(95)=0s      
     http_req_waiting...............: avg=23.74ms  min=783.24µs med=5.01ms max=911.19ms p(90)=34.46ms p(95)=95.44ms 
     http_reqs......................: 44037  489.276736/s
     iteration_duration.............: avg=34.1s    min=4.15s    med=34.34s max=1m3s     p(90)=58.72s  p(95)=1m2s    
     iterations.....................: 150    1.666587/s
     vus............................: 490    min=490            max=500
     vus_max........................: 500    min=500            max=500
```

### 결과 요약 및 초 당 활성 가능 토큰 수 산정
1. **요청 소요 시간**
- 평균 요청 소요 시간: 23.85ms
- 최소 요청 소요 시간: 805.62µs
- 최대 요청 소요 시간: 911.23ms
2. **P90/P95 지연 시간**
- P90 지연 시간: 34.57ms (90%의 요청이 34.57ms 이하로 완료됨)
- P95 지연 시간: 95.66ms (95%의 요청이 95.66ms 이하로 완료됨)
3. **처리량**
- 초당 요청 수 (Requests per second): 489.28 요청/s
- 초당 반복 횟수 (Iterations per second): 1.67 반복/s
4. **요청 차단 시간**
- 평균 요청 차단 시간: 165.6µs
- 최소 요청 차단 시간: 708ns
- 최대 요청 차단 시간: 65.9ms

<br>

해당 결과를 토대로, 대기열 기능의 토큰 활성화 방식을 일정 시간마다 일정 인원을 지속적으로 활성화하도록 변경한다면, 초 당 몇개의 토큰을 활성화 할 수 있는지 계산하면 다음과 같습니다.

**조건**
$$토큰 1개당 예상 요청 수 = 1 + 𝑇 + 3.5 + 3𝐶$$  
```
- 토큰 발급 요청: 1회  
- 활성화 전 상태 조회 요청: 1초마다 1회 (총 𝑇초 동안 발생)  
- 활성화 후 추가 요청: 평균 3.5회 (예약 가능 일정 조회, 예약 가능 좌석 조회, 임시 예약, 예약 확정)  
- 동시성 이슈 발생 시 추가 요청: 3𝐶회 (예약 가능 일정 조회, 좌석 조회, 임시 예약)  
```  

- DB가 견딜 수 있는 최대 TPS는 500
- 동시성 이슈 발생 가능성은 토큰 당 30% (좌석 선점으로 인해 다른 좌석 선택)

**추정**
- 동시성 이슈 가능성: 동시성 이슈가 발생할 확률이 30%이므로, $C=0.3$ 으로 가정 
- 활성화 전 상태 조회 시간: 활성화 전 상태 조회 요청이 1초마다 발생한다고 가정 $T=1초$
- 평균 요청 소요 시간: $23.85ms$

$$예상 요청 수=1+1+3.5+3×0.3$$

$$예상 요청 수=1+1+3.5+0.9=6.4$$ 

=> 토큰 1개당 예상 요청 수는 6.4

**가정**  
- 각 사용자에게 토큰 1개가 발급될 때마다 6.4번의 요청이 발생한다고 가정할 때, 초당 활성 가능한 토큰 수

$$
\text{초당 활성 가능한 토큰 수} = \frac{\text{DB 최대 TPS}}{\text{토큰 1개당 예상 요청 수}}
$$

$$
= \frac{500}{6.4}
$$

$$
\approx 78.125
$$

=> 초당 활성화 가능한 토큰 수는 약 78개


## ▪ 개선 후
### K6 테스트 결과


# ◾️ 결론


<br>
<br>

---
# ◾️ (To-do)캐싱 실습 - 콘서트 일정 조회 

# ◾️ (To-do)캐싱 실습 - 인기 콘서트 목록 조회
> 해당 서비스는 매 시간 별 하나의 콘서트에 대한 예약이 열린다고 가정 - 따라서 대기열은 콘서트 별이 아님


# 참고
- [6 Caching Strategies For System Design Interviews](https://levelup.gitconnected.com/6-caching-strategies-for-system-design-interviews-8cf22193b360)
- [캐시 문제 해결 가이드 - DB 과부하 방지 실전 팁](https://toss.tech/article/25301)
- [What Is Caching Data?](https://www.fortinet.com/resources/cyberglossary/what-is-caching)
- [캐싱](https://hazelcast.com/foundations/caching/caching/)
- [A Crash Course in Caching](https://blog.bytebytego.com/p/a-crash-course-in-caching-final-part)