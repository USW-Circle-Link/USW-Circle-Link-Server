# Test / Verification

프로젝트를 처음 보는 사람도 각 검증이 무엇을 확인했는지 알 수 있도록 결과와 증거를 함께 정리했습니다. 모든 테스트는 테스트용 DB와 FCM 대역 환경 기준입니다.

## 1. 동시 발표 중복 방지

같은 발표 요청 10개를 동시에 보냈을 때 수정 전에는 회원 데이터가 10행 생성되고 FCM 요청도 10회 기록됐습니다. 수정 후에는 한 요청만 신규 발표를 처리해 회원 1행·FCM 요청 1회가 기록됐습니다. 나머지 요청은 이미 발표된 것으로 응답했습니다.

- [수정 전 결과](../Evidence/duplicate-before-10.json)
- [수정 후 결과](../Evidence/duplicate-after-1.json)

## 2. Outbox 저장과 롤백

정상 발표, WAIT 지원자 제외, 동시 발표, 롤백 시나리오를 확인했습니다. 롤백 검증은 Outbox 고유 키 충돌을 유도한 **한 가지 사례**입니다. 이때 새 발표 결과 변경과 회원 반영은 롤백되고 FCM 요청은 0회였습니다.

- [정상 저장](../Evidence/outbox-normal.json)
- [WAIT 제외](../Evidence/outbox-wait.json)
- [동시 요청](../Evidence/outbox-concurrent.json)
- [롤백 사례](../Evidence/outbox-rollback.json)

## 3. 작업자 장애 복구

FCM 대역 응답을 `500 → 500 → 200`으로 구성해 일시 장애 뒤 재시도를 확인했습니다. 장애 복구 테스트 묶음은 28개 테스트 통과, 실패·오류·건너뜀 0건을 기록했습니다. 실제 Firebase나 휴대폰 수신 시험은 아닙니다.

- [장애 복구 결과 요약](../Evidence/fault-recovery-summary.md)
- [테스트 로그](../Evidence/fault-recovery-tests.log)
- [FAILED 작업 재처리 요약](../Evidence/failed-redrive-summary.md)
- [재처리 작업자 E2E JSON](../Evidence/failed-redrive-worker-e2e.json)

## 4. 지속 부하와 수용량

10 VU로 30분 동안 혼합 요청 8,845건을 실행했을 때 HTTP 실패율은 0%, Hikari 대기는 0, 알림 작업은 4,450건 모두 FCM 대역에 접수됐습니다. 20 VU 반복에서는 응답시간과 커넥션 대기가 안정적으로 기준을 만족하지 않아 통과로 판정하지 않았습니다.

- [수용량 판정 자료](../Evidence/capacity-verdict.md)

## 해석 시 주의

시험의 자세한 숫자와 조건은 [Before / After](../Before_After/performance-before-after.md)에 있습니다. `SENT`는 FCM 접수 응답을 뜻하고 실제 휴대폰 수신 증거는 아닙니다.
