# Meta AI Scraper

[![Meta AI Scraper by cloro](https://github.com/cloro-dev/meta-ai-scraper/blob/main/meta-ai-scraper-hero-image.png)](https://cloro.dev/meta-ai/?utm_source=github)

[![cloro](https://img.shields.io/badge/Powered%20by-cloro-blue?style=for-the-badge)](https://cloro.dev/)

The [Meta AI scraper](https://cloro.dev/meta-ai/?utm_source=github) by cloro is an API that returns the answers of Meta AI at `meta.ai` as structured data: the answer text, its sources and its citations. cloro sends each prompt in a logged-out session and returns the answer as JSON, with the answer as Markdown and a URL to the page HTML on request.

## How do you scrape Meta AI?

1. Get an API key at [cloro.dev](https://cloro.dev/?utm_source=github&utm_medium=readme).
2. POST a prompt and a country to `https://api.cloro.dev/v1/monitor/meta-ai`.
3. Read the parsed fields from the JSON response.

Meta AI is the assistant that Meta puts in WhatsApp, Instagram, Facebook and Messenger, and on the web at `meta.ai`. Meta's developer APIs run Meta's models on prompts from your own app. They do not return the answer that `meta.ai` shows a visitor, with its sources and citation chips. cloro returns that answer.

### Request sample (Python)

```python
import requests

payload = {
    'prompt': 'Which CRM do small agencies use most?',
    'country': 'US',
    'include': {'markdown': True},
}

response = requests.post(
    'https://api.cloro.dev/v1/monitor/meta-ai',
    headers={'Authorization': 'Bearer YOUR_API_KEY'},
    json=payload,
)

print(response.json())
```

### Request sample (cURL)

```bash
curl -X POST https://api.cloro.dev/v1/monitor/meta-ai \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Which CRM do small agencies use most?", "country": "US"}'
```

Node.js and async/webhook examples are in the [endpoint documentation](https://cloro.dev/docs/api-reference/endpoint/monitor-meta-ai).

### Request parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `prompt`\* | The question, up to 10,000 characters | none |
| `country`\* | Country code (`US`, `GB`, `DE`). All countries except `CN` and `RU`, where Meta's services are blocked | none |
| `state` | US state code (`CA`, `NY`), only with `country: "US"`. Adds 2 credits | none |
| `include.markdown` | Return the answer as Markdown | `false` |
| `include.html` | Return a URL to the page that Meta AI drew for the answer | `false` |

\* Required

Where Meta AI is not offered, it answers that it is not available in your region, and the request fails.

## What data does the Meta AI scraper return?

```json
{
  "success": true,
  "result": {
    "text": "Short answer: HubSpot.\nIt's not close for small agencies in general. HubSpot leads by customer count in the SMB segment...",
    "sources": [
      {
        "position": 1,
        "label": "Best CRM for Agencies 2026 - Client Management Compared",
        "url": "https://leadspark.questo.media/articles/best-crm-for-agencies-2026"
      },
      {
        "position": 2,
        "label": "Best CRM for Marketing and Creative Agencies",
        "url": "https://software.firstreviewers.com/best-crm-agencies/"
      },
      {
        "position": 3,
        "label": "HubSpot Market Share 2026: CRM Share, Revenue & Customers | Resonate Blog",
        "url": "https://www.resonatehq.com/blog/hubspot-market-share"
      }
    ],
    "citationPills": [
      {
        "position": 3,
        "label": "HubSpot Market Share 2026: CRM Share, Revenue & Customers | Resonate Blog",
        "url": "https://www.resonatehq.com/blog/hubspot-market-share",
        "domain": "resonatehq.com",
        "citationPillId": 1
      }
    ],
    "markdown": "Short answer: **HubSpot**.\n\nIt's not close for small agencies in general...\n\n### The usual top 4 for small agencies\n\n- **HubSpot**: Best default..."
  }
}
```

Alongside `text`:

1. **`sources`**: the web pages that Meta AI found for the answer, one entry per URL in Meta's order, each with position, label (the page title) and URL. The array is empty when Meta AI answers without a web search ([schema](https://cloro.dev/docs/api-reference/endpoint/meta-ai/sources)).
2. **`citationPills`**: one entry per chip and source pair, with the cited domain. A chip that names 3 pages gives 3 entries with the same `citationPillId`. `position` points to the page in `sources` ([schema](https://cloro.dev/docs/api-reference/endpoint/meta-ai/citation-pills)).
3. **`markdown`**: the answer in Markdown, as Meta AI writes it. Section headings, lists and tables are only in this field, and the citation chips are not in it. Only when you set `include.markdown`.
4. **`html`**: a URL to the page that Meta AI drew for the answer. Only when you set `include.html`.

Full field-level schemas are in the [endpoint reference](https://cloro.dev/docs/api-reference/endpoint/monitor-meta-ai).

## Use cases

- **Brand monitoring in Meta AI**: whether Meta AI names your brand and cites your pages on the prompts your buyers ask, by country and US state.
- **Cross-engine coverage**: Meta AI next to ChatGPT, Gemini, Google AI Mode, AI Overview and Bing AI Mode on one API key and one credit balance.
- **Source research**: which pages Meta AI finds and cites for your category.

## FAQ

### Is this the same as the Meta Model API or the Llama API?

No. Meta's developer APIs run Meta's models on prompts from your own app, and you build the product around them. cloro returns the answer that Meta AI shows a visitor on `meta.ai`, with its sources and citation pills.

### Does cloro see what a logged-in user sees?

No. cloro asks Meta AI in a logged-out session, so the answer has no personal history or account settings in it. Logged out, Meta AI ends some prompts without an answer, for example some "best X" product prompts. Those requests fail, and a retry of the same prompt does not help. Failed requests cost nothing ([billing](https://cloro.dev/docs/guides/billing)).

### What does a request cost?

4 credits on the async API, the same as Google AI Mode and Bing AI Mode. A sync request adds 2 credits, and a US `state` adds 2 more ([pricing](https://cloro.dev/docs/guides/providers)).

### Which SDK methods call this endpoint?

In Python, `client.monitor.meta_ai(prompt=..., country=..., state=..., include=...)` from [`cloro`](https://pypi.org/project/cloro/) 0.7.0 or later. In Node, `client.monitor.metaAi({ prompt, country, state, include })` from [`@cloro-dev/cloro`](https://www.npmjs.com/package/@cloro-dev/cloro) 0.7.0 or later.

### How do I run a large prompt set on a schedule?

Send each prompt as `payload` with `taskType: "META_AI"` to `POST /v1/async/task`, or up to 500 at a time to `POST /v1/async/task/batch`. Collect the results by webhook or by polling ([async requests](https://cloro.dev/docs/guides/making-requests/async)). Async tasks have no sync surcharge.

### What is the recommended timeout?

At least 5 minutes (300 seconds), because cloro retries failed attempts server-side before it answers ([retries and cancellation](https://cloro.dev/docs/guides/error-handling#retries-and-cancellation)).

## Learn more

- **Endpoint reference:** [cloro.dev/docs](https://cloro.dev/docs/api-reference/endpoint/monitor-meta-ai)
- **Product page:** [cloro.dev/meta-ai](https://cloro.dev/meta-ai/)

## Other cloro scrapers

[AI Mode](https://cloro.dev/ai-mode/) · [AI Overview](https://cloro.dev/ai-overview/) · [Bing AI Mode](https://cloro.dev/bing-ai-mode/) · [Bing Search](https://cloro.dev/bing-search-api/) · [ChatGPT](https://cloro.dev/chatgpt/) · [Gemini](https://cloro.dev/gemini/) · [Google Search](https://cloro.dev/google-search/) · [Google News](https://cloro.dev/google-news/)

## Contact us

Questions or support: [ask the docs AI assistant](https://cloro.dev/docs/?assistant).
