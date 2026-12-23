# 도마뜰 부동산 홈페이지 (GitHub Pages)

## 공개 전 필수 확인
1. `data/site.js` 의 `license` 에 중개사무소 등록번호 입력 (상가 페이지 하단은 `shop/index.html` 에서도 "(확인 후 입력)" 을 찾아 수정)
2. 상호·대표·주소·전화가 등록증과 같은지 확인

## 선택 설정
- 매물 연동: `data/api.js` (도마뜰 전용 구글시트 Apps Script 주소). 시트 탭: 상가 / 원투룸 / 아파트 / 건물 / 토지 / 분양권 / 재개발
- 상가 지도: `shop/index.html` 의 `KAKAO_JS_KEY`
- 톡톡·카카오 매물접수 버튼: `assets/site.js` 의 `TALK_URL`, `KAKAO_URL`
- 도메인: 연결 시 CNAME 파일, canonical, sitemap.xml 추가

## 배포
압축을 푼 폴더의 내용물을 도마뜰 전용 저장소에 올리고 Settings → Pages 에서 main / root 선택.
