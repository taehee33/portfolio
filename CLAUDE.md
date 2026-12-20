# CLAUDE.md — hth33-dev 포트폴리오

이 파일은 claude.ai 채팅에서 정한 내용을 Claude Code로 넘기기 위한 인수인계 문서입니다.
작업을 시작하기 전에 끝까지 읽고, "확인 필요" 항목은 저장소를 보고 채워 주세요.

## 프로젝트 개요

- 개인 프로젝트를 소개하는 포트폴리오 사이트이며, **Astro 정적 사이트**로 만듭니다.
- 저장소: `taehee33/portfolio` (GitHub 계정 `taehee33`)
- 배포: **Cloudflare Pages, https://hth33-dev.pages.dev** (아래 "Cloudflare 이전"). 옛 주소 https://hth33-dev.vercel.app 은 리디렉트 전용.
  - GitHub와 연동되어 있어 `main`에 push하면 배포됩니다. Vercel도 함께 배포되지만 AASA 말고는 전부 새 주소로 301만 보냅니다.
- 커밋 작성자 메일: `hth33.dev@gmail.com`

## 목표

- 해외에서도 볼 수 있도록 **한국어와 영어를 함께 지원**합니다.
- 한쪽 언어만 고치지 말고, 콘텐츠를 바꾸면 한/영 페이지를 함께 수정합니다.

## 사이트에 포함된 페이지

- 포트폴리오(프로젝트 소개)
- **GR Everyday 앱의 약관/지원 페이지**
  - 앱 쪽에서 이 페이지로 링크했을 수 있으니, 사용자와 먼저 상의하지 않고 **URL 경로를 바꾸지 않습니다**.

## 결정 사항과 배경

- **Vercel을 고른 이유:** 처음에는 GitHub(Pages)만으로 배포하는 방안도 검토했지만, 2026년 11월에 Vercel로 정했습니다.
- **나중에 옮길 가능성:** Vercel Hobby 플랜은 비상업 용도로만 쓸 수 있습니다. GR Everyday는 지금 무료 앱이지만, 상업화하면 **GitHub Pages나 Cloudflare로 옮길** 계획입니다.
  - 그러니 **순수 정적 출력(`output: 'static'`)을 유지**합니다.
  - Vercel 전용 기능(어댑터, 서버리스/Edge 함수, Vercel 전용 Analytics나 이미지 최적화 등)은 쓰지 않습니다. 꼭 필요하면 먼저 사용자에게 물어봅니다.

## Cloudflare 이전 (2026-12-15 결정)

- 이유: Vercel Hobby는 비상업용만 허용. 유료화 전에 옮김. GitHub Pages는 헤더·서버 리디렉션이 안 되고 상업적 사용이 애매해서 제외.
- 새 주소: **`hth33-dev.pages.dev`** (무료 기본 주소, 개인 도메인은 쓰지 않음).
- **현재 (2026-12-16):** 실제 사이트는 Cloudflare. Vercel은 같은 저장소로 계속 배포되지만 리디렉트 전용입니다(아래).
- 설정 파일: 실제 사이트는 `public/_redirects`·`public/_headers`. 옛 GR 경로 리디렉트를 바꾸면 `vercel.json`의 같은 규칙도 함께 고칩니다. Cloudflare 빌드 Node 버전은 `.node-version`.
- `site.config.ts`의 `url`(canonical·sitemap·hreflang)은 2026-12-15 Vercel 리디렉트 전환과 함께 새 주소로 바꿨습니다(canonical이 리디렉트되는 주소를 가리키지 않게).
- **Vercel 리디렉트 전용 (2026-12-15):** `vercel.json`은 모든 경로를 `https://hth33-dev.pages.dev/…`로 영구 리디렉트(Vercel은 308로 응답). 예외는 `/.well-known/apple-app-site-association` 하나: Apple은 AASA를 받을 때 리디렉트를 따라가지 않아서, 옛 GR 앱(1.1 이하, `applinks:hth33-dev.vercel.app`만 있음)과 이미 퍼진 vercel 레시피 링크가 앱으로 열리려면 Vercel이 직접 내보내야 합니다. 레시피 데이터는 `#` 뒤라 리디렉트 때 브라우저가 그대로 가져갑니다. Vercel 프로젝트는 지우지 않습니다(지우면 `hth33-dev.vercel.app` 이름이 풀려 남이 가져갈 수 있음).

