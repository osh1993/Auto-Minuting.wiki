# 기능 설명

v8.0 기준

---

## STT 엔진 (5종)

`설정` → "STT 엔진"에서 선택합니다.

| 엔진 | 언어 | 파일 제한 | API 키 | 특징 |
|------|------|-----------|--------|------|
| **Whisper 온디바이스** | 다국어 | 없음 | 불필요 | 오프라인, ~500MB 모델 다운로드 필요 |
| **Gemini Flash** | 다국어 | 없음 | Google OAuth 또는 API 키 | 빠름, 한국어 우수 |
| **Groq Whisper** | 다국어 | **25MB** | Groq API 키 | 매우 빠름, 무료 티어 있음 |
| **Deepgram Nova-3** | 다국어 | 없음 | Deepgram API 키 | 고정밀 |
| **Naver CLOVA Speech** | 한국어 특화 | 없음 | Naver API 키 | 한국어 특화 |

---

## 회의록 생성 엔진 (3종)

`설정` → "회의록 엔진"에서 선택합니다.

| 엔진 | 지원 언어 | 출력 형식 | API 키 |
|------|-----------|-----------|--------|
| **Gemini Flash** | 다국어 | 구조화된 Markdown 회의록 | Google OAuth 또는 API 키 |
| **Deepgram Intelligence** | 영어만 | 텍스트 분석 요약 | Deepgram API 키 |
| **Naver CLOVA Summary** | 한국어 | 텍스트 요약 | Naver API 키 |

---

## 음성 입력 방법

### URL로 음성 다운로드

`대시보드` 탭 상단 URL 입력 필드에 음성 파일 URL 붙여넣기 → 다운로드 버튼 탭 → 자동 전사 시작

### Plaud 공유 링크

다른 앱에서 web.plaud.ai 링크 공유 → "Auto Minuting" 선택 → 오디오 자동 추출 후 전사

### 삼성 녹음앱 — 단일 파일

녹음 파일 선택 → 공유 → "Auto Minuting"

### 삼성 녹음앱 — 다중 파일 동시 공유 (v8.0)

여러 녹음 파일 다중 선택 → 공유 → "Auto Minuting"
→ 자동으로 하나의 M4A로 합쳐진 후 전사 (재인코딩 없음, 첫 번째 파일명 사용)

> Groq 사용 시 합쳐진 파일이 25MB 초과하면 엔진 변경 안내 알림이 표시됩니다.

---

## 전사 텍스트 직접 입력

이미 전사된 텍스트가 있으면 STT 없이 바로 회의록 생성 파이프라인에 진입할 수 있습니다.

- `.txt` 파일 공유 → "Auto Minuting"
- 메모·브라우저에서 텍스트 선택 → 공유 → "Auto Minuting"
- 여러 텍스트 파일 동시 공유 → 내용이 하나로 합쳐져 저장

---

## 회의록 생성 프롬프트 템플릿

회의록 작성 시 템플릿을 선택할 수 있습니다.

| 템플릿 | 내용 |
|--------|------|
| **구조화된 회의록** | 안건, 논의 내용, 결정 사항, 액션 아이템 |
| **요약 회의록** | 핵심 내용만 간략하게 요약 |
| **액션 아이템** | 담당자별 할 일 목록 중심 |

`설정` → "기본 프롬프트"에서 템플릿을 고정하면 다이얼로그 없이 자동 생성됩니다.

---

## 파이프라인 모드

### 완전 자동 모드

`설정` → "자동 회의록 생성" ON

```
음성 입력 → 전사 완료 → 회의록 자동 생성
```

### 하이브리드 모드

`설정` → "자동 회의록 생성" OFF

```
음성 입력 → 전사 완료 → 사용자 확인 버튼 탭 → 회의록 생성
```

---

## Google Drive 연동

`설정` → "Google Drive" 섹션

1. "Google Drive 연결" 탭 → Google 계정 선택 → Drive 접근 동의
2. (선택) "Drive 폴더 ID" 입력 — 특정 폴더에 저장하려면 폴더 URL의 ID 부분 입력
3. "Drive 자동 업로드" 토글 ON

회의록 생성 완료 시 Markdown 파일이 자동으로 Drive에 저장됩니다.

---

## API 사용량 대시보드

`대시보드` 탭에서 확인합니다.

- STT 엔진별 / 회의록 엔진별 누적 사용 횟수
- Gemini Free 티어 쿼터 사용량 및 90% 초과 시 경고 배너

---

## 전사·회의록 독립 구조

전사 파일과 회의록은 완전히 독립적으로 관리됩니다.

- 전사 파일 삭제 → 연결된 회의록은 보존
- 같은 전사에서 회의록 재생성 → 기존 회의록 보존 + 새 회의록 추가 (⋮ 메뉴 → "추가 생성")

---

## API 키 보안

모든 API 키는 Android **EncryptedSharedPreferences** (AES256)에 암호화 저장됩니다. APK 파일에는 키가 포함되지 않습니다.

---

## 문제 해결

### "No credentials available"

Release APK의 SHA-1이 Google Cloud Console에 미등록된 경우입니다.

**해결:**
1. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials
2. Android 타입 OAuth 클라이언트에 아래 정보로 항목 추가
   - Package name: `com.autominuting`
   - SHA-1 (Release): `22:1C:FD:DB:E8:CE:66:B7:A0:36:23:FB:73:D8:EF:B2:2F:03:A6:76`

### "[28444] Developer console is not set up correctly"

Web Client ID가 없거나 Android 타입 ID를 잘못 입력한 경우입니다.

**해결:**
1. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials
2. **"웹 애플리케이션" 타입** OAuth 클라이언트의 Client ID 복사
   - 없으면: "Create Credentials" → "OAuth client ID" → Application type: **Web application**
3. 앱 `설정` → "Google OAuth Web Client ID" 입력 → "저장"
4. "Google 계정으로 로그인" 재시도

> ⚠️ Android 타입 Client ID와 혼동 주의 — 반드시 **웹 애플리케이션** 타입을 입력해야 합니다.

### Groq 전사 실패 — 파일 크기 초과

Groq Whisper는 25MB 파일 크기 제한이 있습니다.

**해결:** `설정` → STT 엔진을 **Whisper 온디바이스** 또는 **Gemini Flash**로 변경

### 전사가 완료되지 않는 경우

- Whisper 온디바이스: 긴 녹음은 수십 분 소요. 알림 표시줄에서 진행률 확인
- 클라우드 STT: 인터넷 연결 확인
- 비정상 종료 후: 앱 재시작 → 카드 ⋮ 메뉴 → "재전사"

### APK 설치 시 "기존 버전과 충돌" 오류

Debug 빌드와 Release 빌드는 서명이 달라 덮어쓰기 불가합니다. 기존 앱 삭제 후 재설치하세요.
