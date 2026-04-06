# Auto Minuting Wiki

> 녹음에서 회의록까지 — 원클릭 자동화 파이프라인

Plaud 녹음기 또는 삼성 녹음앱에서 음성 파일을 받아 STT로 전사하고, AI가 회의록을 자동 생성하는 Android 앱.

## 페이지 목록

- [APK 다운로드](APK-Downloads) — 버전별 APK 다운로드 링크
- [빠른 시작](Quick-Start) — 설치 및 초기 설정 가이드 (5분)
- [기능 설명](Features) — STT / 회의록 엔진 및 주요 기능
- [버전 히스토리](Version-History) — 버전별 변경 이력
- [상세 매뉴얼](Manual) — 설치, 설정, 기능, 문제 해결 전체 가이드

---

## 최신 버전: v8.0

| 버전 | 날짜 | 주요 변경 | 다운로드 |
|------|------|-----------|----------|
| **v8.0** | 2026-04-06 | 다중 M4A 파일 자동 합치기, Groq 크기 초과 안내 알림 | [AutoMinuting-v8.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v8.0/AutoMinuting-v8.0-release.apk) |
| **v7.0** | 2026-04-05 | Google Drive 연동, 회의록 편집, API 사용량 대시보드 | [AutoMinuting-v7.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v7.0/AutoMinuting-v7.0-release.apk) |
| **v6.0** | 2026-04-01 | 멀티 STT/회의록 엔진, Gemini API 키 보안 강화 | [AutoMinuting-v6.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v6.0/AutoMinuting-v6.0-release.apk) |

전체 릴리스 목록 → [GitHub Releases](https://github.com/osh1993/Auto-Minuting/releases)

---

## 전체 흐름

```
Plaud 녹음기 / 삼성 녹음앱
    ↓ 공유 (단일 또는 다중 파일)
Auto Minuting
    ↓ STT 전사 (5종 엔진 선택)
전사 텍스트
    ↓ AI 회의록 생성 (3종 엔진 선택)
Markdown 회의록 → 공유 / Google Drive 자동 저장
```

## 요구 사항

- Android 12 (API 31) 이상
- Samsung Galaxy 기기 권장
