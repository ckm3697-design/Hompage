# 삼원 홈페이지 관리 가이드

업로드해주신 템플릿을 기반으로 만든 **11개 페이지짜리 홈페이지**입니다. 상단 메뉴를 누르면
각각 별도의 HTML 파일로 이동합니다. jQuery·GSAP·Swiper가 `resources/js/plugin.js`에
모두 들어 있어서 별도 설치 없이 GitHub Pages에 그대로 올리면 동작합니다.

## 페이지 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 홈 — 메인 배너(현장 사진) + 흐르는 강점 배너 + WHY SAMWON 4개 카드 + 제품 카테고리 타일 |
| `about.html` | 회사소개 > 회사개요 (ABOUT SAMWON, Sourcing→Quality Test→Certified→Delivery) |
| `about-greeting.html` | 회사소개 > 인사말 (대표이사 사진 자리 포함) |
| `about-history.html` | 회사소개 > 회사 연혁 (세로 타임라인) |
| `products.html` | 제품안내 > 전선관 본품 |
| `products-cd.html` | 제품안내 > CD관 부속자재 |
| `products-hi.html` | 제품안내 > HI관 부속자재 |
| `products-elp.html` | 제품안내 > ELP관 부속자재 |
| `products-waterproof.html` | 제품안내 > 관로구방수장치·연결부속 |
| `products-etc.html` | 제품안내 > 기타 부속자재 |
| `contact.html` | 오시는 길 · 문의하기 (좌측 Google 지도 / 우측 주소·연락처) |

상단 메뉴는 **회사소개 / 제품안내 / 오시는 길 · 문의하기** 3개입니다(PC 드롭다운과
모바일 메뉴 모두). 지금 보고 있는 메뉴는 파란 밑줄로 표시됩니다.

## 폴더 구성

```
index.html ... contact.html          ← 11개 페이지
resources/
  css/
    setting.css, plugin.css, templatehouse.css, style.css   ← 템플릿 원본 (수정 금지)
    site-overrides.css                ← 삼원 전용 스타일 (색상·레이아웃은 여기서 수정)
  js/
    plugin.js, templatehouse.js, style.js, setting.js       ← 템플릿 원본 (수정 금지)
    site-custom.js                    ← 스크롤 애니메이션, 흐르는 배너
  images/            logo.png, logo_w.png                   ← 로고
  images_custom/     사진 파일들 (아래 표 참고)
  icons/             템플릿 기본 아이콘 (지도 버튼 등)
  icons_custom/      삼원용 아이콘
```

**건드리면 안 되는 파일**: `plugin.js`, `templatehouse.js`, `style.js`, `setting.js`,
`templatehouse.css`, `plugin.css`. 메뉴·애니메이션 동작을 담당하며, 수정하면 11개 페이지
전부에서 깨질 수 있습니다.

**색상 변경**: `site-overrides.css` 맨 위 `:root`의 `--primary`, `--secondary` 값만 바꾸면
버튼·포인트 색이 전체적으로 바뀝니다.

## 사진 교체

`resources/images_custom/`의 파일을 **같은 이름으로 덮어쓰면** 코드 수정 없이 바뀝니다.

| 위치 | 파일명 |
|---|---|
| 메인 배너 | `hero-main.jpg` |
| 회사개요 01 Sourcing | `about-sourcing.jpg` |
| 회사개요 02 Quality Test | `about-quality.jpg` |
| 회사개요 03 Certified | `about-certified.jpg` |
| 회사개요 04 Delivery | `about-delivery.jpg` |
| 인사말 대표이사 사진 | `ceo-photo.jpg` (아직 없음 — 올리면 자동 표시) |

- 가로 1400~1920px, 300~400KB 안팎으로 줄여서 넣으세요. 용량이 크면 사이트가 느려집니다.
- 회사개요 사진은 칸 비율에 맞춰 가장자리가 조금 잘립니다. 중요한 피사체는 가운데에 두세요.
- 메인 배너 글씨가 잘 안 읽히면 `site-overrides.css`의 `.properties-N4` 안 `rgba(10, 28, 52, ...)`
  마지막 숫자(클수록 어두워짐)를 조절하세요.

## 홈 화면

- **흐르는 강점 배너**: `index.html`의 `trust-marquee-group` 안 `<span>` 목록만 고치면 되고,
  이어 붙이는 복제와 속도 계산은 `site-custom.js`가 처리합니다. 속도는 같은 파일의
  `PX_PER_SEC` 숫자(클수록 빠름)로 조절합니다.
- **WHY SAMWON 카드**: `index.html`의 `why-preview-card` 4개에서 제목·문구를 고칩니다.
- **제품 타일**: `product-tile` 6개가 제품안내 6개 페이지로 연결됩니다.
- 요소에 `class="reveal-up"`을 붙이면 스크롤할 때 아래에서 위로 떠오르는 효과가 적용됩니다.

