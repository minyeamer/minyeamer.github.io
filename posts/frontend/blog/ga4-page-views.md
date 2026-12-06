---
title: "Hugo 블로그 방문수 표시하기 - GA4와 Cloudflare Workers 연동"
date: "2026-12-07T00:49:31+09:00"
layout: "post"
description: >
  GA4 Data API와 Cloudflare Workers로 Hugo 블로그에 방문수와 게시글별 조회수를 표시하는 방법을 소개합니다.
  무료 플랜에서 Cron Trigger와 Workers KV로 통계 API를 만들고 서택스(SeoTax) 테마에 연결합니다.
cover: "https://dl.dropboxusercontent.com/scl/fi/7kkv6vwnjv71keesghuh2/ga4-pv-00-cover.webp?rlkey=t2zmbn97to5i1w0tgs9rlzg8a&raw=1"
thumbnail: "https://dl.dropboxusercontent.com/scl/fi/a6dngpg55a1e93ghhj1ns/ga4-pv-00-mobile.webp?rlkey=pyqw8s6lu6f524rev4jmezqye&raw=1"
categories: ["Frontend", "Blog"]
tags: ["Hugo", "서택스 테마", "GA4", "GA4 Data API", "Cloudflare Workers", "Workers KV", "Cron Trigger", "방문수", "조회수"]
series: ["Hugo 테마 만들기"]
---

{{< series "Hugo 테마 만들기" >}}

{{% hint info %}}
<i class="icon-magic"></i> **AI 요약 & 가이드**

Hugo 블로그의 사이드 메뉴에는 전체/오늘/어제 방문수를, 글 제목 아래에는 해당 글의 누적 조회수를 표시합니다.
Cloudflare Worker는 서비스 계정 키를 Secret에 보관하고, 10분마다 GA4 통계를 가져와 Workers KV에 저장합니다.
서택스 테마는 페이지당 한 번의 GET 요청으로 필요한 수치를 가져오며, 같은 응답 형식을 따르는 다른 API도 연결할 수 있습니다.

