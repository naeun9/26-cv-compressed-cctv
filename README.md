# 압축 CCTV 영상의 소형 객체 탐지를 위한 경량 특징 보정 어댑터

**2026-2 컴퓨터비전 캡스톤디자인 · 비전있는 팀**

<br>

CCTV 영상은 저장과 전송을 위해 압축되며, 압축이 강할수록 소형 객체 탐지 성능이 먼저 크게 떨어진다.

이 저장소는 YOLO26s의 neck과 head는 그대로 두고 백본에 경량 어댑터 2개를 추가해, 압축 영상의 특징을 원본 영상의 특징에 가깝게 보정하는 방법 **BKRS**와 그 실험을 담고 있다.

<br>

---

## 주요 결과

UVG-VCM 무압축 영상을 CCTV형 H.264로 압축한 평가 데이터에서 측정하였다.

- 값: 보정 없는 YOLO26s 대비 변화량(%p), 시드 2개 평균
- `*`: 95% 신뢰구간이 0을 포함하지 않음
- `–`: 측정하지 않은 조건

<br>

**CCTV AP**

| | 원본 | 4000 | 2000 | 1000 | 500 | 250 kbps |
|---|---|---|---|---|---|---|
| BKRS | −1.79 | −0.80* | – | +0.15 | **+2.14*** | **+6.23*** |
| BKRS + 보정 강도 조절 | **0.00** | **+0.09** | +0.14 | **+0.43** | **+2.13*** | **+6.24*** |

<br>

**CCTV APs (소형 객체)**

| | 원본 | 4000 | 2000 | 1000 | 500 | 250 kbps |
|---|---|---|---|---|---|---|
| BKRS | −2.90 | −1.57* | – | −0.45 | **+0.79*** | **+1.78*** |
| BKRS + 보정 강도 조절 | **0.00** | **−0.20** | −0.02 | **−0.13** | **+0.79*** | **+1.78*** |

<br>

**요약**

- 500·250 kbps에서 AP와 소형 객체 APs가 모두 높아졌다.

- BKRS는 원본과 약한 압축에서 성능이 낮아졌다.
  보정 강도 조절은 재학습 없이 비트레이트에 따라 보정 강도를 줄여 이 하락을 줄인다.

- **JobFair** (설계에 사용하지 않은 시퀀스)
  250 kbps AP +4.44*.
  보정 강도 조절 후에도 1000·2000·4000 kbps에서 AP가 각각 −0.72*, −0.41*, −0.46*%p로 하락이 남는다.

- **TSBOW** (실제 CCTV, 재학습 없이 적용, BKRS)
  AP +0.90*, APs +0.52 (신뢰구간이 0 포함).

- **추가 비용**
  파라미터 54,368개(+0.54%), GFLOPs +4.7%, T4 지연 시간 FP16 +9.6%, FP32 +14.4%.

<br>

전체 결과는 [`module/README.md`](module/README.md), 결과 CSV는 [`results/`](results/README.md)에 있다.

<br>

---

## 방법

```
압축 영상
  → YOLO26s 백본 [layer 0–2 → 어댑터 A → layer 3–4 → 어댑터 B → layer 5–10]
  → neck · head (고정)
  → 탐지 결과
```

<br>

| 항목 | 내용 |
|---|---|
| 어댑터 | 1×1 conv + GroupNorm + SiLU → 팽창 depthwise 블록 2개 → 0으로 초기화한 1×1 conv. 출력은 X + A(X) |
| 학습 대상 | 어댑터와 백본 layer 0–6. 나머지는 고정 |
| 학습 목표 | 같은 프레임의 원본 영상을 입력한 보정 없는 YOLO26s의 특징 |
| 손실 | P3·P4·P5 특징 오차 + 소형 객체 영역 오차 + 원본 입력 유지 손실 |
| 학습 데이터 | UVG-VCM 6개 시퀀스 + Urban Tracker 3개 시퀀스, 3,278장 |

<br>

---

## 저장소 구조

| 폴더 | 내용 |
|---|---|
| [`preliminary_experiment/`](preliminary_experiment/README.md) | 사전 실험: 데이터셋 구축, 비트레이트별 성능 하락, 주파수·특징 분석 |
| [`module/`](module/README.md) | 최종 모델 `BKRS_final.ipynb`, 보정 강도 조절 `final_improved/`, 팀원별 개발 실험 |
| [`evaluation/`](evaluation/README.md) | 최종 모델 평가: 원본, 지연 시간, RF-DETR 비교, JobFair, TSBOW |
| [`results/`](results/README.md) | 보고서 표별 결과 CSV |
| [`archive/`](archive/README.md) | 보고서에 사용하지 않은 참고 실험 |

<br>

---

## 실행

모든 노트북은 Kaggle(NVIDIA T4)에서 실행하였다.

1. `pip install ultralytics==8.4.165`

2. `preliminary_experiment/00_dataset_build/`로 평가 데이터를 만든다.

3. `module/BKRS_final.ipynb`로 BKRS를 학습한다. (T4 약 4.5시간)

4. `evaluation/`의 노트북으로 평가한다.

5. `module/final_improved/final_improved.ipynb`로 보정 강도 조절 버전을 평가한다.

<br>

각 노트북에 필요한 Kaggle Input은 폴더별 README에 있다.

<br>

---

## 데이터

데이터와 영상은 저장소에 포함하지 않는다. 각 출처에서 받는다.

| 데이터 | 용도 | 출처 |
|---|---|---|
| UVG-VCM | 학습·평가 (무압축 원본 → CCTV형 H.264 압축) | https://tie-ultravideo.rd.tuni.fi/UVG-VCM |
| Urban Tracker | 학습(Rouen, Sherbrooke, René), 검증(St-Marc) | https://www.polymtl.ca/litiv/node/12 |
| TSBOW | 실제 CCTV 일반화 평가 (CC BY-NC-ND) | https://huggingface.co/datasets/SKKUAutoLab/TSBOW |
| Xiph derf | 보정 강도 조절의 검증 | https://media.xiph.org/video/derf/ |

<br>

**저장소에 포함하지 않는 것**

- 영상과 파생 영상 (`*.yuv`, `*.mkv`, `*.mp4`, `*.avi`), 추출 프레임
- 데이터셋 정답 파일
- 모델 가중치 (`*.pt`)

<br>

---

## 라이선스

코드는 MIT 라이선스이다. 탐지기 YOLO26s와 Ultralytics는 AGPL-3.0을 따른다.

<br>

---

## 인용

**Urban Tracker**

> J.-P. Jodoin, G.-A. Bilodeau, N. Saunier, "Urban Tracker: Multiple Object Tracking in Urban Mixed Traffic," IEEE Winter Conference on Applications of Computer Vision (WACV), pp. 885–892, 2014. doi:10.1109/WACV.2014.6836010

```bibtex
@inproceedings{jodoin2014urban,
  author    = {Jodoin, Jean-Philippe and Bilodeau, Guillaume-Alexandre and Saunier, Nicolas},
  title     = {Urban Tracker: Multiple Object Tracking in Urban Mixed Traffic},
  booktitle = {IEEE Winter Conference on Applications of Computer Vision (WACV)},
  pages     = {885--892},
  year      = {2014},
  doi       = {10.1109/WACV.2014.6836010}
}
```
