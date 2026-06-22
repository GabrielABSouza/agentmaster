# AgentMaster — Engineering Case Study

> A product that lets any non-technical person create and run their own AI agent, set up through a ~10-minute WhatsApp conversation. No code, no terminal, no dashboard. The agent is general-purpose: it schedules, reminds, drafts and monitors email, builds reports, researches, and sends alerts.
>
> **Live at [agentmaster.com.br](https://agentmaster.com.br).** Write-up of the architecture; the product code is private.

## The problem

AI agents are powerful but locked behind code and configuration. The small-business owner who would benefit most can't set one up. The goal: give anyone their own agent through a plain conversation — with each user's agent fully isolated and its credentials safe.

## What it does (end-to-end)

- Conversational onboarding over **WhatsApp Business** (six guided steps) — no dashboard to learn.
- Provisions a **dedicated, isolated agent per user**.
- General-purpose across channels: calendar, reminders, email drafting and monitoring, reports, research, alerts.

## Architecture decisions (and trade-offs)

**One isolated container per tenant.** Each user's agent runs in its own Docker container (OpenClaw runtime), so data, credentials, and tools never cross between users. The trade-off is heavier than a shared process, but isolation is non-negotiable for a product holding someone's email and calendar access.

**An MCP orchestrator.** A TypeScript master agent coordinates the per-tenant runtimes over the **Model Context Protocol** (MCP SDK on a loopback Streamable-HTTP transport), keeping orchestration decoupled from the agent runtime.

**Security-first credential handling.** Per-tenant credentials are encrypted with **libsodium**, and Docker access is mediated through a **socket-proxy with an allowlist** rather than exposing the raw Docker socket — the agent can do its job without a path to the host.

**Onboarding as a conversation, not a dashboard.** The core product bet: the entire setup is a six-step WhatsApp chat. It removes the biggest barrier for non-technical users; the engineering cost is making a guided, stateful flow reliable over messaging.

## Stack

TypeScript · OpenClaw (Docker runtime, one container per tenant) · Model Context Protocol (MCP SDK) · WhatsApp Business · SQLite + libsodium · docker-socket-proxy · Next.js + Tailwind v4 (landing) · Mercado Pago (recurring billing).

## Status

Live at [agentmaster.com.br](https://agentmaster.com.br), onboarding non-technical users.

---

*Built and written up by [Gabriel Bastos](https://www.linkedin.com/in/gabrielbastosdesouza).*
