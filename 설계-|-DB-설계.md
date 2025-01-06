<details>
<summary>1차 설계</summary>

## 📌 필요 정보 정의
|구분|필요 정보|
|---|------|
|콘서트|UID, 콘서트 명|
|콘서트 일정|UID, 콘서트UID, 콘서트 일정, 예약가능여부(scheduled, available, soldout)| 
|좌석|UID, 콘서트 일정UID, 좌석 번호, 좌석 상태(available, hold, reserved), 가격|
|임시예약|UID, 예약 좌석UID, 예약자UID, 임시 예약 상태(hold, expired, reserved), 임시 예약 시간, 임시 예약 만료 시간, 가격|
|예약 확정|UID, 예약 좌석UID, 예약자UID, 예약 확정 시간, 가격|
|대기열 토큰|UID, 사용자UID, 토큰, 토큰 상태 (Waiting, available, expired), 생성일자|
|액티브 토큰|UID, 대기열 토큰 UID|
|사용자|UID, 이름|
|지갑|UID, 사용자UID, 지갑 잔액|


## 📌  ERD
```mermaid
erDiagram
    users {
        bigint id PK
        varchar(255) name
    }

    queue_tokens {
        bigint id PK
        bigint user_id
        varchar(36) token
        enum token_status "ENUM('Waiting', 'Available', 'Expired')"
        datetime created_at
    }

    active_tokens {
        bigint id PK
        bigint queue_token_id
    }

    wallet {
        bigint id PK
        bigint user_id
        bigint balance
    }

    concerts {
        bigint id PK
        varchar(255) concert_name
    }

    concert_schedules {
        bigint id PK
        bigint concert_id
        datetime schedule_date
        enum status "ENUM('Scheduled', 'Available', 'SoldOut')"
    }

    seats {
        bigint id PK
        bigint concert_schedule_id
        varchar(20) seat_number
        enum seat_status "ENUM('Available', 'Hold', 'Reserved')"
        bigint price
    }

    temporary_reservations {
        bigint id PK
        bigint seat_id
        bigint user_id
        enum status "ENUM('Hold', 'Expired', 'Reserved')"
        bigint price
        datetime reserved_at
        datetime expired_at
    }

    reservations {
        bigint id PK
        bigint seat_id
        bigint user_id
        bigint price
        datetime confirmed_at
    }

    users ||--o{ queue_tokens : "발급"
    queue_tokens ||--|| active_tokens : "예약가능"
    users ||--|| wallet : "소유"
    concerts ||--o{ concert_schedules : "일정관리"
    concert_schedules ||--o{ seats : "좌석관리"
    seats ||--o{ temporary_reservations : "임시예약"
    seats ||--|| reservations : "최종예약"
    users ||--o{ temporary_reservations : "임시예약 관리"
    users ||--o{ reservations : "최종예약 관리"

```

### DDL
```sql
-- users 테이블
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);

-- queue_tokens 테이블
CREATE TABLE queue_tokens (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    token VARCHAR(36) NOT NULL,
    token_status VARCHAR(20) NOT NULL CHECK (token_status IN ('Waiting', 'Available', 'Expired')),
    created_at DATETIME NOT NULL,
    CONSTRAINT FK_queue_tokens_users FOREIGN KEY (user_id) REFERENCES users(id)
);

-- active_tokens 테이블
CREATE TABLE active_tokens (
    id BIGINT PRIMARY KEY,
    queue_token_id BIGINT NOT NULL,
    CONSTRAINT FK_active_tokens_queue_tokens FOREIGN KEY (queue_token_id) REFERENCES queue_tokens(id)
);

-- wallet 테이블
CREATE TABLE wallet (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    balance BIGINT NOT NULL,
    CONSTRAINT FK_wallet_users FOREIGN KEY (user_id) REFERENCES users(id)
);

-- concerts 테이블
CREATE TABLE concerts (
    id BIGINT PRIMARY KEY,
    concert_name VARCHAR(255) NOT NULL
);

-- concert_schedules 테이블
CREATE TABLE concert_schedules (
    id BIGINT PRIMARY KEY,
    concert_id BIGINT NOT NULL,
    schedule_date DATETIME NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('Scheduled', 'Available', 'SoldOut')),
    CONSTRAINT FK_concert_schedules_concerts FOREIGN KEY (concert_id) REFERENCES concerts(id)
);

-- seats 테이블
CREATE TABLE seats (
    id BIGINT PRIMARY KEY,
    concert_schedule_id BIGINT NOT NULL,
    seat_number VARCHAR(20) NOT NULL,
    seat_status VARCHAR(20) NOT NULL CHECK (seat_status IN ('Available', 'Hold', 'Reserved')),
    price BIGINT NOT NULL,
    CONSTRAINT FK_seats_concert_schedules FOREIGN KEY (concert_schedule_id) REFERENCES concert_schedules(id)
);

-- temporary_reservations 테이블
CREATE TABLE temporary_reservations (
    id BIGINT PRIMARY KEY,
    seat_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('Hold', 'Expired', 'Reserved')),
    price BIGINT NOT NULL,
    reserved_at DATETIME NOT NULL,
    expired_at DATETIME NOT NULL,
    CONSTRAINT FK_temporary_reservations_seats FOREIGN KEY (seat_id) REFERENCES seats(id),
    CONSTRAINT FK_temporary_reservations_users FOREIGN KEY (user_id) REFERENCES users(id)
);

-- reservations 테이블
CREATE TABLE reservations (
    id BIGINT PRIMARY KEY,
    seat_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    price BIGINT NOT NULL,
    confirmed_at DATETIME NOT NULL,
    CONSTRAINT FK_reservations_seats FOREIGN KEY (seat_id) REFERENCES seats(id),
    CONSTRAINT FK_reservations_users FOREIGN KEY (user_id) REFERENCES users(id)
);

```

