<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="DevHunt Scraper API by Piloterr – scrape DevHunt data as JSON" width="100%"></a>
</p>

# DevHunt Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr DevHunt Scraper API** lets you extract public data from DevHunt as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Devhunt Product API** — Fetch one DevHunt tool from its URL or slug.
- **Devhunt Search API** — List DevHunt tools from the homepage, a category URL, or a keyword.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Devhunt Product API](#devhunt-product-api) | `/v2/devhunt/product` | 100 | Fetch one DevHunt tool from its URL or slug. |
| [Devhunt Search API](#devhunt-search-api) | `/v2/devhunt/search` | 100 | List DevHunt tools from the homepage, a category URL, or a keyword. |

## Table of contents

- [How it works](#how-it-works)
- [Devhunt Product API](#devhunt-product-api)
- [Devhunt Search API](#devhunt-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Devhunt Product API

Fetch one DevHunt tool from its URL or slug.

`GET | POST https://api.piloterr.com/v2/devhunt/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A DevHunt tool URL or slug. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/devhunt/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "spring-prompt",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DevhuntProduct = {
  url?: string;
  logo?: string;
  name?: string;
  rank?: number;
  slug?: string;
  price?: number;
  pricing?: string;
  tagline?: string;
  upvotes?: number;
  website?: string;
  currency?: string;
  features?: string[];
  categories?: string[];
  updated_at?: string;
  description?: string;
  impressions?: number;
  screenshots?: string[];
  published_at?: string;
  price_display?: string;
  comments_count?: number;
  maker_links_back?: boolean;
};

const params = new URLSearchParams({
  "query": "spring-prompt",
});

const response = await fetch(`https://api.piloterr.com/v2/devhunt/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DevhuntProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/devhunt/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "spring-prompt"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://devhunt.org/tool/spring-prompt",
  "logo": "https://devhunt-images.b-cdn.net/1795599419393-gxjkwv-logo-220.png?width=160",
  "name": "Spring Prompt",
  "rank": 1,
  "slug": "spring-prompt",
  "price": 49,
  "pricing": "Subscription",
  "tagline": "Self-improving prompt evals: score, rewrite & cut model costs (MCP, CI, SDK)",
  "upvotes": 35,
  "website": "https://springprompt.com/?ref=devhunt",
  "currency": "USD",
  "features": [
    "Prompt scoring",
    "Automated rewrites"
  ],
  "categories": [
    "AI",
    "MCP"
  ],
  "updated_at": "2026-12-05",
  "description": "Self-improving prompt evals: score, rewrite & cut model costs (MCP, CI, SDK) - In our published study, Claude Code's own rewrite of a sal…",
  "impressions": 3132,
  "screenshots": [
    "https://devhunt-images.b-cdn.net/1795599419393-gxjkwv-logo-220.png?width=512",
    "https://devhunt-images.b-cdn.net/1796607669593-mmbwfz-card-3-gallery-1270x760.png?width=750"
  ],
  "published_at": "2026-12-08",
  "price_display": "$49",
  "comments_count": 18,
  "maker_links_back": true
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `rank` | integer |  |
| `slug` | string |  |
| `price` | integer |  |
| `pricing` | string |  |
| `tagline` | string |  |
| `upvotes` | integer |  |
| `website` | string |  |
| `currency` | string |  |
| `features` | string[] |  |
| `categories` | string[] |  |
| `updated_at` | string |  |
| `description` | string |  |
| `impressions` | integer |  |
| `screenshots` | string[] |  |
| `published_at` | string |  |
| `price_display` | string |  |
| `comments_count` | integer |  |
| `maker_links_back` | boolean |  |

## Devhunt Search API

List DevHunt tools from the homepage, a category URL, or a keyword.

`GET | POST https://api.piloterr.com/v2/devhunt/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, the DevHunt homepage, or a /tools/{category} URL. Page belongs on the URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/devhunt/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://devhunt.org/tools/ai",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DevhuntSearch = {
  results?: {
    id?: string;
    url?: string;
    logo?: string;
    name?: string;
    rank?: number;
    slug?: string;
    pricing?: string;
    tagline?: string;
    upvotes?: number;
    categories?: string[];
    impressions?: number;
    launched_on?: unknown;
    upvotes_today?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://devhunt.org/tools/ai",
});

const response = await fetch(`https://api.piloterr.com/v2/devhunt/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DevhuntSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/devhunt/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://devhunt.org/tools/ai"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "43476010",
      "url": "https://devhunt.org/tool/spring-prompt",
      "logo": "https://devhunt-images.b-cdn.net/1795599419393-gxjkwv-logo-220.png?width=128",
      "name": "Spring Prompt",
      "rank": 1,
      "slug": "spring-prompt",
      "pricing": "Subscription",
      "tagline": "Self-improving prompt evals: score, rewrite & cut model costs (MCP, CI, SDK)",
      "upvotes": 37,
      "categories": [
        "AI",
        "MCP"
      ],
      "impressions": 3527,
      "launched_on": null,
      "upvotes_today": 2
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 37,
    "total_pages": 1,
    "total_results": 37
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].rank` | integer |  |
| `results[].slug` | string |  |
| `results[].pricing` | string |  |
| `results[].tagline` | string |  |
| `results[].upvotes` | integer |  |
| `results[].categories` | string[] |  |
| `results[].impressions` | integer |  |
| `results[].launched_on` | null |  |
| `results[].upvotes_today` | integer |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Devhunt Product | Devhunt Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — DevHunt plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape DevHunt?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/devhunt/product` **100**, `/v2/devhunt/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the DevHunt API return?

Each endpoint returns structured JSON: **Devhunt Product** — `url`, `logo`, `name`, `rank`, `slug`, `price`; **Devhunt Search** — `results[]`, `results[].id`, `results[].url`, `results[].logo`, `results[].name`, `results[].rank`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [BetaList Scraper API](https://github.com/piloterr/betalist-scraper)
- [Fazier Scraper API](https://github.com/piloterr/fazier-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [Microlaunch Scraper API](https://github.com/piloterr/microlaunch-scraper)
- [OpenHunts Scraper API](https://github.com/piloterr/openhunts-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>DevHunt is a trademark of its respective owner. This repository is not affiliated with or endorsed by DevHunt. Examples are released under the MIT license.</sub>
