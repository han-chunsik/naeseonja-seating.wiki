## 📌 필요 정보 정의
|구분|필요 정보|
|---|------|
|콘서트|UID, 콘서트 명|
|콘서트 일정|UID, 콘서트UID, 콘서트 일정, 예약가능여부(scheduled, available, soldout)| 
|좌석|UID, 콘서트 일정UID, 좌석 번호, 좌석 상태(available, hold, reserved), 가격|
|임시예약|UID, 예약 좌석UID, 예약자UID, 임시 예약 상태(hold, expired, reserved), 임시 예약 시간, 임시 예약 만료 시간, 가격|
|예약 확정|UID, 예약 좌석UID, 예약자UID, 예약 확정 시간, 가격|
|대기열 토큰|UID, 사용자UID, 토큰 상태 (Waiting, available, expired), 생성일자|
|액티브 토큰|UID, 대기열 토큰 UID|
|사용자|UID, 이름|
|지갑|UID, 사용자UID, 지갑 잔액|

## 📌 개념/논리 설계


## 📌  ERD