### 역할
| 항목               | 설명                         |
|--------------------|------------------------------|
| **users**           | 사용자 정보 관리              |
| **queue_tokens**     | 대기열 토큰 발급 및 상태 관리   |
| **active_tokens**    | 예약 가능 상태 토큰 관리 (최대 10개) |
| **wallet**         | 사용자 잔액 관리              |
| **concerts**        | 콘서트 정보 관리              |
| **concert_schedules**| 콘서트 일정 관리              |
| **seats**           | 콘서트 일정의 좌석 관리       |
| **temporary_reservations** | 임시 예약 관리            |
| **reservations**    | 최종 예약 관리                |

### 관계
- **users ↔ queue_tokens**: 사용자는 여러 개의 대기열 토큰 발급 가능
- **queue_tokens ↔ active_tokens**: 각 대기열 토큰이 예약 가능 상태가 되면 하나의 예약가능 토큰 생성
- **users ↔ wallet**: 사용자는 하나의 지갑만을 소유
- **concerts ↔ concert_schedules**: 하나의 콘서트는 여러 개의 콘서트 일정을 가짐
- **concert_schedules ↔ seats**: 하나의 콘서트 일정은 여러개의 좌석을 가짐
- **seats ↔ temporary_reservations**: 하나의 좌석은 여러개의 임시예약을 가짐
- **seats ↔ reservations**: 하나의 좌석은 하나의 최종 예약을 가짐
- **users ↔ temporary_reservations**: 사용자는 여러개의 임시예약을 가짐
- **users ↔ reservations**: 사용자는 여러 개의 최종 예약을 가짐
</details>


## 📌 필요 정보 정의
|구분|필요 정보|
|---|------|
|콘서트|UID, 콘서트 명|
|콘서트 일정|UID, 콘서트UID, 콘서트 일정, 예약가능여부(scheduled, available, soldout)| 
|좌석|UID, 콘서트 일정UID, 좌석 번호, 좌석 상태(available, soldout), 가격|
|예약(통합)|UID, 예약 좌석UID, 예약자UID, 예약 상태(hold, expired, reserved), 임시 예약 시간, 예약 만료 시간, 예약 확정 시간, 가격|
|대기열 토큰|UID, 사용자UID, 토큰, 토큰 상태 (Waiting, available, expired), 생성일자, 만료일자, 활성일자|
|사용자|UID, 이름|
|지갑|UID, 사용자UID, 지갑 잔액|
|결제 이력(추가)|UID, 지갑UID, 타입(사용, 충전), amount, 생성일자|

## 📌ERD

```mermaid
erDiagram
    user {
        bigint id PK
        varchar(255) name
    }

    queue_token {
        bigint id PK
        bigint user_id
        varchar(36) token
        enum token_status "ENUM('Waiting', 'Available', 'Expired')"
        datetime created_at
        datetime activated_at
        datetime expired_at
    }

    user_balance {
        bigint id PK
        bigint user_id "unique_key"
        bigint balance
    }
    
    balance_history {
        bigint id PK
        bigint wallet_id
        bigint amount
        datetime created_at
    }

    concert {
        bigint id PK
        varchar(255) concert_name
    }

    concert_schedule {
        bigint id PK
        bigint concert_id
        datetime schedule_date
        enum status "ENUM('Scheduled', 'Available', 'SoldOut')"
    }

    seat {
        bigint id PK
        bigint concert_schedule_id
        varchar(20) seat_number
        enum seat_status "ENUM('Available', 'NotAvailable')"
        bigint price
    }

    reservation {
        bigint id PK
        bigint seat_id
        bigint user_id
        bigint price
        enum status "ENUM('Hold', 'Expired', 'Reserved')"
        datetime reserved_at
        datetime expired_at
        datetime created_at
    }

    user ||--o{ queue_token : "발급"
    user ||--|| user_balance : "소유"
    user_balance ||--o{ balance_history : "충전/사용 관리"
    concert ||--o{ concert_schedule : "일정관리"
    concert_schedule ||--o{ seat : "좌석관리"
    seat ||--o{ reservation : "예약"
    user ||--o{ reservation : "예약 관리"
```