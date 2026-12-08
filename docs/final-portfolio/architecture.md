# Architecture Diagram

## 발표 결과와 Outbox 알림 흐름

![발표 결과 저장과 비동기 알림 흐름](architecture.svg)

```mermaid
sequenceDiagram
    actor Leader as 동아리 회장
    participant API as 발표 API / 서비스
    participant DB as MySQL
    participant Worker as Outbox 작업자
    participant FCM as FCM

    Leader->>API: 지원 결과 발표 요청
    API->>DB: 지원서 결과·회원 반영
    API->>DB: Outbox 알림 작업 저장
    Note over API,DB: 결과와 알림 작업을 한 트랜잭션으로 커밋
    API-->>Leader: 처리 완료 응답

    Worker->>DB: PENDING / RETRY 작업 선점
    DB-->>Worker: 임대 토큰과 작업 내용
    Worker->>FCM: 푸시 전송 요청
    FCM-->>Worker: HTTP 응답
    alt FCM 접수 성공
        Worker->>DB: SENT 기록
    else 일시 장애
        Worker->>DB: RETRY와 다음 시각 기록
    else 영구 오류 또는 재시도 소진
        Worker->>DB: FAILED 기록
    end
```

## 설계 요점

- 결과 공개·PASS 회원 반영·Outbox 작업 생성은 같은 DB 트랜잭션으로 처리합니다. 트랜잭션이 실패하면 해당 요청의 변경을 함께 롤백합니다.
- 발표 요청의 경합은 지원서 DB 행 잠금으로 직렬화하고, 고유 제약으로 같은 지원서의 중복 회원·알림 작업 저장을 막습니다.
- FCM 호출은 DB 트랜잭션 밖에서 작업자가 수행하므로 외부 응답을 기다리는 시간이 발표 API 응답시간에서 분리됩니다.
- 기본 작업자 흐름은 `PENDING → PROCESSING → SENT`이며, 일시 오류는 `RETRY`, 영구 오류 또는 최대 시도 초과는 `FAILED`가 됩니다.
- 전송 수락 후 DB에 `SENT`를 기록하기 전에 프로세스가 중단되면 다시 전송될 수 있습니다. 따라서 exactly-once가 아니라 at-least-once 특성과 중복 가능성을 설명합니다.
- `SENT`는 FCM HTTP 접수 성공이며 휴대폰 수신 성공을 보장하지 않습니다.

## 주요 검증 자료

- [발표와 Outbox 트랜잭션 설명](../week11/publication-outbox.md)
- [작업자·재시도 동작](../week11/outbox-worker.md)
- [롤백 시나리오 JSON](../../evidence/final-portfolio/outbox-rollback.json)
- [동시 발표 통합 테스트 JSON](../../evidence/final-portfolio/outbox-rollback.json)
