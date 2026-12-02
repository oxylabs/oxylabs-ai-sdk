# Oxylabs tools for the Vercel AI SDK

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/164-oxylabs-ai-sdk.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[![npm](https://img.shields.io/npm/v/oxylabs-ai-sdk)](https://www.npmjs.com/package/oxylabs-ai-sdk)
[![CI](https://github.com/oxylabs/oxylabs-ai-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/oxylabs/oxylabs-ai-sdk/actions/workflows/ci.yml)

Give your [AI SDK](https://ai-sdk.dev) agent the live web: geo-targeted web search and a page reader
that gets through JavaScript-heavy and bot-protected sites, powered by the
[Oxylabs Web API](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877).

- `webSearch`: ranked organic results for a query, as someone in a given country sees them.
  Optionally reads the top results too, so one call answers most questions.
- `scrape`: any page as Markdown (or HTML), with JavaScript rendering when a page needs it.
  Slow pages are queued and collected for you.

Works with AI SDK 5, 6 and 7, and with zod 3.25+ or 4.

## Install

```bash
npm install oxylabs-ai-sdk ai zod
```

Get an API key in the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877) and set it as
`OXYLABS_WEB_API_KEY`. Keep it on the server: run these tools in route handlers, server actions or
scripts, never in browser code.

## Usage

```ts
import { generateText, isStepCount } from 'ai';
import { oxylabsTools } from 'oxylabs-ai-sdk';

const { text } = await generateText({
  model: 'openai/gpt-5-mini',
  prompt: 'What are the top news headlines in Germany today? Cite your sources.',
  tools: oxylabsTools(),
  stopWhen: isStepCount(10),
});

console.log(text);
```

On AI SDK 5 and 6, use `stepCountIs(10)` instead of `isStepCount(10)`. Agents usually search once and then
read a few pages, so leave room for several steps.

The tools work the same way in `streamText`, `ToolLoopAgent` and anywhere else that takes `tools`.
To use one tool, or to configure each separately:

```ts
import { scrape, webSearch } from 'oxylabs-ai-sdk';

const tools = {
  webSearch: webSearch({ location: 'US', maxResults: 8, scrapeTop: 2 }),
  scrape: scrape({ maxCharacters: 20_000 }),
};
```

## Tools

### `webSearch(options?)`

The model passes `query`, and optionally `maxResults` (1-20) and `location` (a two-letter country
code such as `US` or `DE`). It gets back `{ query, results }`, where each result has `title`, `url`,
`snippet` and `position`.

| Option | Default | |
|---|---|---|
| `maxResults` | `5` | Results when the model doesn't ask for a number. |
| `location` | none | Country to rank for when the model doesn't pass one. |
| `scrapeTop` | `0` | Also read the top N result pages and add their Markdown as `content`. Each page is one extra scrape request. A page that fails gets `contentError` instead. |
| `maxCharacters` | `5000` | Most characters of `content` per page read with `scrapeTop`. |
| `timeoutSeconds` | `60` | Timeout for the search, and separately for each page read with `scrapeTop` (they run in parallel). |

### `scrape(options?)`

The model passes `url`, and optionally `format` (`markdown` or `html`), `renderJs` and `location`.
It gets back `{ url, format, content, statusCode }`. When the content was cut to `maxCharacters`,
the result also has `truncated: { totalCharacters }`. When the page came back nearly empty or as an
error page, it has a `note` that tells the model what to try next.

| Option | Default | |
|---|---|---|
| `maxCharacters` | `50000` | Most characters of page content to return. |
| `timeoutSeconds` | `120` | Timeout, including the wait for slow pages. |

### Shared options

Every factory, and `oxylabsTools(options?)`, also takes:

| Option | Default | |
|---|---|---|
| `apiKey` | `process.env.OXYLABS_WEB_API_KEY` | Oxylabs Web API key. Read when a tool runs, not at import. |
| `baseURL` | `https://webapi.oxylabs.io` | API base URL. |
| `fetch` | global `fetch` | Custom fetch implementation, e.g. for proxies or tests. |

## Errors

API failures throw an `OxylabsApiError` with the HTTP `status` and, when there is one, the
`requestId` to quote to Oxylabs support. The AI SDK passes the message to the model as a tool
error, so it is written to be acted on: a rejected key, a used-up quota, or the field the API
refused. Messages never contain your API key.

Cancelling a call through the AI SDK's `abortSignal` cancels the request to Oxylabs too.

## No code: the hosted MCP server

The same capabilities, plus company search and the dedicated scrapers for sites like Amazon or
Google, are available from the hosted Oxylabs Web API MCP server. The AI SDK's MCP client connects
to it directly:

```bash
npm install @ai-sdk/mcp
```

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { generateText, isStepCount } from 'ai';

const mcp = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://mcp.oxylabs.io/web-api-mcp',
    headers: { Authorization: `Bearer ${process.env.OXYLABS_WEB_API_KEY}` },
  },
});

try {
  const { text } = await generateText({
    model: 'openai/gpt-5-mini',
    prompt: 'Compare the prices of the top 3 standing desks on amazon.de',
    tools: await mcp.tools(),
    stopWhen: isStepCount(8),
  });
  console.log(text);
} finally {
  await mcp.close();
}
```

Use this package when you want two small, typed tools with no extra connection to manage. Use the
MCP server when you want everything the Web API offers.

## Development

```bash
npm ci
npm test            # unit tests with a fake fetch, plus a generateText run with the AI SDK's mock model
npm run test:live   # calls the real API; needs OXYLABS_WEB_API_KEY (or a .env file)
```

## License

MIT
