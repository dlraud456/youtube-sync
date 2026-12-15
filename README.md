# youtube-sync

체크머니 유튜브(`@checkmoney_kr`) 제작 분업 및 어머님 블로그(`dlraud456/blog.naver.com/dlraud45`) 원문 연동 저장소입니다.

## 폴더 구조 및 역할
- `videos/sagwan/GUIDE.md`: 유튜브 『사관의 등불』(`@sagwan_lantern`) 채널 제작 가이드(정책 3원칙·업로드 체크리스트). 회차 제작·업로드 전 확인.
- `videos/{YYYY-MM-DD}-sagwan-epNN/`: 회차별 검수 팩(`review-pack.md`)·대본·자막·썸네일.
- `blog/{logNo}.md` (및 `blog/index.json`): 어머님 비서(`@choigabsun8`)가 전달한 블로그 발행·예약 원문(제목, URL, 발행일, 본문 마크다운). 지민 님 비서가 저장합니다.
- `research/drafts/{topic_id}.json`: 진주 님 뮤즈가 `blog/` 원문 및 공식 출처(국세청·KRX·금융위·법제처 등)를 팩트체크하고 트렌드·수요를 정리해 올리는 리서치 초안.
- `research/approved/{topic_id}.json`: 지민 님 비서가 공식 출처 URL을 교차 검증하고 지민 님 승인 후 이동시키는 확정 리서치.
- `published.json`: 지민 님 뮤즈가 `research/approved/`를 바탕으로 체크머니 영상 제작·업로드를 마친 뒤 기록하는 완료 목록.
