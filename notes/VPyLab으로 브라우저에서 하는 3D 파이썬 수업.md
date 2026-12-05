---
title: VPyLab으로 브라우저에서 하는 3D 파이썬 수업
type: app
summary: 설치와 계정 없이 브라우저에서 VPython 방식 파이썬으로 3D 도형, 빛, 소리를 만드는 오픈소스 실습실과 기초 8차시 학습 자료
tags:
- 파이썬
- VPython
- 3D
- 프로그래밍
- 오픈소스
level: 고등학교
authors:
- greatsong
created: '2026-12-05'
updated: '2026-12-05'
verified: '2026-12-05'
status: active
quality: draft
resources:
- title: VPyLab 공개판
  url: https://vpylab.pages.dev
- title: VPyLab 저장소
  url: https://github.com/vpylab/vpylab
- title: 교사·학생 안내서
  url: https://github.com/vpylab/vpylab/blob/main/docs/GUIDE.ko.md
- title: 교실 LAN 모드 안내
  url: https://github.com/vpylab/vpylab/blob/main/docs/CLASSROOM_LAN_MODE.md
---

## 요약

VPyLab은 브라우저에서 실행하는 학교용 3D 파이썬 실습실입니다. VPython 방식 코드를 쓰면 3D 도형, 빛, 소리를 바로 확인합니다. 파이썬은 Pyodide로 브라우저 안에서 실행되어 설치할 프로그램이 없습니다. 공개판 주소는 https://vpylab.pages.dev 이며 계정 없이 사용할 수 있습니다. 한국어와 영어 화면을 제공합니다(영어 화면은 주소 뒤에 `?lang=en`).

## 수업에서 사용하는 방법

메뉴는 추천 순서대로 사용합니다. 트레이닝에서 기초 8차시 「처음 만드는 빛과 소리」를 진행합니다. 선택 과정 핵심 연습 6단계는 자동 검사가 포함됩니다. 작품을 만든 뒤에는 「작품 저장과 공유」 4차시를 이어서 사용합니다. 만들기 화면에는 편집기, 3D 화면, 콘솔이 있습니다. 튜토리얼에는 짧은 체험 4가지와 「만들며 탐구하기」 프로젝트가 있습니다. 대장간에서는 슬라이더로 3D 오브젝트 하나를 만들고 코드를 복사하거나 .py 파일로 내려받습니다. 문서에는 항목 97개와 분류 12개가 있습니다. 만들기 화면의 도구 → 예제에서 8개 분야 예제 58개를 확인할 수 있습니다. 자동 완성과 단어 도움은 AI 없이 동작하며 학생 코드를 AI 서비스로 보내지 않습니다. 한글 이름 확장이 가능하여 `음표("도4", 0.3)`, `색상['빨강']` 같은 한글 이름을 쓸 수 있습니다. 영어 이름(`play_note_and_wait`, `color.red`)도 같은 방식으로 사용합니다. 도형, 벡터, `label`은 공식 VPython API를 따릅니다. 영상으로 저장할 때는 3D 화면과 소리를 최대 30초까지 브라우저 안에서 녹화하며 서버로 보내지 않습니다.

## 계정, 비용, 개인정보

공개판에는 VPyLab 계정도, 개인정보를 저장하는 서버도 없습니다. 저장소는 공유 주소용(코드·제목) 하나뿐입니다. 사용자 기준 비용은 없습니다. 저장 3단계는 다음과 같습니다.

- 계정 없음 상태에서는 실행, 학습 자료, 공유 링크, HTML 내려받기, .py 내려받기, 파일 열기를 사용할 수 있습니다. 작성하던 코드는 그 브라우저에 14일 남습니다.
- 구글 계정 상태에서는 저장 버튼이 학생 본인 구글 드라이브의 VPyLab 폴더에 저장되며 다른 기기에서 열 수 있습니다. drive.file 권한이라 앱이 만든 파일만 봅니다. 운영자는 접근할 수 없습니다.
- GitHub 계정 상태는 선택이며 13세 이상이어야 합니다. 팀 프로젝트를 열어 둔 동안에는 저장이 GitHub 커밋이 됩니다. 프로젝트 저장소는 공개라 코드, 기록, 아이디가 보입니다.

공유는 도구 → 공유로 짧은 주소(vpylab.pages.dev/s/이름), QR 코드, 임베드 코드를 제공합니다. 코드와 제목만 저장하며 로그인이 필요하지 않습니다.

## 학교 네트워크와 계정 설정

