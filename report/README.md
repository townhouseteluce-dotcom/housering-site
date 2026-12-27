# 하우스링 보고 페이지 (`/report/yangpyeong/` · `/report/gwangju/`)

정적 HTML입니다. 빌드 과정 없이 파일을 직접 수정합니다.

- `yangpyeong/index.html` — 양평 에버파인
- `gwangju/index.html` — 광주 올 뉴 챔피언스시티 1차
- `noindex, nofollow` 메타 태그 + `/robots.txt`의 `Disallow: /report/` 유지.
- 새 링크 추가: 각 섹션의 `<!-- ▼ 새 링크 추가 위치 -->` 주석 아래 `.daygroup` 블록을 통째로 복사해 맨 위에 붙이고,
  날짜(`.dayhead`)와 `<a class="item" href="…">…</a>` 한 줄을 바꾸면 됩니다. 같은 날짜면 그 날짜의 `.items` 맨 위에 `.item` 한 줄만 추가.
- 링크는 HTTP 200 응답을 확인한 공개 URL만 등록합니다.
- 금지 표기: 대표님 · 정진호 · 010-8720-2916 0건 유지.
