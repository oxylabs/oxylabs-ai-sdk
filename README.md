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

- [What does this package do?](#what-does-this-package-do)
- [Install](#install)
- [Usage](#usage)
- [Tools](#tools)
  - [`webSearch(options?)`](#websearchoptions)
  - [`scrape(options?)`](#scrapeoptions)
  - [Shared options](#shared-options)
- [Errors](#errors)
- [No code: the hosted MCP server](#no-code-the-hosted-mcp-server)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)
- [Development](#development)
- [License](#license)

## What does this package do?

An AI SDK agent can only use the tools you hand it. `oxylabs-ai-sdk` is a pair of ready-made,
fully typed tools — web search and page scraping — that drop into any `generateText`, `streamText`
or agent call and give the model live web access.

The work happens on the Oxylabs Web API: requests leave from a residential proxy in the country you
choose, CAPTCHAs and JavaScript rendering are handled, and the page comes back as Markdown the model
can read. Your agent code stays a couple of lines; there is no scraper, proxy pool or parser to run.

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

## Practical use cases

| Use case | How the tools are used |
| --- | --- |
| Research agents with citations | `webSearch` with `scrapeTop` returns results and their page text in one step, so the model can quote and link its sources |
| Deep research and report writing | The agent searches, reads several pages across steps, and writes a summary with references |
| Price and product comparison | `scrape` with a `location` returns the prices and availability shown in that market |
| Competitor and market monitoring | A scheduled job searches a brand or category and scrapes the pages that changed |
| Lead enrichment | The agent searches for a company, then scrapes its site for the details your CRM is missing |
| RAG over live pages | `scrape` returns Markdown ready to chunk and embed, without an HTML parser in between |
| Chat apps that need fresh answers | Drop `oxylabsTools()` into an existing `streamText` route to replace stale model knowledge |

## Why choose Oxylabs?

- **Gets through anti-bot defenses:** CAPTCHA handling, JavaScript rendering and AI-driven
  fingerprinting are included, so pages return content instead of a block page.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, with no IPs for
  you to rotate or retire.
- **LLM-ready output:** Markdown (or HTML) with sensible truncation, so results fit the model's
  context window.
- **Typed and framework-native:** real AI SDK tools with zod schemas, so they work in
  `generateText`, `streamText` and agents without adapters.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see
  [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877).
- **One key, many frameworks:** the same Web API key works here, in MCP clients, LangChain, Dify
  and plain HTTP.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry.
Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which AI SDK versions are supported?

AI SDK 5, 6 and 7, with zod 3.25+ or 4. On AI SDK 5 and 6, use `stepCountIs(n)` where the examples
here use `isStepCount(n)`.

### Should I use this package or the Oxylabs MCP server?

Use this package when you want two small, typed tools and no extra connection to manage. Use the
[hosted MCP server](#no-code-the-hosted-mcp-server) when you want the full Web API surface,
including company search and the dedicated scrapers for sites like Amazon and Google.

### Can I run these tools in the browser?

No. The tools read your API key, so run them on the server — in route handlers, server actions or
scripts. A key shipped to the browser can be read and spent by anyone.

### How do I keep results inside the model's context window?

Set `maxCharacters`, on `scrape` for whole pages and on `webSearch` for each page read through
`scrapeTop`. The result says when content was truncated, so the model knows there is more.

### A page comes back nearly empty — what should I change?

Let the model retry with `renderJs: true`; the page is then loaded in a browser before it is
converted. The tool also returns a `note` in that case, telling the model what to try next.

### Does it work with any model provider?

Yes. These are standard AI SDK tools, so any provider that supports tool calling — OpenAI,
Anthropic, Google and the rest — can use them.

### Is web scraping legal?

Scraping publicly available data is generally allowed, but the answer depends on your jurisdiction,
the type of data you collect and how you use it. Respect each site's terms, avoid personal data and
get legal advice for your specific project.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877) — all endpoints, parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877)
- [oxylabs-ai-sdk on npm](https://www.npmjs.com/package/oxylabs-ai-sdk)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877)

Other AI framework integrations: [Oxylabs MCP server](https://github.com/oxylabs/oxylabs-mcp), [Web API MCP server](https://github.com/oxylabs/web-api-mcp), [Oxylabs for LangChain](https://github.com/oxylabs/langchain-oxylabs), [Oxylabs Web API for Dify](https://github.com/oxylabs/dify-oxylabs-web-api), [Oxylabs Web API for OpenClaw](https://github.com/oxylabs/openclaw-oxylabs-web-api), [Oxylabs Web API for Hermes Agent](https://github.com/oxylabs/hermes-oxylabs-web-api), [Oxylabs Agent Skills](https://github.com/oxylabs/agent-skills), [AI agent frameworks compared](https://github.com/oxylabs/AI-agent-frameworks)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io),
through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-ai-sdk&groupid=877),
or join our [Discord community](https://discord.gg/Pds3gBmKMH). Bugs and feature requests for this
package belong in [GitHub issues](https://github.com/oxylabs/oxylabs-ai-sdk/issues). You can also
watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on
[GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account
manager.

## Development

```bash
npm ci
npm test            # unit tests with a fake fetch, plus a generateText run with the AI SDK's mock model
npm run test:live   # calls the real API; needs OXYLABS_WEB_API_KEY (or a .env file)
```

## License

MIT
