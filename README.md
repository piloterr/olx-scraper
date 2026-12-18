<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="OLX Scraper API by Piloterr – scrape OLX data as JSON" width="100%"></a>
</p>

# OLX Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr OLX Scraper API** lets you extract public data from OLX as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **OLX Ad API** — Read one OLX ad from its URL, including OLX Brazil.
- **OLX Search API** — Search OLX by keyword in Brazil or seven other countries.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [OLX Ad API](#olx-ad-api) | `/v2/olx/ad` | 100 | Read one OLX ad from its URL, including OLX Brazil. You get the price, the location, the seller, the attributes, and the Entrega Fácil and online payment flags. |
| [OLX Search API](#olx-search-api) | `/v2/olx/search` | 100 | Search OLX by keyword in Brazil or seven other countries. Set region=br for OLX Brazil in reais, sort by newest, filter by price, Entrega Fácil or online payment. Region defaults to Poland. |

## Table of contents

- [How it works](#how-it-works)
- [OLX Ad API](#olx-ad-api)
- [OLX Search API](#olx-search-api)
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

## OLX Ad API

Read one OLX ad from its URL, including OLX Brazil. You get the price, the location, the seller, the attributes, and the Entrega Fácil and online payment flags.

`GET | POST https://api.piloterr.com/v2/olx/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | OLX listing URL. |
| `region` | string | — | Ignored when query is a full URL. The host selects the country, for example `br` for olx.com.br. |
| `return_page_source` | boolean | — | When true, return raw HTML. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/olx/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://sp.olx.com.br/grande-campinas/games/consoles-de-video-game/playstation-2-fat-destrav-lindo-leitor-novo-1553134354",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OlxAd = {
  id?: number;
  url?: string;
  image?: string;
  price?: number;
  title?: string;
  images?: string[];
  region?: string;
  status?: unknown;
  currency?: string;
  latitude?: unknown;
  location?: {
    city?: string;
    region?: string;
    district?: string;
  };
  condition?: string;
  longitude?: unknown;
  old_price?: number;
  seller_id?: number;
  created_at?: string;
  negotiable?: unknown;
  parameters?: {
    name?: string;
    value?: string;
  }[];
  breadcrumbs?: {
    url?: string;
    name?: string;
  }[];
  description?: string;
  is_business?: boolean;
  is_promoted?: boolean;
  seller_name?: string;
  refreshed_at?: string;
  free_shipping?: boolean;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://sp.olx.com.br/grande-campinas/games/consoles-de-video-game/playstation-2-fat-destrav-lindo-leitor-novo-1553134354",
});

const response = await fetch(`https://api.piloterr.com/v2/olx/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OlxAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/olx/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://sp.olx.com.br/grande-campinas/games/consoles-de-video-game/playstation-2-fat-destrav-lindo-leitor-novo-1553134354"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 1553134354,
  "url": "https://sp.olx.com.br/grande-campinas/games/consoles-de-video-game/playstation-2-fat-destrav-lindo-leitor-novo-1553134354",
  "image": "https://img.olx.com.br/images/31/310688228456706.jpg",
  "price": 990,
  "title": "PlayStation 2 Fat destrav lindo, leitor NOVO",
  "images": [
    "https://img.olx.com.br/images/31/310688228456706.jpg"
  ],
  "region": "br",
  "status": null,
  "currency": "BRL",
  "latitude": null,
  "location": {
    "city": "Indaiatuba",
    "region": "SP",
    "district": "Jardim Morada do Sol"
  },
  "condition": "Usado - Excelente",
  "longitude": null,
  "old_price": 1090,
  "seller_id": 9807743,
  "created_at": "2026-11-15T16:27:49+00:00",
  "negotiable": null,
  "parameters": [
    {
      "name": "Marca do Console",
      "value": "Sony"
    },
    {
      "name": "Modelo",
      "value": "Playstation 2"
    }
  ],
  "breadcrumbs": [
    {
      "url": "https://www.olx.com.br/estado-sp",
      "name": "São Paulo"
    },
    {
      "url": "https://www.olx.com.br/estado-sp/grande-campinas",
      "name": "Grande Campinas"
    }
  ],
  "description": "Aparelho sem riscos, gaveta abre na primeira, leitor novo.",
  "is_business": false,
  "is_promoted": false,
  "seller_name": "example",
  "refreshed_at": "2026-11-15T16:27:49+00:00",
  "free_shipping": true
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer |  |
| `url` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `title` | string |  |
| `images` | string[] |  |
| `region` | string |  |
| `status` | null |  |
| `currency` | string |  |
| `latitude` | null |  |
| `location` | object |  |
| `location.city` | string |  |
| `location.region` | string |  |
| `location.district` | string |  |
| `condition` | string |  |
| `longitude` | null |  |
| `old_price` | integer |  |
| `seller_id` | integer |  |
| `created_at` | string |  |
| `negotiable` | null |  |
| `parameters[]` | object[] |  |
| `parameters[].name` | string |  |
| `parameters[].value` | string |  |
| `breadcrumbs[]` | object[] |  |
| `breadcrumbs[].url` | string |  |

## OLX Search API

Search OLX by keyword in Brazil or seven other countries. Set region=br for OLX Brazil in reais, sort by newest, filter by price, Entrega Fácil or online payment. Region defaults to Poland.

`GET | POST https://api.piloterr.com/v2/olx/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or OLX search URL. |
| `region` | string | — | Country code. Default `pl`. Ignored when query is a full URL. |
| `page` | number | — | Page number from 1. Page 2 does not repeat page 1 listing ids. |
| `benefit` | string | — | OLX Brazil only. Keep listings with one OLX Guarantee benefit. One value at a time. |
| `sort` | string | — | Order of the results. `newest` puts the latest listings first. Empty keeps the OLX relevance order. |
| `min_price` | number | — | Lowest price in the local currency. OLX Brazil filters whole reais, so decimals round down. |
| `max_price` | number | — | Highest price in the local currency. OLX Brazil filters whole reais, so decimals round up. Must not be below `min_price`. |
| `return_page_source` | boolean | — | When true, return raw HTML. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/olx/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "playstation 2",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OlxSearch = {
  results?: {
    id?: number;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    region?: string;
    currency?: string;
    location?: {
      city?: string;
      region?: string;
      district?: string;
    };
    condition?: string;
    old_price?: number;
    created_at?: string;
    negotiable?: unknown;
    is_business?: boolean;
    is_promoted?: boolean;
    free_shipping?: boolean;
    price_display?: string;
    delivery_enabled?: boolean;
    online_payment_enabled?: boolean;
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
  "query": "playstation 2",
});

const response = await fetch(`https://api.piloterr.com/v2/olx/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OlxSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/olx/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "playstation 2"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 1553134354,
      "url": "https://sp.olx.com.br/grande-campinas/games/consoles-de-video-game/playstation-2-fat-destrav-lindo-leitor-novo-1553134354",
      "image": "https://img.olx.com.br/images/31/310688228456706.jpg",
      "price": 990,
      "title": "PlayStation 2 Fat destrav lindo, leitor NOVO",
      "region": "br",
      "currency": "BRL",
      "location": {
        "city": "Indaiatuba",
        "region": "SP",
        "district": "Jardim Morada do Sol"
      },
      "condition": "Usado - Excelente",
      "old_price": 1090,
      "created_at": "2026-11-15T16:27:49+00:00",
      "negotiable": null,
      "is_business": false,
      "is_promoted": false,
      "free_shipping": true,
      "price_display": "R$ 990",
      "delivery_enabled": true,
      "online_payment_enabled": true
    }
  ],
  "pagination": {
    "next": "https://www.olx.com.br/brasil?q=PlayStation+2&o=2",
    "page": 1,
    "per_page": 50,
    "total_pages": 100,
    "total_results": 5902
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].region` | string |  |
| `results[].currency` | string |  |
| `results[].location` | object |  |
| `results[].condition` | string |  |
| `results[].old_price` | integer |  |
| `results[].created_at` | string |  |
| `results[].negotiable` | null |  |
| `results[].is_business` | boolean |  |
| `results[].is_promoted` | boolean |  |
| `results[].free_shipping` | boolean |  |
| `results[].price_display` | string |  |
| `results[].delivery_enabled` | boolean |  |
| `results[].online_payment_enabled` | boolean |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — OLX plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape OLX?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/olx/ad` **100**, `/v2/olx/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the OLX API return?

Each endpoint returns structured JSON: **OLX Ad** — `id`, `url`, `image`, `price`, `title`, `images`; **OLX Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate OLX results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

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

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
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

<sub>OLX is a trademark of its respective owner. This repository is not affiliated with or endorsed by OLX. Examples are released under the MIT license.</sub>
