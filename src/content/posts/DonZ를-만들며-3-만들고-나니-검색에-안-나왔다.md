---
title: "DonZ를 만들며 #3 — 만들고 나니 검색에 안 나왔다: 사이드 프로젝트 SEO 수정기"
date: 2026-08-31
categories: ["SEO"]
tags: ["SEO", "canonical", "hreflang", "Next.js", "SPA", "i18n"]
---

> DonZ 제작기 3편. [1편](/posts/DonZ를-만들며-1-LLM을-안-부르기로-한-결정)이랑 [2편](/posts/DonZ를-만들며-2-생년월일-하나가-생각보다-어려웠다)은 "어떻게 만들었나"였고, 이번엔 만든 다음 얘기다. 코드는 잘 도는데 검색엔 안 나왔다. 클라이언트 컴포넌트 + 다국어 + 커스텀 도메인 이전이 한꺼번에 겹친, 사이드 프로젝트 SEO 삽질 기록.

## 0. 모든 라우트 제목이 똑같았다

제일 기본이 빠져 있었다. 도구가 여러 개(차 나이 `/age`, 궁합 `/compatibility`, 사주 차량 `/saju-car`)인데 **모든 라우트가 루트 레이아웃의 기본 title을 그대로** 쓰고 있었다. 검색 결과에 다 똑같은 제목으로 뜨니까, 어느 페이지도 자기 키워드로 잡힐 이유가 없었다.

그래서 라우트마다 자기 설명을 갖게 하는 것부터 고쳤는데, 여기서 클라이언트 컴포넌트 함정을 밟았다.

- `/age`는 `page.tsx`가 `'use client'`라서 `metadata`를 export할 수가 없다. → 그 라우트에 **서버 `layout.tsx`를 따로 만들고** title/description은 거기서 채웠다.
- `/saju-car` metadata는 한국어로 하드코딩돼 있었다. → 로케일별 메시지로 바꿨다.

## 1. 홈이 자기 소개를 못 하고 있었다

홈을 도구 허브(대시보드)로 바꿨는데, 사이트 전역 메타는 여전히 **차량 나이 계산기 하나만** 설명하고 있었다. 게다가 홈엔 카드 라벨 말고는 본문도 h1도 없어서, 크롤러 입장에선 "이 사이트가 뭐 하는 곳인지" 읽을 텍스트가 아예 없었다.

그래서 고친 것들:

- `meta.title/description/keywords`를 허브 기준(나이 계산 + 궁합 + 사주 추천)으로 5개 언어 전부 교체.
- 홈 `page.tsx`를 **서버 컴포넌트로 분리**(본문은 `dashboard.tsx`)해서 구조화 데이터를 붙일 수 있게 함.
- 홈 본문에 **h1 + 리드 문구 + "할 수 있는 것" 섹션** 추가(도구 3개 × 2문장, 각 제목은 해당 라우트로 가는 내부 링크).
- **JSON-LD 분리** — 루트 레이아웃은 `WebSite`, 홈은 `ItemList`(도구 3개를 각각 이름·설명·URL·무료 `Offer`가 있는 `WebApplication`으로).
- 5개 언어에서 제각각이던 브랜드명을 **DonZ로 통일**.

그 다음엔 화면 배치 때문에 h1이랑 리드를 카드 그리드 아래로 내렸다. **문서 안에 있고 description이랑 내용이 맞으면, 화면상 위치가 색인 여부를 좌우하진 않는다**고 봤다. (가중치에 영향이 전혀 없다고까진 못 하겠지만, 차이는 작다.) SEO 때문에 레이아웃을 억지로 비틀 필요는 없었다.

## 2. URL 이름이 아무 말도 안 하고 있었다

원래 라우트는 `/ilju`였다. 근데 "ilju"를 검색창에 치는 사람은 아무도 없다. URL 슬러그는 원래 약한 랭킹 신호라서 이것 때문에 순위가 갈리진 않지만, 검색 결과에 보이는 URL이 무슨 페이지인지 하나도 말해주지 못하는 건 손해다. 그래서 `/saju-car`로 옮겼다.

