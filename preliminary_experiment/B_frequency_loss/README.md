# 사전실험 B: 압축에 따른 주파수 손실과 작은 객체 탐지 실패

노트북: [B1_pre_experiment_b](B1_pre_experiment_b.ipynb) (B-1·B-2·B-3을 한 노트북에서 실행)

| 실험 | 질문 | 답 |
|---|---|---|
| B-1 | 어떤 주파수가 얼마나 사라지나? | High → Mid → Low 순으로 크게 사라진다 |
| B-2 | 작은 객체 영역의 손실이 유독 큰가? | 아니다. 크기나 배경과의 차이가 일정하지 않고 영상마다 다르다 |
| B-3 | 놓친 객체는 주파수 손실이 더 컸나? | 250kbps에서는 Low·Mid 손실이 더 컸지만 500kbps 이상에서는 일관되지 않다 |

즉, **작은 객체가 무너지는 이유를 "작은 객체의 주파수가 더 많이 사라져서"라고 설명하기는 어렵다.** 비슷하게 손상돼도 작은 객체의 탐지가 더 쉽게 실패했다. 그래서 대역을 직접 바꿔 보는 [사전실험 C](../CD_band_drift/README.md)로 이어졌다.

## B-1 전체 프레임

시퀀스 6개의 평균이다. 에너지 비율은 원본 에너지 중 압축 후 남은 비율이다.

| 비트레이트 | Low | Mid | High | Y-PSNR (dB) |
|---|---:|---:|---:|---:|
| 4000kbps | 0.985 | 0.929 | 0.756 | 39.49 |
| 2000kbps | 0.968 | 0.871 | 0.642 | 37.50 |
| 1000kbps | 0.929 | 0.763 | 0.490 | 34.99 |
| **500kbps** | 0.847 | **0.595** | 0.323 | 32.05 |
| **250kbps** | 0.688 | **0.371** | 0.166 | 28.84 |
| 125kbps | 0.516 | 0.171 | 0.065 | 25.96 |

DC는 모든 단계에서 1.00에 가깝다. Wavelet에서도 세밀한 대각 성분 HH1이 가장 많이 사라져 같은 경향을 보였다.

- 8×8 블록 DCT: 대각선(u+v) 0–14, 요약 대역 DC(0)·Low(1–2)·Mid(3–6)·High(7–14)
- 2레벨 Haar Wavelet: LL2, LH2, HL2, HH2, LH1, HL1, HH1

## B-2 객체 영역과 배경 영역

500kbps Mid 대역의 정규화 오차(오차 에너지 ÷ 원본 에너지, 낮을수록 손실이 작음)다.

| 크기 | 객체 영역 | 같은 크기의 배경 영역 |
|---|---:|---:|
| 작음 | 0.369 | 0.447 |
| 중간 | 0.363 | 0.387 |
| 큼 | 0.382 | 0.392 |

평균으로는 작은 객체 영역의 오차가 배경보다 작지만 영상마다 방향이 달랐다. HighwayView, CampusView, FloorballGame은 객체 쪽이, FloorballTrain, JobFair, VolleyballGame은 배경 쪽이 오차가 작았다.

- 객체 영역은 GT 박스, 배경 영역은 같은 크기의 박스를 모든 GT와 겹치지 않는 무작위 위치에 배치 (최대 30회 시도, `SEED = 42`)
- 박스를 확대하지 않고 8×8 블록과 겹치는 비율로 가중

## B-3 탐지 실패와의 관계

원본에서 찾은 객체를 압축 후 놓친 비율이다. 시퀀스 6개를 합쳤고 신뢰도 0.25 기준이다.

| 비트레이트 | 작음 | 중간 | 큼 |
|---|---:|---:|---:|
| 4000kbps | 8.9% | 2.0% | 1.3% |
| 2000kbps | 12.5% | 2.9% | 1.6% |
| 1000kbps | 16.1% | 5.4% | 2.2% |
| **500kbps** | **22.6%** | 9.6% | 5.9% |
| **250kbps** | **51.5%** | 23.3% | 17.7% |
| 125kbps | 81.5% | 49.6% | 54.1% |

놓친 작은 객체와 찾은 작은 객체의 주파수 오차를 같은 시퀀스·비트레이트 안에서 비교했다. 250kbps에서는 비교 가능한 시퀀스 4개 모두에서 놓친 객체의 Low·Mid 오차가 더 컸다(평균 차이 0.143, 0.117). 500kbps에서는 Mid 오차가 더 큰 시퀀스가 5개 중 2개뿐이었다.

- 원본에서 검출된 GT만 대상. 같은 클래스, IoU ≥ 0.5, 신뢰도 0.25(주)·0.10(민감도)
- (sequence, frame, annotation_id, bitrate_kbps)로 B-2의 객체 영역 측정값과 결합

## 실험 조건

| 항목 | 내용 |
|---|---|
| Input | `uvg_cctv` (기준 영상), `A3_uvg_eval3_gop60` (`cctv_gop60` 압축본), `A1_uvg_eval_yolo` (GT). 가중치는 Input 폴더에서 찾은 `yolo26s.pt` |
| 시퀀스 | HighwayView, CampusView, JobFair, VolleyballGame, FloorballGame, FloorballTrain |
| 비트레이트 | 4000 / 2000 / 1000 / 500 / 250 / 125kbps (GOP 60) |
| 프레임 | 5프레임 간격 |
| 탐지 | YOLO26s, `imgsz=640`, `conf=0.001`, `max_det=300` |
| Y 추출 | `cv2.VideoCapture` BGR → `cv2.COLOR_BGR2YCrCb` Y 채널 |
| 환경 | GPU T4, PyWavelets, Ultralytics (버전 미고정) |

## b_results.zip

Git LFS로 관리한다. 클론한 뒤 파일이 열리지 않으면 `git lfs pull`을 실행한다.

| 폴더 | 파일 |
|---|---|
| `B1_results/` | `freqB1_frame.csv`, `freqB1_bitrate.csv`, `freqB1_psnr.csv`, `B1_overall_DCT_energy_ratio.png`, 시퀀스별 `{seq}_DCT_summary_error.png`·`{seq}_Wavelet_error.png` |
| `B2_results/` | `B2_roi_raw.csv` (154MB), `B2_roi_summary.csv`, `B2_DCT_{Low,Mid,High}_size.png` |
| `B3_results/` | `B3_detection_status.csv`, `B3_miss_rate.csv`, `B3_frequency_comparison.csv`, `B3_frequency_detection_merged.csv` (79MB), `B3_within_stratum_difference.csv`, `B3_miss_rate.png`, `B3_small_DCT_error_difference.png` |
