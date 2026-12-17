# 00 데이터셋 구축

압축 강도의 영향만 보려면 **압축되지 않은 원본과 탐지 라벨이 함께 있는 영상**이 필요하다. UVG-VCM 4K 원본을 CCTV 규격(720p·30fps)의 무손실 기준 영상으로 바꾼 뒤 비트레이트별로 압축했다.

```text
UVG-VCM 4K·60fps → 짝수 프레임(30fps) → 1280×720 무손실 기준 영상 → 비트레이트별 H.264 압축
```

## 노트북

| 노트북 | 내용 | 설정 | Output |
|---|---|---|---|
| [01_uvg_build_dataset](01_uvg_build_dataset.ipynb) | 원본을 저장하지 않고 받으면서 바로 기준 영상으로 변환. H.264 2-pass(medium, GOP 250) 4000/2000/1000/500kbps 압축. 원본 라벨 저장 | Internet On, CPU, ffmpeg | `uvg_cctv/{seq}/ref_720p30.mkv`, `h264_{k}k.mp4`, `ann_raw.json`, `done.json`, `first.png`/`last.png`, `meta.csv`, `contact_sheet.png` |
| [02_uvg_label_inspect](02_uvg_label_inspect.ipynb) | `ann_raw.json` 구조 확인, 첫 프레임에 박스를 그려 좌표 해석 확인 | Input: `uvg_cctv` | `overlay_{seq}_key{k}.png` |
| [03_uvg_rest_seq_encode](03_uvg_rest_seq_encode.ipynb) | A-3에 없던 6개 시퀀스를 A-3과 같은 명령으로 압축(4000–125kbps, 2-pass 500) + 720p GT + YOLO26s 예측. `ONLY_REST = False`면 12개 전체 | Input: `uvg_cctv`, GPU T4, Ultralytics 8.4.165 | `bdata/{seq}/cctv_{k}k.mp4`, `bdata/{seq}/2pass_500k.mp4`, `bdata/gt/`, `bdata/pred/`, `bitrate.csv` |

01의 2-pass 압축본은 A-1에서만 썼다. 이후 실험은 A-3과 03의 CCTV형 압축본을 사용한다.

## 시퀀스 (12개)

| 용도 | 시퀀스 |
|---|---|
| 사전실험 A·B (6개) | HighwayView, CampusView, JobFair, VolleyballGame, FloorballGame, FloorballTrain |
| 03에서 추가 압축 (6개) | HighwayDrive, WinterDrive, TrafficLights, OfficeWalk, SpotRobot, BoatReverse |

추가한 6개는 이후 최종 모듈(BKRS)의 학습 데이터로 쓰였다.

**라벨 대응:** 원본 라벨 키는 1부터 시작한다. 기준 영상의 `i`번 프레임은 원본 `2i`번 프레임이므로 라벨 키는 `2i+1`이다.

## 03 시퀀스별 GT (720p, 실행 로그)

| 시퀀스 | 프레임 | 전체 박스 | 작은 객체 | CCTV 클래스 박스 | CCTV 작은 객체 |
|---|---:|---:|---:|---:|---:|
| HighwayDrive | 300 | 2,695 | 1,493 | 2,695 | 1,493 |
| WinterDrive | 300 | 2,311 | 950 | 2,311 | 950 |
| TrafficLights | 300 | 6,219 | 4,187 | 2,325 | 765 |
| SpotRobot | 300 | 3,567 | 890 | 339 | 0 |
| OfficeWalk | 300 | 4,065 | 238 | 0 | 0 |
| BoatReverse | 150 | 943 | 146 | 0 | 0 |

CCTV 클래스: person, bicycle, car, motorcycle, bus, truck

## 참고

- 저장소의 노트북에는 실행 출력이 없다. 위 표는 Kaggle 실행 로그에서 옮긴 값이다.
- 영상은 용량 때문에 저장소에 포함하지 않는다. 01과 03을 실행하면 다시 만들 수 있다.
