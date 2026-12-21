# Website Audit Microservice — proof prototype (Cat Dev)

A working prototype of a Docker-based website audit service: submit a URL,
get back a structured audit (HTTP status, timings, console errors, failed
requests, Lighthouse scores, screenshot) as JSON. This repository contains
architecture notes and real sample outputs from a running system; it is a
proof/demo, not the full source release.

## Architecture

Five containers under Docker Compose, all host ports bound to loopback only
(verified with `ss -tln`); public access, if wanted, goes through a TLS
reverse proxy in front:

- **audit-api** (loopback port 18000) — FastAPI, API-key header required
  (requests without a key return 401, tested).
- **audit-worker** — Playwright/Chromium + Lighthouse 12.2.1, `shm_size: 1gb`,
  2.5 GiB memory cap, non-root user, all capabilities dropped, max 2 browser
  contexts, browser recycled every 50 jobs, `--disable-dev-shm-usage`.
- **redis** — high/low priority queues (high drained before low), AOF
  persistence on, no host port.
- **postgres** — job store (`id`, `url`, `priority`, `status`, result JSONB,
  `error`, timestamps), no host port.
- **n8n** (loopback port 15678) — self-hosted n8n for workflow automation
  around the audit API; `/healthz` returns HTTP 200.

## API shape

```
GET  /health                     -> {status, redis_ping, queue_high, queue_low}
POST /audits {url, priority}     -> 202 {id, ...}   (X-API-Key header)
GET  /audits/{id}                -> status + result JSON
GET  /audits/{id}/screenshot     -> PNG 1365x768
```

SSRF guard: http/https only, no embedded credentials, every DNS answer must
be a public IP (a loopback target returns HTTP 422, "blocked non-public
address"), plus a Playwright route guard that aborts subresource requests to
non-public hosts.

## Measured sample results

Real runs against public sites; full JSON and screenshots are in `samples/`.

| URL | HTTP | load wall | TTFB | FCP | resources | console err | failed req | Lighthouse perf/a11y/bp/seo | LCP |
|---|---|---|---|---|---|---|---|---|---|
| example.com | 200 | 204ms | 100ms | 148ms | 1 | 0 | 0 | 0.96 / 1.00 / 1.00 / 0.80 | 1043ms |
| n8n.io | 200 | 6408ms | 151ms | 1365ms | 250 | 19 | 3 | 0.29 / 0.99 / 0.93 / 0.92 | 7062ms |
| github.com/linhchicot | 200 | 2569ms | 566ms | 1592ms | 69 | 0 | 0 | 0.38 / 0.95 / 0.96 / 1.00 | 7793ms |

Lighthouse runs for real (Node 20 + lighthouse@12.2.1, using the Playwright
Chromium build): scores plus LCP/CLS/TBT/speed-index are in each sample JSON.
One audit end-to-end (Playwright + Lighthouse) takes roughly 20–45s; three
jobs completed sequentially through the queue in testing. Worker memory after
runs was ~171MiB of the 2.5GiB cap.

## Demo limits — what this proof does not include

- This repo ships documentation and sample outputs only; the runnable source
  is delivered as part of a paid engagement, adapted to the client's schema
  and API contract.
- No off-server backup job, TLS vhost setup, or domain configuration here —
  those depend on the deployment environment.
- Accessibility coverage is the Lighthouse accessibility category; a dedicated
  axe scan is a possible extension, not included.
- Auth is a shared API key; rate limits, retries/dead-letter handling and
  metrics are production hardening beyond this proof.
- DNS-rebinding note: the route guard re-resolves per request but does not
  pin IPs, so a strict TOCTOU window remains.

## Contact

Cat Dev — linhchicot@muse.ai
