# 신채소 스무디 페이지 (무료 상품)

유튜브 채널 **신채소의 건강다이어트**의 무료 상품 페이지예요. 십자화과 스무디 취향 테스트, 레시피 6가지, 쉽게 만드는 노하우, 추천 재료와 도구(쿠팡파트너스 링크)를 담고 있어요.

- 공개 주소: https://shinchaeso-smoothie.netlify.app
- 저장소: https://github.com/bomom0401-web/shinchaeso-smoothie
- 사용자: 신채소. 10년 경력 대학병원 간호사 출신 크리에이터예요. 한국어로, 쉬운 말로 대화해요.

## 배포 방식

- `main` 브랜치에 push하면 Netlify가 1~2분 안에 자동으로 배포해요.
- 빌드 과정은 없어요. `netlify.toml`의 publish 경로는 `.`(저장소 루트)예요.
- Netlify 프로젝트 이름은 `shinchaeso-smoothie`예요.
- 공개 설정: 본 사이트(production)는 누구나 볼 수 있고, 미리보기는 팀만 볼 수 있어요.
- 수정한 뒤에는 커밋하고 push한 다음, 반영됐는지 사용자에게 휴대폰에서 새로고침해 보라고 안내해요.

## 파일 구조

- `index.html`: 페이지 전체예요. HTML, CSS, JS가 한 파일에 다 들어 있어요. 외부 라이브러리는 Google Fonts(Noto Sans KR)만 써요.
- `img/`: 사진 파일이에요. 가로 1100px 이하 JPG, 품질 82 정도로 줄여서 넣어요.
  - `banner.jpg`: 채널 배너. 유튜브 배너처럼 위아래를 바짝 잘랐어요.
  - `yeondu-main.jpg`, `yeondu-ing.jpg`, `pink-main.jpg`, `pink-ing.jpg`: 스무디 완성 사진과 재료 사진
  - `story-*.jpg`: 01 섹션 경험 사진 (스무디, 처방전, 피부 전후)
  - `tool-*.jpg`: 추천 도구 4개
  - `product.jpg`: 06 섹션 제품 사진. 누르면 `BUSY_URL`로 이동해요.

## 페이지 순서 (휴대폰 기준으로 설계)

주황 상단 띠 → 배너 → 히어로 → 바로가기 카드 6개(2열) → 섹션 01~07 → 푸터

| 번호 | id | 내용 |
|---|---|---|
| 01 | `story` | 3년간 스무디로 경험한 변화. 사진은 문장 사이에 있어요. |
| 02 | `recipe` / `recipes` | 취향 테스트(`#box`) + 레시피 모아보기(`#grid`, 휴대폰 2열) |
| 03 | `why` | 십자화과 채소가 좋은 이유. 채소 SVG 그림 6개와 연구 2개(출처 포함) |
| 04 | `know-how` | 쉽게 만드는 노하우 3가지 |
| 05 | `items` | 레시피별 재료 아코디언(`#ingAcc`) + 추천 도구 카드(`#toolGrid`, 휴대폰 2열) |
| 06 | `easy` | 만들기 어렵다면? 제품 사진과 십자화과 스무디 링크 |
| 07 | `faq` | 자주 묻는 질문 3가지. 항상 맨 마지막에 둬요. |

레시피 상세 창(`openSheet`) 순서: 사진 → 제목과 한 줄 설명 → 이런 분께 잘 맞아요 → 준비 재료(한 줄 목록: 이름 · 양 · 제품 보기) → 만드는 방법(STEP) → 소분·보관 → 하단 고정 버튼(닫기 / 바쁜 날엔 간편하게)

## 내용 수정은 `<script>` 안의 데이터만 고치면 돼요

| 상수 | 역할 |
|---|---|
| `FORM_URL` | 구글폼 링크. 값을 넣으면 테스트 결과에 "7일 스무디 가이드 무료로 받기" 버튼이 생겨요. 지금은 비어 있어요. |
| `BUSY_URL` | 십자화과 채소 스무디 제품 링크예요(bit.ly). 상단 띠, 06 섹션 사진·버튼, 상세 창 하단 버튼에 같이 쓰여요. |
| `L` | 재료 상품: `[표시 이름, 쿠팡 링크, 이모지, 설명]`. 설명은 현재 화면에 표시하지 않아요. |
| `TOOLS` | 추천 도구: `[이름, 링크, 이미지 경로, 한 줄 배지, 설명]` |
| `R` | 레시피 6개: 이름, 색, 태그 문장, 이런 분께(why), 재료(ing), 기본 재료(base), 만드는 법(prep), tip(현재 표시 안 함), 링크 키 |
| `EXTRA` | 레시피별 사진 경로(img, ingImg), 레벨, 주재료, 맛. `img`가 비어 있으면 `jarSVG()`가 병 그림을 그려요. |
| `ING_LINK` | 재료 이름(R의 ing/base 첫 칸) → `L` 키 연결 |
| `Q` | 테스트 질문 7개. 각 선택지 `[아이콘, 제목, 설명, 점수]`. 점수 키는 yeondu/green/gosomi/pink/gold/ruby예요. |
| `ORDER` | 레시피 표시 순서 |

