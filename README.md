# Venu Kumar

AI Systems Architect. I design, ship, and operate **agentic / multi-agent AI platforms** — coordination, quality gating, durable event-driven runtime, and production deployment on Docker / Kubernetes / Azure.

## Focus areas

- **Agentic & multi-agent AI systems** — coordination, planning, orchestration, blind quality audit, rule extraction, regression-gated self-improvement
- **AI content automation workflows** — multi-LLM routing, tool-use loops, human-in-the-loop approval, post-publishing pipelines
- **Infrastructure automation, orchestration, deployment** — Docker, Kubernetes (AKS with Kata Containers), Terraform, GitHub Actions, Azure, GCP, Ubuntu
- **Secure & scalable system architecture** — per-tenant isolation, circuit breakers, rate limiting, observability, durable recovery, monolith-to-microservice paths
- **APIs & integrations** — FastAPI, OAuth, JWKS, PayPal, Stripe, Telegram Bot API, X / Twitter, Meta Graph, OpenAI / Anthropic / Google Gen-AI SDKs

## Selected work

- **[MAX](https://github.com/Problemsolver0070/MAX)** — Multi-agent orchestration platform. 6 persistent agents + 4 ephemeral agent types coordinated through Redis Streams with consumer groups, dead-letter queues, and orphaned-task recovery. Blind quality audit protocol with rule extraction and pattern learning. Hybrid memory (knowledge graph + pgvector + full-text, merged via Reciprocal Rank Fusion). 80 native tools across 15 categories. Sentinel-guarded self-modification with 24 regression benchmarks. Python 3.12 / FastAPI / PostgreSQL + pgvector / Redis / Docker / Azure Container Apps.

- **[Bricks (thefixer)](https://github.com/Problemsolver0070/thefixer)** — Browser-based agentic IDE. Two modes: Builder (chat-first, no-code) and Claude Code (terminal IDE). Per-user Kata-isolated sandboxes on AKS, multi-LLM routing via Azure AI Foundry, FastAPI backend on Lambda, Vite + React + TypeScript frontend.

- **[baozi-openclaw](https://github.com/Problemsolver0070/baozi-openclaw)** — Contribution to the **OpenClaw** agentic framework: `x402 Agent Intel Marketplace` skill for Baozi prediction markets on Solana. Analyst registration, intel publishing, purchase flow, accuracy tracking. Upstream PR #146.

- **[solfoundry](https://github.com/Problemsolver0070/solfoundry)** — Contributions to an autonomous AI software factory on Solana: bounty coordination, multi-LLM review pipeline, reputation system. Upstream PR #213 with AI-code-review compliance per their CONTRIBUTING.

- **[homelab-stack](https://github.com/Problemsolver0070/homelab-stack)** — 8 stack-level feature contributions to a Docker-based one-click self-hosted infrastructure platform: AI stack, base infrastructure, media, notifications, productivity, robustness, SSO (Authentik), and storage. Upstream PRs #309–#317.

- **[llmfixer-api](https://github.com/Problemsolver0070/llmfixer-api)** — Multi-LLM optimization gateway backend (FastAPI on Azure Container Apps). Supabase auth with JWKS validation, PayPal billing, workspace seats with invite/refund logic, support workflow, multi-provider routing (Anthropic, OpenAI, Google).

## Stack

Python 3 · TypeScript · FastAPI · React · PostgreSQL (pgvector, partitioning, JSONB) · Redis (Streams, pub/sub) · Docker · Kubernetes (AKS + Kata Containers) · Terraform · GitHub Actions · Azure (Container Apps, AKS, Key Vault, ACR, Front Door, AI Foundry) · GCP (Cloud Run, Cloud SQL, GCS) · OpenTelemetry · Ubuntu · OAuth · Webhooks · Anthropic SDK · OpenAI SDK · Google Gen-AI SDK · Voyage AI · Telegram Bot API · PayPal REST · Supabase

## How I work

I use Claude (via Claude Code) and other LLM tooling extensively for testing, refactoring, and code review on my own projects. Disclosed here in one place rather than via per-commit trailers — the work is mine, the workflow is AI-assisted.

For bounty programs that require AI-reviewed contributions ([SolFoundry](https://github.com/SolFoundry/solfoundry), [OpenClaw / Baozi](https://github.com/bolivian-peru/baozi-openclaw), [homelab-stack](https://github.com/illbnm/homelab-stack)), I follow the upstream CONTRIBUTING workflow, including the required AI-review attribution on those PRs.

## Available for

Senior / architect roles on **agentic AI systems**, **multi-agent platforms**, and **AI content automation infrastructure**. Remote-friendly. Comfortable owning architecture review, scalability and security audit, milestone delivery, and hands-on implementation through to production.

## Contact

problemsolver0070@gmail.com
