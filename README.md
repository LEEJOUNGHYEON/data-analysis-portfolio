# 이중현 | 데이터 분석 포트폴리오

사용자가 지원하거나 결제하기 전에 어떤 행동을 했는지 분석하고, 서비스 개선안을 검증할 실험을 설계합니다.

코드잇 스프린트에서 진행한 네 팀 프로젝트의 분석 기록입니다. 프로젝트명을 선택하면 제가 맡은 작업, 지표를 계산한 기준, 팀이 제안한 개선안과 해석의 한계를 볼 수 있습니다.

| 프로젝트 | 분석 질문 | 주요 결과 |
|---|---|---|
| [익명 투표 SNS](./sns-user-behavior-analysis/README.md) | 무료 보상 횟수에 따라 결제율이 달라질까? | 투표 0세트와 6세트 이상 집단의 30일 결제율 차이 **10.41%p** |
| [공유 오피스](./coworking-space-conversion/README.md) | 어떤 체험 행동이 결제와 관련 있을까? | 6,026명 분석 · LightGBM ROC-AUC **0.633** |
| [채용 플랫폼](./recruitment-funnel-analysis/README.md) | 공고 조회 후 어디서 이탈할까? | 상세 조회자의 **53.77%**가 지원서 작성 전에 이탈 |
| [서울시 지하철](./seoul-subway-safety-analysis/README.md) | 어느 승강장부터 점검할까? | 출입문·발 빠짐 사고의 **59.53%**가 곡선 승강장에서 발생 |

## 분석 방법별로 보기

- **SQL과 행동 로그 분석** · [결제 전 행동의 시간 순서](./sns-user-behavior-analysis/) · [지원 퍼널과 재방문](./recruitment-funnel-analysis/)
- **예측 모델 평가** · [ROC-AUC와 재현율로 비교한 네 모델](./coworking-space-conversion/)
- **공공데이터 통합** · [역명 표준화와 사고 지표 해석](./seoul-subway-safety-analysis/)

이 저장소에는 분석을 설명하는 Markdown 문서만 수록했습니다. SNS 프로젝트의 공동 작업물은 [팀 저장소](https://github.com/DA15-Lab/sns-user-behavior-analysis)에서 볼 수 있습니다.
