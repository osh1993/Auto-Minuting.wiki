# APK 다운로드

Android 기기에 직접 설치할 수 있는 APK 파일 목록입니다.

## 설치 방법

1. 아래 표에서 원하는 버전의 APK 링크 클릭
2. Android 기기에서 `설정` → `생체 인식 및 보안` → `출처를 알 수 없는 앱 설치` → APK 전달 앱 → **허용**
3. 다운로드한 `.apk` 파일 탭하여 설치

> **요구 사항**: Android 12 (API 31) 이상 / Samsung Galaxy 기기 권장

---

## 버전별 다운로드

| 버전 | 출시일 | 주요 변경 | 다운로드 |
|------|--------|-----------|----------|
| **v8.0** | 2026-04-06 | 다중 M4A 파일 자동 합치기, Groq 크기 초과 안내 알림 | [AutoMinuting-v8.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v8.0/AutoMinuting-v8.0-release.apk) |
| **v7.0** | 2026-04-05 | Google Drive 연동, 회의록 편집, API 사용량 대시보드 | [AutoMinuting-v7.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v7.0/AutoMinuting-v7.0-release.apk) |
| **v6.0** | 2026-04-01 | 멀티 STT/회의록 엔진, Gemini API 키 보안 강화 | [AutoMinuting-v6.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v6.0/AutoMinuting-v6.0-release.apk) |

전체 릴리스 목록 → [GitHub Releases](https://github.com/osh1993/Auto-Minuting/releases)

---

## 버전별 릴리스 노트

### v8.0 — 다중 파일 합치기

**출시일**: 2026-04-06

- 삼성 녹음앱에서 여러 M4A 파일 다중 선택 공유 → 자동으로 하나로 합쳐서 전사 (재인코딩 없음)
- Groq 엔진 사용 시 합쳐진 파일이 25MB 초과하면 엔진 변경 안내 알림 표시

---

### v7.0 — Google Drive 연동

**출시일**: 2026-04-05

- Google Drive 연동 — 회의록 생성 완료 시 Drive 자동 업로드
- 회의록 편집 기능 — 생성된 회의록 직접 수정 가능
- API 사용량 대시보드 — 엔진별 사용 횟수 및 Gemini 쿼터 모니터링
- 설정 UI 재구성

---

### v6.0 — 멀티 STT/회의록 엔진 확장

**출시일**: 2026-04-01

- 신규 STT 엔진: Groq Whisper, Deepgram Nova-3, Naver CLOVA Speech
- 신규 회의록 엔진: Deepgram Audio Intelligence, Naver CLOVA Summary
- 설정 화면에서 STT / 회의록 엔진 독립 선택
- Gemini API 키 APK 내장 제거 (보안 강화)

---

### v5.x — 회의록 자동 생성

- Gemini API 기반 회의록 자동 생성
- 전사·회의록 독립 구조 도입

---

### v2.0 — 실동작 파이프라인

- 실동작 STT 파이프라인 완성
- BLE 연결 안정화

---

### v1.0 — 기초 파이프라인

- Plaud 녹음기 BLE 연결
- 음성 파일 수신 및 로컬 저장