- `src/app/ilju` → `src/app/saju-car`, `public/ilju` → `public/saju-car`.
- sitemap, 대시보드 카드 href(5개 로케일), 공유 링크 경로, 캐릭터 SVG 경로를 **한 번에** 수정.
- 아직 색인 전이라 리다이렉트는 안 걸었다(`/ilju`는 404). 대신 옮기기 전에 퍼진 `/ilju/share/...` 공유 링크가 있었다면 그건 깨진다. 출시 직후라 그 정도는 감수했는데, 공유가 이미 돌고 있었다면 301을 거는 게 맞다.
- 도메인 모듈 `src/lib/ilju`는 그대로 뒀다. 이건 **개념 이름**이라서. URL 슬러그랑 코드 안의 이름은 다른 문제다.

## 3. 다국어라 URL이 언어마다 하나씩 생긴다

5개 로케일(ko/en/ja/zh/ar)을 지원하면, 언어마다 **크롤러가 접근할 수 있는 자기 URL**이 있어야 한다(hreflang). 라우팅은 Next 16 프록시로 처리했다.

```ts
// proxy.ts — 기본(ko)은 무접두 루트, 나머지는 접두 경로
// /ko/... -> 무접두 canonical (기본 로케일의 중복 URL 방지)
if (pathLocale === defaultLocale) {
  url.pathname = pathname.replace(/^\/ko(?=\/|$)/, '') || '/';
  const res = NextResponse.redirect(url);
  res.cookies.set(LOCALE_COOKIE, defaultLocale, { path: '/', maxAge: ONE_YEAR });
  return res;
}
// /en, /ja, ... -> 공유 라우트 트리로 rewrite + 로케일/경로 헤더 전달
if (pathLocale) {
  headers.set('x-locale', pathLocale);
  headers.set('x-pathname', pathname);
  return NextResponse.rewrite(url, { request: { headers } });
}
// 무접두 경로(ko)도 같은 헤더를 달아 NextResponse.next()로 넘긴다
headers.set('x-locale', defaultLocale);
headers.set('x-pathname', pathname);
```

canonical은 실제 경로를 `x-pathname` 헤더로 받아서 로케일별로 만든다.

```ts
// layout.tsx — generateMetadata
const suffix = stripLocalePrefix(store.get('x-pathname') || '/');
const canonical = localizePath(locale, suffix);
const languages = { 'x-default': localizePath(defaultLocale, suffix) };
for (const loc of locales) languages[loc] = localizePath(loc, suffix);
return { metadataBase: new URL(SITE_URL), alternates: { canonical, languages }, /* … */ };
```

sitemap도 4개 경로 × 로케일마다 엔트리를 만들고, 각각에 `x-default` + 언어별 `alternates`를 붙였다. 기본 로케일을 무접두로 리다이렉트한 이유도 이거다. 안 그러면 `/`랑 `/ko/`가 내용이 같은 중복 URL이 돼버린다.

## 4. 중복 콘텐츠 막기

반대로 색인되면 안 되는 것들도 있다.

- **공유 페이지**(`/share/[data]`, `/saju-car/share/[data]`)엔 `noindex`. 결과 조합마다 URL이 생겨서 사실상 무한 중복 콘텐츠다. 사이트맵에도 안 넣었다.
- **preview·로컬 배포는 크롤 자체를 차단.** Vercel 프리뷰는 커밋마다 임시 URL이 생기는데, 이게 색인되면 사이트 전체가 복제된다.

```ts
// robots.ts — production 배포만 크롤 허용
if (process.env.VERCEL_ENV !== 'production') {
  return { rules: { userAgent: '*', disallow: '/' } };
}
return { rules: { userAgent: '*', allow: '/' }, sitemap: `${SITE_URL}/sitemap.xml`, host: SITE_URL };
```

