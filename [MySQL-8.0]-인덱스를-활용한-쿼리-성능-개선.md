# 쿼리 성능 개선
## 1. 콘서트 테이블

```sql
CREATE TABLE concert (
     id BIGINT AUTO_INCREMENT PRIMARY KEY,
     concert_name VARCHAR(255) NOT NULL
);
```

## **1.2 비즈니스 요구사항**

- 현재 서비스에서는 PK인 id를 사용하여 조회하는 경우가 대부분
- 콘서트는 데이터 추가, 수정, 삭제를 빈번하게 하지 않음

## 1.3 쿼리 분석

```sql
SELECT * FROM concert WHERE id = ?;
```

- **필터링 조건**
    - **Id** : `WHERE id = ?`
- **쿼리 수정 및 인덱스 적용 ❌**
    - PK `id` 는 클러스터 인덱스로 해당 조건으로 검색할 경우 이미 효율적으로 조회 가능
        
![image](https://github.com/user-attachments/assets/2134329e-d8ae-458e-a601-ee62cbd10a2e)
