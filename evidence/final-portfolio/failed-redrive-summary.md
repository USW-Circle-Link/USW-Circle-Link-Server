# Outbox 운영자 재처리 SQL 검증

검증 대상은 전용 로컬 MySQL의 별도 `outbox_redrive_validation` 스키마와 합성 데이터다. 실제 배포 DB, Firebase, 사용자 토큰은 사용하지 않았다.

| 사례 | 사전 상태 | 조건 | 실행 결과 |
|---|---|---|---|
| 101 | `FAILED`, 시도 5회, `HTTP_500` | 저장된 수신 토큰이 현재 프로필 토큰과 일치 | `rows_rearmed=1`; `RETRY`, 시도 0회로 변경 |
| 102 | `FAILED`, 시도 5회, `HTTP_404` | 저장된 토큰이 현재 프로필 토큰과 불일치 | `rows_rearmed=0`; `FAILED` 상태 유지 |

검증은 재처리 SQL의 조건부 DB 상태 변경과 영구 오류·낡은 토큰 차단을 확인했다. 별도 통합 테스트에서는 합성 작업을 `FAILED/HTTP_500`으로 만든 뒤 실제 runbook SQL로 `RETRY` 처리하고, 작업자가 WireMock에 전송해 최종 `SENT`로 기록되는 흐름까지 확인했다. 실제 Firebase나 휴대폰 단말은 사용하지 않았다.

원시 SQL 출력: [eligible-case.log](eligible-case.log), [rejected-case.log](rejected-case.log)

작업자 연결 테스트: [테스트 결과](worker-e2e/retry-2/TEST-com.USWCicrcleLink.server.baseline.OutboxWorkerEndToEndTest.xml), [재처리 증거](worker-e2e/retry-2/REDRIVE-WORKER-E2E.json), [전체 로그](worker-e2e/retry-2/test.log)
