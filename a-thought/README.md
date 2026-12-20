# 어떤 문장 / A Thought 공개 페이지

App Store·Play 제출과 앱 설정에서 여는 페이지. 정적 파일만 있고 외부 의존 없음.

| 파일 | 용도 | 쓰는 곳 |
|---|---|---|
| `index.html` + `landing/` | 광고 랜딩 (한) — 아이콘·이름·부제·스토어 버튼, 화면 세 장 | Meta(인스타그램) 트래픽 광고의 웹사이트 URL. 광고 관리자가 App Store 주소를 받지 않아 여기를 거친다 |
| `privacy.html` / `privacy-en.html` / `privacy-ja.html` | 개인정보처리방침 (한/영/일) | App Store Connect·Play Console 개인정보 처리방침 URL, 앱 설정 (`AppLinks.privacyPolicy`) |
| `support.html` / `support-en.html` / `support-ja.html` | 지원·문의 (한/영/일) | App Store Connect 지원 URL |
| `press.html` + `press/` | 프레스 킷 (영어) — 소개·사실 정보, 스크린샷·크리에이티브 자산 3개 언어 원본 PNG, 아이콘 1024 | App Store 피처링 추천 보충 자료, 출시 게시물·기자 (writing #153) |

- 앱이 새 정보를 다루게 되면 앱 업데이트 전에 개인정보처리방침부터 고친다.
- `press/` 이미지는 앱 저장소 `docs/appstore/screenshots/<언어>/`·`creative/` 에서 복사한다. 스크린샷을 다시 찍으면 여기도 바꾼다 (`preview/` 는 `sips --resampleWidth 480`(스크린샷)·`1200`(크리에이티브) JPEG).
- `press.html` 은 출시(2026-11-10)하면서 `noindex` 를 뺐다가, 피처링 신청 기간이 지나 2026-12-07 에 다시 넣었다 — 주소를 아는 사람만 본다. 두 스토어 링크 모두 캠페인 `2611-press-ai` 꼬리표를 단다 — App Store 는 제공자 토큰 `pt=72910800` 과 `ct`, Google Play 는 `referrer` UTM (writing 04 운영 '마케팅 링크').
- `index.html` 은 주소의 `?c=` 값을 두 스토어 링크의 캠페인으로 넘긴다 — App Store 는 `pt=72910800` 과 `ct`, Google Play 는 `referrer` 의 `utm_source=instagram` · `utm_medium=ad` · `utm_campaign`. 영문 소문자·숫자·하이픈만 받고, 없거나 그 밖의 값이면 캠페인 값 없는 기본 링크다. 예) `https://softseed-office.github.io/public/a-thought/?c=2612-meta-diary`
- Android 에서는 Play 버튼이 `market://details?id=…&referrer=…` 로 Play 스토어 앱을 바로 연다. 인스타그램 앱 안 브라우저가 `https://play.google.com` 주소를 웹 Play 스토어로 열어 설치가 끊기는 것을 피한다(2026-12-20, 인앱 브라우저 동작은 실기기 확인 전). 앱이 열리지 않으면 1.5초 뒤 웹 주소로 넘긴다. 그 밖의 기기와 스크립트가 꺼진 경우는 웹 주소 그대로다.
- iPhone 에서는 App Store 버튼을, Android 에서는 Google Play 버튼을 위에 둔다. 자동으로 스토어로 넘기지 않는다 (광고 심사).
- `landing/` 의 화면 세 장은 1.5.0 광고용 자료(`devlog/insta-athought/assets/app-1.5.0/samples/images/ad-*`)를 720px 로 줄인 것. 자물쇠(서포터 잠금)가 보이는 화면은 쓰지 않는다.
- 링크 미리보기 `landing/og.png` 는 `landing/og.html` 로 찍는다 — 명령은 그 파일 맨 위에.
