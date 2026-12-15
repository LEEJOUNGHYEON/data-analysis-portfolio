# 이중현 | 데이터 분석 포트폴리오

> **SQL · Python · 사용자 행동 분석 · 예측 모델링 · 실험 설계**  
> 사용자 행동 기록에서 이탈이 집중되는 구간을 찾고, 개선안을 평가할 지표와 실험을 설계합니다.

## 1. 대표 프로젝트

### [익명 투표 SNS의 사용자 행동과 결제 전환](https://github.com/LEEJOUNGHYEON/sns-user-behavior-analysis)

결제하지 않은 사용자도 재화를 반복적으로 사용했습니다. 미결제자 3,009명의 재화 사용 횟수 중앙값은 **14회**였습니다. 무료 투표 보상이 결제와 어떤 관계가 있는지 확인하기 위해 첫 힌트 사용 전 행동을 재구성했습니다.

| 분석 단계 | 직접 수행한 작업 |
|---|---|
| 데이터 정제 | 투표·포인트·결제 로그의 순서를 맞추고 첫 힌트보다 결제가 앞선 19명 제외 |
| 집단 비교 | 투표 0세트와 6세트 이상 집단의 30일 결제율 비교 **12.01% vs 1.60%** |
| 실험 설계 | 첫 참여 보상을 유지하고 반복 보상만 조정하는 정책 실험과 안내 문구 A/B 테스트 분리 |

[탐색 SQL](https://github.com/DA15-Lab/sns-user-behavior-analysis/blob/main/sql/exploration/ljh/EDA_joung_hyeon.sql) · [결제 분석 노트북](https://github.com/DA15-Lab/sns-user-behavior-analysis/blob/main/notebooks/eda/selected_segments/step4_5_spend_to_payment/step4_5_ljh.ipynb) · [팀 대시보드](https://datastudio.google.com/reporting/c228ff0c-9ace-4d31-9511-fa9867d1479e/page/hAFAG) · [팀 저장소](https://github.com/DA15-Lab/sns-user-behavior-analysis)

---

## 2. 전체 프로젝트

| 프로젝트 | 분석 질문 | 주요 결과 |
|---|---|---|
| [익명 투표 SNS](https://github.com/LEEJOUNGHYEON/sns-user-behavior-analysis) | 투표 완료 횟수에 따라 결제율이 달라질까? | 투표 0세트와 6세트 이상 집단의 30일 결제율 차이 **10.41%p** |
| [공유 오피스](https://github.com/LEEJOUNGHYEON/coworking-space-conversion) | 어떤 체험 행동이 결제와 관련 있을까? | 6,026명 분석 · LightGBM ROC-AUC **0.633** |
| [채용 플랫폼](https://github.com/LEEJOUNGHYEON/recruitment-funnel-analysis) | 공고 조회 후 어디서 이탈할까? | 상세 조회자의 **53.77%**가 지원서 작성 전에 이탈 |
| [서울시 지하철](https://github.com/LEEJOUNGHYEON/seoul-subway-safety-analysis) | 어느 승강장부터 점검할까? | 출입문·발 빠짐 사고의 **59.53%**가 곡선 승강장에서 발생 |

## 3. 분석 도구와 활용 사례

| 도구 | 분석에 적용한 방법 |
|---|---|
| MySQL · pandas | 행동 로그를 사용자 단위로 결합하고 지원 퍼널과 코호트별 리텐션 비교 |
| scikit-learn · LightGBM · XGBoost | 분류 모델 네 개의 ROC-AUC, 재현율, 정밀도 비교 |
| Optuna · SHAP | 모델 튜닝과 주요 변수 해석 |
| Plotly | 승강장 형태에 따른 사고 분포 시각화 |

---

## 4. 저장소 구성

```text
data-analysis-portfolio/
├── README.md
├── sns-user-behavior-analysis/README.md
├── coworking-space-conversion/README.md
├── recruitment-funnel-analysis/README.md
└── seoul-subway-safety-analysis/README.md
```

코드잇 스프린트에서 진행한 팀 프로젝트 4건을 개인 기여 중심으로 정리했습니다. 각 문서에서 분석 기준과 팀 제안, 검증이 필요한 가설을 구분했습니다. SNS 분석 코드는 팀 저장소의 원본 파일로 연결됩니다.
