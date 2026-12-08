# FAILED 알림 재처리 시험 요약

전용 로컬 MySQL의 합성 데이터로 FAILED 상태 알림의 운영자 재처리 조건을 확인했습니다.

- HTTP 500 일시 오류: 저장 당시 토큰과 현재 토큰이 일치하는 작업을 재처리 대상으로 바꾸고, 작업자 E2E에서 SENT 및 FCM 대역 요청 1회를 확인.
- HTTP 404/토큰 변경: 재처리 대상에서 제외하고 FAILED 상태 유지.
- 실제 Firebase, 운영 DB, 실제 휴대폰은 사용하지 않음.

세부 값은 [재처리 작업자 E2E JSON](failed-redrive-worker-e2e.json)에서 확인하세요.
