<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=devhunt-scraper"><img src="images/banner.png" alt="DevHunt Scraper API by Piloterr – scrape DevHunt data as JSON" width="100%"></a>
</p>

# DevHunt Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr DevHunt Scraper API** lets you extract public data from DevHunt as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Devhunt Product API** — Read one developer tool from DevHunt by URL or slug: pitch, website, categories, pricing, upvotes and comments, to research launches.
- **Devhunt Search API** — List developer tools on DevHunt by keyword, category page or this week's homepage, with rank, upvotes and pricing, to follow new launches.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Devhunt Product API](#devhunt-product-api) | `/v2/devhunt/product` | 100 | Read one developer tool from DevHunt by URL or slug |
| [Devhunt Search API](#devhunt-search-api) | `/v2/devhunt/search` | 100 | List developer tools on DevHunt by keyword, category page or this week's homepage, with rank, upvotes and pricing, to follow new launches. |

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

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Devhunt Product API

Read one developer tool from DevHunt by URL or slug: pitch, website, categories, pricing, upvotes and comments, to research launches.

`GET | POST https://api.piloterr.com/v2/devhunt/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | The tool to read: its DevHunt page URL (https://devhunt.org/tool/{slug}) or just the slug. |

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
  launched_on?: string;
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
  "rank": null,
  "slug": "spring-prompt",
  "price": 49,
  "pricing": "Subscription",
  "tagline": "The AI engineering toolkit for agents. Score your app's prompts, fix what fails",
  "upvotes": 65,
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
  "description": "The AI engineering toolkit for agents. Score your app's prompts, fix what fails - Spring Prompt is the AI engineering toolkit for coding …",
  "impressions": 5340,
  "launched_on": "2026-12-08",
  "screenshots": [
    "https://devhunt-images.b-cdn.net/1795599419393-gxjkwv-logo-220.png?width=512",
    "https://devhunt-images.b-cdn.net/1796607669593-mmbwfz-card-3-gallery-1270x760.png?width=750"
  ],
  "published_at": "2026-12-08",
  "price_display": "$49",
  "comments_count": 26,
  "maker_links_back": true
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | DevHunt page of the tool. |
| `logo` | string | URL of the logo image. |
| `name` | string | Name of the tool. |
| `rank` | number | Launch ranking of the tool; null when the page shows none. |
| `slug` | string | Identifier of the tool in its DevHunt URL. |
| `price` | integer | Price announced on the page, in the given currency. |
| `pricing` | string | Pricing model, for example Subscription. |
| `tagline` | string | One-line pitch shown under the name. |
| `upvotes` | integer | Number of upvotes from the community. |
| `website` | string | Official website of the tool, as linked by DevHunt. |
| `currency` | string | Currency code of the price. |
| `features` | string[] | Feature list published for the tool. |
| `categories` | string[] | Categories the tool is listed in. |
| `updated_at` | string | Last update date of the page (YYYY-MM-DD). |
| `description` | string | Summary text of the page; it may end with an ellipsis as published. |
| `impressions` | integer | Number of impressions shown for the page. |
| `launched_on` | string | Launch date of the tool on DevHunt (YYYY-MM-DD). |
| `screenshots` | string[] | URLs of the gallery images. |
| `published_at` | string | Publication date of the page (YYYY-MM-DD). |
| `price_display` | string | Price formatted with its symbol. |
| `comments_count` | integer | Number of comments on the page. |
| `maker_links_back` | boolean | Whether the maker's website links back to DevHunt. |

## Devhunt Search API

List developer tools on DevHunt by keyword, category page or this week's homepage, with rank, upvotes and pricing, to follow new launches.

`GET | POST https://api.piloterr.com/v2/devhunt/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, the DevHunt homepage URL, or a category page URL. The page number goes inside the URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/devhunt/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "mcp",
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
    id?: unknown;
    url?: string;
    logo?: string;
    name?: string;
    rank?: number;
    slug?: string;
    pricing?: unknown;
    tagline?: string;
    upvotes?: number;
    categories?: unknown[];
    impressions?: unknown;
    launched_on?: string;
    upvotes_today?: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "mcp",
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

{"query": "mcp"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": null,
      "url": "https://devhunt.org/tool/articos-mcp",
      "logo": "https://devhunt-images.b-cdn.net/1793010443035-u1mxvq-import.svg?width=64",
      "name": "Articos MCP",
      "rank": 1,
      "slug": "articos-mcp",
      "pricing": null,
      "tagline": "Test ideas and messaging with simulated buyers, in your MCP agent",
      "upvotes": 91,
      "categories": [],
      "impressions": null,
      "launched_on": "2026-10-27",
      "upvotes_today": null
    },
    {
      "id": null,
      "url": "https://devhunt.org/tool/redditapis",
      "logo": "https://devhunt-images.b-cdn.net/1792762382203-sogxws-rd-logo-220.png?width=64",
      "name": "RedditAPIs",
      "rank": 2,
      "slug": "redditapis",
      "pricing": null,
      "tagline": "Reddit MCP server and Reddit API alternative for AI agents",
      "upvotes": 82,
      "categories": [],
      "impressions": null,
      "launched_on": "2026-10-27",
      "upvotes_today": null
    }
  ],
  "pagination": {
    "next": "https://devhunt.org/tools/mcp?page=2",
    "page": 1,
    "per_page": 50,
    "total_pages": 5,
    "total_results": 220
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Tools: id, name, slug, url, tagline, logo, rank, upvotes, upvotes_today, impressions, pricing, categories, launched_on |
| `results[].id` | null |  |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].rank` | integer |  |
| `results[].slug` | string |  |
| `results[].pricing` | null |  |
| `results[].tagline` | string |  |
| `results[].upvotes` | integer |  |
| `results[].categories` | any[] |  |
| `results[].impressions` | null |  |
| `results[].launched_on` | string |  |
| `results[].upvotes_today` | null |  |
| `pagination` | object | page, per_page, total_results, total_pages, next |
| `pagination.next` | string |  |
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
- **One API key, hundreds of sources** — DevHunt plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape DevHunt?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/devhunt/product` **100**, `/v2/devhunt/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper) for plans.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=devhunt-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=devhunt-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=devhunt-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>DevHunt is a trademark of its respective owner. This repository is not affiliated with or endorsed by DevHunt. Examples are released under the MIT license.</sub>