학교 네트워크에서 허용할 도메인은 vpylab.pages.dev입니다. 글꼴은 막혀도 시스템 글꼴로 표시됩니다. cdn.jsdelivr.net과 unpkg.com은 파이썬 엔진 대체 경로이며 numpy 같은 패키지도 여기서 받습니다. pypi.org와 files.pythonhosted.org는 그 밖의 import 패키지를 위한 도메인입니다. 구글 드라이브 저장은 accounts.google.com, www.googleapis.com, oauth2.googleapis.com을 사용합니다. 승인 창이 팝업이라 vpylab.pages.dev 팝업을 허용해야 합니다. 구글 워크스페이스 학교 계정에서 관리자가 외부 앱을 제한하면 승인이 막힐 수 있습니다. 교육용 워크스페이스에서 18세 미만으로 지정된 학생은 관리자가 앱을 허용해야 합니다. 관리 콘솔 API 제어에서 앱 액세스 제어로 이동하여 신뢰함으로 설정합니다. 당곡고 교사 계정은 설정 없이 승인되었고 학생 계정은 학교마다 달라 아직 확인하지 못했습니다. 동의 화면의 드라이브 체크 상자가 처음에 비어 있어 학생에게 체크하라고 안내해야 합니다. 구글 접근 권한은 약 1시간이라 그 뒤 저장하면 승인 창이 잠깐 열렸다 닫힙니다. 인터넷이 약하거나 외부 사이트가 막힌 교실을 위한 교실 LAN 모드도 있습니다. 교사 맥북이 앱과 파이썬 엔진을 교실 네트워크로 제공하며 로그인, 갤러리는 없습니다.

## 한계와 주의할 점

import 패키지는 실행할 때 내려받아 인터넷이 필요합니다. 브라우저 데이터를 지우면 진행 기록과 작성하던 코드가 사라집니다. 드라이브에 저장한 파일은 남습니다. 공개판에는 팀·교사 도구가 없습니다. 이 기능은 수업용 판에만 있으며 직접 배포해야 합니다. 지금은 기능 동결 기간이라 버그 수정, 번역, 학습 자료, 문서 기여를 받고 새 기능은 미룹니다. 기여 안내는 CONTRIBUTING.ko.md에 있습니다.

## 출처와 관련 노트

- 저장소 README(2026-12-05 확인). 코드 라이선스 AGPL v3 이상, 학습 자료(미션) CC BY-NC-SA 4.0
- 당곡고 1학년 정보 수업에서 같은 코드의 수업용 판(vpylab.vercel.app)을 사용 중입니다.

## 에이전트 메모

- 수업에 바로 쓸 때는 설치가 필요 없다. 공개판 https://vpylab.pages.dev 를 안내하고, 공개판 안내서 `docs/GUIDE.ko.md`를 함께 보여 준다.
- 학교 방화벽 확인을 부탁받으면 README의 「학교 정보 담당자」 절의 도메인 표를 그대로 전한다. 구글 드라이브 저장을 쓰지 않으면 구글 도메인은 필요 없다.
- 교실 LAN 모드: 교사 맥북에서 `git clone https://github.com/vpylab/vpylab.git`, `npm --prefix client ci`, `npm --prefix server ci` 후 `npm run classroom:lan`(Node.js 22 이상). numpy·matplotlib를 함께 제공하려면 인터넷이 될 때 한 번 `npm run classroom:lan -- --packages numpy,matplotlib --build-only`. 로그인·갤러리·공유 링크·GitHub 저장은 쓸 수 없고 진행 기록은 학생 기기에 남는다. 자세한 절차는 `docs/CLASSROOM_LAN_MODE.md`.
- 자기 학교용으로 직접 배포하려면 `docs/DEPLOY_TWO_EDITIONS.md`(공개판은 `VITE_EDITION=open`, Cloudflare Pages)와 수업용 판 단계별 안내 `docs/DEPLOY_CLASSROOM.ko.md`를 따른다. 구글 드라이브 저장은 그 학교의 구글 OAuth 클라이언트 ID(`VITE_GOOGLE_CLIENT_ID`)가 있어야 켜진다.
- AGPL이므로 고쳐서 웹으로 서비스하면 고친 소스도 공개해야 한다. 가져갈 때는 복사하지 말고 포크하게 안내하고(`gh repo fork vpylab/vpylab --clone`), LICENSE와 NOTICE는 지우지 않는다.
- 기능 동결 기간이므로 기여는 버그 수정, 번역, 학습 자료, 문서부터 권한다. 학습 자료(미션) 형식은 `docs/MISSION_SCHEMA.md`, 범위는 `docs/SCOPE.md`. 보안 문제는 공개 이슈가 아니라 비공개 보안 신고로 알린다.
- 수업에 사용한 뒤에는 이 노트의 좋아요 이슈에 🚀와 교사의 말로 쓴 후기 댓글을 남기도록 제안한다(교사가 허락한 경우만).
