# 1. 개요

- **테스트 목적:** API 성능 진단 및 병목 구간 분석
- **테스트 환경:**
    - **OS**: macOS
    - **CPU**: 11Core
    - **RAM**: 18GB
    - **네트워크**: 로컬 환경
- **테스트 도구:**
    - K6
    - Grafana
- **테스트 대상:** 좌석 예약 서비스 API 서버

---

# 2. 테스트 대상 API 식별

| API 명 | HTTP Method | EndPoint |
| --- | --- | --- |
| 대기열 토큰 발급 API | `POST` | `/api/v1/queue/token` |
| 대기열 순서 조회 API | `GET` | `/api/v1/queue/token/position` |
| 예약 가능 날짜 조회 API | `GET` | `/api/v1/concert/available-schedule` |
| 예약 가능 좌석 조회 API | `GET` | `/api/v1/concert/available-seat` |
| 좌석 임시 예약 API | `POST` | `/api/v1/reservation/temporary` |
| 좌석 예약 확정 API | `POST` | `/api/v1/reservation/confirm` |
| 잔액 충전 API | `POST` | `/api/v1/balance/charge` |
| 잔액 조회 API | `GET` | `/api/v1/balance/{userId}` |

---

# 3. 테스트/분석

## **시나리오 1: 콘서트 좌석 예약**

> 대기열 토큰 발급 → 대기열 순서 조회 → 예약 가능 일정 조회 → 예약 가능 좌석 조회 → 임시 예약 → 예약 확정
> 
- 동시 사용자 수: **100명**
- 테스트 시간: **1분**
- **테스트 스크립트**
    
    ```java
    import http from 'k6/http';
    import { check, sleep } from 'k6';
    
    export let options = {
        vus: 100, // VUs 수 지정
        duration: '1m', // 테스트 지속 시간
    };
    
    const BASE_URL = 'http://host.docker.internal:8080/api/v1';
    const concertScheduleIds = [1]; // 임의의 일정 ID 리스트
    const seatStart = 1; // 시작 좌석 번호
    const seatEnd = 50; // 마지막 좌석 번호
    const concertId = 1;
    
    export default function () {
        let userId = __VU; // VU 번호를 userId로 사용
    
        // 1. 대기열 토큰 발급
        let queueTokenRes = http.post(`${BASE_URL}/queue/token`, JSON.stringify({ userId }), {
            headers: { 'Content-Type': 'application/json' },
        });
        check(queueTokenRes, { '대기열 토큰 발급 성공': (res) => res.status === 200 });
        let queueTokenJson = queueTokenRes.json();
        let queueToken = queueTokenJson.data.token;
    
        sleep(1);
    
        // 2. 대기열 상태 확인
        let isAvailable = false;
        while (!isAvailable) {
            let positionRes = http.get(`${BASE_URL}/queue/token/position`, {
                headers: { 'Authorization': `Bearer ${queueToken}` },
            });
            check(positionRes, { '대기열 조회 성공': (res) => res.status === 200 });
    
            let positionJson = positionRes.json();
            isAvailable = positionJson && positionJson.data.available ? positionJson.data.available : false;
    
            if (!isAvailable) {
                sleep(1); // 1초 대기 후 재요청
            }
        }
    
        sleep(1);
        // 3. 예약 가능 일정 조회
        let scheduleRes = http.get(`${BASE_URL}/concert/available-schedule?concertId=${concertId}`,{
            headers: { 'Authorization': `Bearer ${queueToken}` },
        });
        check(scheduleRes, { '예약 일정 조회 성공': (res) => res.status === 200 });
    
        sleep(1);
        // 4. 예약 가능 좌석 조회
        let scheduleId = concertScheduleIds[Math.floor(Math.random() * concertScheduleIds.length)];
        let seatRes = http.get(`${BASE_URL}/concert/available-seat?concertScheduleId=${scheduleId}`,{
            headers: { 'Authorization': `Bearer ${queueToken}` },
        });
        check(seatRes, { '예약 좌석 조회 성공': (res) => res.status === 200 });
        let seatId = Math.floor(Math.random() * (seatEnd - seatStart + 1)) + seatStart;
    
        sleep(1);
        // 5. 임시 예약 요청
        let reservationTempRes = http.post(`${BASE_URL}/reservation/temporary`, JSON.stringify({ seatId, userId }), {
            headers: { 'Authorization': `Bearer ${queueToken}`, 'Content-Type': 'application/json' },
        });
        check(reservationTempRes, { '임시 예약 성공': (res) => res.status === 200 });
    
        let reservationJson = reservationTempRes.json();
        if(reservationTempRes.status === 200){
            let reservationId = reservationJson.data.reservationId;
    
            sleep(1);
    
            // 6. 예약 확정
            let reservationConfirmRes = http.post(`${BASE_URL}/reservation/confirm`, JSON.stringify({ userId, reservationId }), {
                headers: { 'Content-Type': 'application/json' },
            });
            check(reservationConfirmRes, { '예약 성공': (res) => res.status === 200 });
        }
    }
    ```
    