질문 점수를 바꾸면 모든 답 조합에서 6개 결과가 골고루 나오는지 node로 확인해요.

## 현재 쿠팡파트너스 링크

| 재료/도구 | 링크 |
|---|---|
| 냉동 유기농 콜리플라워 | https://link.coupang.com/a/iEfWeERuUe |
| 냉동 아보카도 | https://link.coupang.com/a/iEf19pJWMu |
| 유기농 양배추 | https://link.coupang.com/a/iEgU79xJD2 |
| 냉동 유기농 브로콜리 | https://link.coupang.com/a/ji3WxnOWaq |
| 유기농 적양배추 | https://link.coupang.com/a/iEhxvnApDE |
| 유기농 애호박 | https://link.coupang.com/a/iEhbL2PVDg |
| 유기농 레몬즙 | https://link.coupang.com/a/iEhcTlNEFU |
| 알룰로스 | https://link.coupang.com/a/iEhksNMpdk |
| 유기농 청경채 | https://link.coupang.com/a/iPkvLaSYyO |
| 유기농 시금치 | https://link.coupang.com/a/iPkQOgOgvZ |
| 친환경 인증 토마토 | https://link.coupang.com/a/iPkVcees6n |
| 유기농 배추 | https://link.coupang.com/a/iPkZMXx6xU |
| 무농약 찐 비트 | https://link.coupang.com/a/iPlbgY8Jjg |
| 눈금 유리병 | https://link.coupang.com/a/iEfxj12OFE |
| 스테인리스 깔때기 | https://link.coupang.com/a/iPleFH11aK |
| AMT 찜기 | https://link.coupang.com/a/iEfNKKSNdk |
| 바이타믹스 블렌더 | https://link.coupang.com/a/iEfPtaDzm8 |
| 십자화과 채소 스무디 (BUSY_URL) | https://bit.ly/4zu2xqd |

## 디자인 규칙

- **휴대폰 화면이 기준이에요.** 페이지가 길어지지 않게 하고, 카드는 2열로 배치해요. 그리드는 `repeat(2,minmax(0,1fr))`로 칸 너비를 똑같이 맞춰요.
- 강조 글씨는 **#FF9000**(`--hl`)을 써요. 버튼과 진행 바는 `--accent` #F57F00, 작은 라벨은 `--accent-deep` #C86400, 연한 배경은 `--accent-soft` #FFF1DE예요. 초록색은 쓰지 않아요. 스무디 색은 예외예요.
- 글꼴은 Noto Sans KR이고, `word-break:keep-all`을 써요.
- 히어로 문구: "만성염증, 장 건강을 위한 채소 습관" / (주황) "나에게 딱 맞는 스무디 찾고 / 쉽게 시작하세요." 휴대폰에서는 `.mbr` 줄바꿈으로 세 줄이에요.
- 상단 메뉴 바는 없어요(사용자가 지움). "직접 만들어 봤어요" 배지, 신채소의 한마디, 체크 문구 줄도 지운 상태예요. 다시 넣지 않아요.
- 고친 뒤에는 Playwright로 390px, 360px 화면을 캡처해서 확인해요.

## 내용(편집) 원칙

- 단정적인 건강 효과 표현을 쓰지 않아요("염증을 없앤다" 대신 상황·습관 중심으로 써요). 거짓 통계도 쓰지 않아요.
- 경험담은 사용자가 직접 겪은 것만 써요. 사용자가 바쁜 날 이 스무디 제품을 마신다고 쓰지 않아요.
- 레시피는 닥터라이블리 레시피를 참고했어요. "라이블리 스무디 레시피를 참고했어요" 문구와 푸터 출처(닥터라이블리, 로단테염증해방라이프)를 유지해요. 라이블리 레시피표 이미지는 쓰지 않아요.
- 쿠팡파트너스 고지 문구를 링크 근처와 푸터에 유지해요.
- 01 섹션의 "개인의 경험이며, 사람마다 결과는 다를 수 있어요" 문구와 FAQ의 "기저질환이 있다면 담당 의사와 상담하세요" 문구를 유지해요.

## 남은 일

- 구글폼 링크를 받으면 `FORM_URL`에 넣어요(전화번호 수집용).
- 그린, 고소미, 골드, 루비 스무디 사진을 받으면 `img/`에 넣고 `EXTRA`의 `img`/`ingImg`에 경로를 적어요.
