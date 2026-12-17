# 보고서 결과 파일

보고서 표의 숫자가 나온 CSV이다. 원본 실행 결과는 `module/module_KNE/results/`에 있다.

| 보고서 | 파일 | 원본 실행 결과 |
|---|---|---|
| 표4 비트레이트별 CCTV 탐지 성능 | `table4_evalset_BKRS.csv` | `v13_BKRS/`, `ref_latency/ref_evalset_*.csv`(원본), `rfdetr/rfdetr_evalset_*.csv`(보정 없음) |
| 표5 연산량과 지연 시간 | `table5_latency.csv`, `table5_gflops.csv` | `latency_fp16/`, `ref_latency/` |
| 표6 RF-DETR 비교 | `table6_rfdetr_evalset.csv`, `table6_rfdetr_cost.csv` | `rfdetr/` |
| 표7 보정 위치별 비교 | — | `module/module_KNE/results/fcb_v5_runs.zip` |
| 표8 추가 어댑터 및 학습 설정 비교 | — | `v14_small_val/`, `v15_E7_compare/`, `v16_fix_val/` |
| 표9 손실 및 학습 범위별 비교 | — | `v11_backbone_keep/` |
| 4.5.2 계층별 특징 대체 분석 | — | `evidence_E1-E5/` |
| 4.5.3 Urban Tracker 제외 | — | `v10_UT_ablation/` |
| 표10 JobFair | `table10_jobfair.csv` | `jobfair/` |
| 표11 TSBOW | `table11_tsbow.csv`, `table11_tsbow_ci.csv` | `tsbow/` |

`table4_evalset_BKRS.csv`의 `BKRS_mean`, `diff`는 CSV의 반올림된 시드별 값으로 계산하였다. 보고서 표4의 차이와 0.01 차이가 나는 항목이 있다.

`table5_gflops.csv`에서는 GFLOPs 열만 표5에 사용하였다. 같은 파일의 지연 시간 열은 별도 측정값이며, 표5의 지연 시간은 `table5_latency.csv`이다. 표5의 thop GFLOPs(47.6, 50.2)는 CSV로 저장되지 않았다.

영상, 프레임, 예측 배열(`.npy`), 모델 가중치(`.pt`), 데이터셋 정답 파일은 포함하지 않는다.
