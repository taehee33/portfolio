# CLAUDE.md — hth33-dev 포트폴리오

이 파일은 claude.ai 채팅에서 정한 내용을 Claude Code로 넘기기 위한 인수인계 문서입니다.
작업을 시작하기 전에 끝까지 읽고, "확인 필요" 항목은 저장소를 보고 채워 주세요.

## 프로젝트 개요

- 개인 프로젝트를 소개하는 포트폴리오 사이트이며, **Astro 정적 사이트**로 만듭니다.
- 저장소: `taehee33/portfolio` (GitHub 계정 `taehee33`)
- 배포: **Vercel (Hobby 플랜)**, https://hth33-dev.vercel.app
  - GitHub와 연동되어 있어 push하면 Vercel이 배포합니다. 어느 브랜치가 프로덕션인지는 확인이 필요합니다.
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
- `vercel.json` — AASA의 `Content-Type` 헤더와 옛 GR 경로(`/gr-everyday/privacy`, `/en/gr-everyday/...` 등)의 301 리디렉션

**URL을 바꾸면 안 되는 경로:** `/gr-everyday/` 아래 전부(`c/`, `r/`, 언어별 privacy·terms 포함), `vercel.json`의 리디렉션 원본 경로, `/.well-known/apple-app-site-association`.

### 프로덕션 브랜치
- **`main`** (README 기준 main에 push하면 Vercel이 자동 배포). 원격 브랜치도 `main` 하나뿐입니다.

### 다음에 할 작업
- [x] 로컬 Node를 26.15.0으로 올림(2026-12-15). 같은 Mac의 합주어플은 `engines`가 `<23`이고 `engine-strict=true`라서, Node 26에 맞추기 전까지 `npm install`이 막힙니다.
- [x] `package.json`의 `engines.node`를 `>=22.23.4`로 맞춤
- [x] Vercel 빌드 Node 버전이 22.23.4 이상인지 확인 (2026-12-15 배포 성공으로 확인)
- [x] 영어판 누락: `src/content/projects/en/nuxbt-fork.md` (2026-12-15 작성)
- [ ] (이전할 때) `vercel.json`의 헤더·리디렉션은 Vercel 전용 설정입니다. Cloudflare Pages로 가면 `_headers`/`_redirects`로 옮기고, GitHub Pages는 커스텀 헤더·서버 리디렉션을 지원하지 않으므로 AASA 헤더와 301 처리 방법을 따로 정해야 합니다.
- [ ] `site.config.ts`의 구글·네이버 소유권 확인 코드가 비어 있음(필요하면 채우기)
