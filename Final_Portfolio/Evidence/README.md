# Evidence 파일 안내

이 폴더에는 포트폴리오의 핵심 결과를 확인할 수 있는 원본 JSON, CSV, 테스트 로그를 담았습니다. 데이터는 테스트용 합성 데이터이며 운영 사용자 자료가 아닙니다.

| 파일 | 확인할 내용 |
|---|---|
| `duplicate-before-10.json` / `duplicate-after-1.json` | 동시 발표 요청 10개 전·후의 응답, 회원 수, FCM 요청 수 |
| `outbox-normal.json`, `outbox-wait.json` | 정상 저장과 WAIT 지원자 제외 |
| `outbox-concurrent.json`, `outbox-rollback.json` | 동시 요청 처리와 한 가지 DB 롤백 사례 |
| `async-performance-comparison.json`, `async-performance-runs.csv` | 동기·비동기 발표 API 성능 비교 |
| `capacity-verdict.md` | 10 VU·30분 및 20 VU 수용량 판정 요약 |
| `fault-recovery-summary.md`, `fault-recovery-tests.log` | 작업자 재시도 장애 복구 결과와 테스트 로그 |
| `failed-redrive-summary.md`, `failed-redrive-worker-e2e.json` | FAILED 작업 운영자 재처리 확인 |
| `API_DB_Timing/` | API별 응답 및 SQL 실행시간 3회 측정 요약 JSON |

측정 방법과 결과 해석은 [검증 결과](../Test_Result/test-results.md) 및 [Before / After](../Before_After/performance-before-after.md)를 참고하세요.
