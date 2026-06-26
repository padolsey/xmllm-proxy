# xmllm-proxy

A tiny public proxy for the [xmllm](https://github.com/padolsey/xmllm) demos
([xmllm.j11y.io](https://xmllm.j11y.io)). It runs the `xmllm-proxy` server that
ships with the `xmllm` package, so the browser-side demos can reach an LLM
without exposing API keys client-side.

It's deliberately thin — all the logic lives in `xmllm`; this repo is just the
deploy unit (a `package.json` + start command).

## Run

```bash
npm install
npm start          # xmllm-proxy --corsOrigins=*
```

Listens on `$PORT` (default `3124`). Endpoints:

- `POST /api/stream` — SSE streaming endpoint used by xmllm's `ClientProvider`
- `GET  /api/limits` — current global rate-limit status

## Configuration (env vars)

| Var | Purpose |
|-----|---------|
| `OPENROUTER_API_KEY` | LLM provider key (**required**). The proxy reads provider keys from env. |
| `PORT` | Port to listen on (Railway sets this automatically). |
| `GLOBAL_RATE_LIMIT` | Global requests / minute |
| `GLOBAL_TOKENS_PER_MINUTE` | Global tokens / minute |
| `GLOBAL_REQUESTS_PER_HOUR` | Global requests / hour |
| `GLOBAL_TOKENS_PER_HOUR` | Global tokens / hour |

CORS is `*` (set via the start command). The rate limits exist so the public
key can't be abused into runaway spend — keep them conservative.

## Deploy (Railway)

```bash
railway up
```

Set the env vars on the service (the key + the `GLOBAL_*` limits), then generate
a domain. Point the demos' `NEXT_PUBLIC_PROXY_URL` at `<domain>/api/stream`.

Currently deployed at `https://proxy-production-9587.up.railway.app`.
