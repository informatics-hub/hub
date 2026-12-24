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
updated: '2026-12-24'
verified: '2026-12-24'
status: active
quality: draft
resources:
- title: 학교 나이스 코드 찾기
  url: https://greatsong.github.io/dglunch/#school
- title: 나이스 교육정보 개방 포털
  url: https://open.neis.go.kr/
---

## 요약

나이스 교육정보 개방 포털은 전국 초·중·고 학교의 급식 식단을 공개 API로 제공합니다. 학교 기본정보 API로 학교 코드를 찾고, 급식식단정보 API로 날짜별 식단을 받습니다. 인증키 없이 호출하면 한 번에 5건까지만 응답하며, 이는 2026-12-24에 다시 확인한 내용입니다. 인증키는 포털에서 신청하며, 인증키를 넣으면 더 많은 건수를 한 번에 받을 수 있습니다. 학생의 일상과 가까운 공공 데이터이므로 데이터 수집·전처리·시각화 수업에 적합합니다.

## 주요 요청 변수

| API | 주소 | 주요 변수 |
|---|---|---|
| 학교 기본정보 | `https://open.neis.go.kr/hub/schoolInfo` | `SCHUL_NM`(학교 이름) |
| 급식식단정보 | `https://open.neis.go.kr/hub/mealServiceDietInfo` | `ATPT_OFCDC_SC_CODE`, `SD_SCHUL_CODE`, `MMEAL_SC_CODE`, `MLSV_YMD` 또는 `MLSV_FROM_YMD`·`MLSV_TO_YMD` |

두 API 모두 `Type=json`을 붙이면 JSON으로 응답합니다.

## 학교 코드 찾기

[학교 나이스 코드 찾기](https://greatsong.github.io/dglunch/#school)에서 학교 이름을 넣으면 교육청 코드와 학교 코드가 나옵니다. 인증키는 필요 없습니다. 학교를 여러 곳 담으면 AI에게 줄 프롬프트, 자바스크립트 코드, 구글 시트에 붙일 표를 만들어 줍니다. 여러 학교의 급식을 비교하는 프로젝트에 사용할 수 있습니다.

## 인증키 없이 한 달치 받기

기간을 1주씩 나누어 요청하면 인증키 없이도 한 달치를 받을 수 있습니다. 한 주의 급식이 보통 5일을 넘지 않기 때문입니다. 당곡고등학교의 2026년 11월 중식 18건을 이 방법으로 모두 받았습니다. 인증키가 없으면 다음 쪽 번호(`pIndex`)를 넣어도 같은 5건이 다시 옵니다.

## 데이터 다룰 때 주의

메뉴 이름 필드(DDISH_NM)에는 메뉴 사이에 줄바꿈 태그 <br/>가 들어 있습니다. 메뉴 뒤 괄호 속 숫자는 알레르기 유발 식품 번호입니다. 날짜는 여덟 자리 문자열(예: 20261102)이며, 중식은 식사 코드 2입니다. 방학·휴일에는 데이터가 없으므로 빈 응답 처리가 필요합니다.

## 출처와 관련 노트

- 2026-12-04와 2026-12-24에 당곡고등학교(B10, 7010073)로 직접 호출해 확인했습니다. 2026년 11월 1일~30일 범위를 요청했을 때 전체 18건 가운데 5건만 응답했습니다.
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

```js
// 브라우저에서 바로 부를 수 있다(응답 헤더 Access-Control-Allow-Origin: *). 내 컴퓨터에서 연 HTML 파일에서도 된다
async function getMenus(school, day) {   // school = { office: "B10", school: "7010073" }, day = "20261201"
  const params = new URLSearchParams({
    Type: "json", ATPT_OFCDC_SC_CODE: school.office, SD_SCHUL_CODE: school.school, MMEAL_SC_CODE: "2", MLSV_YMD: day,
  });
  const data = await (await fetch("https://open.neis.go.kr/hub/mealServiceDietInfo?" + params)).json();
  if (!data.mealServiceDietInfo) return [];   // 휴일, 방학
  return data.mealServiceDietInfo[1].row[0].DDISH_NM.split("<br/>")
    .map(m => m.replace(/\([0-9.\s]*\)/g, "").trim()).filter(m => m);
}
```

- 응답 구조: `mealServiceDietInfo[0].head`(전체 건수 `list_total_count`, 결과 코드), `mealServiceDietInfo[1].row`(식단 목록).
- 인증키 없이 호출하면 `pSize`를 크게 주어도 5건만 온다. 한 달치는 `MLSV_FROM_YMD`와 `MLSV_TO_YMD`를 7일씩 나누어 받는다. 더 긴 기간이 필요하면 교사에게 포털 인증키 발급을 안내하고, 키는 공개 저장소의 코드에 넣지 말고 앱 화면의 입력칸으로 받는다(GitHub Pages에는 비밀값을 숨길 곳이 없다).
- 학교 검색도 5건까지만 온다. 이름이 흔하면 `ATPT_OFCDC_SC_CODE`(교육청)와 `SCHUL_KND_SC_NM`(예: 고등학교)을 함께 넣어 좁힌다. 교육청 코드: B10 서울, C10 부산, D10 대구, E10 인천, F10 광주, G10 대전, H10 울산, I10 세종, J10 경기, K10 강원, M10 충북, N10 충남, P10 전북, Q10 전남, R10 경북, S10 경남, T10 제주, V10 재외한국학교.
- 메뉴 이름 뒤에 `-`, `` ` ``, `(완)`, `(자율)` 같은 표시를 붙이는 학교가 있다. 여러 학교를 비교해 셀 때는 이 표시도 정리한다.
