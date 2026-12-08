# Before / After Performance

## 발표 API 응답시간

각 조건에서 새 발표 요청 30개를 실행하고 독립 실행 3회의 p95 평균을 비교했습니다. 표의 평균은 각 실행의 p95를 평균한 값이며, 원시 표본을 합쳐 만든 단일 p95가 아닙니다.

| 지원자 수 | Before p95 평균 | After p95 평균 | 평균 기준 감소율 | After p95 범위 |
|---:|---:|---:|---:|---:|
| 50명 | 11,703.760ms | 725.782ms | 93.8% | 620.910–881.048ms |
| 100명 | 22,395.908ms | 1,222.535ms | 94.5% | 1,173.758–1,277.901ms |

**목표 발표 API p95 < 200ms는 달성하지 못했습니다.**

## 조건

- Java 17, 전용 로컬 MySQL 8.0.35, JVM heap 1GB, Hikari 최대 10
- 지원자 50명·100명, VU 1, 조건별 30개 신규 발표 요청, 3회 반복
- 동일 JVM의 WireMock FCM 대역 서버를 사용하고 응답 지연은 200ms로 설정
- Google 인증 서버·서비스 계정 인증 비용과 실제 Firebase는 제외
- Before는 중복 방지 수정이 포함된 동기 방식(`0abdb14e` / `f16b6b87`); 수정 전 중복 재현 커밋과 혼동하지 않음

원시 자료: [비동기 성능 보고서](../week11/async-performance.md), [Before/After 비교 JSON](../../evidence/final-portfolio/async-performance-comparison.json), [회차별 CSV](../../evidence/final-portfolio/async-performance-runs.csv), [환경 manifest](../../evidence/final-portfolio/async-performance-comparison.json)

## API 응답과 알림 완료시간은 다릅니다

API 호출 시작부터 해당 배치 전체가 FCM 대역에 접수되어 `SENT`를 확인하기까지의 p95 범위입니다.

| 대상 | 발표 API p95 평균 | 배치 전체 `SENT` 확인 p95 범위 |
|---:|---:|---:|
| 50명 | 0.726초 | 19.537–27.456초 |
| 100명 | 1.223초 | 38.628–41.923초 |

API 응답은 빨라졌지만 모든 알림이 완료되는 시간은 수십 초였습니다. 대역 서버 접수는 실제 휴대폰 도착시각이 아닙니다. 작업자는 한 번에 최대 10건을 순차 처리하고 기본 폴링 간격은 1초입니다.

## API별 SQL 진단

20 VU 혼합 부하에서 결과 발표는 전체 요청의 1%였고, 발표 API 자체 p95는 2.654–3.280초였습니다. 해당 API는 요청당 SQL 251회, 요청별 SQL 실행 합계 p95 868–909ms, Hikari 연결 획득 p95 2.3–3.0ms였습니다.

이는 SQL 작업량을 우선 조사할 근거지만 지연의 유일 원인이나 정확한 비율을 증명하지 않습니다. 전체·경로·SQL p95는 각기 다른 분포이며 서로 빼서 나머지 처리시간을 구할 수 없습니다. [상세 API·DB 요약](evidence-index.md#api별-sql-진단)
