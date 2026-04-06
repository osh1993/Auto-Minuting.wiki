# 상세 사용자 매뉴얼

**버전**: v8.0  
**대상 기기**: 삼성 갤럭시 스마트폰 (Android 12 이상)

---

## 목차

1. [앱 소개](#1-앱-소개)
2. [설치 방법](#2-설치-방법-비스토어-배포)
3. [초기 설정](#3-초기-설정)
4. [주요 기능](#4-주요-기능)
5. [파이프라인 상세](#5-파이프라인-상세)
6. [설정 화면 안내](#6-설정-화면-안내)
7. [문제 해결](#7-문제-해결)

---

## 1. 앱 소개

Auto Minuting은 Plaud 녹음기에서 녹음한 음성 파일을 받아 자동으로 회의록을 만들어주는 Android 앱입니다.

**전체 흐름:**

```
Plaud 녹음기 / 삼성 녹음앱 → (공유) → Auto Minuting → STT 전사 → AI → 회의록
```

**STT 엔진 5종 (설정에서 선택):**
- **Whisper 온디바이스**: 오프라인 동작, 무제한, 느림 (~500MB 모델 다운로드 필요)
- **Gemini Flash**: Google 클라우드, 한국어 지원, 빠름
- **Groq Whisper**: 빠른 클라우드 처리 (25MB 파일 제한)
- **Deepgram Nova-3**: 고정밀 인식
- **Naver CLOVA Speech**: 한국어 특화

**회의록 엔진 3종 (설정에서 선택):**
- **Gemini Flash**: 구조화된 Markdown 회의록
- **Deepgram Intelligence**: 텍스트 분석 기반 (영어 지원)
- **Naver CLOVA Summary**: 한국어 요약

---

## 2. 설치 방법 (비스토어 배포)

앱이 Google Play Store에 등록되어 있지 않으므로 APK 파일을 직접 설치합니다 (사이드로딩).

### 2.1 APK 파일 다운로드

[APK 다운로드](APK-Downloads) 페이지에서 최신 APK를 다운로드합니다.

### 2.2 APK 파일 전달 방법

**방법 A — Google Drive / OneDrive로 전달**
1. APK 파일을 클라우드 드라이브에 업로드
2. 기기에서 드라이브 앱을 열어 APK 파일 다운로드
3. 다운로드 완료 후 탭하여 설치 시작

**방법 B — USB 케이블로 직접 전달**
1. USB 케이블로 PC와 기기 연결
2. 기기에서 "파일 전송(MTP)" 모드 선택
3. APK 파일을 기기의 Download 폴더에 복사
4. 기기 파일 관리자 앱에서 APK 파일 탭하여 설치

**방법 C — ADB로 직접 설치 (개발자용)**
```bash
adb install AutoMinuting-v8.0-release.apk
```

### 2.3 "출처를 알 수 없는 앱" 허용

**Android 12 이상 (삼성 갤럭시 기준):**
1. `설정` → `생체 인식 및 보안` → `출처를 알 수 없는 앱 설치`
2. APK를 다운로드한 앱(예: Chrome, 파일 관리자) 선택
3. "이 출처의 앱 허용" 토글 ON

> **보안 주의**: 설치 완료 후 해당 토글을 다시 OFF로 되돌리는 것을 권장합니다.

### 2.4 설치 진행

1. APK 파일을 탭하면 설치 화면이 나타납니다
2. "설치" 버튼을 탭합니다
3. "Play Protect 경고"가 나타나면 "설치" 탭 (개인 개발 앱이라 Play 검증 미통과)
4. 설치 완료 후 앱 목록에서 "Auto Minuting" 확인

> **이전 버전(debug 빌드)이 설치된 경우**: release 빌드와 서명이 달라 덮어쓰기 불가. 이전 버전 삭제 후 설치하세요.

---

## 3. 초기 설정

### 3.1 STT 엔진 선택 및 API 키 설정

`설정` → "STT 엔진" 에서 사용할 전사 엔진을 선택합니다.

| 엔진 | API 키 필요 | 파일 크기 제한 | 특징 |
|------|------------|----------------|------|
| Whisper 온디바이스 | 없음 | 없음 | 오프라인, 느림 |
| Gemini Flash | Google OAuth 또는 API 키 | 없음 | 빠름, 한국어 우수 |
| Groq Whisper | Groq API 키 | **25MB** | 매우 빠름 |
| Deepgram Nova-3 | Deepgram API 키 | 없음 | 고정밀 |
| Naver CLOVA | Naver API 키 | 없음 | 한국어 특화 |

#### Gemini Flash 설정

**방법 A — Google 계정 (OAuth):**
1. `설정` → "Google 계정" 섹션에서 인증 방식 "Google 계정 (OAuth)" 선택
2. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials에서 **웹 애플리케이션 타입** OAuth Client ID 복사
3. "Google OAuth Web Client ID" 입력 후 저장
4. "Google 계정으로 로그인" 버튼 탭

**방법 B — API 키:**
1. `설정` → "Google 계정" 섹션에서 인증 방식 "API 키" 선택
2. [Google AI Studio](https://aistudio.google.com/)에서 API 키 발급
3. "Gemini API 키" 항목에 붙여넣기 후 저장

#### Groq Whisper 설정

1. [console.groq.com](https://console.groq.com)에서 API 키 발급
2. `설정` → "Groq API 키" 항목에 입력 후 저장
3. ⚠️ **파일 크기 25MB 제한** — 여러 파일을 합친 경우 초과 시 다른 엔진으로 변경 필요

#### Deepgram 설정

1. [deepgram.com](https://deepgram.com)에서 API 키 발급
2. `설정` → "Deepgram API 키" 항목에 입력 후 저장

#### Naver CLOVA 설정

1. [NAVER Cloud Platform](https://www.ncloud.com)에서 CLOVA Speech API 키 발급
2. `설정` → "Naver API 키" 항목에 입력 후 저장

#### Whisper 온디바이스 설정

1. `설정` → "Whisper 모델 다운로드" 탭
2. 약 500MB 다운로드 (Wi-Fi 권장)
3. 다운로드 완료 후 온디바이스 전사 사용 가능

### 3.2 회의록 엔진 선택

`설정` → "회의록 엔진" 에서 선택합니다.

| 엔진 | 특징 |
|------|------|
| Gemini Flash | 구조화된 Markdown 회의록, 한국어 |
| Deepgram Intelligence | 텍스트 분석 기반 (영어 지원) |
| Naver CLOVA Summary | 한국어 요약 |

### 3.3 알림 권한 허용 (Android 13 이상)

앱 첫 실행 시 알림 권한을 요청합니다. "허용"을 탭하면 전사/회의록 완료 알림을 받을 수 있습니다.

> `설정 → 앱 → Auto Minuting → 알림 → 허용`에서 언제든 활성화 가능합니다.

### 3.4 Google Drive 연동 (선택)

1. `설정` → "Google Drive" 섹션에서 "Google Drive 연결" 탭
2. Google 계정 선택 → Drive 접근 동의
3. (선택) "Drive 폴더 ID" 입력: 폴더 URL의 ID 부분 입력
4. "Drive 자동 업로드" 토글 ON

---

## 4. 주요 기능

### 4.1 음성 입력 방법

**방법 1 — URL로 음성 다운로드**

`대시보드` 탭 상단의 URL 입력 필드에 음성 파일 URL 붙여넣기 → 다운로드 버튼 탭 → 자동 전사 시작

**방법 2 — Plaud 공유 링크 수신**

다른 앱에서 web.plaud.ai 링크 공유 → "Auto Minuting" 선택 → 오디오 자동 추출 후 전사

**방법 3 — 삼성 녹음앱에서 단일 파일 공유**

녹음 파일 하나 선택 → 공유 → "Auto Minuting" → 자동 전사 시작

**방법 4 — 삼성 녹음앱에서 여러 파일 동시 공유 (v8.0)**

여러 녹음 파일 다중 선택 → 공유 → "Auto Minuting"
→ 자동으로 하나의 M4A로 합쳐진 후 전사 (첫 번째 파일명 사용)

### 4.2 전사 텍스트 직접 입력

**방법 A — 텍스트 파일 공유**: `.txt` 파일 → 공유 → "Auto Minuting"

**방법 B — 텍스트 직접 공유**: 메모·브라우저에서 텍스트 선택 → 공유 → "Auto Minuting"

**방법 C — 여러 텍스트 파일 동시 공유**: 다중 선택 → 공유 → 내용이 하나로 합쳐져 저장

### 4.3 전사 목록 (Transcripts 탭)

**카드 액션 메뉴 (⋮ 탭):**

| 액션 | 설명 |
|------|------|
| 회의록 작성 | 전사 완료 파일에서 회의록 생성 |
| 추가 생성 | 기존 회의록 보존하고 새 회의록 추가 생성 |
| 재전사 | 전사를 다시 실행 |
| 공유 | 전사 텍스트를 다른 앱으로 공유 |
| 삭제 | 전사 파일 삭제 (연결된 회의록은 보존) |

### 4.4 회의록 목록 (Minutes 탭)

**카드 액션 메뉴 (⋮ 탭):**

| 액션 | 설명 |
|------|------|
| 편집 | 회의록 내용 직접 편집 |
| 공유 | 회의록을 Markdown 형식으로 공유 |
| 삭제 | 회의록만 삭제 (전사 파일은 보존) |

### 4.5 회의록 생성 프롬프트 선택

| 템플릿 | 내용 |
|--------|------|
| 구조화된 회의록 | 안건, 논의 내용, 결정 사항, 액션 아이템 |
| 요약 회의록 | 핵심 내용만 간략하게 요약 |
| 액션 아이템 | 담당자별 할 일 목록 중심 |

`설정` → "기본 프롬프트"에서 고정하면 다이얼로그 없이 자동 생성됩니다.

### 4.6 API 사용량 대시보드

`대시보드` 탭 → STT/회의록 엔진별 누적 사용 횟수 확인, Gemini Free 티어 쿼터 90% 초과 시 경고 배너

---

## 5. 파이프라인 상세

### 5.1 완전 자동 모드

`설정` → "자동 회의록 생성" ON

```
음성 입력 → 전사 완료 → 회의록 자동 생성 (기본 템플릿 적용)
```

### 5.2 하이브리드 모드

`설정` → "자동 회의록 생성" OFF

```
음성 입력 → 전사 완료 → 대시보드 "회의록 생성" 버튼 → 사용자 확인 → 회의록 생성
```

### 5.3 다중 파일 합치기 (v8.0)

```
여러 파일 공유 → 자동 합치기 (MediaMuxer, 재인코딩 없음) → 단일 파일 → STT → 회의록
```

- 파일 순서: 공유 시 선택한 순서 그대로
- Groq 엔진 사용 시: 합쳐진 파일이 25MB 초과하면 엔진 변경 안내 알림

### 5.4 전사·회의록 독립 구조

- 전사 파일 삭제 → 연결된 회의록은 보존
- 같은 전사에서 회의록 재생성 → 기존 보존 + 새 회의록 추가

---

## 6. 설정 화면 안내

### Google 계정 섹션

| 항목 | 설명 |
|------|------|
| Google 계정으로 로그인 | Gemini OAuth 인증 및 Drive 연동에 사용 |
| 인증 방식 | API 키 / Google 계정 (OAuth) 선택 |
| Google OAuth Web Client ID | Google Cloud Console의 **웹 애플리케이션** 타입 Client ID |

### STT 섹션

| 항목 | 설명 |
|------|------|
| STT 엔진 | 5종 중 선택 |
| Gemini API 키 | API 키 인증 방식 사용 시 |
| Groq API 키 | Groq Whisper 사용 시 |
| Deepgram API 키 | Deepgram 사용 시 |
| Naver API 키 | Naver CLOVA 사용 시 |
| Whisper 모델 다운로드 | 온디바이스 전사용 모델 (~500MB) |

### 회의록 섹션

| 항목 | 설명 |
|------|------|
| 회의록 엔진 | 3종 중 선택 |
| 자동 회의록 생성 | ON: 전사 완료 즉시 자동 생성 / OFF: 수동 확인 |
| 기본 프롬프트 | 회의록 생성 시 기본으로 사용할 템플릿 |
| 커스텀 프롬프트 | 직접 작성한 프롬프트를 기본으로 설정 |

### Google Drive 섹션

| 항목 | 설명 |
|------|------|
| Google Drive 연결 | Drive OAuth 인증 (Google 계정 로그인 필요) |
| Drive 자동 업로드 | 회의록 생성 완료 시 Drive에 자동 저장 |
| Drive 폴더 ID | 저장할 특정 폴더 ID (미입력 시 루트에 저장) |

---

## 7. 문제 해결

### Google 계정 로그인 실패: "No credentials available"

Release APK의 서명 키(SHA-1)가 Google Cloud Console에 미등록된 경우입니다.

**해결:**
1. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials
2. Android 타입 OAuth 클라이언트에 추가
   - Package name: `com.autominuting`
   - SHA-1 (Release): `22:1C:FD:DB:E8:CE:66:B7:A0:36:23:FB:73:D8:EF:B2:2F:03:A6:76`

> Debug APK와 Release APK의 SHA-1이 다릅니다. 두 환경 모두 사용한다면 각각 등록하세요.

### Google 계정 로그인 실패: "[28444] Developer console is not set up correctly"

Web Client ID가 없거나 Android 타입 ID를 잘못 입력한 경우입니다.

**해결:**
1. [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials
2. **"웹 애플리케이션" 타입** OAuth 클라이언트의 Client ID 복사
   - 없으면: "Create Credentials" → "OAuth client ID" → Application type: **Web application**
3. 앱 `설정` → "Google OAuth Web Client ID" 입력 → "저장"
4. "Google 계정으로 로그인" 재시도

> ⚠️ `setServerClientId()`에는 반드시 **웹 애플리케이션** 타입 ID를 입력해야 합니다.

### Groq 전사 실패: 파일 크기 초과

Groq Whisper는 **25MB 파일 크기 제한**이 있습니다.

**해결:** `설정` → STT 엔진을 **Whisper 온디바이스** 또는 **Gemini Flash**로 변경

### 전사가 오래 걸리거나 완료되지 않는 경우

- **Whisper 온디바이스**: 긴 녹음 파일은 수십 분 소요. 알림 표시줄에서 진행률 확인
- **클라우드 STT**: 인터넷 연결 확인
- **앱 종료 후 재시작**: 카드 ⋮ 메뉴 → "재전사"

### 회의록 생성이 실패하는 경우

- 선택한 회의록 엔진의 API 키가 올바른지 확인
- Gemini Free 티어 일일 한도 초과 시 다음 날 자동 초기화
- 대시보드의 API 사용량 위젯에서 쿼터 상태 확인

### 알림이 표시되지 않는 경우

`설정 → 앱 → Auto Minuting → 알림 → 허용`에서 알림 권한을 활성화하세요.

### APK 설치 시 "기존 버전과 충돌" 오류

기존 앱을 완전히 삭제 후 재설치하세요. (기존 데이터 삭제됨에 주의)

### APK 설치 후 앱이 실행되지 않는 경우

Android 12 미만 기기는 지원하지 않습니다 (minSdk 31).
