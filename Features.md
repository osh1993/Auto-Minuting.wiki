# 기능 설명

## STT 엔진

설정 화면에서 음성→텍스트 변환에 사용할 엔진을 선택할 수 있습니다.

| 엔진 | 언어 | 무료 티어 | API 키 입력 위치 |
|------|------|-----------|-----------------|
| **Gemini Flash** | 다국어 | 있음 (RPM 제한) | 설정 → Gemini API 키 |
| **Groq Whisper** | 다국어 | 있음 | 설정 → Groq API 키 |
| **Deepgram Nova-3** | 다국어 | 있음 ($200 크레딧) | 설정 → Deepgram API 키 |
| **Naver CLOVA Speech** | 한국어 특화 | 유료 | 설정 → Naver API 키 + Invoke URL |

## 회의록 생성 엔진

전사된 텍스트로 회의록을 생성하는 엔진을 선택할 수 있습니다.

| 엔진 | 지원 언어 | 출력 형식 | API 키 |
|------|-----------|-----------|--------|
| **Gemini Flash** | 다국어 | 구조화된 Markdown 회의록 | Gemini API 키 |
| **Deepgram Intelligence** | **영어만** | 텍스트 요약 | Deepgram API 키 |
| **Naver CLOVA Summary** | 한국어 | 텍스트 요약 | Naver Client ID/Secret |

## 텍스트 파일 공유 수신

다른 앱에서 텍스트 파일을 공유하면:
- 파일의 **원본 파일명**이 전사 카드 제목으로 저장
- 단일 파일 / 다중 파일 모두 지원

## API 키 보안

모든 API 키는 Android **EncryptedSharedPreferences**에 암호화 저장됩니다.
APK 파일에는 키가 포함되지 않습니다.
