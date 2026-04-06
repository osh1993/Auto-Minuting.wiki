# 버전 히스토리

## v8.0 — 다중 파일 합치기
**출시일**: 2026-04-06
**다운로드**: [AutoMinuting-v8.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v8.0/AutoMinuting-v8.0-release.apk)

- 삼성 녹음앱에서 여러 M4A 파일을 다중 선택 공유 → 자동으로 하나의 파일로 합쳐서 전사 시작 (MediaMuxer, 재인코딩 없음)
- 합쳐진 파일이 Groq 25MB 제한 초과 시 "전사 엔진 변경 필요" 알림 표시

---

## v7.0 — Google Drive 연동
**출시일**: 2026-04-05
**다운로드**: [AutoMinuting-v7.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v7.0/AutoMinuting-v7.0-release.apk)

- Google Drive 연동 — 회의록 생성 완료 시 Drive에 Markdown 파일 자동 업로드
- Drive 폴더 ID 설정 — 특정 폴더 지정 가능
- 회의록 편집 기능 — 생성된 회의록 내용 직접 수정
- API 사용량 대시보드 — STT/회의록 엔진별 누적 사용 횟수, Gemini Free 쿼터 경고 배너
- 설정 UI 재구성 — Google 계정 / STT / 회의록 / Drive 섹션 분리

---

## v6.0 — 멀티 STT/회의록 엔진 확장
**출시일**: 2026-04-01
**다운로드**: [AutoMinuting-v6.0-release.apk](https://github.com/osh1993/Auto-Minuting/releases/download/v6.0/AutoMinuting-v6.0-release.apk)

- 신규 STT 엔진: Groq Whisper, Deepgram Nova-3, Naver CLOVA Speech
- 신규 회의록 엔진: Deepgram Audio Intelligence, Naver CLOVA Summary
- 설정 화면에서 STT / 회의록 엔진 독립 선택
- Groq / Deepgram / Naver API 키 입력 UI 추가
- Gemini API 키 APK 내장 제거 (보안 강화)
- APK 파일명 버전 번호 포함

---

## v5.x — 회의록 자동 생성 / NotebookLM 연동

- Gemini API 기반 회의록 자동 생성
- NotebookLM MCP 서버 연동
- Google OAuth 인증
- 전사·회의록 독립 구조 도입 (전사 삭제 시 회의록 보존)

---

## v2.0 — 실동작 파이프라인

- 실동작 STT 파이프라인 완성
- BLE 연결 안정화
- 회의 목록 / 상세 UI

---

## v1.0 — 기초 파이프라인

- Plaud 녹음기 BLE 연결
- 음성 파일 수신 및 로컬 저장
- 기본 UI 구성
