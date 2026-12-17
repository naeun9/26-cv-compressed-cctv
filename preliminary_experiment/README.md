# 사전실험

모듈을 설계하기 전에 **압축이 작은 객체 탐지를 얼마나, 왜 떨어뜨리는지** 확인한 실험이다. 데이터셋을 직접 만들고(00), 성능 하락(A), 주파수 손실(B), 대역별 중요도와 탐지기 내부 변화(C·D)를 차례로 분석했다. 모든 노트북은 Kaggle에서 실행했다.

## 결론

1. **작은 객체가 먼저 무너진다.** 원본 대비 APₛ가 500kbps에서 73.3%, 250kbps에서 37.6%로 떨어졌다. 같은 조건에서 큰 객체 APₗ는 거의 유지됐다. (A)
2. **압축은 고주파부터 지운다.** 500kbps에서 High 대역 에너지는 32%, Mid는 60%, Low는 85%만 남았다. (B)
3. **입력 1280에서는 Mid 대역을 원본으로 되돌릴 때 작은 객체가 가장 많이 회복됐다.** 250kbps CCTV APₛ가 11.45에서 25.93으로 올랐다. (C)
4. **작은 객체 미탐과 가장 강하게 연결된 특징은 넥 P3와 P4였다.** 다만 상관관계이므로 보정 위치는 별도 비교 실험으로 정했다. (D)

이 결과로 500kbps를 주 조건, 250kbps를 보조 조건, 입력 크기를 1280으로 정했다.

## 폴더

| 폴더 | 질문 | 결과 위치 |
|---|---|---|
| [00_dataset_build](00_dataset_build/README.md) | 압축 강도를 조절할 수 있는 평가 데이터를 어떻게 만들까? | Kaggle Output |
| [A_bitrate_detection](A_bitrate_detection/README.md) | 비트레이트가 낮아지면 탐지 성능이 얼마나 떨어지나? | README 표 (최종보고서 수치) |
| [B_frequency_loss](B_frequency_loss/README.md) | 어떤 주파수가 사라지고, 미탐과 관련이 있나? | `b_results.zip`, 노트북 출력 |
| [CD_band_drift](CD_band_drift/README.md) | 어떤 대역이 중요하고, 탐지기 내부는 어디서 변하나? | `cd_results.zip`, `newD_output.zip` |
| [TSBOW_check](TSBOW_check/README.md) | 우리 압축 설정이 실제 CCTV와 비슷한가? | `T2_results.zip` |
| [BKRS](BKRS/README.md) | 최종 모듈의 위치와 학습 방법에 근거가 있나? | `module/module_KNE/results/evidence_E1-E5/` |

`BKRS/`는 이름과 달리 설계 이후에 근거를 확인한 실험이다.

**최종보고서와 이름이 다르다.** 보고서의 "사전실험 A"는 이 폴더의 A-3이고, 보고서의 "사전실험 B"는 이 폴더의 **D**다. 보고서의 "모듈 분석 실험 E1~E5"는 `BKRS/`에 있으며 `module_CYS`의 E1~E11과는 다른 실험이다.

## 실행 순서 (Kaggle Input 관계)

```text
01_uvg_build_dataset ──▶ uvg_cctv
   ├─▶ 02_uvg_label_inspect
   ├─▶ 03_uvg_rest_seq_encode ──▶ bdata
   ├─▶ A1_uvg_eval_yolo ──▶ gt_{seq}_720p30.json
   ├─▶ A2_uvg_eval2_cctv_encode ──▶ cctv_enc ──▶ T1_tsbow_encoding_probe (비교 셀)
   ├─▶ A3_uvg_eval3_gop60 ──▶ cctv_gop60
   │      └─▶ B1_pre_experiment_b (Input: uvg_cctv, A1, A3)
   ├─▶ CD1_cd_preliminary, newD (Input: uvg_cctv, bdata)
   └─▶ FCB_1280_evidence_E1-E5 (Input: uvg_cctv, cctv_gop60, bdata)

T2_tsbow_val_verify (Input 없음, Hugging Face에서 다운로드)
```

## 공통 조건

- **데이터:** UVG-VCM(A~D), TSBOW(TSBOW_check). Urban Tracker St-Marc는 `BKRS/`에서만 사용
- **기준 영상:** UVG-VCM 4K·60fps → 짝수 프레임(30fps) → 1280×720 yuv420p, FFV1 무손실
- **압축(A-3 이후):** libx264, veryfast, zerolatency, High, CBR(`-b:v`=`-maxrate`=`-bufsize`), GOP 60, scene cut 끔
- **탐지기:** COCO 사전학습 YOLO26s, 추가 학습 없음, `conf=0.001`, `max_det=300`
- **객체 크기:** 720p 기준 면적으로 작음 `< 32²`, 중간 `32²~96²`, 큼 `≥ 96²`
- **Ultralytics:** 8.4.165 고정. B만 버전을 고정하지 않음

## 해석할 때 주의할 점

- 평가 영상이 적다. CCTV 2개(HighwayView, CampusView), 공 3개 시퀀스다.
- 압축을 다시 하면 파일이 조금 달라져 AP도 바뀐다. 같은 조건이라도 노트북 사이의 작은 차이는 의미를 두지 않는다.
- A와 B는 입력 640, C·D는 640과 1280, `BKRS/`는 1280이다. 입력 크기가 다른 AP는 서로 비교하지 않는다.
