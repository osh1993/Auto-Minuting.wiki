# 빠른 시작 — 5분 안에 첫 회의록 만들기

v8.0 기준

---

## Step 1 — APK 설치

1. [APK 다운로드](APK-Downloads) 페이지에서 `AutoMinuting-v8.0-release.apk` 다운로드
2. `설정` → `생체 인식 및 보안` → `출처를 알 수 없는 앱 설치` → APK 전달 앱 → **허용**
3. 파일 관리자에서 APK 탭 → **설치**

> 이전 버전이 설치된 경우 먼저 삭제 후 설치하세요 (debug↔release 서명 차이로 덮어쓰기 불가)

---

## Step 2 — STT 엔진 선택 및 API 키 설정

`설정` 탭 → "STT 엔진" 에서 선택 후 해당 API 키 입력

| 엔진 | 특징 | 필요한 것 |
|------|------|-----------|
| **Groq Whisper** (추천) | 빠름, 무료 | Groq API 키 (25MB 제한) |
| **Gemini Flash** | 한국어 우수 | Google 계정 또는 API 키 |
| **Whisper 온디바이스** | 오프라인, 무제한 | 500MB 모델 다운로드 |
| Deepgram Nova-3 | 고정밀 | Deepgram API 키 |
| Naver CLOVA Speech | 한국어 특화 | Naver API 키 |

### Groq API 키 발급

1. [console.groq.com](https://console.groq.com) → API Keys → Create
2. `설정` → "Groq API 키" 입력 → 저장

### Gemini (API 키)

1. [aistudio.google.com](https://aistudio.google.com) → "Get API key" → 키 복사
2. `설정` → 인증 방식 "API 키" 선택 → "Gemini API 키" 입력 → 저장

### Gemini (Google 계정 OAuth)

1. `설정` → 인증 방식 "Google 계정 (OAuth)" 선택
2. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials에서 **웹 애플리케이션** 타입 OAuth Client ID 복사
3. "Google OAuth Web Client ID" 입력 → 저장
4. "Google 계정으로 로그인" 탭

> 로그인 오류가 발생하면 [기능 설명 → 문제 해결](Features#문제-해결) 참조

---

## Step 3 — 파일 가져오기

### 음성 파일 (단일)

- **삼성 녹음앱**: 파일 하나 선택 → 공유 → **Auto Minuting**
- **URL 입력**: `대시보드` → URL 필드에 음성 파일 주소 붙여넣기
- **Plaud 링크**: 카카오톡 등에서 web.plaud.ai 링크 공유 → **Auto Minuting**

### 음성 파일 (여러 개 동시 — v8.0 신기능)

- 삼성 녹음앱에서 **여러 파일 다중 선택** → 공유 → **Auto Minuting**
- 자동으로 하나의 파일로 합쳐진 후 전사 시작

### 전사 텍스트 (STT 없이 바로 회의록)

- `.txt` 파일 공유 → **Auto Minuting**
- 메모·브라우저에서 텍스트 선택 후 공유 → **Auto Minuting**

---

## Step 4 — 전사 확인

`전사` 탭 → 진행 중인 파일 확인 (배지로 상태 표시)

완료되면 알림이 옵니다 (`설정 → 앱 → Auto Minuting → 알림 → 허용` 필요)

---

## Step 5 — 회의록 생성

### 자동 모드

`설정` → "자동 회의록 생성" ON → 전사 완료 즉시 자동 생성

### 수동 모드

전사 카드의 **⋮ 메뉴** → **회의록 작성** → 프롬프트 선택 → 생성

---

## Step 6 — 결과 확인

`회의록` 탭 → 카드 탭 → Markdown 회의록 전문 확인

- **편집**: 카드 ⋮ 메뉴 → **편집**
- **공유**: 카드 ⋮ 메뉴 → **공유**
- **Drive 저장**: `설정` → Google Drive 연결 → Drive 자동 업로드 ON

---

## 핵심 팁

| 상황 | 해결 |
|------|------|
| 전사가 너무 느림 | 설정 → Groq 또는 Gemini STT로 변경 |
| 인터넷 없이 전사 | Whisper 모델 다운로드 후 온디바이스 전사 |
| 여러 녹음 파일 한 번에 | 삼성 녹음앱에서 다중 선택 공유 (v8.0) |
| Groq 파일 크기 초과 | 설정 → STT 엔진을 Gemini 또는 Whisper로 변경 |
| 같은 녹음으로 다른 형식 | ⋮ 메뉴 → "추가 생성" (기존 보존) |
| API 쿼터 초과 | 대시보드 쿼터 위젯 확인, 내일 자동 초기화 |
| 회의록 Drive 자동 저장 | 설정 → Google Drive 연결 → 자동 업로드 ON |

---

*설치, 설정, 기능, 문제 해결 전체 내용은 [상세 매뉴얼](Manual)을 참조하세요.*
