# 사전실험 A: 비트레이트별 작은 객체 탐지 성능

**질문:** 압축이 강해지면 탐지 성능은 얼마나 떨어지고, 어떤 크기의 객체가 가장 큰 영향을 받나?

**답:** 작은 객체가 먼저, 가장 크게 떨어진다. 큰 객체는 250kbps에서도 거의 그대로다.

## 노트북

인코딩 설정을 실제 CCTV에 가깝게 바꾸며 세 번 실험했다. **이후 실험의 기준은 A-3이다.**

| 노트북 | 차수 | 인코딩 | 비트레이트 (kbps) | Output |
|---|---|---|---|---|
| [A1_uvg_eval_yolo](A1_uvg_eval_yolo.ipynb) | A-1 | 2-pass, medium, GOP 250 (`01_uvg_build_dataset` 압축본) | 4000 / 2000 / 1000 / 500 | `results_all.csv`, `results_bitrate.csv`, `gt_{seq}_720p30.json`, `pred_{seq}_{level}.json`, `overlay_{seq}.png` |
| [A2_uvg_eval2_cctv_encode](A2_uvg_eval2_cctv_encode.ipynb) | A-2 | CCTV형 1-pass CBR, veryfast, zerolatency, GOP 250 | 4000 ~ 125 + 2-pass 500 (A-1 압축본) | `results2_all.csv`, `results2_bitrate.csv`, `cctv_enc/` |
| [A3_uvg_eval3_gop60](A3_uvg_eval3_gop60.ipynb) | A-3 (최종) | CCTV형 1-pass CBR, veryfast, zerolatency, GOP 60 | 4000 ~ 125 + 2-pass 500 (GOP 60 재인코딩) | `results3_all.csv`, `results3_bitrate.csv`, `cctv_gop60/` |

## A-3 결과

HighwayView + CampusView의 CCTV 클래스, 입력 640. 공은 Volleyball·Floorball 3개 시퀀스다.

| 비트레이트 | CCTV AP | **APₛ** | APₘ | APₗ | **APₛ 원본 대비** | 공 AP |
|---|---:|---:|---:|---:|---:|---:|
| 원본 | 48.42 | 22.40 | 53.03 | 75.29 | 100.0% | 12.07 |
| 4000kbps | 47.80 | 19.25 | 52.78 | 77.76 | 85.9% | 11.26 |
| 2000kbps | 47.45 | 19.40 | 51.65 | 78.56 | 86.6% | 10.93 |
| 1000kbps | 46.56 | 17.90 | 51.71 | 79.93 | 79.9% | 10.61 |
| **500kbps** | 44.82 | **16.41** | 50.63 | 75.49 | **73.3%** | 9.47 |
| **250kbps** | 36.78 | **8.43** | 44.43 | 75.53 | **37.6%** | 5.55 |

- 작은 객체는 4000kbps에서도 원본의 85.9%로 떨어졌다.
- 500kbps에서 250kbps로 갈 때 하락 폭이 가장 컸다.
- 실제 CCTV 운용 수준(제조사 720p 녹화 기준 400kbps)이 이 두 단계 사이에 있어, 500kbps를 주 조건, 250kbps를 보조 조건으로 정했다.

## 평가 조건

- Ultralytics 8.4.165, YOLO26s, `imgsz=640`, `conf=0.001`, `max_det=300`, pycocotools
- 입력: ffmpeg로 추출한 PNG 프레임 → Ultralytics 내부 리사이즈
- 평가 시퀀스: HighwayView, CampusView, JobFair, VolleyballGame, FloorballGame, FloorballTrain
- 묶음: Highway+Campus CCTV 클래스 / Volleyball+Floorball 2개 sports ball / 고정 시점 5개 (참고)
- CCTV 클래스: person, bicycle, car, motorcycle, bus, truck

## A-3 인코딩 명령

```bash
ffmpeg -i ref_720p30.mkv -c:v libx264 -preset veryfast -tune zerolatency -profile:v high -pix_fmt yuv420p \
  -b:v {k}k -maxrate {k}k -bufsize {k}k -g 60 -keyint_min 60 -sc_threshold 0 -an
```

## 참고

저장소의 노트북에는 실행 출력이 없다. 위 결과 표는 최종보고서 표 2의 수치다. A-1, A-2와 125kbps 결과는 저장소에 남아 있지 않다.
