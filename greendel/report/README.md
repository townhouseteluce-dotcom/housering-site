# 파주 그린델 보고 페이지 (`/greendel/report/`)

정적 HTML 1장(`index.html`)입니다. 빌드 과정 없이 파일을 직접 수정합니다.

- `noindex, nofollow` 메타 태그 + `/robots.txt`의 `Disallow: /greendel/report/` 유지.
- 새 링크 추가: 각 섹션의 `<!-- ▼ 새 링크 추가 위치 -->` 주석 아래 `.daygroup` 블록을 통째로 복사해 맨 위에 붙이고,
  날짜(`.dayhead`)와 `<a class="item" href="…">…</a>` 한 줄을 바꾸면 됩니다. 같은 날짜면 그 날짜의 `.items` 맨 위에 `.item` 한 줄만 추가.
- 링크는 HTTP 200 응답을 확인한 공개 URL만 등록합니다.
- 이미지: `greendel_home_1227_crop.png` · `daangn_greendel_1227_crop.png` · `naver_greendel_1227_crop.png` (12.27 실제 화면 캡처)
