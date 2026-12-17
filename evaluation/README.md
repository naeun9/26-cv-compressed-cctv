# evaluation

최종 모델(BKRS)의 평가 노트북이다. 모두 Kaggle(NVIDIA T4)에서 실행하며, 학습이나 설정 선택은 하지 않는다.

## 노트북

| 노트북 | 보고서 | 내용 | 결과 |
|---|---|---|---|
| `FCB_1280_v13_ref_latency.ipynb` | 표4(원본), 표5 | 평가 데이터 원본 영상의 AP, GFLOPs | `fcb_ref_runs.zip` |
| `FCB_1280_v13_latency_fp16.ipynb` | 표5 | FP32·FP16 지연 시간 (T4, batch 1, 1280×736, NMS 제외, 100회×5번 중앙값) | `fcb_lat_runs.zip` |
| `FCB_1280_RFDETR_compare.ipynb` | 표6 | RF-DETR Nano·Medium과 비교 (COCO 사전학습, 학습 없음) | `fcb_rfdetr_runs.zip` |
| `FCB_1280_final_JobFair.ipynb` | 표10 | JobFair 원본·4000~250 kbps 평가 | `fcb_jobfair_runs.zip` |
| `FCB_1280_v13_TSBOW.ipynb` | 표11 | TSBOW 카메라 분리 검증 세트 3,292장, 재학습 없이 평가 | `fcb_tsbow_runs.zip` |

결과 CSV는 저장소 맨 위 `results/`와 `module/module_KNE/results/`에 있다.

## 실행 준비 (Kaggle)

- Input 데이터셋: `uvg_build_dataset`, `uvg_eval3_gop60`, `uvg_B_data_prep`
- 최종 가중치: `fcb-v13-runs` (`module/BKRS_final.ipynb` 실행 결과). RF-DETR 비교는 필요 없음
- Settings: GPU T4, Internet on (ultralytics·rfdetr 설치와 가중치 다운로드)
- TSBOW: `tsbow-data-prep` 노트북 출력을 Input으로 붙인다. 없으면 Hugging Face에서 받으며, 이때 Add-ons → Secrets에 `HF_TOKEN`을 연결해야 한다.

## TSBOW 클래스 대응

| TSBOW | YOLO26s (COCO) |
|---|---|
| pedestrian | person |
| micromobility | bicycle, motorcycle |
| car | car |
| bus | bus |
| small truck, truck | truck |

unidentified, others는 제외한다. 클래스 무관 평가도 함께 수행한다.
