---
title: 수업용 AI 채팅 직접 배포하기
type: app
summary: Claude·Gemini·ChatGPT·Solar를 한 화면에서 사용하고 교사가 대화 기록을 확인하는 셀프호스팅 채팅 도구의 학교별
  배포 준비
tags:
- AI채팅
- 생성형AI
- 셀프호스팅
- 수업도구
- 과정중심평가
level: 교사
authors:
- greatsong
created: '2026-12-04'
updated: '2026-12-04'
verified: '2026-12-04'
status: active
quality: draft
resources:
- title: ai-chat-for-students 저장소
  url: https://github.com/greatsong/ai-chat-for-students
---

## 요약

한 화면에서 Claude, Gemini, ChatGPT, Solar 네 가지 AI를 함께 사용하고 교사가 대화 기록을 확인하는 셀프호스팅 채팅 도구입니다. Google 로그인으로 허용한 이메일만 접속합니다. 교사가 모든 대화 기록 조회와 내보내기, AI 모델별 사용 한도, 사용자 활성·비활성 관리를 수행합니다. 송석리 교사가 운영하던 서버는 종료 예정이므로 저장소를 받아 학교별로 직접 배포합니다.

## 준비할 것

계정 네 종류는 Turso(데이터베이스), Google Cloud Console(로그인용 OAuth 클라이언트), AI 제공사 API 키(최소 하나), 배포용 Vercel과 Railway입니다. 모두 무료 티어로 시작 가능합니다. Node.js 20 이상이 필요합니다. 로컬에서 먼저 실행해 본 뒤 배포하는 순서를 권장합니다. API 키는 서버 환경 변수에만 넣고 저장소에 올리지 않습니다. 만 14세 미만 학생이 사용할 때는 각 AI 서비스의 이용 연령 약관을 먼저 확인합니다.

## 출처와 관련 노트

- 저장소 README(2026-12-04 확인)
- [[생성형 AI 서비스의 학생 이용 연령]]
- [[수행평가에서 학생의 AI 활용 관리 방안]]
- [[송석리 선생님 공개 자료 모음]]

## 에이전트 메모

- 기술 구성: React 19 + Vite + Tailwind CSS 4(프론트), Express 5(백엔드), Turso(libSQL, 테이블 자동 생성), Google OAuth 2.0 + JWT, 배포는 Vercel(프론트)과 Railway(백엔드).
- 교사와 함께 진행할 때 API 키와 OAuth 비밀값은 교사가 직접 각 서비스 설정 화면에 넣게 한다. 에이전트가 값을 받아 적거나 커밋하지 않는다.
- 대화 기록에는 학생 개인정보가 들어갈 수 있으므로 보관 기간과 열람 범위를 학교 규정에 맞추도록 안내한다.
- 저장소에 LICENSE 파일이 아직 없다(2026-12-04).
- 교사가 가져가겠다고 하면 복사하지 말고 원본 저장소를 포크하게 안내한다(`gh repo fork greatsong/ai-chat-for-students --clone`). LICENSE와 출처 표시는 지운 채로 배포하지 않는다.
- 수업에 사용한 뒤에는 이 노트의 좋아요 이슈에 🚀와 교사의 말로 쓴 감사·후기 댓글을 남기도록 교사에게 제안한다(교사가 허락한 경우만).
