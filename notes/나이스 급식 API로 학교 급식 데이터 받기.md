---
title: 나이스 급식 API로 학교 급식 데이터 받기
type: tool
summary: 나이스 교육정보 개방 포털 API로 학교 코드를 찾고 날짜별 급식 식단을 받는 방법과 데이터 처리 주의점
tags:
- 나이스API
- 공공데이터
- 급식
- 데이터수집
- API
level: 공통
authors:
- greatsong
created: '2026-12-04'
updated: '2026-12-04'
verified: '2026-12-04'
status: active
quality: draft
resources:
- title: 나이스 교육정보 개방 포털
  url: https://open.neis.go.kr/
---

## 요약

나이스 교육정보 개방 포털은 전국 초·중·고 학교의 급식 식단을 공개 API로 제공합니다. 학교 기본정보 API로 학교 코드를 찾고, 급식식단정보 API로 날짜별 식단을 받습니다. 인증키 없이 호출하면 한 번에 5건까지만 응답하며, 이는 2026-12-04에 확인된 내용입니다. 인증키는 포털에서 신청하며, 인증키를 넣으면 더 많은 건수를 한 번에 받을 수 있습니다. 학생의 일상과 가까운 공공 데이터이므로 데이터 수집·전처리·시각화 수업에 적합합니다.

## 주요 요청 변수

| API | 주소 | 주요 변수 |
|---|---|---|
| 학교 기본정보 | `https://open.neis.go.kr/hub/schoolInfo` | `SCHUL_NM`(학교 이름) |
| 급식식단정보 | `https://open.neis.go.kr/hub/mealServiceDietInfo` | `ATPT_OFCDC_SC_CODE`, `SD_SCHUL_CODE`, `MMEAL_SC_CODE`, `MLSV_YMD` 또는 `MLSV_FROM_YMD`·`MLSV_TO_YMD` |

두 API 모두 `Type=json`을 붙이면 JSON으로 응답합니다.

## 데이터 다룰 때 주의

메뉴 이름 필드(DDISH_NM)에는 메뉴 사이에 줄바꿈 태그 <br/>가 들어 있습니다. 메뉴 뒤 괄호 속 숫자는 알레르기 유발 식품 번호입니다. 날짜는 여덟 자리 문자열(예: 20261102)이며, 중식은 식사 코드 2입니다. 방학·휴일에는 데이터가 없으므로 빈 응답 처리가 필요합니다.

## 출처와 관련 노트

- 2026-12-04에 당곡고등학교(B10, 7010073)로 직접 호출해 확인했습니다. 2026년 11월 1일~30일 범위를 요청했을 때 전체 18건 가운데 5건만 응답했습니다.
- [[두근두근 급식실 8차시 앱 프로젝트]]
- [[우리 학교 급식으로 두근두근 급식실 바꾸기]]

## 에이전트 메모

```bash
# 학교 코드 찾기
curl -s "https://open.neis.go.kr/hub/schoolInfo?Type=json&SCHUL_NM=%EB%8B%B9%EA%B3%A1%EA%B3%A0%EB%93%B1%ED%95%99%EA%B5%90"
# 하루 중식
curl -s "https://open.neis.go.kr/hub/mealServiceDietInfo?Type=json&ATPT_OFCDC_SC_CODE=B10&SD_SCHUL_CODE=7010073&MMEAL_SC_CODE=2&MLSV_YMD=20261102"
```

```python
import re, requests
URL = "https://open.neis.go.kr/hub/mealServiceDietInfo"
params = {"Type": "json", "ATPT_OFCDC_SC_CODE": "B10", "SD_SCHUL_CODE": "7010073",
          "MMEAL_SC_CODE": "2", "MLSV_YMD": "20261102"}
data = requests.get(URL, params=params, timeout=10).json()
if "mealServiceDietInfo" not in data:          # 휴일·방학은 {"RESULT": {"CODE": "INFO-200"}}
    menus = []
else:
    row = data["mealServiceDietInfo"][1]["row"][0]
    menus = [re.sub(r"\s*\([\d.]+\)", "", m).strip() for m in row["DDISH_NM"].split("<br/>")]
print(menus)   # 알레르기 번호를 뺀 메뉴 목록
```

- 응답 구조: `mealServiceDietInfo[0].head`(전체 건수 `list_total_count`, 결과 코드), `mealServiceDietInfo[1].row`(식단 목록).
- 인증키 없이 호출하면 `pSize`를 크게 주어도 5건만 온다. 한 달치가 필요하면 교사에게 포털 인증키 발급을 안내하고, 키는 공개 저장소의 코드에 넣지 말고 앱 화면의 입력칸으로 받는다(GitHub Pages·stlite 앱은 비밀 저장소가 없다).