**Vercel 주소를 쓰는 곳 (전환 때 고칠 것)**
- GR 앱(`../GR`): `Sources/Shared/RecipeLink.swift`(링크 생성·**한 호스트만 인식**), `App/GRMac.entitlements`·`iOSApp/GRiOS.entitlements`(`applinks:`), App Store Connect 지원·처리방침 URL(ko/en/ja), 문서(`APPSTORE.md`, `PLAN-recipe.md`, `docs/app-privacy-label.md`, `docs/launch-progress.md`, `scripts/legal-pages.py`, 마이그레이션 주석)
- Service Dashboard(`../Service Dashboard`): `services.json`, `site/status.json`
- GitHub 저장소 홈페이지 링크: `portfolio`, `claude-usage-bar`, `claude-christmas-mod`
- 이 저장소: `src/site.config.ts`, `gr-everyday/c`·`r` 페이지 주석
- 네이버 블로그 글, 크롬·웨일 스토어 설명, Ko-fi: 확인 결과 옛 주소 없음(5b)
- 고칠 필요 없음: Supabase(출처 제한 없음), `moment-img` 워커(CORS `*`), 로그인 리디렉트(앱 스킴만 씀)

**순서**
- [x] 1. Cloudflare용 파일 추가(`_redirects`, `_headers`, `.node-version`), `src/pages/404.astro`(없으면 Cloudflare가 없는 주소에 첫 화면을 200으로 보여 줌)
- [x] 2. Cloudflare Pages 프로젝트 `hth33-dev`를 이 저장소에 연결(2026-12-15. 빌드 `npm run build`, 출력 `dist`, 환경 변수 `NODE_VERSION=26.15.0`, GitHub 앱 권한은 `portfolio` 저장소만)
- [x] 3. 새 주소 점검: 전체 페이지, 리디렉션, AASA `Content-Type`, 404 (2026-12-15 통과)
- [x] 4. GR 앱: 두 호스트 모두 인식, 새 링크는 새 주소로, `applinks:`에 새 주소 추가(옛 주소 유지) (GR a8e1e66, 2026-12-15). App Store Connect 지원·처리방침 URL도 pages.dev로 바꿔 GR 1.1.1로 심사 제출(2026-12-16). 호스트 목록은 GR `Sources/Shared/RecipeLinkHosts.swift`
- [x] 5a. 전환: `site.config.ts` url, Service Dashboard, GitHub 홈페이지 링크 3개 (2026-12-16 확인)
- [x] 5b. 옛 주소 확인 (2026-12-20): 네이버 블로그 최근 글 50개(RSS), 크롬 웹스토어 설명, Ko-fi 프로필 모두 포트폴리오 주소 없음. 웨일 스토어는 페이지를 읽을 수 없어 확장 저장소의 `07_문서/스토어_등록정보.md` 원고로 확인(주소 없음)
- [x] 5c. 검색 등록(구글·네이버)을 새 주소로 (2026-12-20). 구글 Search Console: URL 접두어 속성, HTML 태그 확인, `sitemap-index.xml`·`sitemap-0.xml` 제출. 색인 요청은 새 속성이라 "할당량 초과"로 막힘. 네이버 서치어드바이저: HTML 태그 확인, `sitemap-index.xml` 제출. 두 확인 코드는 `site.config.ts`에 있으며 지우면 확인이 풀림
- [x] 6a. Vercel을 리디렉트 전용으로(AASA만 직접) + `site.config.ts` url 전환 (2026-12-15)
- [ ] 6b. 유료화 전에 Vercel 끄기: 끄는 대신 프로젝트는 남기는 쪽이 안전(위 이유). 끌 때는 옛 앱 사용자가 충분히 줄었는지 먼저 확인

## 작업 규칙

- 변경한 뒤에는 빌드가 통과하는지 확인합니다(`npm run build` 또는 이 프로젝트의 패키지 매니저 명령).
- 커밋과 push 전에 변경 내용을 요약해서 사용자에게 확인받습니다. push하면 바로 배포되기 때문입니다.
- 커밋 메시지는 짧고 명확하게 씁니다.

## 저장소 현황 (2026-12-15 확인)

