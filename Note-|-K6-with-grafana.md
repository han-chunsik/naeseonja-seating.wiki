### docker compose file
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

### 실행
```
docker-compose -f ./docker-compose-k6.yml up -d
```

### grafana 데이터 소스 추가 및 대시보드 import
- localhost:3000 접속 -> 좌측 하단 Configuration -> datasources -> Add data source -> InfluxDB 클릭 -> 아래 정보 입력 -> 제일 하단 Save & test 클릭
  - url: http://influxdb:8086
  - Database: k6
<img width="793" alt="image" src="https://github.com/user-attachments/assets/b078f97f-7a73-4f8a-abd9-41bc326efdec" />

### 대시보드 import(grafana lab에 올라가 있는거중에 깔쌈한거 암거나)
- Copy ID to clipboard 눌러서 id 복사: https://grafana.com/grafana/dashboards/2587-k6-load-testing-results/ 
  - 좌측 네모네개 -> 우측 New -> import -> 복사한 id 입력 -> Load -> Ctrl + s 눌러서 대시보드 저장
<img width="877" alt="image" src="https://github.com/user-attachments/assets/895690af-4cea-4b30-a0f0-f6ef6759d2f4" />

### k6 테스트 실행
- localhost API 호출 시 `http://host.docker.internal:8080` 이렇게 주소 써야함
- 로컬에는 k6라는 폴더가 생겨있을건데 해당 폴더 하위에 테스트에 사용할 js 파일 작성 하면됨(컨테이너 경로는 /scripts 라서 실행 시 해당 경로를 잡는거임)
```
docker-compose -f docker-compose-k6.yml run k6 run /scripts/test.js
```

### 테스트 실행 후 결과
<img width="824" alt="image" src="https://github.com/user-attachments/assets/e6028994-5e1e-4509-98e6-fab1018b239b" />
<img width="1439" alt="image" src="https://github.com/user-attachments/assets/b947164b-f592-49fd-b7cc-9389560d969b" />
