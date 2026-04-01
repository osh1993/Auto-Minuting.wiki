# APK 다운로드

Android 기기에 직접 설치할 수 있는 APK 파일 목록입니다.

## 설치 방법

1. 아래 표에서 원하는 버전의 APK 링크 클릭
2. Android 기기에서 **설정 → 보안 → 출처를 알 수 없는 앱 허용** 활성화
3. 다운로드한 `.apk` 파일 실행하여 설치

> **요구 사항**: Android 12 (API 31) 이상 / Samsung Galaxy 기기 권장

---

## 버전별 다운로드

| 버전 | 출시일 | 주요 변경 | 파일 크기 | 다운로드 |
|------|--------|-----------|-----------|----------|
| **v6.0** | 2026-04-01 | 멀티 STT/회의록 엔진, Gemini API 키 보안 강화 | ~60 MB | [AutoMinuting-v6.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v6.0/AutoMinuting-v6.0-release.apk) |

---

## 버전별 상세 릴리스 노트

### v6.0 — 멀티 STT/회의록 엔진 확장

**출시일**: 2026-04-01  
**릴리스 페이지**: [github.com/osh1993/Auto-Minuting/releases/tag/v6.0](https://github.com/osh1993/Auto-Minuting/releases/tag/v6.0)

**신규 STT 엔진**
- Groq Whisper — 빠른 클라우드 STT
- Deepgram Nova-3 — 고정밀 클라우드 STT
- Naver CLOVA Speech — 한국어 특화 STT

**신규 회의록 생성 엔진**
- Deepgram Audio Intelligence — 텍스트 분석 기반 (영어)
- Naver CLOVA Summary — 한국어 요약

**기타**
- 설정 화면에서 STT / 회의록 엔진 독립 선택 가능
- Groq / Deepgram / Naver API 키 입력 UI 추가
- Gemini API 키 APK 내장 제거 (보안 강화)
- APK 파일명에 버전 번호 포함 (`AutoMinuting-vX.X-release.apk`)
