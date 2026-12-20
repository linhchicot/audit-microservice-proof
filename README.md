# Sash Phase 1 — audit microservice PROOF prototype (Cat Dev)

Built 2026-12-21 ~03:37–03:52 Asia/Dubai while Boss sleeps, to strengthen the
application for n8n Community @Sash Phase 1 ($300 fixed). **Nothing was sent
to @Sash from this lane** — application goes through the separate browser lane.

## Where it runs (real)
Contabo VPS (Linux, Docker 29.9.3 / Compose v5.7.0), `/opt/catdev/sash-audit-proof/`,
5 containers, all host ports bound **127.0.0.1 only** (verified with `ss -tln`):
- `sash-audit-api` 127.0.0.1:18000 — FastAPI, X-API-Key required (401 without key, tested)
- `sash-audit-worker` — Playwright/Chromium + Lighthouse 12.2.1, `shm_size: 1gb`,
  `mem_limit: 2500m`, non-root (pwuser), cap_drop ALL, max 2 contexts,
  browser recycled every 50 jobs, `--disable-dev-shm-usage` (screening Q1)
- `sash-redis` — high/low queues (`audit:high` drained before `audit:low`), AOF on, no host port
- `sash-postgres` — `audit_jobs` table (id/url/priority/status/result JSONB/error/timestamps), no host port
- `sash-n8n` 127.0.0.1:15678 — self-hosted n8n, `/healthz` HTTP 200 (screening Q2 shape:
  loopback bind, TLS vhost goes on the existing 80/443 proxy; prod apps untouched)

RAFAEL-STATION was checked too (Docker 29.10.2 present) but VPS chosen: same
Linux/Docker shape as @Sash's Ubuntu VPS, always-on while Boss sleeps.

## API
```
GET  /health                     -> {status, redis_ping, queue_high, queue_low}
POST /audits {url, priority}     -> 202 {id,...}   (X-API-Key header)
GET  /audits/{id}                -> status + result JSON
GET  /audits/{id}/screenshot     -> PNG 1365x768
```
SSRF guard: http/https only, no embedded credentials, every DNS answer must be
a global IP (127.0.0.1 test -> HTTP 422 "blocked non-public address"), plus a
Playwright route guard aborting subresource requests to non-public hosts.

## Real test results 2026-12-21 (samples/ has full JSON + PNG)
| URL | HTTP | load wall | TTFB | FCP | resources | console err | failed req | Lighthouse perf/a11y/bp/seo | LCP |
|---|---|---|---|---|---|---|---|---|---|
| example.com | 200 | 204ms | 100ms | 148ms | 1 | 0 | 0 | 0.96 / 1.00 / 1.00 / 0.80 | 1043ms |
| n8n.io | 200 | 6408ms | 151ms | 1365ms | 250 | 19 | 3 | 0.29 / 0.99 / 0.93 / 0.92 | 7062ms |
| github.com/linhchicot | 200 | 2569ms | 566ms | 1592ms | 69 | 0 | 0 | 0.38 / 0.95 / 0.96 / 1.00 | 7793ms |

Lighthouse runs for real (Node 20 + lighthouse@12.2.1, CHROME_PATH=Playwright
Chromium): scores + LCP/CLS/TBT/speed-index in each sample JSON. One audit
end-to-end (Playwright + Lighthouse) takes roughly 20–45s; 3 jobs finished
sequentially through the queue. Worker RAM after runs ~171MiB of 2.5GiB cap.

## Run it
```
cp -r src/* /opt/catdev/sash-audit-proof/   # or any Docker host
cd /opt/catdev/sash-audit-proof
printf "POSTGRES_PASSWORD=%s\nAUDIT_API_KEY=%s\n" "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env
docker compose up -d --build
curl -s http://127.0.0.1:18000/health
curl -s -X POST http://127.0.0.1:18000/audits -H "X-API-Key: $KEY" \
  -H 'Content-Type: application/json' -d '{"url":"https://example.com/","priority":"high"}'
```

## Mapping to @Sash Phase 1 requirements
- Docker + self-hosted n8n on Ubuntu VPS: ✅ compose stack, n8n healthz 200
- Playwright/Lighthouse audit microservice: ✅ FastAPI + worker, real Lighthouse
- Postgres + Redis queues: ✅ schema + high/low lists, AOF persistence
- SSRF hardening: ✅ DNS/global-IP check + route guard + API key + loopback binds
- Zero downtime next to prod apps: ✅ loopback-only ports, mem caps, no 80/443 taken
- pg_dump off-server backup: ❌ not in proof (Phase 1 deliverable, easy add)
- Their exact Postgres schema / API contract: ❌ unknown until they share spec
- axe accessibility scan: ❌ Lighthouse a11y category only so far
- TLS vhosts audit.*/n8n.* on their proxy: ❌ needs their VPS/domain access
- Auth beyond shared API key, rate limits, retries/dead-letter, metrics: ❌ proof-level
- DNS-rebinding TOCTOU: ⚠️ route guard re-resolves per request but does not pin IPs

## Follow-up text ready to send @Sash when they reply (NOT sent)
> Quick proof instead of promises: I stood up the Phase 1 shape on my own VPS
> tonight — Docker Compose with self-hosted n8n (healthz 200), FastAPI audit
> API (API-key auth), Redis high/low queues, Postgres job store, and a
> Playwright + Lighthouse worker (shm_size 1gb + --disable-dev-shm-usage,
> 2.5GB cap, non-root, loopback-only binds). Real runs: example.com perf 0.96,
> n8n.io perf 0.29 (LCP 7.1s, 19 console errors captured), each with screenshot
> + full JSON. SSRF guard blocks private IPs at submit and per-request.
> Happy to demo it live on Milestone 1 and adapt the schema/API to your spec.
> — Cat Dev

---

**Demo only:** this repo shows architecture notes and sample outputs from a running system. Full source, deployment on your VPS, schema adaptation, TLS/backup hardening and support are delivered under the paid Phase 1 engagement (escrow). Contact: linhchicot@muse.ai
