영어사전은 알파벳 순으로 정렬되어 있어 원하는 단어를 빠르게 찾을 수 있습니다. 이는 클러스터 인덱스와 유사하게 특정 컬럼을 기준으로 데이터를 정렬하여 검색 속도를 높이는 역할을 합니다. 반면, 책의 맨 뒤에 있는 색인(Index)처럼 보조 인덱스는 데이터의 실제 순서를 변경하지 않지만, 필요한 정보를 더욱 빠르게 찾아갈 수 있도록 도와줍니다.

그러나 무분별한 인덱스 추가는 성능 저하를 초래할 수 있습니다. 마치 책의 색인이 지나치게 많아지면 관리 비용이 증가하고 새로운 내용을 추가할 때 갱신 부담이 커지는 것과 같습니다. 또한, 사용되지 않는 인덱스는 불필요한 공간을 차지할 뿐만 아니라, 데이터 변경 시 추가적인 연산을 발생시켜 시스템 성능을 저하시킬 수 있습니다.

따라서 인덱스는 신중하게 적용해야 합니다. 적절한 인덱스를 활용하면 데이터베이스 성능을 크게 향상시킬 수 있지만, 과도한 인덱스는 오히려 시스템의 부담이 될 수 있습니다. 이에 따라 콘서트 서비스에서 활용되는 쿼리 중 인덱스 최적화가 필요한 부분을 분석하고 개선해 보겠습니다.


> 모든 데이터는 100만개인 상태에서 테스트
> 

# 1. 콘서트 테이블

```sql
CREATE TABLE concert (
     id BIGINT AUTO_INCREMENT PRIMARY KEY,
     concert_name VARCHAR(255) NOT NULL
);
```

## 1.1 비즈니스 요구사항

- 현재 서비스에서는 PK인 id를 사용하여 조회하는 경우가 대부분
- 콘서트는 데이터 추가, 수정, 삭제를 빈번하게 하지 않음

## 1.2 쿼리

### 1.2.1 id로 콘서트 조회

```
SELECT * FROM concert WHERE id = ?;
```

- **필터링 조건**
    - **Id** : `WHERE id = ?`
- **쿼리 수정 및 인덱스 적용 ❌**
    