## 제품안내

제품은 **본품**(관 자체)과 **부속자재**(커넥터·커플링·캡 등, 관 종류별 페이지)로 나뉘고,
좌측 소분류 박스에서 이동합니다. 표의 한 줄은 아래 형태입니다.

```html
<tr>
  <td class="col-item">품목명</td>
  <td class="col-size"><span class="size-chip">16C</span><span class="size-chip">22C</span></td>
  <td class="col-note">비고(없으면 -)</td>
</tr>
```

- 품목 추가: `<tr>...</tr>` 한 덩어리를 복사해서 `<tbody>` 안에 붙여넣고 내용만 바꿉니다.
- 규격 추가·삭제: `<span class="size-chip">규격값</span>`을 복사하거나 지우면 됩니다
  (화면에는 값 사이에 `|` 구분선이 자동으로 들어갑니다).
- `products-waterproof.html`은 규격 옆에 **벽체두께** 칸이 하나 더 있습니다.
- 가격은 넣지 않았습니다. 상세 설명·사진이 생기면 이 표에 맞춰 추가할 수 있습니다.
- 새 카테고리(페이지)를 추가하려면 제품 페이지 6개 전부의 좌측 소분류 메뉴와
  헤더 메뉴(PC용·모바일용)에 링크를 똑같이 추가해야 합니다.

## 회사소개

- 좌측 소분류 박스(회사개요/인사말/회사 연혁)는 3개 페이지 모두에 같은 모양으로 들어 있습니다.
  항목을 추가하면 3개 파일 전부의 `subnav-list`에 똑같이 추가하세요.
- **회사 연혁** 한 줄 추가:
  ```html
  <div class="timeline-row reveal-up">
    <div class="timeline-dot">2027</div>
    <div class="timeline-card">
      <strong>태그(영문)</strong>
      <p>새로운 소식</p>
    </div>
  </div>
  ```
- **인사말**: `about-greeting.html`의 `greeting-lead`, `greeting-desc` 문단, 하단 이름을 고칩니다.

## 오시는 길 · 문의하기

- 좌측 지도는 **Google 지도**를 불러옵니다(주소만 맞으면 자동 표시). 핀이 건물과 어긋나 보이면
  Google 지도에서 위치 검색 → `공유` → `지도 퍼가기`의 HTML을 복사해 `<iframe ...></iframe>`
  부분을 통째로 교체하세요. 캡처한 이미지를 쓰려면 `<iframe>` 자리에
  `<img src="./resources/images_custom/내지도.png" alt="본사 지도" />`를 넣습니다.
- 보안을 위해 이름·연락처를 입력받는 **문의 양식을 두지 않았습니다**. 전화·이메일은 클릭해도
  앱이 열리지 않는 단순 텍스트 표시입니다. 홈페이지는 어떤 개인정보도 입력받거나 저장하지 않습니다.

## 회사 정보 수정

아래 정보는 **11개 페이지 전부**의 푸터에 들어 있습니다. 파일마다 `Ctrl+F`로 찾아 같은 방식으로
모두 바꿔주세요.

- 주소: `경기도 하남시 산곡동로 106번길 64 (하산곡동)` (`contact.html`에는 지도·링크에도 있음)
- 전화 `031-795-0616` / 이메일 `isamwon@naver.com` (`contact.html`에는 연락처 카드에도 있음)
- 맨 아랫줄: `사업자등록번호 126-81-55392 · 대표 최진식 · © 2026 SAMWON ELECTRIC INDUSTRIAL CO. ALL RIGHTS RESERVED`
- 인사말 하단 대표이사 이름은 `about-greeting.html`에 따로 있습니다.

## GitHub Pages 배포

1. github.com에서 새 저장소 생성 (Public)
2. 11개 HTML 파일과 `resources` 폴더 전체를 저장소 루트에 업로드 (`Add file` → `Upload files`)
3. `Settings` → `Pages` → Branch를 `main` / `/(root)` → Save
4. 1~2분 뒤 `https://내아이디.github.io/저장소이름/` 접속

## 자주 묻는 질문

- **수정한 내용이 안 보여요** → 저장 후 1~2분 기다린 뒤 강력 새로고침(Ctrl+Shift+R / Cmd+Shift+R),
  그래도 같으면 시크릿 창으로 열어보세요.
- **메뉴·애니메이션이 동작하지 않아요** → `resources/js/` 폴더 전체가 올라갔는지 확인하세요.
- **상단 메뉴가 스크롤에 따라 투명해졌으면 좋겠어요** → `site-overrides.css`의
  "네비게이션 바 색상 고정" 부분을 지우면 원래 템플릿 동작으로 돌아갑니다.
