# llm-observability 🔭 — Self-hosted Langfuse on Lightsail; fire-and-forget ingestion, zero SDK dependencies.

<p align="center">
  <img src="assets/hero.png" alt="LLM Observability hero" width="1100">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Langfuse-000000?style=for-the-badge&logoColor=white" alt="Langfuse">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS">
</p>

Self-hosted Langfuse instance on AWS Lightsail providing full LLM observability: token usage, cost tracking, latency percentiles, error rates, and trace visualization. Fire-and-forget ingestion ensures zero impact on production latency. No Langfuse SDK dependency -- uses raw HTTP API.

> **This is a closed-source project. The README documents the architecture and learnings.**

## What it does

- Tracks every LLM call: model, tokens, cost, latency, status
- Fire-and-forget ingestion (no production latency impact)
- Zero SDK dependency -- raw HTTP POST to Langfuse API
- Cost dashboards: daily, weekly, per-model, per-feature
- Trace visualization for multi-step LLM chains
- Self-hosted on Lightsail ($10/month) vs Langfuse Cloud ($59+/month)

## How it works

```
LLM wrapper emits trace event
  → Async HTTP POST to Langfuse (no await)
  → Langfuse ingests and indexes
  → Dashboards show real-time cost, latency, and error metrics

No SDK means:
  No dependency conflicts
  No version pinning
  No import overhead
  Just fetch() and forget
```

## Tech stack

- **Observability:** Langfuse (self-hosted via Docker Compose)
- **Database:** PostgreSQL (dedicated, not shared with app DB)
- **Infra:** AWS Lightsail ($10/month instance)
- **Integration:** Raw HTTP API, no SDK dependency
- **Monitoring:** Uptime Kuma for Langfuse health checks

## What I learned

- Self-hosting Langfuse saved ~$50/month and gave full control over data retention and access
- Fire-and-forget was the key insight -- the initial implementation with `await` added 150-200ms to every LLM call
- 11 bugs in the first deployment (documented in internal notes) -- Docker networking, CORS, auth tokens, and timezone mismatches were the worst
