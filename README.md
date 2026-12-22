# 디팡 서포터즈 진행현황 대시보드

화면: https://dfangaiai-blip.github.io/dpang-dashboard/

데이터는 디팡 구글 계정의 Apps Script 웹앱(구글시트)에서 불러옵니다. index.html 안 `API_URL` 참고.

## 스마트스토어 리뷰

네이버 커머스API에는 리뷰 조회가 없어서, 스마트스토어센터에서 받은 리뷰 엑셀을 "리뷰 모아보기" 화면에서 올리면 구글시트에 저장됩니다. 구매자 ID·주문번호는 저장하지 않습니다.

## 인플루언서 관리 대시보드

화면: https://dfangaiai-blip.github.io/dpang-dashboard/influencer/

디팡 인플루언서(인스타·유튜브·브랜드커넥트·공구) 섭외 현황. 운영 데스크와 같은 Apps Script 웹앱(`infList`·`infSave`·`infImport`·`infDelete`)으로 읽고 저장합니다. 저장 위치는 "디팡 운영 데스크 저장 데이터" 시트의 "협업 인플루언서" 탭이고, 추가·수정·삭제와 연락처 보기는 편집 코드가 필요합니다. Apps Script에 이 기능이 아직 배포되지 않았으면 미리보기 모드로 열립니다.

## 다른 파트 대시보드

- MD 데일리: 왼쪽 메뉴에서 같은 화면 안에 열립니다(iframe). 비밀번호와 데이터는 MD 사이트에만 있고 이 저장소에는 넣지 않습니다. MD 쪽 메뉴 주소(`#분류/화면`)가 바뀌면 `index.html` 의 `md-…` 메뉴도 맞춰 주세요.
- 통합 광고 대시보드: 그 사이트가 다른 화면 안에 열리는 것을 막아 두어(`frame-ancestors 'none'`, `X-Frame-Options: DENY`) 새 창으로 엽니다.