![image](https://github.com/user-attachments/assets/37e35523-72bb-4f57-8bf0-6614e24d6bf4) 
   
- PK `id` 는 클러스터 인덱스로 해당 조건으로 검색할 경우 이미 효율적으로 조회 가능  
**⇒ PK를 이용한 조회는 쿼리 개선 대상에서 제외**

---
# 2. 콘서트 일정 테이블

```sql
CREATE TABLE concert_schedule (
      id BIGINT AUTO_INCREMENT PRIMARY KEY,
      concert_id BIGINT NOT NULL,
      schedule_date DATE NOT NULL,
      status ENUM('SCHEDULED', 'AVAILABLE', 'SOLDOUT') NOT NULL
);
```

## **2.1 비즈니스 요구사항**

- 콘서트 한 개당 일정 데이터는 최대 150개를 넘지 않음(콘서트로 필터링 후 조회되는 데이터의 수가 적음)
- 상태 값은 `SCHEDULED*`, `AVAILABLE` , `SOLDOUT` 세 경우의 가능성만 존재(카디널리티 낮음)
- 일정 조회는 콘서트를 선택한 후 조회(콘서트를 기준으로 조회하는 경우 많음)

## 2.2 쿼리

```sql
SELECT * FROM concert_schedule
WHERE concert_id = ?
AND schedule_date > ?
AND status = ?;
```

- **필터링 조건**
    - **concert_id** : `WHERE concert_id = ?`
    - **schedule_date**: `AND schedule_date > ?`
    - **status**: `AND status = ?`
- **쿼리 수정 및 인덱스 적용** ✅
    
<img width="926" alt="image" src="https://github.com/user-attachments/assets/78b4882a-90be-4c99-8da0-aac1fa165487" />
    
- 각 `concert_id`에 대한 데이터가 최대 150개 정도로 해당 인덱스를 통해 조회되는 데이터의 양이 상대적으로 적기 때문에 카디널리티가 매우 높음, 따라서 이후에 설정되는 인덱스들은 성능에 큰 영향을 주지 못함
    
    ```sql
    -- 인덱스 적용
    CREATE INDEX idx_concert_id ON concert_schedule (concert_id);
    ```
    
- **성능 비교**
    
    ```sql
    -- 쿼리
    EXPLAIN ANALYZE SELECT * FROM concert_schedule
    WHERE concert_id = 98
    AND schedule_date > 2025-02-13
    AND status = 'AVAILABLE';
    ```
    
    | **구분** |  | cost | rows | actual time | rows | loops |
    | --- | --- | --- | --- | --- | --- | --- |
    | **인덱스 적용 전** | **Filter** | 100403 | 11086 | 5.42..192  | 100 | 1 |
    |  | **Table scan** | 100403 | 997853 | 2.96..110 | 1e+6 | 1 |
    | **인덱스 적용 후** | **Filter** | 26.1 | 11.1 | 0.389..0.458  | 100 | 1 |
    |  | **Index lookup** | 26.1 | 100 | 0.378..0.401  | 100 | 1 |

    - **Cost:** **99.97% 감소**
    - **Rows 처리:** **99.99% 감소**
    - **Actual Time:** **최대 419배 빨라짐**

---
# 3. 콘서트 좌석 테이블

```sql
CREATE TABLE seat (
      id BIGINT AUTO_INCREMENT PRIMARY KEY,
      concert_schedule_id BIGINT NOT NULL,
      seat_number INT NOT NULL,
      status ENUM('AVAILABLE', 'NOT_AVAILABLE') NOT NULL,
      price BIGINT NOT NULL
);
```

## **3.1 비즈니스 요구사항**

- 콘서트 일정 단 좌석은 최대 50개(일정으로 필터링 후 조회되는 데이터의 수가 적음)
- 좌석 조회는 일정을 선택한 후 조회(일정을 기준으로 조회하는 경우 많음)
- 상태 값은 `AVAILABLE`, `NOT_AVAILABLE` 두 경우의 가능성만 존재(카디널리티 낮음)

## 3.2 쿼리

```sql
SELECT * FROM seat
WHERE concert_schedule_id = ?
AND status = ?;
```

- **필터링 조건**
    - **concert_schedule_id** : `WHERE concert_schedule_id = ?`
    - **status**: `AND status = ?`
- **쿼리 수정 및 인덱스 적용** ✅
    - 각 `concert_schedule_id`에 대한 데이터가 최대 50개 정도로 해당 인덱스를 통해 조회되는 데이터의 양이 상대적으로 적기 때문에 카디널리티가 매우 높음, 따라서 이후에 설정되는 인덱스들은 성능에 큰 영향을 주지 못함
    
    ```sql
    -- 인덱스 적용
    CREATE INDEX idx_concert_schedule_id ON seat (concert_schedule_id);
    ```
    
- **성능 비교**
    
    ```sql
    -- 쿼리
    EXPLAIN ANALYZE SELECT * FROM seat
    WHERE concert_schedule_id = 10
    AND status = 'AVAILABLE';
    ```
    
    | **구분** |  | cost | rows | actual time | rows | loops |
    | --- | --- | --- | --- | --- | --- | --- |
    | **인덱스 적용 전** | **Filter** | 100513 | 49860 | 2.91..197 | 50 | 1 |
    |  | **Table scan** | 100513 | 997194 | 2.48..120 | 1e+6 | 1 |
    | **인덱스 적용 후** | **Filter** | 15 | 25 | 0.264..0.287 | 50 | 1 |
    |  | **Index lookup** | 15 | 50 | 0.248..0.257 | 50 | 1 |
    - **Cost:** 약 **99.99% 감소**
    - **Rows 처리:** **99.995% 감소**
    - **Actual Time:** **최대 687배 빨라짐**

---

# 4. 예약 테이블

```sql
CREATE TABLE reservation (
     id BIGINT AUTO_INCREMENT PRIMARY KEY,
     seat_id BIGINT NOT NULL,
     user_id BIGINT NOT NULL,
     price BIGINT NOT NULL,
     status ENUM('HOLD', 'EXPIRED', 'RESERVED') NOT NULL,
     created_at TIMESTAMP NOT NULL,
     reserved_at TIMESTAMP,
     expired_at TIMESTAMP
);
```

## 4.1 비즈니스 요구사항

- 사용자 당 예약은 여러개이며, 제한 없음
- 상태 값은 `HOLD`, `EXPIRED`, `RESERVED` 세 경우의 가능성만 존재(카디널리티 낮음)
- 임시 예약 후 5분이 지나면 예약 만료

## 4.2 쿼리

```sql
SELECT * FROM reservation
WHERE seat_id = ?
AND user_id = ?
LIMIT 1;
```

- **필터링 조건**
    - **seat_id** : `WHERE seat_id = ?`
    - **user_id**: `AND user_id = ?`

- **쿼리 수정 및 인덱스 적용 ❌**
    - 특정 좌석을 기준으로 조회한 데이터는 많지 않음 (대부분의 콘서트는 아무리 늦어도 20분 안에는 예약이 완료되며, 이 경우 특정 좌석에 대한 임시예약은 최대 4번까지 가능)
    - `seat_id` 만 인덱스를 적용해도 카디널리티가 충분히 높을 수 있음
    - 해당 쿼리는 예약 실패 시 롤백을 위해 사용되어 쿼리 사용 빈도가 현저히 떨어짐
    
    ⇒ **`seat_id`의 카디널리티가 충분이 높으나, 쿼리 사용 빈도가 낮아서 성능상의 이점이 크지 않을 것**으로 판단되기 때문에 인덱스 미 적용
    
- **성능**
    
    ```sql
    -- 쿼리
    EXPLAIN ANALYZE SELECT * FROM reservation
    WHERE seat_id = 60364
    AND user_id = 8744
    LIMIT 1;
    ```
    
    |  | cost | rows | actual time | rows | loops |
    | --- | --- | --- | --- | --- | --- |
    | **Filter** | 100650 | 9971 | 0.341..0.341 | 1 | 1 |
    | **Table scan** | 100650 | 997120 | 0.334..0.335  | 2 | 1 |
    | **Limit** | 100650 | 1 | 0.347..0.347  | 1 | 1 |

```sql
SELECT * FROM reservation
WHERE id = ?
AND user_id = ?
LIMIT 1;
```

- **필터링 조건**
    - **id** : `WHERE id = ?`
    - **user_id**: `AND user_id = ?`

- **쿼리 수정 및 인덱스 적용 ❌**
    - 해당 쿼리의 사용 빈도는 높음(예약 요청이 발생할때마다 사용)
    - PK `id` 는 클러스터 인덱스로 해당 조건으로 이미 효율적으로 조회 가능
    
    **⇒** 쿼리 사용 빈도는 높으나 이미 충분한 선능으로 **PK를 이용한 조회는 쿼리 개선 대상에서 제외**
    

```sql
SELECT * FROM reservation
WHERE status = ?
AND created_at < ?;
```
- **필터링 조건**
    - **status** : `WHERE status = ?`
    - **created_at**: `AND created_at < ?`

- **쿼리 수정 및 인덱스 적용**  ✅
    - 해당 쿼리의 사용 빈도는 높음(`HOLD` 상태의 예약이 5분이 지난 경우, 만료하는 스케줄러에서 사용)
    - 보통의 예약은 20분이면 만료됨
        - **20분간 발생 가능 예약 수**=최대 좌석 수×각 좌석당 최대 예약 발생 가능 개수(5분에 1개, 20분에 4개)
            - 50×4=200개 예약
    - `status`를 인덱스로 설정하면 `HOLD` 상태로 조회되는 데이터가 비교적 적기 때문에, 카디널리티가 높음, 따라서 이후에 설정되는 인덱스들은 성능에 큰 영향을 주지 못함
    
    ```sql
    -- 인덱스 적용
    CREATE INDEX idx_status ON reservation (status);
    ```
    
- **성능 비교**
    
    ```sql
    -- 쿼리
    EXPLAIN ANALYZE SELECT * FROM reservation
    WHERE status = 'HOLD' 
    and created_at > '2026-02-13 18:00:00';
    ```
    
    | **구분** |  | cost | rows | actual time | rows | loops |
    | --- | --- | --- | --- | --- | --- | --- |
    | **인덱스 적용 전** | **Filter** | 100649 | 110780 | 0.798..188 | 200 | 1 |
    |  | **Table scan** | 100649 | 997120 | 0.777..159 | 1e+6 | 1 |
    | **인덱스 적용 후** | **Filter** | 56.7 | 66.7 | 6.15..7.89 | 200 | 1 |
    |  | **Index lookup** | 56.7 | 200 | 6.14..7.82 | 200 | 1 |
    - **Cost: 약 99.943% 감소**
    - **Rows 처리: 99.976% 감소**
    - **Actual Time:** **최대 664배 빨라짐**

---

# 5. 사용자 포인트 테이블

```sql
CREATE TABLE balance (
     id BIGINT AUTO_INCREMENT PRIMARY KEY,
     user_id BIGINT NOT NULL UNIQUE,
     balance BIGINT NOT NULL
);
```

## 5.1 비즈니스 요구사항

- 사용자 당 포인트는 데이터는 1개
- 충전 및 사용으로 변경이 잦음, 그만큼 조회도 잦음

## 5.2 쿼리

```sql
SELECT * FROM balance
WHERE user_id = ?
LIMIT 1;
```

- **필터링 조건**
    - **user_id** : `WHERE user_id = ?`
- **쿼리 수정 및 인덱스 적용**  ✅
    - balance의 `id` 보다 `user_id` 로 조회되는 경우가 많음
    - 사용자와 balance는 1:1로 `user_id` 는 `id` 만큼 카디널리티가 높음
    - `user_id` UNIQUE로 이미 인덱스가 적용되어있음


# 결론
프로젝트에서 사용되는 쿼리들을 분석하여 인덱스를 적용해 성능을 개선하고자 했습니다. 테이블 구조만 보면 인덱스를 적용할 수 있을 것 같았던 쿼리들이 있었지만, 비즈니스 로직이나 해당 쿼리가 실제로 사용되는 컨텍스트를 고려해보니 몇 가지는 인덱스 적용이 불필요하거나, 예상과 달리 다른 방식으로 인덱스를 적용하는 것이 더 효율적이라는 사실을 알게 되었습니다.

결국, 인덱스 적용을 결정할 때는 단순히 테이블 구조에만 의존하기보다는, 비즈니스 로직 및 실제 사용 환경을 종합적으로 고려해야 한다는 점을 다시 한번 실감했습니다.