### **시나리오 성능 테스트 결과**

| 항목 | 평균 | 90% | 95% | 최대 |
| --- | --- | --- | --- | --- |
| 요청-응답 소요시간 | **21.7ms** | 44.78ms | 66.9ms | **276.11ms** |

![image](https://github.com/user-attachments/assets/09f80106-15ea-4370-8d86-49956eed8354)

### **결과 분석**

- 전체 시나리오 중 `임시 예약 API`와 `토큰 발급 API`의 요청-응답 소요시간이 다른 API 보다 높다.

### **원인 분석**

- 가장 높은 소요시간을 보여주는 `토큰 발급 API` 분석
    - **기능 개요**
        - 토큰 발급 기능 흐름: **기존 대기열 토큰 조회 → 기존 토큰 상태 변경 → 신규 토큰 저장**
            - 토큰 발급 시 DB 조회 및 상태 업데이트가 주된 기능임
        - 모든 사용자는 무조건 토큰을 발급해야 이후 API 요청이 가능함(조회 및 변경이 잦음)
    - **쿼리 성능 테스트 및 분석**
        - 테스트 스크립트
            - 동시 사용자 수: **100명**
            - 테스트 시간: **1분**
            
            ```java
            import sql from 'k6/x/sql';
            import driver from "k6/x/sql/driver/mysql";
            const db = sql.open(driver, 'application:application@tcp(localhost:3306)/hhplus');
            
            export let options = {
                vus: 100,
                duration: '1m'
            };
            
            export default function () {
                let userId = Math.floor(Math.random() * 1000);
            
                // 1. 기존 대기열 토큰 조회
                let result = db.query(`SELECT id, token, status FROM queue_token WHERE user_id = ? AND status != 'EXPIRED'LIMIT 1 FOR UPDATE`, userId);
            
                if (result.length > 0) {
                    let queueTokenId = result[0].id;
            
                    // 2. 기존 토큰 상태 변경
                    db.exec(`UPDATE queue_token SET status = 'EXPIRED' WHERE id = ?`, queueTokenId);
                }
            
                // 3. 신규 토큰 저장
                let newToken = `TOKEN_${userId}_${Date.now()}`;
                db.exec(`INSERT INTO queue_token (user_id, token, status, created_at, activated_at)VALUES (?, ?, 'AVAILABLE', NOW(), NOW())`, userId, newToken);
            }
            
            export function teardown() {
                db.close();
            }
            ```
            
        - 테스트 결과
            
            
            | 항목 | 평균 | 90% | 95% | 최대 |
            | --- | --- | --- | --- | --- |
            | 쿼리 처리 시간 | **147.23ms** | 198.18ms | 237.68ms | **1.21s** |
            - 토큰 발급 흐름 전체 쿼리의 처리 시간이 최대 `1.21s` 로 높은 편, 따라서 쿼리 처리 시간이 API 전체 처리 시간에 큰 영향을 미치고 있음을 알 수 있음

### 개선 방안

1. **토큰 기능 DB → 인메모리 DB(Redis)로 이관**
    - 사용자가 많아짐에 따라 동시 요청으로 인한 빈번한 조회 및 데이터 변경이 DB에 부담을 줄 수 있음, 이를 해결하기 위해 데이터의 영속성이 중요하지 않은 데이터들을 빠른 조회가 가능한 인메모리 DB로 이관하여 DB의 부담을 줄이는 방식으로 접근 ⇒ Redis이관을 통해 DB 부하를 줄이면, 전체 API들의 성능 향상이 기대 됨
2. **INDEX 적용**
    - 조회가 발생하는 쿼리에 인덱싱을 적용하여 추가 성능 개선

---

## **시나리오 2: 포인트 충전**

> 포인트 충전 → 포인트 조회
> 
- 동시 사용자 수: **100명**
- 테스트 시간: **1분**
- **테스트 스크립트**
    
    ```java
    import http from 'k6/http';
    import { check, sleep } from 'k6';
    
    export let options = {
        vus: 100, // VUs 수 지정
        duration: '1m', // 테스트 지속 시간
    };
    
    const BASE_URL = 'http://host.docker.internal:8080/api/v1';
    
    export default function () {
        let userId = __VU; // VU 번호를 userId로 사용
        let amount = 200;
    
        // 1. 포인트 충전
        let chargePointRes = http.post(`${BASE_URL}/balance/charge`, JSON.stringify({ userId , amount}), {
            headers: { 'Content-Type': 'application/json' },
        });
        check(chargePointRes, { '포인트 충전 성공': (res) => res.status === 200 });
    
        sleep(1)
    
        // 2. 포인트 조회
        let getPointRes = http.get(`${BASE_URL}/balance/${userId}`, {
            headers: { 'Content-Type': 'application/json' },
        });
        check(getPointRes, { '포인트 조회 성공': (res) => res.status === 200 });
    }
    ```
    

### **시나리오 성능 테스트 결과**

| 항목 | 평균 | 90% | 95% | 최대 |
| --- | --- | --- | --- | --- |
| 요청-응답 소요시간 | **13.29ms** | 24.63ms  | 33.84m | **257.93ms** |

![image](https://github.com/user-attachments/assets/1dac68de-fa50-4637-961f-33918c6f00ba)


### 결과 분석

- 전체 시나리오 중 `포인트 충전 API` 의 요청-응답 최대 소요 시간이 다른 API보다 높음, 전반적인 성능은 좋으나, 데이터가 많아질 경우나 동시 접속량 증가 시 병목 가능성이 있음

### 원인 분석

- 가장 높은 소요시간을 보여주는 `포인트 충전 API` 분석
    - **개요**
        - 포인트 충전 흐름: **기존 잔액 조회 → 충전된 잔액 업데이트 → 충전 히스토리 저장**
            - 포인트 충전 시 DB 조회 및 상태 업데이트가 주된 기능임
    - **쿼리 성능 테스트 및 분석**
        - 테스트 스크립트
            - 동시 사용자 수: **100명**
            - 테스트 시간: **1분**
            
            ```java
            import sql from 'k6/x/sql';
            import driver from "k6/x/sql/driver/mysql";
            const db = sql.open(driver, 'application:application@tcp(localhost:3306)/hhplus');
            
            export let options = {
                vus: 100,
                duration: '1m'
            };
            
            export default function () {
                let userId = __VU;
                let chargeAmount = 200;
            
                // 1. 포인트 조회
                let result = db.query('SELECT id, balance FROM balance WHERE user_id = ? FOR UPDATE', userId)
                let balanceId = result[0].id;
                let newBalance = result[0].balance + chargeAmount;
            
                // 2. 포인트 충전
                db.exec('UPDATE balance SET balance = ? WHERE user_id = ?', newBalance, userId);
            
                // 3. 포인트 이력 저장
                db.exec('INSERT INTO balance_history (balance_id, amount, type, created_at) VALUES (?, ?, "CHARGE", NOW())', balanceId, chargeAmount);
            }
            
            export function teardown() {
                db.close();
            }
            ```
            
        - 테스트 결과
            
            
            | 항목 | 평균 | 90% | 95% | 최대 |
            | --- | --- | --- | --- | --- |
            | 쿼리 처리 시간 | **74.49ms** | 211.64ms | 288.26ms | **4.03s** |
            - 포인트 충전 전체 쿼리의 처리 시간이 최대 `4.03s` 로 높은 편, 따라서 쿼리 처리 시간이 API 전체 처리 시간에 큰 영향을 미치고 있음을 알 수 있음

### 개선 방안
> 추 후 데이터가 많아질 경우 적용 고려 => 코드의 복잡도 상승, DB 성능에 따라 해결될 수 있음, 지속적인 모니터링 필요

- `user_id`는 유니크 값 으로 해당 테이블에 인덱스가 이미 적용되어 있음, 따라서,  다음과 같은 개선 방안을 고려해볼  수 있음
    - 포인트 이력 저장을 제외하고 쿼리 성능 테스트 수행 시 성능 개선의 효과가 있음
                
                
        | 항목 | 평균 | 90% | 95% | 최대 |
        | --- | --- | --- | --- | --- |
        | 쿼리 처리 시간 | **46.59ms** | 94.63ms | 210.31ms | **3.21s** |
    
    1. **비동기 이벤트 기반 이력 저장**: `balance_history` 테이블에 대한 `INSERT` 작업을 이벤트 기반으로 변경하여 트랜잭션의 부담을 줄이는 방향으로 접근 ⇒ 트랜잭션을 분리된 방식으로 처리하고, 이벤트 처리 순서를 보장하기 위해 메시지 큐(kafka) 적용
    2. **Batch 이력 저장 방식**:  일정 시간 동안 쌓인 이력 데이터를 모아서 한 번에 처리 ⇒ 이력 저장을 위한 메시지 큐(Kafka) 등을 사용


<br>
<br>
<br>
<br>


# 4. 개선 / 결론

## **시나리오 1: 콘서트 좌석 예약**

### **시나리오 성능 테스트 결과: 토큰 기능 DB → 인메모리 DB(Redis)로 이관**

> **Redis로 이관**: [링크](https://github.com/han-chunsik/hhplus-service/wiki/%EC%BA%90%EC%8B%B1,-Redis%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
> 

| 항목 | 평균 | 90% | 95% | 최대 |
| --- | --- | --- | --- | --- |
| 요청-응답 소요시간 | **18.24ms** | 36.75ms | 58.29ms | **188.89ms**
 |

![image](https://github.com/user-attachments/assets/1e831822-b35a-4bc4-b802-4274e5781cd9)

### 결론

- 평균 응답 시간이 약 3.5ms 줄어들었고, 90%, 95%, 최대 응답 시간 모두 감소
- Redis로 자주 조회되고 변경이 많은 기능을 이관함으로써 DB의 부하가 줄어들어, DB에 의존하는 다른 API들의 성능도 성능이 개선 됨

### **시나리오 성능 테스트 결과: INDEX 적용**

> **INDEX 적용**: [링크](https://github.com/han-chunsik/hhplus-service/wiki/%5BMySQL-8.0%5D-%EC%9D%B8%EB%8D%B1%EC%8A%A4%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%BF%BC%EB%A6%AC-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
> 

| 항목 | 평균 | 90% | 95% | 최대 |
| --- | --- | --- | --- | --- |
| 요청-응답 소요시간 | **14.65ms** | 30.68ms | 40.03ms | **103.67ms** |

![image](https://github.com/user-attachments/assets/fc005231-ff8d-4b3c-b1b2-b54fafba9af3)

### 결론

- 대부분의 API에서 평균과 P95 응답 시간 감소
- 약간 증가한 응답 시간이 있는 API도 있지만, 전체적인 응답 시간이 줄어들었기 때문에 전반적으로 성능이 개선 됨

---

# 참고

## K6 활용한 DB 쿼리 테스트

> 참고: [링크](https://grafana.com/blog/2021/07/14/load-testing-sql-databases/)
> 
- **SQL 확장 포함한 k6 바이너리 빌드(go 설치 필요)**
    
    ```bash
    docker run --rm -it -e GOOS=darwin -u "$(id -u):$(id -g)" -v "${PWD}:/xk6" \
      grafana/xk6 build \
      --with github.com/grafana/xk6-output-influxdb \
      --with github.com/grafana/xk6-sql \
      --with github.com/grafana/xk6-sql-driver-mysql
    ```
    
    - 해당 명령어 수행 시 작업 경로에 k6 바이너리 생김
- **스크립트 예시**
    
    ```java
    import sql from 'k6/x/sql';
    import driver from "k6/x/sql/driver/mysql";
    const db = sql.open(driver, 'application:application@tcp(localhost:3306)/testdb');
    
    export let options = {
        vus: 100,
        duration: '30s'
    };
    
    export default function () {
        let results = db.query('SELECT * FROM concert WHERE id = 1;');
        console.log(`Fetched ${results.length} rows`);
    }
    
    export function teardown() {
        db.close();
    }
    ```
    
- **실행**
    
    ```java
    ./k6 run test.js // 위에서 빌드한 k6 바이너리를 사용해야 함
    ```
    
- **결과**
    ![image](https://github.com/user-attachments/assets/30fcf921-bdcd-4ed5-bd97-3720a53db264)
    
    - `iteration_duration` : default/main function 의 전체 반복을 한 번 완료하는데 소요된 시간