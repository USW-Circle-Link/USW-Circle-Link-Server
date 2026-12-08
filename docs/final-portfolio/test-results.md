# Test Results

이 문서는 자동 테스트와 대역 서버 결과를 요약합니다. 실제 Firebase, 운영 DB, 휴대폰 알림 수신 검증과 구분합니다.

## 기능·정합성·트랜잭션

| 시나리오 | 실행 결과 | 근거 |
|---|---|---|
| 동시 발표 10개 | 수정 전 회원 10행·FCM 대역 호출 10회. 수정 후 완료 응답 1개, 이미 발표 응답 9개, 회원 1행·호출 1회 | [수정 전](../../evidence/final-portfolio/duplicate-before-10.json), [수정 후](../../evidence/final-portfolio/duplicate-after-1.json) |
| Outbox 저장 정상 흐름 | PASS·FAIL 결과와 알림 작업의 저장, WAIT 제외, 토큰 없음 상태 등을 검증 | [Outbox 저장 테스트](../../evidence/final-portfolio/OUTBOX-01-normal.json), [WAIT](../../evidence/final-portfolio/OUTBOX-02-wait.json) |
| 트랜잭션 롤백 | **OUTBOX-06 한 시나리오**에서 두 번째 Outbox 저장 시 고유 키 오류로 HTTP 500을 유발. 새 회원 변경 0, FCM 호출 0, 미리 있던 Outbox 작업만 유지 | [OUTBOX-06 JSON](../../evidence/final-portfolio/outbox-rollback.json) |
| 권한·잘못된 지원서 | 일반 사용자·타 동아리 접근, 타 동아리·없는 지원서 요청을 거절하고 변경/FCM 부작용을 확인 | [시나리오 evidence](../../evidence/final-portfolio/) |

## 작업자 장애·재시도

- 장애 복구 테스트 실행에서 **28개 테스트 통과, 실패·오류·건너뜀 0건**을 기록했습니다.
- FCM 대역 응답 `500 → 500 → 200` 후 작업 3건 모두 `SENT`가 됐습니다. HTTP 호출 기록은 실패 2회와 성공 3회입니다.
- 지수 재시도 2·4·8·16초, 최대 5회, `Retry-After`, 영구 400/404 분류, 만료 임대 회수, 두 작업자 간 중복 선점 방지를 확인했습니다.
- 앱/JVM이나 MySQL을 실제 종료·재시작하는 시험은 이 결과에 포함하지 않았습니다.

근거: [장애 복구 테스트 README와 JSON](../../evidence/final-portfolio/fault-recovery-summary.md), [전체 테스트 로그](../../evidence/final-portfolio/fault-recovery-tests.log)

## 지속 부하·수용량 판정

- 10 VU·30분: 8,845 요청, API p95 52.0ms, HTTP 실패율 0%, Hikari 대기 최대 0, Outbox 4,450/4,450 `SENT`, 종료 시 미처리·FAILED 0.
- 20 VU는 3회 중 2회 API p95 200ms 초과, 3회 모두 Hikari 대기가 관측되어 안정 통과로 판정하지 않았습니다.
- 10 VU는 이 테스트 조건에서 통과한 수준이지 시스템 최대 수용량은 아닙니다.

근거: [12주차 수용량 판정 및 실행 자료](../../evidence/final-portfolio/capacity-verdict.md)
