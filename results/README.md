# results

보고서 표의 숫자가 나온 CSV 파일이다.

## 파일

| 보고서 | 파일 | 내용 |
|---|---|---|
| 표4 | `table4_evalset_BKRS.csv` | 비트레이트별 AP·APs (보정 없음, BKRS 시드 0·1, 평균, 차이) |
| 표5 | `table5_latency.csv` | FP32·FP16 지연 시간 |
| 표5 | `table5_gflops.csv` | GFLOPs (FlopCounterMode) |
| 표6 | `table6_rfdetr_evalset.csv` | RF-DETR 비트레이트별 AP |
| 표6 | `table6_rfdetr_cost.csv` | RF-DETR GFLOPs |
| 표10 | `table10_jobfair.csv` | JobFair 비트레이트별 AP |
| 표11 | `table11_tsbow.csv` | TSBOW AP (보정 없음, BKRS 시드별) |
| 표11 | `table11_tsbow_ci.csv` | TSBOW 차이와 95% 신뢰구간 |

## 나머지 실험 결과

표7~9와 4.5절 결과는 `module/module_KNE/results/`에 있다.

| 보고서 | 폴더 |
|---|---|
| 표7 보정 위치 비교 | `fcb_v5_runs.zip` |
| 표8 추가 어댑터·학습 설정 | `v14_small_val/`, `v15_E7_compare/`, `v16_fix_val/` |
| 표9 손실·학습 범위 | `v11_backbone_keep/` |
| 4.5.2 계층별 특징 대체 | `evidence_E1-E5/` |
| 4.5.3 Urban Tracker 제외 | `v10_UT_ablation/` |

## 참고

- 표4의 차이는 CSV의 반올림된 값으로 계산하여 보고서와 0.01 차이가 나는 항목이 있다.
- `table5_gflops.csv`의 지연 시간 열은 별도 측정값이다. 표5의 지연 시간은 `table5_latency.csv`이다.
- 표5의 thop GFLOPs(47.6, 50.2)는 CSV로 저장되지 않았다.
- 영상, 프레임, 예측 배열(`.npy`), 모델 가중치(`.pt`), 데이터셋 정답 파일은 포함하지 않는다.
