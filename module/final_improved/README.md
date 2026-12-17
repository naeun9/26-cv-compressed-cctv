# final_improved: 비트레이트별 보정 강도 조절

BKRS를 원본 영상과 약한 압축 영상에 적용하면 탐지 성능이 낮아진다(평가 데이터 CCTV AP 원본 −1.79%p, 4000 kbps −0.80%p, JobFair AP 원본 −2.17%p, 4000 kbps −2.45%p). 이 방법은 평가 데이터와 JobFair에서 이 하락을 확인한 뒤에 추가하였다. 보정 강도는 평가 데이터와 JobFair를 사용하지 않고 검증 데이터로 정하였다.

## 방법

재학습 없이 BKRS 가중치와 원래 YOLO26s 가중치를 비율 α로 섞는다.

- 백본 layer 0~6: θ(α) = θ₀ + α(θ_BKRS − θ₀), θ₀는 원래 YOLO26s 가중치
- 어댑터: 출력 X + αA(X)
- α = 1이면 BKRS, α = 0이면 보정 없는 YOLO26s와 같다.
- 참고: Deep Network Interpolation (Wang et al., CVPR 2019), WiSE-FT (Wortsman et al., CVPR 2022)

입력 영상의 비트레이트 b에 따라 α를 정한다.

| 비트레이트 | α |
|---|---|
| b ≤ 500 kbps | 1 |
| 500 < b ≤ 1000 | 0.75 |
| 1000 < b ≤ 2000 | 0.25 |
| 2000 < b ≤ 4000 | 0.25 |
| b > 4000, 원본 | 0 |

## α 선택

규칙은 검증 결과를 보기 전에 정하였다.

- 후보: α ∈ {0, 0.25, 0.5, 0.75, 1}
- 500 kbps 이하는 α = 1로 고정한다(BKRS 결과 유지).
- 1000 → 2000 → 4000 → 원본 순서로, 두 검증 데이터 모두 AP 차이(보정 없음 대비)가 0 이상이고 바로 아래 비트레이트의 α 이하인 후보 중 두 검증 데이터의 평균 AP 차이가 가장 큰 α를 고른다. 같으면 작은 α를 고른다.
- 가중치: HighwayDrive를 학습에서 제외하고 다시 학습한 BKRS 시드 0·1

| 단계 | 검증 데이터 | 결과 |
|---|---|---|
| v17 (`alpha_select_v17_stmarc.ipynb`) | St-Marc, UVG-val(HighwayDrive) | 사용하지 않음. 같은 가중치의 St-Marc 결과가 이전 실행과 달라(입력 압축본 차이로 보임) 검증 데이터를 바꿈 |
| v18 (`alpha_select_v18_xiph.ipynb`) | Xiph rush_hour·pedestrian_area(각 300프레임), UVG-val | 최종 α. Xiph는 사람 라벨이 없어 무압축 원본에 YOLO26x를 적용한 결과(신뢰도 0.25 이상, CCTV 6클래스)를 의사 정답으로 사용 |

## 결과

평가 데이터(CCTV: HighwayView·CampusView, 공: VolleyballGame·FloorballGame·FloorballTrain)와 JobFair. 차이는 BKRS 시드 평균 − 보정 없음(%p)이며, *는 블록 부트스트랩 95% 신뢰구간이 0을 포함하지 않는 경우이다.

| 지표 | 원본 (α 0) | 4000 (0.25) | 2000 (0.25) | 1000 (0.75) | 500 (1) | 250 (1) |
|---|---|---|---|---|---|---|
| CCTV AP | 0.00 | +0.09 | +0.14 | +0.43 | +2.13* | +6.24* |
| CCTV APs | 0.00 | −0.20 | −0.02 | −0.13 | +0.79* | +1.78* |
| CCTV APm | 0.00 | +0.35* | +0.50* | +1.11* | +4.61* | +7.14* |
| 공 APs | 0.00 | +0.22* | +0.24* | +0.92* | +1.74* | +2.29* |
| JobFair AP | 0.00 | −0.46* | −0.41* | −0.72* | +0.57 | +4.44* |
| JobFair APm | 0.00 | −0.95* | −0.95* | −1.56* | −0.02 | +2.42* |

- 500·250 kbps는 BKRS(α = 1)와 같은 결과이다.
- 원본은 α = 0이므로 보정 없는 탐지기와 같다.
- TSBOW 평가는 아직 실행하지 않았다(`final_improved.ipynb`의 Part B).

## 한계

- 입력 영상의 비트레이트를 알아야 한다.
- BKRS 가중치와 원래 YOLO26s 가중치를 모두 저장해야 한다.
- Xiph 검증 데이터는 의사 정답이며 시퀀스가 2개이다.
- JobFair의 1000~4000 kbps에서는 AP 하락(−0.41~−0.72%p)이 남아 있다.
- 평가 데이터는 이 평가가 8번째 사용, JobFair는 2번째 사용이다.

## 파일

| 파일 | 내용 |
|---|---|
| `final_improved.ipynb` | 최종 평가. Part A: 평가 데이터·JobFair, Part B: TSBOW |
| `alpha_select_v17_stmarc.ipynb` | α 선택 1차 (St-Marc, 사용하지 않음) |
| `alpha_select_v18_xiph.ipynb` | α 선택 2차 (Xiph, 최종) |
| `results/v17/`, `results/v18/` | α별 검증 결과와 선택 결과 (`v18_choice.json`) |

Kaggle Input: `final_improved.ipynb`는 `module/BKRS_final.ipynb`의 결과(`fcb-v13-runs`), α 선택 노트북은 HighwayDrive 제외 가중치(`fcb-v14-runs`)를 붙인다. TSBOW(Part B)는 `tsbow-data-prep` 출력 또는 Add-ons → Secrets의 `HF_TOKEN`이 필요하다.