### Astro 버전과 패키지 매니저
- Astro **7.4.12**, `@astrojs/sitemap` 3.7.x. 패키지 매니저는 **npm**(`package-lock.json`).
- Astro 7.4.12는 **Node >= 22.23.4**가 필요합니다(`package.json`의 `engines`도 `>=22.23.4`). 로컬 Mac은 Node 26.15.0(2026-12-15 설치).
- 빌드: `npm run build` → `dist/`. `output`은 따로 지정하지 않아 기본값(정적)이고, 어댑터는 없습니다.

### 다국어 구현
- **Astro 내장 i18n 라우팅**(`astro.config.mjs`): `defaultLocale: 'ko'`, `locales: ['ko', 'en']`, `prefixDefaultLocale: false`, `trailingSlash: 'always'`.
  - 한국어는 접두사 없이 `/`, `/projects/<slug>/`, 영어는 `/en/`, `/en/projects/<slug>/`.
- UI 문구: `src/i18n/ui.ts`(ko/en 사전).
- 프로젝트 콘텐츠: `src/content/projects/ko/`와 `en/`에 **같은 slug**로 둡니다(hreflang 자동 연결).
- **예외 — GR Everyday 페이지:** Astro i18n과 별개로 `/gr-everyday/[lang]/` 경로를 쓰고 **ko·en·ja 3개 언어**를 지원합니다. 문구는 `src/data/gr-everyday.json`에 있습니다. 이 페이지를 고칠 때는 일본어도 함께 수정합니다.

### 디렉터리 구조
- `src/pages/` — 라우트
  - `index.astro`, `projects/[...slug].astro` (한국어)
  - `en/index.astro`, `en/projects/[...slug].astro` (영어)
  - `gr-everyday/index.astro` — App Store 지원 URL. 브라우저 언어를 보고 `/gr-everyday/{ko,en,ja}/`로 보냄
  - `gr-everyday/[lang]/`, `[lang]/privacy/`, `[lang]/terms/` — 앱 지원·개인정보처리방침·약관
  - `gr-everyday/c/` (레시피 코드 링크), `gr-everyday/r/` (레시피 페이지) — 앱의 공유 링크·Universal Link 대상
  - `robots.txt.ts`
- `src/components/` — `HomePage`, `ProjectPage`, `GrEverydayPage`, `SupportBox`
- `src/layouts/Base.astro`, `src/styles/global.css`, `src/scripts/gr-recipe-lang.ts`
- `src/content.config.ts` — projects 컬렉션 스키마
- `src/site.config.ts` — 사이트 주소, 블로그, 후원 링크, 검색엔진 확인 코드
- `public/.well-known/apple-app-site-association` — iOS Universal Link(앱과 연결됨, 함부로 바꾸지 않음)
- `vercel.json` — 옛 Vercel 주소용: AASA의 `Content-Type` 헤더, 그 밖의 모든 경로를 새 주소로 301(옛 GR 경로는 바로 최종 주소로)
- `public/_redirects`, `public/_headers` — Cloudflare Pages(실제 사이트)의 헤더·옛 GR 경로 301. 옛 GR 경로를 바꾸면 `vercel.json`도 함께 고칩니다
- `.node-version` — Cloudflare 빌드용 Node 버전

**URL을 바꾸면 안 되는 경로:** `/gr-everyday/` 아래 전부(`c/`, `r/`, 언어별 privacy·terms 포함), `vercel.json`의 리디렉션 원본 경로, `/.well-known/apple-app-site-association`.

### 프로덕션 브랜치
- **`main`** (main에 push하면 Vercel·Cloudflare가 자동 배포). 원격 브랜치도 `main` 하나뿐입니다.

### 다음에 할 작업
- [x] 로컬 Node를 26.15.0으로 올림(2026-12-15). 같은 Mac의 합주어플은 `engines`가 `<23`이고 `engine-strict=true`라서, Node 26에 맞추기 전까지 `npm install`이 막힙니다.
- [x] `package.json`의 `engines.node`를 `>=22.23.4`로 맞춤
- [x] Vercel 빌드 Node 버전이 22.23.4 이상인지 확인 (2026-12-15 배포 성공으로 확인)
- [x] 영어판 누락: `src/content/projects/en/nuxbt-fork.md` (2026-12-15 작성)
- [ ] Cloudflare 이전 마무리 (위 "Cloudflare 이전"의 6b)
- [x] 구글·네이버 검색 등록 (2026-12-20, 위 5c)
