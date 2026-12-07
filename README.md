# 2027 77여전도회 성경읽기

2027년 1월 4일부터 시작하는 77여전도회 성경통독표 웹 앱입니다.

- **이름으로 시작**: 처음 열면 이름을 고르거나 새로 적습니다. 고른 이름은 기억되어 다음 접속 때 그 이름의 기록을 구글 시트에서 자동으로 불러옵니다. (상단 이름 배지를 누르면 이름 전환)
- **구글 시트 자동 저장**: 구절 체크·장 완료 때마다 0.8초 뒤 시트에 저장되고, 상단에 `저장 중…` / `구글 시트 저장됨 ✓` 로 표시됩니다.
- **구절 터치 = 읽음 체크만**: 복사는 하단 `복사` 버튼을 켰을 때만 됩니다(기본 꺼짐).
- **장 완료 ✓**: 장 제목 옆 버튼 한 번으로 그 장 전체를 읽음/해제 (모두 읽으면 `완료됨 ✓`).
- 날짜/월 선택, 글자 크기 조절, 오늘의 말씀 바로가기.

주소: https://sae360-netizen.github.io/bible-2027/

## 파일

- `index.html` — 앱 전체 (단일 파일, 외부 의존성 없음)
- `.nojekyll` — GitHub Pages에서 Jekyll 처리 없이 그대로 서빙

## 연결된 저장소

- 구글 시트 「2027 77여전도회 성경읽기 기록」 (`기록` 탭)
  https://docs.google.com/spreadsheets/d/1_xlx2JFf7JV1eoOiFlqXBMWK0yxSmqiNQUaqzpQVdXA
- Apps Script 웹 앱 (index.html의 `SHEET_API`)
  https://script.google.com/macros/s/AKfycbym2vkZJIgnJbMIdWV56QQlQXlMgtbgVznSni0VX_IRW0yINf1zDzzFoW8VWgGA3g4/exec
- 앱 소스(빌드 원본)는 워크스페이스 `work/` — `app_template.html` + `build_app.py`