> 💡 robots `disallow`는 *크롤*을 막는 거지 *색인*을 막는 게 아니다. 외부 링크가 걸려 있으면 URL만 색인될 수도 있다. 실제로 색인을 막아주는 건 Vercel이 프리뷰 배포에 기본으로 붙이는 `X-Robots-Tag: noindex` 헤더고, robots.ts는 크롤 낭비를 줄이는 보조 장치 정도로 보면 된다.

## 5. 도메인 하나로 모으기

마지막은 커스텀 도메인 이전(`vercel.app` → `www.east2lab.com`)이었다. 이건 의외로 하나도 안 아팠는데, 그 전에 **절대 URL을 한 군데서만 만들도록** 정리해뒀기 때문이다. canonical·hreflang·OG·sitemap·robots·JSON-LD가 layout·robots·sitemap 세 곳에 각각 하드코딩돼 있던 걸 `lib/site.ts` 하나로 모았다.

```ts
// site.ts — 크롤러가 보는 모든 절대 URL의 단일 출처
export const SITE_URL =
  (process.env.NEXT_PUBLIC_SITE_URL ?? 'https://www.east2lab.com').replace(/\/$/, '');
```

덕분에 도메인 이전은 환경변수 한 줄 바꾸는 걸로 끝났다.

> 💡 곁다리로, 분석 쪽에도 비슷한 구멍이 있었다. Firebase Analytics 초기화할 때 찍히는 자동 `page_view`가 처음 `/`에서 한 번만 잡히고, 클라이언트 라우트 전환은 집계가 안 됐다. (GA4 웹 스트림의 향상된 측정에서 "브라우저 기록 이벤트 기반 페이지 변경"이 켜져 있으면 `pushState` 전환도 잡히니까, 같은 증상이면 스트림 설정부터 확인해보자.) 나는 `send_page_view:false`로 자동 전송을 끄고, 화면 전환마다 `trackScreen`으로 직접 보내서 같은 라우트 안의 입력/결과 화면까지 나눠서 보도록 했다.

## 정리

코드가 잘 도는 거랑 검색에 잡히는 건 완전히 다른 문제였다. 돌아보면 원칙은 두 개였다.

1. **라우트마다 자기 설명을 갖게 하기** — 공용 기본 메타에 묻어가면 아무 페이지도 안 잡힌다. title, h1, 구조화 데이터, 내부 링크까지.
2. **절대 URL은 한 군데서만 만들기** — canonical·hreflang·sitemap·robots·OG가 한 값에서 나오면, 도메인 이전이 환경변수 한 줄로 끝난다.

## 관련 작업

- 라우트별 metadata + 공유 noindex: `src/app/*/layout.tsx`, `generateMetadata`(`5513c5f`).
- 홈 허브 메타·h1·JSON-LD·DonZ 통일: `src/app/_components/dashboard.tsx`(`971b505`), h1 위치(`058fd6d`).
- 슬러그 이관 `/ilju → /saju-car`: sitemap·href·공유·SVG 동시 수정(`00df67c`).
- 로케일 라우팅·canonical·hreflang: `src/proxy.ts`, `src/app/layout.tsx`, `src/app/sitemap.ts`.
- 크롤 정책: `src/app/robots.ts`(production-only) + Vercel 프리뷰 기본 `X-Robots-Tag: noindex`.
- 절대 URL 단일 출처·도메인 이전: `src/lib/site.ts`, `NEXT_PUBLIC_SITE_URL`(`ae8ae90`).
- 앞 편: [#1 LLM을 안 부르기로 한 결정](/posts/DonZ를-만들며-1-LLM을-안-부르기로-한-결정) · [#2 생년월일 하나가 생각보다 어려웠다](/posts/DonZ를-만들며-2-생년월일-하나가-생각보다-어려웠다)
