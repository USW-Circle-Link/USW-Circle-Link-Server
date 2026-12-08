# Before / After 성능 결과

## 발표 API 응답시간

지원자 50명·100명 각각에 대해 새 발표 요청 30개를 실행하고, 각 조건을 독립적으로 3회 반복했습니다. 아래 수치는 세 실행에서 각각 계산한 p95를 평균한 값입니다. 원시 요청 표본을 합산해 계산한 단일 p95가 아닙니다.

| 지원자 수 | 동기 처리 p95 평균 | 비동기 처리 p95 평균 | 감소율 | 비동기 3회 p95 범위 |
|---:|---:|---:|---:|---:|
| 50명 | 11,703.760ms | 725.782ms | 93.8% | 620.910~881.048ms |
| 100명 | 22,395.908ms | 1,222.535ms | 94.5% | 1,173.758~1,277.901ms |

**목표 p95 200ms는 달성하지 못했습니다.** 측정은 Java 17, 전용 로컬 MySQL, Hikari 최대 10개, JVM heap 1GB, FCM 대역 응답 지연 200ms 조건입니다. Google 인증 서버 비용과 실제 Firebase 호출은 포함하지 않았습니다.

## API 응답시간과 알림 완료시간

| 지원자 수 | 비동기 발표 API p95 평균 | 배치의 FCM 대역 접수 완료 p95 범위 |
|---:|---:|---:|
| 50명 | 0.726초 | 19.537~27.456초 |
| 100명 | 1.223초 | 38.628~41.923초 |

비동기 처리로 API가 빠르게 응답해도, 해당 배치의 알림이 전부 처리되기까지는 더 오래 걸릴 수 있습니다. API 응답시간과 알림 완료시간은 서로 다른 지표입니다.

## API별 SQL 진단

20 VU 혼합 요청을 세 번 실행했습니다. 결과 발표 API는 각 실행에서 18회 호출됐고 요청당 SQL 251회를 기록했습니다.

| 실행 | 발표 API p95 | 요청별 SQL 실행시간 합계 p95 | Hikari 연결 획득 p95 |
|---|---:|---:|---:|
| r1 | 3,280ms | 868ms | 2.5ms |
| r2 | 2,837ms | 909ms | 3.0ms |
| r3 | 2,654ms | 873ms | 2.3ms |

SQL 시간은 JDBC 호출의 경과시간 합계이며 DB 내부 CPU 실행시간만을 뜻하지 않습니다. 이 자료는 조사할 병목 후보를 보여주지만, SQL이 지연의 유일한 원인이라고 증명하지는 않습니다.

- [동기·비동기 비교 JSON](../Evidence/async-performance-comparison.json)
- [회차별 성능 CSV](../Evidence/async-performance-runs.csv)
- [r1 API·DB 측정 JSON](../Evidence/API_DB_Timing/api-db-20vu-final-r1.json)
- [r2 API·DB 측정 JSON](../Evidence/API_DB_Timing/api-db-20vu-final-r2.json)
- [r3 API·DB 측정 JSON](../Evidence/API_DB_Timing/api-db-20vu-final-r3.json)
