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
    User {
        bigint ID PK
        varchar(255) Name
    }

    QueueToken {
        bigint ID PK
        bigint UserID
        varchar(36) token
        enum TokenStatus "ENUM('Waiting', 'Available', 'Expired')"
        datetime CreatedAt
    }

    ActiveToken {
        bigint ID PK
        bigint QueueTokenID
    }

    Wallet {
        bigint ID PK
        bigint UserID
        bigint Balance
    }

    Concert {
        bigint ID PK
        varchar(255) ConcertName
    }

    ConcertSchedule {
        bigint ID PK
        bigint ConcertID
        datetime ScheduleDate
        enum Status "ENUM('Scheduled', 'Available', 'SoldOut')"
    }

    Seat {
        bigint ID PK
        bigint ConcertScheduleID
        varchar(20) SeatNumber
        enum SeatStatus "ENUM('Available', 'Hold', 'Reserved')"
        bigint Price
    }

    TemporaryReservation {
        bigint ID PK
        bigint SeatID
        bigint UserID
        enum Status "ENUM('Hold', 'Expired', 'Reserved')"
        bigint Price
        datetime ReservedAt
        datetime ExpiredAt
    }

    Reservation {
        bigint ID PK
        bigint SeatID
        bigint UserID
        bigint Price
        datetime ConfirmedAt
    }

    User ||--o{ QueueToken : "발급"
    QueueToken ||--|| ActiveToken : "활성화"
    User ||--|| Wallet : "소유"
    Concert ||--o{ ConcertSchedule : "일정 관리"
    ConcertSchedule ||--o{ Seat : "좌석 관리"
    Seat ||--o{ TemporaryReservation : "임시 예약"
    Seat ||--|| Reservation : "최종 예약"
    User ||--o{ TemporaryReservation : "임시 예약 관리"
    User ||--o{ Reservation : "최종 예약 관리"
```