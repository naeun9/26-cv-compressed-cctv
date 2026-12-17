# TSBOW 확인: 실제 CCTV 압축 환경

**질문:** 우리가 만든 "CCTV형" 압축 설정이 실제 CCTV 영상과 비슷한가? TSBOW의 영상과 라벨을 평가에 바로 쓸 수 있나?

**답:** 코덱, 프로파일, 해상도는 같고 비트레이트 범위도 겹친다. 다만 라벨 번호가 영상 프레임과 맞지 않아, 평가에는 영상 대신 배포된 이미지와 라벨 쌍을 써야 한다.

## 노트북

| 노트북 | 내용 | Output |
|---|---|---|
| [T1_tsbow_encoding_probe](T1_tsbow_encoding_probe.ipynb) | 영상 20개의 인코딩 설정 확인 (ffprobe: 코덱·프로파일·해상도·fps·B프레임·GOP·비트레이트·x264 옵션). 선택 셀은 `A2_uvg_eval2_cctv_encode`의 `cctv_enc`(GOP 250)와 비교 | `tsbow_encoding.csv`, `ours_encoding.csv` |
| [T2_tsbow_val_verify](T2_tsbow_val_verify.ipynb) | `v1.1.0_camera_held_out` val 영상 40개의 특성, 라벨 번호와 영상 프레임 대응 확인. 실행 후 영상·이미지 삭제 | `num1_results/video_profile.csv`, `summary.txt`, `frame_check.csv` |

T1의 실행 출력과 CSV는 저장소에 없다. 아래는 모두 T2 결과다.

## T2 결과

| 항목 | TSBOW val 40개 | 우리 압축 설정 (A-3) |
|---|---|---|
| 코덱·해상도 | H.264 High, 1280×720 | 같음 |
| fps | 약 30: 33개, 20: 5개, 19.17·15: 각 1개 | 30 |
| 비트레이트 | 311 ~ 2,100kbps, 중앙값 1,032 | 4000 ~ 125kbps |
| GOP | 250프레임 37개, 241·90·248 각 1개 | **60프레임** |

GOP는 TSBOW와 다르다. 60프레임(2초)은 카메라의 기본 I 프레임 간격을 참고해 정했다(최종보고서 표 1).

**라벨 대응 확인:** 라벨 이미지 3,292장 중 번호가 영상 프레임 수 안에 있는 것은 76장이었다. 그중 22장을 픽셀로 비교했지만 같은 번호의 프레임과 일치한 것은 없었다.

## T2_results.zip

`num1_results/`에 위 3개 파일이 있다.

## 라이선스

TSBOW는 CC BY-NC-ND다. 영상과 이미지는 저장소에 포함하지 않는다. 실행하려면 Kaggle Secrets에 `HF_TOKEN`이 필요하며 코드에는 토큰이 없다.
