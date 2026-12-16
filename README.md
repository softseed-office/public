# public — softseed 공개 문서

GitHub Pages 로 내보내는 정적 페이지. 앱과 App Store·Play 가 읽는 공개 문서만 둔다 — 앱 소스는 비공개 저장소에.

| 폴더 | 내용 | 주소 |
|---|---|---|
| [`index.html`](index.html) | 회사 앱 소개 — 인스타그램 프로필 링크용 | https://softseed-office.github.io/public/ |
| [`a-thought/`](a-thought/) | 어떤 문장 / A Thought — 광고 랜딩(`index.html`, 한)·개인정보처리방침·지원 (한·영·일) | https://softseed-office.github.io/public/a-thought/ |
| [`aomo/`](aomo/) | AOMO — 이용약관·개인정보처리방침 (한·영) | https://softseed-office.github.io/public/aomo/ |
| [`geulk/`](geulk/) | 긁 — 이용약관·개인정보처리방침 (한·영·일) | https://softseed-office.github.io/public/geulk/privacy.html |
| [`little-world/`](little-world/) | 어? / Huh? — 이용약관·개인정보처리방침 (한·영·일) | https://softseed-office.github.io/public/little-world/privacy.html |
| [`merry-wish-tree/`](merry-wish-tree/) | Merry Wish Tree — 이용약관·개인정보처리방침·이용 안내 (한·영, v6 2026-12-04) | [이용약관 KO](https://softseed-office.github.io/public/merry-wish-tree/terms.html) · [EN](https://softseed-office.github.io/public/merry-wish-tree/terms-en.html) / [개인정보처리방침 KO](https://softseed-office.github.io/public/merry-wish-tree/privacy.html) · [EN](https://softseed-office.github.io/public/merry-wish-tree/privacy-en.html)  / [이용 안내 KO](https://softseed-office.github.io/public/merry-wish-tree/guide/ko.html) · [EN](https://softseed-office.github.io/public/merry-wish-tree/guide/en.html) |
| [`piano-checker/`](piano-checker/) | 피아노 체커 / Piano Checker — 개인정보처리방침·지원 (한) | https://softseed-office.github.io/public/piano-checker/privacy.html |
| [`spinningtop/`](spinningtop/) | 팽이치기 / Top Spinning — 이용약관·개인정보처리방침 (한·영·일) | https://softseed-office.github.io/public/spinningtop/privacy.html |

## 회사 앱 소개 페이지 — 카드 순서·필터

열 때마다 앱 카드 순서가 섞인다. 주소에 `?filter=이름` 을 달면 그 묶음의 카드만 보이고, 그 안에서 섞인다.

| 주소 | 보이는 카드 |
|---|---|
| https://softseed-office.github.io/public/ | 전부 |
| https://softseed-office.github.io/public/?filter=lesser | 어떤 문장 · 어? |
| https://softseed-office.github.io/public/?filter=squirrel | 긁 · 팽이치기 · 어? |
| https://softseed-office.github.io/public/?filter=bunny | Merry Wish Tree |

- 묶음은 `index.html` 의 각 카드 `data-filter` 에 적는다 — 여러 묶음이면 띄어 쓴다(`data-filter="lesser squirrel"`). 카드를 더하면 거기에 묶음을 달고 이 표도 고친다.
- `filter` 가 없거나 모르는 이름이면 전부 보인다.
- 캠페인 꼬리표와 함께 쓸 수 있다 — `?filter=lesser&from=threads`.
- 링크 미리보기(제목·이미지 `og.png`)는 `?filter=` 와 상관없이 같다.
- `og.png` 는 [`og/og.html`](og/og.html) 로 찍는다 — 앱을 더하면 그 파일의 `ICONS` 에 아이콘을 더하고, 파일 맨 위 명령으로 다시 찍은 뒤 `index.html` 의 `og.png?v=` 숫자를 올린다.

## 배포

- `main` 에 머지하면 바로 배포된다. `.nojekyll` 로 Jekyll 처리를 끈다.
- 앱이 주소를 코드에 갖고 있다 — 폴더·파일 이름을 바꾸지 않는다.
