# 💭 오또 (OddO)
> **하루를 말로 들려주면, 표정·목소리·말을 함께 읽어 감정을 찾아 주는 AI 감정 일기 앱**

마스코트 '오또'와 통화하듯 오늘 있었던 일을 이야기하면, 오또가 평소의 나와 비교해 감정을 분석합니다.
정리된 하루는 3인칭 숏폼 영상과 CBT 기반 상담으로 다시 보여주어, 내 감정을 한 걸음 떨어져 바라보게 돕습니다.

---

### 💡 Why We Built This

2030 세대는 MBTI 같은 성향 검사로 자신을 알고 싶어 하지만, 정작 힘든 날 내가 어떤 감정인지는 잘 알아차리지 못합니다.
국내 우울증 진료 인원은 2022년 처음으로 **100만 명**을 넘었고, 그중 **20·30대가 약 36%** 로 가장 많습니다. *(건강보험심사평가원, 2022)*

힘든 일을 혼자 계속 곱씹는 **반추(Rumination)** 는 우울을 깊게 만드는 대표적인 습관입니다.
그런데 기존 감정 기록 앱은 이모티콘을 고르거나 글을 쓰게 해서, 결국 내가 이미 아는 감정만 다시 곱씹게 됩니다.
그래서 우리는 두 가지 심리학 개념에 주목했습니다.

- **감정 명명(Affect labeling)**: 감정에 이름을 붙이는 것만으로 감정 반응이 누그러진다.
- **자기 거리두기(Self-distancing)**: 같은 기억도 제3자 시점으로 돌아보면 반추에 빠지지 않고, 덜 아프게, 더 차분하게 정리할 수 있다.

**Solution**: 감정을 고르게 하지 않고 대화에서 읽어 주고, 그 하루를 남의 하루처럼 다시 보여줍니다.

---

### 🌟 Key Features

| 기능 | 설명 |
|---|---|
| 🎯 **베이스라인 측정** | 처음 한 번 평소 표정·목소리를 재 두고, 이후 감정은 모두 "평소와의 차이(Δ)"로 판단 |
| 🎙️ **대화형 음성 일기** | 탄카츄가 육하원칙과 그때 기분을 묻고, CLOVA Speech로 받아 적어 일기로 정리 |
| 📊 **멀티모달 감정 분석** | 말(KOTE) + 표정(MediaPipe AU) + 목소리(librosa)를 결합, 말과 표정이 어긋나는 **모순**까지 감지 |
| 🎬 **3인칭 숏폼 영상** | 하루를 30초 안팎의 관찰 시점 영상으로 재구성 (Veo 3.1 Fast) |
| 💬 **CBT 상담** | 공감 → 탐색 → 거리두기 순서로 대화하고, 내일 해 볼 작은 행동 하나를 제안 |
| 🛡️ **안전 계층** | 위험 발화를 5개 축 × 3단계로 판별해 전문 기관(109 등)으로 연결, 상담 답변은 8개 규칙으로 검사 |
| 📝 **감정 리포트** | 오늘의 마음 요약, 알아차린 것, 주간 리포트 |
| 🧭 **성향 검사** | IPIP Big Five 50문항으로 상담 말투와 대화 상대를 개인화 |

---

### 🛠 Tech Stack

앱은 화면과 카메라·마이크 입력에 집중하고, 무겁거나 API 키가 필요한 일은 모두 FastAPI 서버가 맡습니다.
인증·데이터·파일은 Firebase 관리형 서비스에 맡겨, 팀은 감정 분석·상담·영상 개발에 집중했습니다.

#### **Client**
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![Riverpod](https://img.shields.io/badge/Riverpod-2D9CDB?style=for-the-badge) ![go_router](https://img.shields.io/badge/go__router-02569B?style=for-the-badge)

#### **Backend & Data**
![Python](https://img.shields.io/badge/Python_3.11-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white) ![Firestore](https://img.shields.io/badge/Cloud_Firestore-FFA000?style=for-the-badge&logo=firebase&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

#### **Emotion Analysis**
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=mediapipe&logoColor=white) ![librosa](https://img.shields.io/badge/librosa-4D4D4D?style=for-the-badge) ![KOTE](https://img.shields.io/badge/KOTE_(KcELECTRA)-FFB000?style=for-the-badge&logo=huggingface&logoColor=black) ![CLOVA Speech](https://img.shields.io/badge/CLOVA_Speech-03C75A?style=for-the-badge&logo=naver&logoColor=white)

#### **Generative AI & Media**
![OpenAI](https://img.shields.io/badge/GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white) ![Vertex AI](https://img.shields.io/badge/Vertex_AI_(Gemini·Veo·Lyria)-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![CLOVA Voice](https://img.shields.io/badge/CLOVA_Voice-03C75A?style=for-the-badge&logo=naver&logoColor=white) ![Fish Audio](https://img.shields.io/badge/Fish_Audio-1F7A8C?style=for-the-badge) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)

#### **Tools & Collaboration**
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) ![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)

---

### 👥 Team 사고뭉치

| 이름 | 담당 | 기술 설명 |
|---|---|---|
| **김다경** (팀장) | 상담 · 안전 · 리포트 | GPT-4o로 공감 → 탐색 → 거리두기 CBT 단계형 상담을 구현했습니다. 위험 발화는 상담 전에 5축 × 3단계로 판별하고, 상담 답변은 8개 규칙으로 검사합니다. 위반이 나오면 다시 생성 → 수정 → 안전 문장 순으로 처리합니다. SFT 데이터 준비와 학습 파이프라인을 만들었고, 감정 리포트 생성도 맡았습니다. |
| **박성진** | 3인칭 숏폼 영상 | 하루 일기를 3인칭 관찰 시점 영상으로 만드는 파이프라인을 맡았습니다. 순서는 GPT 스토리보드 → Veo 3.1 Fast 영상 → TTS·Lyria 배경음 → FFmpeg 합성 → WebVTT 자막입니다. 영상 생성이 오래 걸리는 점을 고려해 로딩 UX도 설계했습니다. |
| **정재영** | 대화형 일기 · 멀티모달 융합 | 탄카츄가 육하원칙으로 질문하는 대화형 일기 흐름을 만들었습니다. 답변은 CLOVA Speech로 받아 적습니다. 텍스트 감정은 KOTE(KcELECTRA)의 44개 라벨을 6가지 감정으로 묶어 분류합니다. 여기에 표정과 음성 결과를 텍스트 중심으로 합치고, 말과 표정이 어긋나는 **모순**을 찾아냅니다. |
| **차한규** | 베이스라인 · 표정/음성 분석 | 처음 한 번 사용자의 평소 표정과 목소리를 측정해 베이스라인을 저장합니다. 표정은 MediaPipe Face Landmarker로 AU 9종을, 목소리는 librosa pYIN으로 3초 단위 피치·에너지를 뽑습니다. 이후 측정값은 z-score로 바꿔 "평소와의 차이(Δ)"로 비교합니다. |

---

### 🤝 How We Work
- `main` 직접 푸시 금지 → 이슈 → 브랜치 → PR → CI(analyze · test) 통과 후 병합
- 레포 루트 `CLAUDE.md`에 구조 · 코딩 규칙 · 진행 상황을 모아, 팀원과 AI 코딩 도구가 같은 맥락으로 작업

---

### 📁 Repositories
* [🎨 Frontend (Flutter)](https://github.com/Team-SaGoMuGChi/sagomugchi-frontend)
* [⚙️ Backend (FastAPI)](https://github.com/Team-SaGoMuGChi/sagomugchi-backend)
