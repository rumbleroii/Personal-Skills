# Observability checklist

## API service

- [ ] `RequestIdMiddleware` (generate/propagate `X-Request-ID`)
- [ ] Logging filter/contextvars bind `request_id`, `user_id`
- [ ] JSON logging when `ENV != local`
- [ ] Request timing log on completion (`duration_ms`, `status_code`)
- [ ] Sentry init in lifespan; PII/scrub hooks
- [ ] Prometheus metrics middleware or instrumentator
- [ ] `/metrics` not exposed publicly in prod (network policy / auth)
- [ ] Enqueue path copies `request_id` onto job meta

## Worker service

- [ ] Log `job_id`, `job_type`, `attempt`, `request_id` on start/end
- [ ] Metrics for started/succeeded/failed/dead/duration
- [ ] Queue lag gauge (Redis depth or oldest `queued` job age)
- [ ] Sentry on handler exceptions
- [ ] Alert rules documented in README

## Shared

- [ ] `SERVICE_NAME`, `ENV` required settings
- [ ] Document log field dictionary in repo README
- [ ] Sample dashboard: API latency + 5xx + queue lag + dead jobs
