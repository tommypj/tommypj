<h1 align="center">Dan Tomescu</h1>
<p align="center"><b>AI Integration &amp; MCP Engineer</b> — production Claude / ChatGPT agents, MCP servers, and the resilient backends around them.</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Anthropic" src="https://img.shields.io/badge/Claude%20%2F%20Anthropic-D97757?logo=anthropic&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-Model%20Context%20Protocol-6E56CF">
  <img alt="Node" src="https://img.shields.io/badge/Node.js-5FA04E?logo=node.js&logoColor=white">
</p>

---

I build the unglamorous parts that turn an AI demo into a service you can put in front of customers: **SSRF-safe fetchers, durable job queues, agent orchestration with budget and concurrency guardrails, push pipelines, and MCP servers** — auth-safe, retried, rate-limited, observable, and tested. Every repository below is the bar I hold my work to.

The portfolio is deliberately small and deep: **5 shipped projects, ~180 passing tests, across Python and TypeScript** — each one secure-by-default, fully documented, and runnable in one command.

## Featured work

| Project | What it is | Stack |
| --- | --- | --- |
| 🔌 **[readable-mcp](https://github.com/tommypj/readable-mcp)** | A production **MCP server** that turns any URL into clean, LLM-ready Markdown — SSRF-safe, rate-limited, retried, cached. | Python · FastMCP · httpx |
| ⏱️ **[mcp-job-queue](https://github.com/tommypj/mcp-job-queue)** | An MCP server **+ worker daemon** for long jobs: durable SQLite queue, isolated child-process execution, hard timeouts, retries, backpressure, crash recovery. | TypeScript · Node · `node:sqlite` |
| 🤖 **[agent-orchestrator](https://github.com/tommypj/agent-orchestrator)** | A control plane for **autonomous Claude agents**: cron routines, concurrency & turn caps, budget guardrails, retries, and human-in-the-loop approvals. | Python · asyncio · Anthropic SDK |
| 🛡️ **[ssrf-safe-fetch](https://github.com/tommypj/ssrf-safe-fetch)** | An **SSRF-safe HTTP fetcher**: resolve-then-check validation, allowlists, per-redirect re-validation, and IP pinning against DNS rebinding. | Python · requests |
| 🔔 **[fcm-push-service](https://github.com/tommypj/fcm-push-service)** | A **push-notification pipeline** over FCM: token registry, deep-link routing, delivery tracking with auto invalid-token pruning, retry/backoff, state-diff events. | TypeScript · Node · Firebase |

Each repo ships with a polished README, a 2-minute demo script, a runnable offline demo, and a real test suite.

## What I build

- **MCP servers & Claude/ChatGPT integrations** — tool design, structured outputs, typed errors, the agentic loop done right.
- **AI agent systems** — multi-agent orchestration with the guardrails that keep autonomous agents from burning budget or taking unapproved actions.
- **Resilient backends** — durable queues, worker daemons, retry/backoff, rate limiting, process isolation, observability.
- **Application security** — SSRF defense, input validation, safe-by-default fetching, secrets hygiene.

## How I work

Production-quality by default: explicit timeouts and retries, typed errors that never crash on bad input, deny-by-default security, structured logging, and tests that cover the failure paths — not just the happy one. If I have to choose between more features and more polish on the feature that exists, I choose polish.

## Let's work together

I'm available for freelance and contract work on AI integrations, MCP servers, and the backends that support them.

- 💼 **Hire me on Upwork** — *(add your Upwork profile link here)*
- ✉️ **Email** — tommytomescu@gmail.com

<sub>Browse the pinned repositories above to see exactly how I build.</sub>
