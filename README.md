# 디팡 서포터즈 진행현황 대시보드

화면: https://dfangaiai-blip.github.io/dpang-dashboard/

데이터는 디팡 구글 계정의 Apps Script 웹앱(구글시트)에서 불러옵니다. index.html 안 `API_URL` 참고.

## 스마트스토어 리뷰

네이버 커머스API에는 리뷰 조회가 없어서, 스마트스토어센터에서 받은 리뷰 엑셀을 "리뷰 모아보기" 화면에서 올리면 구글시트에 저장됩니다. 구매자 ID·주문번호는 저장하지 않습니다.

## 인플루언서 관리 대시보드

화면: https://dfangaiai-blip.github.io/dpang-dashboard/influencer/

디팡 인플루언서(인스타·유튜브·브랜드커넥트·공구) 섭외 현황. 팀 공유 저장은 구글시트 Apps Script 웹앱으로 합니다. `influencer/Code.gs.txt` 를 시트의 Apps Script에 붙여넣어 웹앱으로 배포하고, `influencer/index.html` 의 `API_BAKED` 에 주소를 넣으세요. 연결 전에는 시트 기준 270명이 보이고 수정은 각자 브라우저에만 저장됩니다.
