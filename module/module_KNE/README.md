# module_KNE

BKRS 개발 과정의 실험 노트북이다. 최종 모델 학습 노트북은 [`../BKRS_final.ipynb`](../BKRS_final.ipynb)이다.

모든 노트북은 Kaggle(NVIDIA T4)에서 실행하였다.

<br>

## ablation

보고서 4.5절 설계 요소 분석에 사용한 실험이다.

| 노트북 | 내용 | 보고서 |
|---|---|---|
| `FCB_1280_v5_position_ABC.ipynb` | 보정 위치 비교 (입력 영상 / 백본 어댑터 / 특징 공간) | 표7 |
| `FCB_1280_v10_UT_ablation.ipynb` | Urban Tracker를 학습에서 제외한 비교 | 4.5.3 |
| `FCB_1280_v11_backbone_keep.ipynb` | 백본 앞부분 학습 + 원본 입력 유지 손실 | 표9 |
| `FCB_1280_v11-2_BK_rerun.ipynb` | v11 BK 설정 재실행 (예측 파일 유실분) | 표9 |
| `FCB_1280_v14_small_val.ipynb` | 소형 객체 개선 시도, UVG-val 추가 | 표8, 4.5.4 |
| `FCB_1280_v15_E7_compare.ipynb` | 넥 P3 어댑터(E7)와 BKRS 비교·결합 | 표8 |
| `FCB_1280_v16_fix_val.ipynb` | 검증 데이터 고정, 6000 step 등 후보 2개 | 표8, 4.5.3 |

<br>

## dev

보고서에 직접 쓰지 않은 개발 과정 실험이다.

| 노트북 | 내용 |
|---|---|
| `fcb-1280-setup.ipynb`, `fcb-1280-train.ipynb` | 공통 설정과 학습 코드 |
| `FCB_1280_train_v2_NMSfix_screenS0-S4.ipynb` | NMS 수정 + 스크리닝 S0–S4 |
| `FCB_1280_train_v3_screenD1-D3.ipynb` | 스크리닝 D1–D3 (보정 모듈 입력 변경) |
| `FCB_1280_train_v4_oracle_KD.ipynb` | 오라클 주입 상한 + 출력 증류 스크리닝 |
| `FCB_1280_v6_B_stmarc.ipynb` | 백본 어댑터 개선 비교 + St-Marc 검증 |
| `FCB_1280_v7_Rloss_cond.ipynb` | 손실 정규화 + 비트레이트 조건 |
| `FCB_1280_v8-1_temporal_oracle.ipynb` | 시간 축 오라클 (학습 없음) |
| `FCB_1280_v8-2_data_scaling.ipynb` | 학습 데이터 양·종류에 따른 일반화 |
| `FCB_1280_v8-3_improve.ipynb` | CCTV 데이터 확대, 학습 길이·용량 |
| `FCB_1280_v9_final.ipynb` | 이전 최종 설정 선택과 평가 |
| `FCB_1280_v12_data_deeper.ipynb` | CCTV 학습 데이터 추가(René) + 백본 학습 범위 확대 |

<br>

## results

실험별 결과 CSV·JSON이다. 보고서 표와의 대응은 저장소 맨 위 [`results/README.md`](../../results/README.md)에 있다.
