# Evidence Index

아래 자료는 ZIP에 함께 들어 있는 실제 결과 파일입니다. 테스트 데이터는 로컬 전용 MySQL과 가짜 FCM 서버에서 만든 합성 데이터이며, 실제 휴대폰 수신을 증명하지 않습니다.

| 확인할 내용 | 결과 요약 | 증거 파일 |
|---|---|---|
| 동시 발표 중복 | Before: 요청 10개가 회원 10행·FCM 요청 10회 생성. After: 회원 1행·FCM 요청 1회 | [수정 전 JSON](../../evidence/final-portfolio/duplicate-before-10.json) · [수정 후 JSON](../../evidence/final-portfolio/duplicate-after-1.json) |
| Outbox 롤백 | Outbox 저장 실패를 유도한 단일 시나리오에서 결과 변경 롤백과 FCM 호출 0회 확인 | [롤백 JSON](../../evidence/final-portfolio/outbox-rollback.json) |
| 비동기 성능 | 50명·100명 동기/비동기 발표 응답 p95, 회차별 요약 | [비교 JSON](../../evidence/final-portfolio/async-performance-comparison.json) · [회차별 CSV](../../evidence/final-portfolio/async-performance-runs.csv) |
| 작업자 재시도 | FCM 대역 500 이후 재시도 성공 및 작업자 테스트 결과 | [요약](../../evidence/final-portfolio/fault-recovery-summary.md) · [테스트 로그](../../evidence/final-portfolio/fault-recovery-tests.log) |
| 지속 부하·수용량 | 10 VU 30분 통과, 20 VU는 반복 결과가 안정적이지 않아 미통과 판정 | [판정 자료](../../evidence/final-portfolio/capacity-verdict.md) |
| FAILED 재처리 | 재처리 SQL의 대상 조건과 작업자 E2E 확인 | [재처리 요약](../../evidence/final-portfolio/failed-redrive-summary.md) · [E2E JSON](../../evidence/final-portfolio/failed-redrive-worker-e2e.json) |

## API별 SQL 진단

20 VU 혼합 부하를 3회 반복한 결과로, API별 응답 p95와 요청별 SQL 실행시간 요약을 제공합니다. SQL 실행시간은 JDBC 호출 경과시간 합계이며 DB 내부 CPU 시간으로 해석하지 않습니다.

- [1회차 요약 JSON](evidence/api-db-20vu-final-r1.json)
- [2회차 요약 JSON](evidence/api-db-20vu-final-r2.json)
- [3회차 요약 JSON](evidence/api-db-20vu-final-r3.json)
- 해석과 제한 사항은 [Before / After](performance-before-after.md#api별-sql-진단)에 있습니다.
