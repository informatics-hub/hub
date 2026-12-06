---
title: 한글(hwpx) 계획서·보고서를 에이전트와 만드는 hwpx-report 스킬
type: tool
summary: Claude Code·Codex가 한글 프로그램 없이 hwpx 계획서·결과보고서를 양식 그대로 채우고 다듬으며, 자료→뼈대→원고→조판→그림→점검→마무리 단계마다 선생님 확인을 받아 완성하게 하는 에이전트 스킬
tags:
- 한글
- hwpx
- 계획서
- 결과보고서
- 업무
- 에이전트
- 스킬
level: 공통
authors:
- greatsong
created: '2026-12-06'
updated: '2026-12-06'
verified: '2026-12-06'
status: active
quality: draft
resources:
- title: hwpx-report 저장소
  url: https://github.com/greatsong/hwpx-report
- title: 설치 안내(에이전트용)
  url: https://github.com/greatsong/hwpx-report/blob/main/INSTALL.md
---

## 요약

AI 에이전트(Claude Code, Codex)가 한글 프로그램 없이 hwpx 파일을 고치게 하는 스킬입니다. 지난해 계획서 양식에 올해 내용을 넣고, 쪽을 맞추고, 사진·QR·조직도를 넣고, 쪽 그림을 찍어 확인합니다. 한 번에 뽑지 않습니다. 자료→뼈대→원고→조판→그림→점검→마무리 단계마다 에이전트가 결과를 보여 주고 선생님 확인을 받은 뒤 다음 단계로 갑니다. 확인한 내용은 작업 폴더의 결정 기록에 선생님 말 그대로 남습니다.

## 대상과 상황

운영계획서, 결과보고서, 교육청 양식 보고서처럼 양식이 정해진 한글 문서를 쓰는 선생님을 위한 도구입니다. 자기 컴퓨터에서 명령을 실행하는 에이전트(Claude Code, Codex)가 필요합니다. 준비물은 파이썬 3, Node.js, Google Chrome이며, 설치 스크립트가 나머지를 사용자 폴더 안에만 설치합니다(관리자 권한 불필요).

## 내용

- **처음 안내**: 새 문서를 부탁하면 에이전트가 먼저 받을 자료를 알려 줍니다. 꼭 필요한 것은 ① 문서 종류·제출처·마감 ② 양식 파일 ③ 내용 재료입니다. 작성 요령·심사 기준표·앞 해 문서를 함께 주면 문서가 더 좋아집니다.
- **양식 그대로 채우기**: 양식 문단을 복제해 글만 바꾸므로 양식 모양이 유지됩니다. 항목 늘리기·줄이기, 일정표 칸 칠, 예산표 행 높이까지 다룹니다.
- **쪽 편성**: 제목과 그 표·그림을 한 쪽에 두고, 쪽 아래 빈칸은 표 행을 늘려 채웁니다. 낱말이 줄 끝에서 잘리지 않게 하되 띄어쓰기가 벌어지는 문단은 그대로 둡니다.
- **확인**: 웹 RHWP로 쪽 그림을 찍어 쪽마다 빈칸을 재고, 표기·숫자 어긋남·표 합계를 점검합니다.
- **지키는 것**: 숫자는 지어내지 않고 모르는 값은 ○로 비웁니다. 학생 이름·학번은 넣지 않고 학생 얼굴은 흐림 처리합니다.

## 실제 결과

AI 중점학교 운영결과보고서(21쪽, 글꼴별 판과 PDF 포함)와 다음 해 운영계획서(9쪽, 지난해 계획서 양식 사용)를 이 방식으로 만들었습니다. 공유판은 새 사용자 환경에서 설치부터 쪽 그림까지 시험했고, 설치한 스킬만 준 Claude와 Codex 모두 단계마다 확인받는 흐름을 따랐습니다(2026-12-06).

## 잘 안 된 점과 개선

- 쪽 그림은 웹 RHWP 기준이라 한글 화면과 조금 다를 수 있습니다. 쪽마다 10~15mm 여유를 두고, 제출 전에 한글에서 한 번 열어 확인해야 합니다.
- 맥에서 시험했습니다. 윈도우 설치 스크립트(install.ps1)는 아직 실제로 돌려 보지 못했습니다.
- 다이어그램 기본 스타일이 남색 한 가지라 학교마다 비슷해 보일 수 있습니다. 학교 색을 받아 바꾸는 방식을 검토 중입니다.

## 출처와 관련 노트

- 저장소 README·INSTALL·SKILL(2026-12-06 확인), 라이선스 MIT
- 한글 파일을 그리는 엔진: RHWP(@rhwp/core, MIT)

## 에이전트 메모

- 설치: 교사가 허락하면 `git clone --depth 1 https://github.com/greatsong/hwpx-report.git hwpx-report` 후 `bash hwpx-report/install.sh`(윈도우 `powershell -ExecutionPolicy Bypass -File hwpx-report\install.ps1`). 스킬은 `~/.claude/skills/hwpx-report`, `~/.codex/skills/hwpx-report`에 복사되고 파이썬 가상환경은 `~/.cache/hwpx-report/venv`에 생긴다. 설치 뒤 `INSTALL.md` 4절대로 처음 안내를 보여 준다.
- 문서 작업은 `SKILL.md`부터 읽는다. 한 번에 끝까지 만들지 말고 `references/pipeline.md`의 단계마다 결과를 보여 주고 확인받는다. 새 문서는 `scripts/start_project.py`로 작업 폴더와 `결정기록.md`를 만든다.
- 점검만 해 볼 때: `~/.cache/hwpx-report/venv/bin/python ~/.claude/skills/hwpx-report/scripts/check_setup.py <파일.hwpx>`.
- 교사가 가져가 고쳐 쓰겠다고 하면 복사하지 말고 원본 저장소를 포크하게 안내한다. LICENSE와 출처 표시는 지우지 않는다.
- 수업이나 업무에 사용한 뒤에는 이 노트의 좋아요 이슈에 🚀와 교사의 말로 쓴 후기 댓글을 남기도록 제안한다(교사가 허락한 경우만).
