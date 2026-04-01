# 빠른 시작

## 1. APK 설치

[APK 다운로드](APK-Downloads) 페이지에서 최신 버전 APK를 다운로드하여 설치합니다.

## 2. Gemini API 키 설정 (필수)

앱 실행 후 **설정** 화면으로 이동합니다.

1. **Gemini API 키** 입력란에 키 입력
2. Google AI Studio ([aistudio.google.com](https://aistudio.google.com)) 에서 무료 키 발급 가능

## 3. STT 엔진 선택

설정 화면에서 음성 인식에 사용할 엔진을 선택합니다.

| 엔진 | API 키 필요 | 특징 |
|------|------------|------|
| Gemini Flash | Gemini API 키 | 기본값, 한국어 지원 |
| Groq Whisper | Groq API 키 | 빠른 처리 |
| Deepgram Nova-3 | Deepgram API 키 | 고정밀 |
| Naver CLOVA Speech | Naver API 키 + Invoke URL | 한국어 특화 |

## 4. 회의록 엔진 선택

설정 화면에서 회의록 생성에 사용할 엔진을 선택합니다.

| 엔진 | API 키 필요 | 특징 |
|------|------------|------|
| Gemini Flash | Gemini API 키 | 기본값, 구조화된 Markdown |
| Deepgram Intelligence | Deepgram API 키 | 영어만 지원 |
| Naver CLOVA Summary | Naver API 키 | 한국어 요약 |

## 5. 텍스트 파일 공유로 전사 등록

다른 앱에서 텍스트 파일을 공유(`공유 → Auto Minuting`)하면 파일명이 전사 카드 제목으로 저장됩니다.
