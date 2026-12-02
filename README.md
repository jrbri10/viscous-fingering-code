# Hele-Shaw 셀 안 불투과성 장애물과 점성 손가락의 비대칭 성장

방사형 Hele-Shaw 셀에서 물이 식용유를 밀어낼 때 생기는 점성 손가락(viscous fingering)이
원형 장애물 하나 때문에 방향에 따라 어떻게 다르게 자라는지 분석한 과제연구의 코드입니다.
보고서의 「보충 자료」에 실린 코드와 같습니다. 각 압축 파일을 내려받아 풀어서 쓰세요.

| 파일 | 내용 | 보고서 |
|---|---|---|
| `viscous_finger_simulation.zip` | 레벨셋 시뮬레이터(engine.js), 일괄 계산(run_batch.js), 결과 분석(analyze.py), 화면용 변수 계산(analysis.js) | 1~4번 |
| `pump_arduino_code.zip` | 일정한 유량으로 물을 넣는 시린지 펌프 Arduino 코드 (ULN2003 + 28BYJ-48) | 5번 |
| `video_analysis.zip` | 실험 영상에서 구역별 r_tip, R_f, 주름 정도를 구하는 영상 분석 프로그램 v2.23 | 6~9번 |

## 구역과 변수

주입구를 중심으로 90°씩 네 구역(장애물 쪽, 옆1, 반대쪽, 옆2)으로 나누고, 0° = 장애물 방향입니다.
시뮬레이터와 영상 분석 프로그램은 같은 정의를 씁니다.

- `r_tip`: 구역 안에서 주입구로부터 가장 먼 물까지의 거리
- `R_f = r_tip − R_i`: 손가락 구간의 길이 (R_i = 그 구역에서 가장 깊은 골)
- 주름 정도: 구역의 계면 길이 ÷ (R_eq·π/2)
- `E`: 같은 시각·같은 구역의 대조군 평균으로 r_tip을 나눈 값 − 1
- `S`: 반대쪽과 장애물 쪽의 E 차이로 만든 방향 비대칭
- `S_geo`: 장애물이 그림자만 가린다고 할 때의 S (`S − S_geo`가 그림자 밖의 효과)

## 시뮬레이터 (`viscous_finger_simulation.zip`)

Node.js(18 이상)와 Python 3.9 이상(numpy, matplotlib)이 필요합니다.
압축을 푼 폴더(`engine.js`가 있는 곳)에서 터미널을 열고 실행합니다.

```bash
node run_batch.js --reps 50                                # 대조군 + d = 20~60 mm, 조건당 50회 -> results/sim_runs.json
python analyze.py --input results/sim_runs.json --req 26   # 표(CSV)와 그림(PNG)을 results/분석_R26/ 에 저장
```

`run_batch.js`의 기본값(장애물 반지름 10 mm, Γ = 0.2 mm, 판 간격 불균일 0.3, R_eq 34 mm까지)이
보고서의 계산 조건입니다. `analysis.js`는 브라우저 화면용 파일이며 화면 파일(index.html 등)은 싣지 않았습니다.

## 시린지 펌프 (`pump_arduino_code.zip`)

압축 안의 `syringe_pump_uln2003.ino`를 Arduino에 올립니다. 배선은 ULN2003 보드의 IN1~IN4를 D8~D11에 연결하고,
보드 전원은 5 V, GND는 Arduino와 같이 씁니다. 시리얼 모니터는 115200 baud, 줄 끝 Newline입니다.

| 명령 | 동작 |
|---|---|
| `q 1.5` | 유량 설정 (mL/min) |
| `s` / `x` | 주입 시작 / 정지 |
| `z` | 스텝 카운터를 0으로 |
| `t`, `c 17.7` | 보정: 50000스텝을 밀어 받은 물의 무게(g)를 `c`로 입력하면 1스텝의 부피를 계산해 저장 |
| `r` | 저장한 보정값 지우기 |
| `p 20` / `f 20` / `g 20` | 피스톤 20 mm를 천천히 당기기 / 빠르게 당기기 / 빠르게 밀기 |

## 영상 분석 프로그램 (`video_analysis.zip`)

Python 3.9 이상이 필요합니다. 압축을 푼 폴더(`fingering.py`가 있는 곳)에서 터미널을 열고 실행합니다.

```bash
pip install -r requirements.txt
python fingering.py setup 영상.mp4      # 카메라 위치가 바뀔 때마다 한 번: 눈금자, 셀 영역, 주입구 클릭
python fingering.py auto 영상.mp4       # 영상만 주면 시각을 알아서 정해 분석
```

- 영상 파일 이름: 대조군 `ctrl_r1.mp4`, 장애물이 있으면 `d30_r1.mp4` (d = 주입구에서 장애물 중심까지의 거리 mm)
- Windows에서는 `영상분석_실행.bat` 위에 영상 파일을 끌어다 놓아도 됩니다.
- 결과는 `results/` 폴더에 저장됩니다. 같은 실험 세트는 같은 폴더에 넣어야 서로 비교됩니다.
- 명령은 `setup`, `auto`, `check`, `analyze`, `summary`, `color`, `exclude`이며, 자세한 설명은 압축 안의 `README_상세설명.md`에 있습니다.