- **[방문수와 조회수 정의하기](#방문수와-조회수-정의하기)**: GA4의 `sessions`와 `screenPageViews` 지표, 방문수와 게시글별 조회수의 집계 기간 정의
- **[GA4 Data API 준비하기](#ga4-data-api-준비하기)**: Data API 활성화, 서비스 계정 생성, GA4 속성 읽기 권한 부여
- **[Cloudflare Worker 작성하기](#cloudflare-worker-작성하기)**: Cron으로 GA4 보고서 조회, Workers KV에 통계 저장, 공개 GET API 구현
- **[배포하고 API 응답 확인하기](#배포하고-api-응답-확인하기)**: Wrangler로 Worker 배포, `curl`로 방문수와 게시글별 조회수 응답 확인
- **[서택스 테마에 적용하기](#서택스-테마에-적용하기)**: `siteStats.endpoint` 설정, 사이드 메뉴의 방문수와 글 상단의 조회수 표시
{{% /hint %}}

티스토리에서 블로그를 운영할 때, 티스토리에서 수집되는 방문 통계를 보여줄 수 있었습니다.
현재 Github Pages에서 배포하는 방식의 Hugo 블로그로 이전한 뒤에도
이러한 방문 통계를 보여줄 수 있으면 좋겠다는 생각을 하고 있었습니다.

{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/t8c4bc28o4i0acfiqfhy7/ga4-pv-01-tistory-menu.webp?rlkey=8fltifr86rhrg35794pec97p1&raw=1"
  alt="티스토리 - 전체 방문자, 오늘, 어제"
  caption="티스토리 블로그 좌측 메뉴에서 확인할 수 있는 방문 통계" >}}

이전 글에서 Hugo Themes에 테마를 등록한 시점에서 서택스(SeoTax) 테마를 완성시켰다고 생각했는데,
이번에 블로그 방문자들에게 해당 블로그의 통계를 보여주는 기능을 새로 추가하기 위해
오랜만에 테마의 소스코드를 수정했습니다.

https://minyeamer.github.io 도메인을 사용하는 Minystory 블로그는
2025년부터 연동해 둔 Google Analytics 4(GA4) 데이터가 있었기에 기존 기록을 활용할 수 있었습니다.
통계를 보여주기 위해 별도의 서버 비용을 지불하고 싶지는 않아서,
API는 Cloudflare의 무료 플랜 범위에서 운영하기로 했습니다.

## 방문수와 조회수 정의하기

Hugo 블로그에서 보여줄 방문 통계는 블로그에 방문한 사용자 수에 대응되는 **방문수**와
각각의 개별 게시글에 대한 **조회수**입니다.

**방문수**는 티스토리에서 보여주던 방문 통계와 같은 지표인데, GA4에서는 `sessions`에 대응됩니다.
`sessions`는 사이트 또는 앱에서 시작된 세션수입니다. 한 사람이 여러 차례 방문하면
세션이 여러 개로 집계될 수 있지만, 한 세션에서 여러 페이지를 조회하면 세션 수는 1로 집계됩니다.
[API 측정기준 및 측정항목](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema#metrics)
문서에 따르면 `session_start` 이벤트가 발생한 횟수를 센다고 안내합니다.

**조회수**는 티스토리에서 보여주는 지표는 아니지만 개별 게시글이 어느 정도 노출되었는지
보여주면 좋을 것 같아서 추가했고, GA4에서는 `screenPageViews` 지표를 사용하기로 했습니다.
`screenPageViews`는 사용자가 조회한 앱 화면 또는 웹페이지의 수에 해당하고,
한 페이지 또는 한 화면을 반복해서 조회한 횟수도 집계에 포함됩니다.
동일한 문서에 따르면 `screen_view` 이벤트 수와 `page_view` 이벤트 수의 합으로 계산된다고 안내합니다.
추가로, 게시글별 조회수를 구분하기 위해 페이지 경로에 해당하는 `pagePath`를 측정기준으로 사용합니다.

Hugo 블로그에서 보여줄 지표를 표로 정리하면 다음과 같습니다.

| 표시 위치 | 응답 필드 | GA4 지표 | 조회 기간 |
| --- | --- | --- | --- |
| 사이드 메뉴 > 전체 방문수 | `total` | `sessions` | 수집 시작일부터 어제까지 |
| 사이드 메뉴 > 오늘 방문수 | `today` | `sessions` | 오늘 |
| 사이드 메뉴 > 어제 방문수 | `yesterday` | `sessions` | 어제 |
| 글 제목 아래 > 조회수 | `pageViews[경로]` | `screenPageViews` | 수집 시작일부터 어제까지, `pagePath`로 구분 |

날짜는 GA4 속성의 보고 시간대인 `Asia/Seoul`을 기준으로 계산했습니다.
전체 방문수에는 오늘 집계된 수치가 포함되지 않고, 글 조회수에도 같은 누적 범위를 적용했습니다.
GA4에서 제공하는 데이터 보고 기대치 문서의
[데이터 최신 상태](https://developers.google.com/analytics/devguides/reporting/data/v1/reporting-data-expectations?hl=ko#data_freshness)
문단에 따르면, 오늘 방문수는 GA4 자체의 처리 지연이 있어, 방문 직후에도 화면의 숫자가 그대로일 수 있습니다.

## 통계 수집과 표시 방식 정하기

GitHub Pages는 Hugo가 만든 HTML과 JavaScript 파일을 제공하는 정적 호스팅입니다.
페이지가 브라우저에 전달된 뒤 실행되는 JavaScript에는 비밀 정보를 안전하게 보관할 서버 측 공간이 없습니다.
GA4 Data API는 Analytics 속성에 접근할 인증 정보가 필요하므로,
브라우저에서 GA4에 직접 요청하려면 그 인증 정보를 공개 페이지에 노출해야 합니다.
서비스 계정 키를 JavaScript에 넣으면 누구나 내려받을 수 있어 이 방식은 사용할 수 없습니다.

대신 Cloudflare Worker가 서비스 계정 키를 Secret으로 보관하고,
Cron Trigger가 10분마다 GA4 Data API에서 통계를 가져와 Workers KV에 스냅샷으로 저장합니다.
Hugo 페이지는 공개 GET API를 한 번 호출해 KV에 저장된 집계 숫자만 받습니다.
이렇게 인증이 필요한 GA4 조회와 방문자에게 통계를 보여주는 일을 나누면,
키를 공개하지 않고도 정적 블로그에서 방문수와 조회수를 표시할 수 있습니다.

```mermaid
flowchart LR
  Cron["Cron Trigger · 10분마다"] --> Refresh["Worker · scheduled"]
  Refresh <-->|"보고서 요청과 응답"| GA4["GA4 Data API"]
  Refresh -->|"최신 스냅샷 저장"| KV["Workers KV"]
  Blog["Hugo 블로그"] <-->|"GET /stats · JSON"| API["Worker · fetch"]
  API -->|"스냅샷 읽기"| KV
```

## GA4 Data API 준비하기

Google Cloud에 이미 가입되어 있고, 블로그와 GA4가 연동되어 있음을 전제로
GA4 Data API를 사용하기 위한 준비 과정을 안내합니다.

### GA4 Data API 활성화하기

Google Cloud Console에서 프로젝트를 만들고
**Google Analytics Data API**를 활성화합니다.
상단의 검색창에 그대로 입력하거나, **API 및 서비스 → 라이브러리** 화면에서 찾아볼 수 있습니다.

![Google Analytics Data API 사용](https://dl.dropboxusercontent.com/scl/fi/aupmsmawsmxpz8szec2t0/ga4-pv-02-enable-ga4-data-api.webp?rlkey=dacmtq35dh4p3hlrjm5u7qmbk&raw=1)

### 구글 서비스 계정 만들기

**IAM 및 관리자 → 서비스 계정** 화면으로 이동해서 Worker가 사용할 서비스 계정을 만듭니다.
GA4 보고서 조회 권한은 뒤에서 Analytics 속성에 부여하므로,
Google Cloud 프로젝트 역할은 생략할 수 있습니다. 저는 뷰어(Viewer) 권한을 부여했습니다.

![서비스 계정 만들기](https://dl.dropboxusercontent.com/scl/fi/3gvoqy6ltptxnnejyhbfk/ga4-pv-03-create-service-account.webp?rlkey=ed84fcra2evflxb514lge6iq1&raw=1)

서비스 계정 화면으로 다시 이동하면 앞에서 생성한 서비스 계정의 이메일 주소를 확인할 수 있습니다.

![서비스 계정](https://dl.dropboxusercontent.com/scl/fi/n0cnl7m2jy9k5fgg4mjft/ga4-pv-04-service-account.webp?rlkey=msm4nex14d0chve6ljtfy1s6u&raw=1)

이어서 서비스 계정 상세 화면의 **키 → 키 추가 → 새 키 만들기** 화면에서 **JSON**을 선택합니다.
다운로드한 원본 키는 외부에 노출되지 않게 공개 저장소 밖에 보관하고,
뒤에서 Cloudflare Worker의 Secret으로 등록할 것입니다.

![새 키 만들기](https://dl.dropboxusercontent.com/scl/fi/xqclpz3z1bgr0j9djnixc/ga4-pv-05-create-key-json.webp?rlkey=xnkmftfgl942yxa08r0a4489v&raw=1)

### GA4 속성에 읽기 권한 부여하기

앞에서 만든 서비스 계정이 GA4 속성에 접근할 수 있도록 권한을 부여해야 합니다.
블로그와 연동된 Google Analytics의 **관리 → 계정 액세스 관리** 화면에서 **사용자 추가**를 클릭합니다.

![계정 액세스 관리](https://dl.dropboxusercontent.com/scl/fi/t4sj465uir00kbguyisaf/ga4-pv-06-account-access.webp?rlkey=3susnwg5he9pl1zxwebwpqbji&raw=1)

서비스 계정의 이메일 주소를 입력하고 **뷰어(Viewer)** 역할을 선택합니다.

![역할 및 데이터 제한 추가](https://dl.dropboxusercontent.com/scl/fi/9iiu4ll7pn6jvnh2jbe5r/ga4-pv-07-account-role.webp?rlkey=pbzicb0ynf3w5wt6btoa0p4fr&raw=1)

마지막으로 **관리 → 속성 세부정보** 화면에서 숫자로 된 **속성 ID**와 **보고 시간대**를 확인합니다.
여기서 확인한 속성 ID가 Cloudflare Worker의 `GA4_PROPERTY_ID` 값이 됩니다.
Hugo 블로그 설정에서 GA4 연동을 위해 등록한 `G-...` 형식의 측정 ID와는 용도가 다릅니다.

![속성 세부정보](https://dl.dropboxusercontent.com/scl/fi/un84824txzi5dkeo1ijpy/ga4-pv-08-property-id.webp?rlkey=rde9292rfeo5v48aiouhhi5ef&raw=1)

## Cloudflare Worker 작성하기

Cloudflare의 공식 CLI 도구인 Wrangler로 KV Namespace를 생성하고,
Worker의 코드를 작성하는 과정을 안내합니다.

### Wrangler와 KV 준비하기

별도의 디렉터리로 이동해서 Wrangler을 사용해 Cloudflare에 로그인합니다. 다음과 같이 Wrangler를 설치하고
[KV Namespace](https://developers.cloudflare.com/workers/wrangler/commands/kv/)를
만들 수 있습니다.

```bash
npm init -y
npm install -D wrangler@latest
npx wrangler login
npx wrangler kv namespace create HIT_COUNTER
```

`HIT_COUNTER`라는 명칭의 KV Namespace를 만들면 `id`가 반환됩니다.

```bash
 ⛅️ wrangler 4.171.0
────────────────────
Resource location: remote 

🌀 Creating namespace with title "HIT_COUNTER"
✨ Success!
To access your new KV Namespace in your Worker, add the following snippet to your configuration file:
{
  "kv_namespaces": [
    {
      "binding": "HIT_COUNTER",
      "id": "..."
    }
  ]
}
```

이후 Wrangler 프로젝트의 설정 파일 `wrangler.toml`을 다음과 같은 내용으로 생성하면서
`kv_namespaces` 테이블의 `id`에 앞서 전달받은 값을 입력합니다.

그리고, `vars` 테이블에는 앞서 GA4 속성 세부정보에서 확인한
**속성 ID**와 **보고 시간대**를 각각 `GA4_PROPERTY_ID`, `GA4_TIME_ZONE` 값으로 입력합니다.
`GA4_START_DATE`는 전체 방문수 및 조회수의 기준일로 GA4 데이터 집계가 시작된 날짜를 작성합니다.

```toml
# wrangler.toml
name = "minystory-ga4-api"
main = "src/index.js"
compatibility_date = "2026-12-05"

[vars]
GA4_PROPERTY_ID = "YOUR_GA4_PROPERTY_ID"
GA4_START_DATE = "2025-10-20"
GA4_TIME_ZONE = "Asia/Seoul"
ALLOWED_ORIGIN = ["https://minyeamer.github.io"]

[[kv_namespaces]]
binding = "HIT_COUNTER"
id = "YOUR_KV_NAMESPACE_ID"

[triggers]
crons = ["*/10 * * * *"]
```

[Cron Trigger](https://developers.cloudflare.com/workers/configuration/cron-triggers/)는
UTC 기준으로 실행됩니다. 10분 간격은 Worker를 깨우는 주기이고,
보고서에서 오늘과 어제를 나누는 기준은 코드에서 사용하는 `GA4_TIME_ZONE`입니다.

### 서비스 계정 인증하기

여기서부터는 Worker 코드를 부분 별로 나눠서 설명하겠습니다.

Worker 코드의 첫 부분에서는 Secret에 있는 JSON을 읽습니다.
서비스 계정 이메일과 읽기 전용 OAuth 범위를 JWT에 넣고,
JSON의 개인 키를 Web Crypto API로 가져와 RS256으로 서명합니다.

서명한 JWT를 Google 토큰 엔드포인트에 보내 Access Token을 받아 두면,
한 번의 갱신 작업에서 여러 보고서 요청에 같은 토큰을 사용할 수 있습니다.

{{% details summary="Worker 코드 1 · 서비스 계정 인증" %}}
```javascript
// src/index.js
// GA4 보고서에 사용할 읽기 전용 액세스 토큰을 가져옵니다.
const SNAPSHOT_KEY = "snapshot";
const PAGE_REPORT_LIMIT = 10000;
const MAX_PATHS = 40;
const MAX_PATHS_LENGTH = 4000;

function base64Url(bytes) {
  let binary = "";
  for (const byte of bytes) binary += String.fromCharCode(byte);

  return btoa(binary)
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=+$/g, "");
}

function encodeJsonBase64Url(value) {
  return base64Url(new TextEncoder().encode(JSON.stringify(value)));
}

function pemToBytes(pem) {
  const base64 = pem
    .replace(/-----BEGIN PRIVATE KEY-----/g, "")
    .replace(/-----END PRIVATE KEY-----/g, "")
    .replace(/\s/g, "");

  const binary = atob(base64);
  return Uint8Array.from(binary, (character) => character.charCodeAt(0));
}

async function getAccessToken(serviceAccountJson) {
  const serviceAccount = JSON.parse(serviceAccountJson);
  const now = Math.floor(Date.now() / 1000);

  const unsignedJwt = [
    encodeJsonBase64Url({ alg: "RS256", typ: "JWT" }),
    encodeJsonBase64Url({
      iss: serviceAccount.client_email,
      scope: "https://www.googleapis.com/auth/analytics.readonly",
      aud: serviceAccount.token_uri,
      iat: now,
      exp: now + 3600,
    }),
  ].join(".");

  const privateKey = await crypto.subtle.importKey(
    "pkcs8",
    pemToBytes(serviceAccount.private_key),
    { name: "RSASSA-PKCS1-v1_5", hash: "SHA-256" },
    false,
    ["sign"],
  );

  const signature = await crypto.subtle.sign(
    "RSASSA-PKCS1-v1_5",
    privateKey,
    new TextEncoder().encode(unsignedJwt),
  );

  const assertion =
    `${unsignedJwt}.${base64Url(new Uint8Array(signature))}`;

  const response = await fetch(serviceAccount.token_uri, {
    method: "POST",
    headers: {
      "content-type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({
      grant_type: "urn:ietf:params:oauth:grant-type:jwt-bearer",
      assertion,
    }),
  });

  if (!response.ok) {
    throw new Error(`Google OAuth failed: ${response.status}`);
  }

  const tokenData = await response.json();
  return tokenData.access_token;
}
```
{{% /details %}}

### GA4 보고서 조회 및 저장하기

`runReport()` 함수는 숫자형 속성 ID가 들어간 주소에 Bearer 토큰과 보고서 조건을 보냅니다.
세션 보고서는 날짜 범위에 해당하는 값 하나를 읽고, 조회수 보고서는 `pagePath`를 기준으로 행을 나눕니다.
한 번에 최대 10,000행씩 요청하고, 읽은 행만큼 `offset`을 옮겨 나머지 경로를 가져옵니다.

`refreshSnapshot()` 함수에서는 세 가지 집계 기간의 세션 보고서와 경로별 조회수 보고서를 병렬로 읽습니다.
모든 보고서가 성공한 뒤에만 `HIT_COUNTER`의 `snapshot` 키에 JSON을 씁니다.
도중에 오류가 나면 기존 스냅샷이 유지되므로, 이미 집계된 수치는 계속 제공할 수 있습니다.

{{% details summary="Worker 코드 2 · 날짜 계산, 보고서 조회, KV 저장" %}}
```javascript
// src/index.js
// 보고 시간대 기준으로 날짜를 나눈 뒤 최신 통계 한 묶음을 저장합니다.
function dateInTimeZone(date, timeZone) {
  const parts = new Intl.DateTimeFormat("en-US", {
    timeZone,
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
  }).formatToParts(date);

  const values = Object.fromEntries(
    parts.map(({ type, value }) => [type, value]),
  );

  return `${values.year}-${values.month}-${values.day}`;
}

function shiftDate(dateString, days) {
  const date = new Date(`${dateString}T12:00:00Z`);
  date.setUTCDate(date.getUTCDate() + days);
  return date.toISOString().slice(0, 10);
}

async function runReport(env, token, requestBody) {
  const response = await fetch(
    `https://analyticsdata.googleapis.com/v1beta/properties/${env.GA4_PROPERTY_ID}:runReport`,
    {
      method: "POST",
      headers: {
        authorization: `Bearer ${token}`,
        "content-type": "application/json",
      },
      body: JSON.stringify(requestBody),
    },
  );

  if (!response.ok) {
    // 응답 본문에는 내부 세부 정보가 있을 수 있으므로 브라우저로 전달하지 않습니다.
    throw new Error(`GA4 runReport failed: ${response.status}`);
  }

  return response.json();
}

function firstMetricValue(report) {
  return Number(report.rows?.[0]?.metricValues?.[0]?.value ?? 0);
}

async function getSessionCount(env, token, startDate, endDate) {
  const report = await runReport(env, token, {
    dateRanges: [{ startDate, endDate }],
    metrics: [{ name: "sessions" }],
  });

  return firstMetricValue(report);
}

async function getPageViews(env, token, startDate, endDate) {
  const pageViews = {};
  let offset = 0;

  while (true) {
    const report = await runReport(env, token, {
      dateRanges: [{ startDate, endDate }],
      dimensions: [{ name: "pagePath" }],
      metrics: [{ name: "screenPageViews" }],
      limit: PAGE_REPORT_LIMIT,
      offset,
    });

    for (const row of report.rows ?? []) {
      const path = row.dimensionValues?.[0]?.value;
      const views = Number(row.metricValues?.[0]?.value ?? 0);

      if (typeof path === "string" && path.startsWith("/")) {
        pageViews[path] = views;
      }
    }

    const returnedRows = report.rows?.length ?? 0;
    offset += returnedRows;

    if (returnedRows < PAGE_REPORT_LIMIT || offset >= Number(report.rowCount ?? 0)) {
      break;
    }
  }

  return pageViews;
}

async function refreshSnapshot(env) {
  const serviceAccountJson = env.GA4_SERVICE_ACCOUNT_JSON;
  const token = await getAccessToken(serviceAccountJson);
  const timeZone = env.GA4_TIME_ZONE || "Asia/Seoul";

  const today = dateInTimeZone(new Date(), timeZone);
  const yesterday = shiftDate(today, -1);

  const [
    totalVisits,
    todayVisits,
    yesterdayVisits,
    pageViews,
  ] = await Promise.all([
    getSessionCount(env, token, env.GA4_START_DATE, yesterday),
    getSessionCount(env, token, today, today),
    getSessionCount(env, token, yesterday, yesterday),
    getPageViews(env, token, env.GA4_START_DATE, yesterday),
  ]);

  const snapshot = {
    total: totalVisits,
    today: todayVisits,
    yesterday: yesterdayVisits,
    pageViews,
  };

  // 네 보고서 조회가 모두 성공한 뒤에만 기존 KV 값을 교체합니다.
  await env.HIT_COUNTER.put(SNAPSHOT_KEY, JSON.stringify(snapshot));

  return snapshot;
}
```
{{% /details %}}

### 통계를 반환하는 API 만들기

`fetch()` 함수는 `GET /stats`로 들어온 요청에서 `paths` 파라미터를 읽고 KV를 한 번 조회합니다.
Worker는 반복된 `paths`도 처리할 수 있지만, 현재 테마는 글 페이지에서 경로 하나만 보냅니다.
경로는 최대 40개, 디코딩한 값의 길이 합계는 4,000자로 제한하고 중복값은 제거합니다.
요청 경로와 스냅샷의 경로가 정확히 일치하면 해당 조회수를 `pageViews`에 담습니다.

응답에는 방문수인 `total`, `today`, `yesterday`와 요청한 경로의 조회수를 담은 `pageViews`만 포함합니다.
`paths`가 없는 메인 페이지 등에서는 방문수와 빈 `pageViews`를 반환합니다.

{{% details summary="Worker 코드 3 · 공개 GET API, CORS, 정기 실행" %}}
```javascript
// src/index.js
// GET은 KV를 읽고 Cron은 GA4에서 새 스냅샷을 만듭니다.
function corsHeaders(origin, env) {
  const headers = {
    "content-type": "application/json; charset=utf-8",
    "cache-control": "public, max-age=60",
    "vary": "Origin",
  };

  if (origin && env.ALLOWED_ORIGIN.includes(origin)) {
    headers["access-control-allow-origin"] = origin;
    headers["access-control-allow-methods"] = "GET, OPTIONS";
    headers["access-control-allow-headers"] = "content-type";
    headers["access-control-max-age"] = "86400";
  }

  return headers;
}

function jsonResponse(data, env, origin, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: corsHeaders(origin, env),
  });
}

function readRequestedPaths(url) {
  const values = url.searchParams.getAll("paths");
  const rawLength = values.reduce((sum, value) => sum + value.length, 0);

  if (values.length > MAX_PATHS || rawLength > MAX_PATHS_LENGTH) {
    return { error: "Too many paths" };
  }

  const paths = [];

  for (const value of values) {
    // 경로만 허용하고 URL의 도메인, 쿼리, fragment는 받지 않습니다.
    if (
      !value.startsWith("/") ||
      value.startsWith("//") ||
      value.includes("?") ||
      value.includes("#")
    ) {
      return { error: "Invalid path" };
    }

    paths.push(value);
  }

  return { paths: [...new Set(paths)] };
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const origin = request.headers.get("Origin");

    if (request.method === "OPTIONS") {
      return new Response(null, {
        status: 204,
        headers: corsHeaders(origin, env),
      });
    }

    if (request.method !== "GET" || url.pathname !== "/stats") {
      return jsonResponse({ error: "Not found" }, env, origin, 404);
    }

    const requested = readRequestedPaths(url);
    if (requested.error) {
      return jsonResponse({ error: requested.error }, env, origin, 400);
    }

    try {
      const snapshot = await env.HIT_COUNTER.get(SNAPSHOT_KEY, "json");

      if (!snapshot) {
        return jsonResponse(
          { error: "Statistics have not been generated yet" },
          env,
          origin,
          503,
        );
      }

      // 다음 Cron 실행이 성공해 새 스키마로 덮어쓸 때까지 이전 스키마를 읽습니다.
      const storedViews = snapshot.pageViews ?? snapshot.postViews;
      const pageViews = {};
      for (const path of requested.paths) {
        if (Object.hasOwn(storedViews, path)) {
          pageViews[path] = storedViews[path];
        }
      }

      return jsonResponse(
        {
          total: snapshot.total ?? snapshot.totalVisits,
          today: snapshot.today ?? snapshot.todayVisits,
          yesterday: snapshot.yesterday ?? snapshot.yesterdayVisits,
          pageViews,
        },
        env,
        origin,
      );
    } catch {
      return jsonResponse(
        { error: "Statistics are temporarily unavailable" },
        env,
        origin,
        503,
      );
    }
  },

  async scheduled(_controller, env, ctx) {
    ctx.waitUntil(
      refreshSnapshot(env).catch((error) => {
        // 오류 로그에 Secret이나 GA4 응답 본문을 기록하지 않습니다.
        console.error("GA4 snapshot refresh failed:", error.message);
      }),
    );
  },
};
```
{{% /details %}}

{{% hint warning %}}
브라우저에서 블로그와 다른 도메인의 API를 호출하면 교차 출처 요청이 되므로,
Worker가 응답에 CORS 헤더를 보내야 브라우저가 그 응답을 읽을 수 있습니다.

`ALLOWED_ORIGIN`에는 허용할 출처를 배열로 입력합니다.
코드에서는 요청의 `Origin` 헤더가 `env.ALLOWED_ORIGIN` 배열에 포함될 때만
해당 출처를 `Access-Control-Allow-Origin` 응답 헤더에 설정합니다.

CORS는 브라우저의 응답 읽기를 제어할 뿐 API 접근을 인증하지 않으므로,
API에는 공개해도 되는 집계 숫자만 반환합니다.
{{% /hint %}}

## 배포하고 API 응답 확인하기

앞의 세 코드 블록을 순서대로 `src/index.js`에 작성한 뒤 배포합니다.
JSON 키 전체는 표준 입력을 통해 Worker Secret에 넣습니다.

```bash
npx wrangler deploy
npx wrangler secret put GA4_SERVICE_ACCOUNT_JSON < "/path/to/service-account.json"
```

첫 배포에서 `workers.dev`
[하위 도메인](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)을
지정해야 합니다. 실제 Worker 주소는 `<Worker 이름>.<하위 도메인>.workers.dev` 형태로 구성됩니다.
저는 하위 도메인을 `hit-count`로 정했습니다.

```bash
✔ Would you like to register a workers.dev subdomain now? … yes
✔ What would you like your workers.dev subdomain to be? It will be accessible at https://<subdomain>.workers.dev … hit-count
✔ Creating a workers.dev subdomain for your account at https://hit-count.workers.dev. Ok to proceed? … yes
Success! It may take a few minutes for DNS records to update.
```

최초 스냅샷이 생기기 전에 요청하면 `503`이 반환됩니다.
Secret 등록 후 첫 Cron 실행이 완료되면 먼저 공통 통계를 요청해 보고,
다음으로 실제 글 경로를 넣어 GET API가 정상적으로 작동하는지 확인합니다.

```bash
API_URL="https://minystory-ga4-api.hit-count.workers.dev/stats"

curl -i "$API_URL"

curl -i --get "$API_URL" \
  -H 'Origin: https://minyeamer.github.io' \
  --data-urlencode 'paths=/blog/hugo-blog-1/'
```

```json
{
  "total": 14104,
  "today": 17,
  "yesterday": 13,
  "pageViews": {
    "/blog/hugo-blog-1/": 2163
  }
}
```

처음 `/stats` 응답를 확인했을 때는 `200 OK`와 함께 `pageViews` 맵이 비어 있었습니다.
게시글 경로를 전달하지 않은 요청에는 방문수와 빈 `pageViews`가 오는 것이 정상입니다.

게시글 경로를 보냈는데도 비어 있다면 GA4의 `pagePath`와 Hugo의 상대 고유 링크를 비교합니다.
현재 구현은 정확히 일치하는 키를 사용하므로 끝 슬래시나 언어 접두사가 달라도 서로 다른 경로로 취급합니다.
브라우저에서만 통계가 안 보인다면 위 요청처럼 `Origin`을 넣어 `Access-Control-Allow-Origin` 헤더가 맞는지 확인합니다.

### 무료 플랜에서 사용량 확인하기

10분 간격이면 하루 144번의 정기 실행이 예정됩니다. 매번 성공한다면 KV에 스냅샷을 144번 쓰고,
경로별 보고서가 한 페이지에 들어오는 경우 GA4의 `runReport`는 하루 576회 호출합니다.
경로가 많으면 보고서를 더 읽고, OAuth 토큰 요청은 이 보고서 요청 수와 별개입니다.
페이지 방문으로 발생하는 GET은 집계된 KV를 한 번 읽으므로 글을 읽는 사람이 늘어도
GA4 보고서 호출량이 같은 비율로 늘어나지 않습니다.

Cloudflare 무료 플랜에서는 Worker 요청과 KV 읽기가 각각 하루 100,000건 한도입니다.
응답의 `Cache-Control: public, max-age=60`은 60초 동안 응답을 재사용할 수 있게 합니다.
요청이 실제로 Worker까지 도달하면 요청 수에 포함되며,
이 코드에서는 유효한 통계 GET을 처리할 때마다 KV를 읽습니다.

구체적인 내용은
[Workers 한도](https://developers.cloudflare.com/workers/platform/limits/),
[Workers KV 한도](https://developers.cloudflare.com/kv/platform/limits/)
문서를 참고할 수 있습니다.

Cloudflare UI에서 **Compute → Workers & Pages** 메뉴로 이동하면
Wrangler로 생성한 Worker를 확인할 수 있습니다.
동시에 해당 Worker의 하루 무료 사용량 100,000건 중 몇 건이 요청되었는지도 볼 수 있습니다.

![Workers & Pages](https://dl.dropboxusercontent.com/scl/fi/r08e5yxtssa22c0sy5b3x/ga4-pv-09-cloudflare-workers.webp?rlkey=9yz29nu3ef8iizlfa1v14qt6d&raw=1)

## 서택스 테마에 적용하기

Worker 응답을 확인한 뒤 블로그의 `config.yaml`에 공개 API 주소를 넣었습니다.
`params.siteStats.endpoint` 하나로 사이드 메뉴의 방문수와 글 상단의 조회수를
함께 활성화할 수 있습니다. API 주소를 생략하면 통계 HTML과 스크립트를 출력하지 않습니다.

<!-- config.yaml -->
```yaml
params:
  siteStats:
    endpoint: "https://minystory-ga4-api.hit-count.workers.dev/stats"
```

서택스 테마는 브라우저에서 인증 정보 없이 호출할 수 있는 GET API와 약속된 JSON 응답만 사용합니다.
API가 내부적으로 GA4를 사용하는지, Cloudflare를 사용하는지는 따지지 않습니다.
이것은 서택스 테마가 모든 사람들이 사용할 수 있는 공개된 테마이기 때문에
기대하는 응답 형식에 맞는 API라면 어떤 방식으로 만든 것이든 사용할 수 있게 하기 위함입니다.

### 사이드 메뉴와 글 상단의 레이아웃

사이드 메뉴의 `menu/nav.html`은 링크와 검색창 사이에서 `menu/stats.html`을 호출합니다.
이 템플릿은 출처가 되는 API 주소를 `data-stats-endpoint` 속성에 담고,
항목 이름과 숫자를 각각 `<dt>`와 `<dd>`로 짝지어 출력합니다.
`data-stats-metric` 속성의 값은 JSON 응답의 필드 이름과 같아서
하나의 반복문으로 세 숫자를 채울 수 있습니다.
처음 렌더링할 때는 `hidden`을 붙여 데이터가 도착하기 전까지 숫자가 비어 있는 메뉴를 숨깁니다.

```go-html
<!-- layouts/_partials/menu/stats.html -->
{{ with .Site.Params.siteStats.endpoint }}
<dl class="menu-stats" data-stats-endpoint="{{ . }}" hidden>
  {{ range $metric := slice "total" "today" "yesterday" }}
    {{ $label := printf "menu.stats.%s" $metric }}
    <div>
      <dt data-i18n-id="{{ $label }}" data-i18n-text>{{ i18n $label }}</dt>
      <dd data-stats-metric="{{ $metric }}"></dd>
    </div>
  {{ end }}
</dl>
{{ end }}
```

글 상단에서는 `baseof.html`의 `content-header`가 카테고리와 제목 아래에
`content/meta.html`을 배치합니다.
각 항목의 표시 조건은 개별 템플릿에서 판단하고,
`meta.html`은 작성 일시, 조회수, 읽는 시간을 표시하는 순서를 정합니다.

```go-html
<!-- layouts/baseof.html -->
{{ define "content-header" }}
  <header class="content-header">
    {{ partial "content/categories" . }}
    {{ partial "content/title" . }}
    {{ partial "content/meta" . }}
  </header>
{{ end }}
```

```go-html
<!-- layouts/_partials/content/meta.html -->
<div class="content-meta">
  {{ partial "content/meta-items/published-at" . }}
  {{ partial "content/meta-items/post-views" . }}
  {{ partial "content/meta-items/reading-time" . }}
</div>
```

`post-views.html`은 API 주소가 있고 현재 페이지가 게시글 섹션에 속하는 개별 글일 때만 렌더링합니다.
섹션 이름은 `params.posts.section`에서 읽고, 값이 없으면 기본으로 `posts`를 사용합니다.
`.RelPermalink`를 `data-stats-post-path`에 담아 현재 글의 경로를 스크립트에 넘깁니다.
다른 페이지에서는 이 요소가 렌더링되지 않으므로 사이트 방문수만 요청하게 됩니다.

```go-html
<!-- layouts/_partials/content/meta-items/post-views.html -->
{{- $showViews := and .Site.Params.siteStats.endpoint .IsPage (eq .Section (default "posts" .Site.Params.posts.section)) -}}
{{- if $showViews }}
<span class="content-meta-item content-post-views" data-stats-post-path="{{ .RelPermalink }}" hidden>
  {{- $count := printf `<span data-stats-count></span>` -}}
  <span data-i18n-id="post.views.format" data-i18n-text='{{ jsonify (dict "%d" "$[data-stats-count]") }}'>
    {{ replace (i18n "post.views.format" | default "Views %d") "%d" $count | safeHTML }}
  </span>
</span>
{{- end }}
```

라벨은 서택스 테마가 지원하는 모든 언어로 번역했습니다. 우측 하단 툴바의 지구본 아이콘을 통해 언어 전환 시,
`data-i18n-id`와 `data-i18n-text` 속성을 사용해 방문수 및 조회수 라벨이 해당 언어로 표시됩니다.
이 속성을 이용한 서택스 테마의 클라이언트 사이드 번역 방식은
[Hugo 동적 다국어 번역](/blog/hugo-seotax-3/#텍스트-요소-번역) 글을 참고해 주시기 바랍니다.

### 사이트 통계를 불러오는 스크립트

스크립트는 사이드 메뉴에서 API 주소를 읽고, 개별 글에서는 `URLSearchParams`로 `paths` 파라미터를 추가합니다.
요청에 쿠키나 인증 정보를 포함하지 않고, 하나의 JSON 응답에서 사이드 메뉴와 글 상단에 필요한 값을 각각 찾습니다.

사이드 메뉴의 방문수는 세 가지 지표(`total`, `today`, `yesterday`)가 모두 유효할 때만 표시하고,
글의 조회수는 `pageViews`에 현재 글의 경로가 있는지를 별도로 확인합니다.
숫자는 0 이상의 안전한 정수인지 검사한 뒤 `Intl.NumberFormat`으로 문서 언어에 맞춰 표시합니다.
따라서 조회수 0도 화면에 나오며, 요청이 실패하거나 해당 경로의 값이 누락된 경우에는 조회수 영역이 숨겨진 상태로 남습니다.

```javascript
// assets/js/partials/site-stats.js
(async function () {
  const sidebar = document.querySelector('[data-stats-endpoint]');
  if (!sidebar) return;

  const post = document.querySelector('[data-stats-post-path]');
  const metrics = [...sidebar.querySelectorAll('[data-stats-metric]')];
  const isCount = value => Number.isSafeInteger(value) && value >= 0;

  try {
    const url = new URL(sidebar.dataset.statsEndpoint, document.baseURI);
    if (post) url.searchParams.append('paths', post.dataset.statsPostPath);

    const response = await fetch(url, { credentials: 'omit' });
    if (!response.ok) return;

    const stats = await response.json();
    const formatter = new Intl.NumberFormat(document.documentElement.lang || undefined);
    const counts = metrics.map(element => stats[element.dataset.statsMetric]);

    if (counts.every(isCount)) {
      metrics.forEach((element, index) => {
        element.textContent = formatter.format(counts[index]);
      });
      sidebar.hidden = false;
    }

    if (post) {
      const views = stats.pageViews?.[post.dataset.statsPostPath];
      if (isCount(views)) {
        post.querySelector('[data-stats-count]').textContent = formatter.format(views);
        post.hidden = false;
      }
    }
  } catch {
  }
})();
```

이러한 스크립트는 `head.html`에서 `siteStats.endpoint`가 있을 때에만 불러오게 하여,
API 엔드포인트가 설정된 경우에만 스크립트를 불러와 불필요한 리소스 요청을 줄였습니다.

```go-html
<!-- layouts/_partials/head.html -->
{{- if .Site.Params.siteStats.endpoint }}
{{- $siteStatsJS := resources.Get "js/partials/site-stats.js" | resources.Minify | resources.Fingerprint }}
<script defer src="{{ partial `links/resource-precache` $siteStatsJS }}" {{ template `integrity` $siteStatsJS }}></script>
{{- end }}
```

### 테마 적용 결과 확인하기

로컬 Hugo 서버를 열어 사이드 메뉴의 방문수와 글 상단의 조회수가 기대했던 대로 나오는지 확인했습니다.

![Minystory 블로그](https://dl.dropboxusercontent.com/scl/fi/m2nhpepyjae060ipuek9d/ga4-pv-10-hugo-blog.webp?rlkey=1vctbpo0h7y5aqsic1dorokgo&raw=1)

개발자 도구의 Network 탭에서는 `/stats` 요청에 대해, 메인 페이지의 요청에는 `paths` 파라미터가 없고,
게시글 페이지의 요청에는 현재 글 경로가 `paths` 파라미터로 전달되는 것을 검증했습니다.

티스토리에서 보던 방문수 표시를 재현하고 싶어서 시작한 작업이었는데,
블로그에 이미 쌓여 있던 GA4 기록을 활용할 수 있었던 점이 가장 만족스러웠습니다.
이제 사이드 메뉴에서는 사이트 방문 추이를, 글에서는 그 글이 얼마나 읽혔는지를 바로 볼 수 있습니다.

통계를 공급하는 방식도 테마의 API 규격과 분리해 두었으니,
다른 서택스 사용자도 자신의 데이터로 같은 화면을 구성할 수 있습니다.
