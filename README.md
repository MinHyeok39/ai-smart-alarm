# Stop Snoring

**AI 기반 스마트 알람 앱 (앱 이름: AI 알람)**

수면 기록으로 알람 강도를 예측해 볼륨과 알람음을 조절하는 Flutter 알람 앱입니다. 취침을 시작하면 앱이 취침·기상 시각, 수면 시간, 수면 중 깨는 횟수를 서버로 보내고, 서버의 모델이 예측한 강도로 알람이 울립니다. 대학 캡스톤 디자인 프로젝트이고, 3명 팀의 팀장을 맡았습니다.

| 항목 | 내용 |
|---|---|
| 과정 | 대학 캡스톤 디자인 (2025학년도 2학기) |
| 기간 | 2025.09 – 2025.11 |
| 팀 | The frontier · 3명 |
| 역할 | 팀장 |
| 담당 | Firebase 프로젝트 연결, Firestore 저장 코드 초기 구현 |
| 팀 저장소 | [shoonkang123/Stop_Snoring](https://github.com/shoonkang123/Stop_Snoring) (`AI` 브랜치) |

<br>

## 동작 흐름

```mermaid
flowchart LR
    A["취침 시작<br/>Start 버튼"] --> B["앱: 입력값 계산<br/>취침·기상 시각<br/>수면 시간"]
    B --> C["FastAPI 서버<br/>강도 예측 요청"]
    C --> D{"개인 모델이<br/>있는가"}
    D -->|없음| E["공통 모델<br/>LightGBM"]
    D -->|있음| F["개인화 모델<br/>LSTM"]
    E --> G["알람 강도"]
    F --> G
    G --> H["Firestore에<br/>수면 기록 저장"]
    G --> I["앱: 강도에 맞는<br/>볼륨·알람음"]
    H -.->|"기록 30건마다"| J["개인 모델<br/>transfer<br/>learning"]
```

<br>

## 주요 기능

| 기능 | 내용 |
|---|---|
| 회원가입·로그인 | 아이디·이메일·비밀번호로 가입(Firebase Authentication). 로그인할 때는 아이디에 연결된 이메일을 찾아 인증 |
| 사용자 정보 | 이름, 성별, 나이, 수면 패턴(규칙적·불규칙적), 수면 중 깨는 횟수 입력 |
| 알람 관리 | 알람 추가·수정·삭제, 이름·요일·진동 설정. Firestore에 저장하고 기기 알람과 동기화 |
| 취침 시작 | 가장 가까운 알람을 기상 시각으로 잡아 입력값을 만들고, 서버에 강도 예측을 요청 |
| 강도별 알람 | 강도 1~5에 따라 볼륨(40·60·80·100%)과 알람음을 골라 전체 화면으로 울림 |
| 미루기 | 5분 뒤 다시 울림, 최대 3번. 미룰 때마다 강도가 한 단계 올라감 |
| 수면 기록 | 목표 수면 시간 설정, 요일별 수면 시간 그래프와 달성률 |
| 메뉴 | 사용자 정보, 최근 기록 7건의 평균 취침·기상 시각 |

<br>

## AI 모델

`AI/` 폴더에 예측 서버와 학습 코드가 있습니다. 취침·기상 시각과 날짜는 주기가 드러나도록 sin·cos 값으로 바꿔 feature로 씁니다.

| 구분 | 공통 모델 | 개인화 모델 |
|---|---|---|
| 구조 | LightGBM multiclass classifier | FeatureExtractor(MLP) + LSTM + FC |
| 입력 | feature 7개: 취침·기상 시각, 수면 시간, 깨는 횟수, 불규칙 수면 여부 | feature 12개: 왼쪽 7개 + 요일, 취침·기상 날짜 |
| 학습 | 공개 수면 데이터 + synthetic data 2,176행 (train 80% · test 20%) | 같은 규모의 데이터로 pretraining한 뒤 사용자 기록 30건으로 fine-tuning |
| 쓰는 때 | 개인 모델이 없는 사용자 | 개인 모델이 만들어진 사용자 (기록 30건부터) |

- **학습 데이터**: 공개 수면 데이터(약 450명)에서 feature를 뽑고, 그 평균과 공분산을 따르는 multivariate normal 분포에서 synthetic data 1,750명분(규칙적 수면 1,500 · 불규칙 수면 250)을 생성해 합쳤습니다.
- **라벨**: 수면 질 지표에 PCA를 적용한 1축 점수를 1~4 범위로 맞춰 알람 강도 라벨을 만들었습니다(불규칙 수면은 한 단계 높임). 미룬 횟수(snooze count)도 PCA 점수에 규칙을 적용해 만들고, 2회 이하면 기상 성공으로 표시했습니다.
- **Class imbalance**: 강도별 데이터 수 차이는 class weight로 보정했습니다.
- **개인화**: 사용자 기록이 30건의 배수가 될 때마다 서버가 최근 30건으로 transfer learning을 실행합니다. FeatureExtractor는 freeze하고 LSTM과 출력층만 다시 학습해 사용자별 weight 파일로 저장합니다.
- **보정**: 개인화 모델의 예측은 최근 기록 7건의 기상 성공률이 0.5보다 낮으면 한 단계 올립니다.

**서버 API** (`AI/app_server.py`)

| 경로 | 내용 |
|---|---|
| `POST /Predict` | 입력값으로 강도를 예측해 Firestore에 저장하고 `model_used`, `strength`를 반환 |
| `POST /train-personal-model` | 사용자 ID를 받아 개인 모델 학습을 직접 실행 |

<br>

## 데이터 구조 (Cloud Firestore)

```text
users_kim/{아이디}/users_info/information
  user_id, email, name, gender, age, awakenings, Irregular_flag, goal_sleep_time

users_kim/{아이디}/users_info/alarms/alarms/{알람 ID}
  hour, minute, days, label, vibrate, isEnabled

users_kim/{아이디}/Sleep_data/{날짜_시각}
  입력 feature(Bed_sin, Wake_sin, Sleep_duration …), model_used, strength, snooze_count, created_at
```

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 앱 | Flutter (Dart), alarm, Firebase Authentication, Cloud Firestore |
| 서버 | FastAPI, firebase-admin |
| 모델 | LightGBM, PyTorch (LSTM), scikit-learn, CatBoost(깨는 횟수 추정) |

<br>

## 실행 방법

앱

```bash
flutter pub get
flutterfire configure    # 본인 Firebase 프로젝트 연결 (google-services.json 생성)
flutter run              # Android 기기 또는 에뮬레이터
```

예측 서버 (저장소 루트에서)

```bash
pip install fastapi uvicorn lightgbm torch pandas numpy scikit-learn firebase-admin
uvicorn AI.app_server:app --port 8000
```

- 학습된 weight(`AI/weight_pt`), 데이터셋(`AI/csv`), Firebase 서비스 계정 키는 저장소에 올리지 않았습니다. 서버를 띄우려면 학습 코드로 weight를 만들고, 키 경로를 `AI/app_server.py`에 맞춰야 합니다.
- 앱은 예측 서버를 `http://127.0.0.1:8000`으로 호출합니다(`lib/home_page.dart`). 기기에서 실행할 때는 PC의 서버에 닿도록 주소를 바꾸거나 포트를 연결해야 합니다.

<br>

## 저장소 구조

```text
├── lib/
│   ├── main.dart                 # 앱 진입점, 알람 수신, 로그인 화면
│   ├── sign_up_page.dart         # 회원가입
│   ├── customer_page.dart        # 사용자 정보 입력
│   ├── home_page.dart            # 취침 시작, 입력값 계산, 서버 예측 요청
│   ├── alarm_page.dart           # 알람 목록·설정, 강도별 볼륨·알람음
│   ├── alarm_screen.dart         # 알람 화면 (끄기, 미루기)
│   ├── sleep_tracker_page.dart   # 수면 기록, 목표·달성률
│   ├── menu_page.dart            # 사용자 정보, 수면 패턴
│   ├── common_layout.dart        # 공통 상단·하단 레이아웃
│   ├── firestore_service.dart    # 회원 등록, 사용자 정보·알람·수면 기록 저장
│   ├── firebase_options.dart     # Firebase 연결 정보 (CLI 자동 생성)
│   └── sleep_page.dart           # 이전 수면 화면 (현재 쓰지 않음)
├── AI/
│   ├── app_server.py             # FastAPI 예측 서버
│   ├── model/
│   │   ├── lightgbm.py           # 공통 모델 학습
│   │   ├── Pretrain.py           # 개인화 모델 pretraining
│   │   └── Personalize_freeze.py # 사용자별 transfer learning
│   ├── mk_csv/                   # feature 추출, synthetic data·라벨 생성
│   └── firebase_mk.py            # CSV 수면 기록을 Firestore에 올리는 스크립트
├── assets/                       # 알람음, 아이콘
└── android/ ios/ web/ windows/
```

<br>

## 팀 구성

| 맡은 일 | 담당 |
|---|---|
| 팀장, Firebase 프로젝트 연결, Firestore 저장 코드 초기 구현 | **김민혁** |
| 앱 화면, 알람·미루기 기능, 수면 기록 화면 | 강\*\* |
| AI 모델과 예측 서버, 데이터 생성, 앱·서버 연동 | 김\*\* |

<br>

## 한계

- 학습 라벨은 실제 알람 반응이 아니라 공개 수면 데이터에 규칙을 적용해 만든 값입니다.
- 미룬 횟수와 기상 성공 여부를 수면 기록에 저장하는 부분이 앱 코드에 연결되어 있지 않습니다. 서버는 미룬 횟수를 0으로 저장하고, 미룬 횟수가 들어 있는 기록은 `AI/firebase_mk.py`로 CSV를 올려야 만들어집니다.
- 예측 서버 주소(127.0.0.1)와 Firebase 키 경로가 코드에 고정되어 있어, 실행 환경에 맞게 고쳐야 합니다.
