# Receipts — Onboarding Guide

> **What you'll walk away with:** an understanding of what an *agent audit-trail
> receipt* is, a live one you can read in your browser, and a two-minute path to make
> your **own** agent produce one — no signup, no token, no credit card. Everything here
> runs against the public demo endpoint.

This guide is about the **adotob-mcp storefront receipts** — the receipt an agent gets
back when it takes a real business action through [`mcp.adotob.com`](https://mcp.adotob.com).
For the full operator walkthrough with all sixteen screenshots, see the
[Happy-Path SOP](./HAPPY-PATH-SOP.md); this is the shorter "learn it and try it" on-ramp.

---

## 1. What a receipt is (30 seconds)

A **receipt** is a publicly readable URL that enumerates *every supervision-layer check
that fired* when an agent acted on someone's behalf — and it's the **same artifact** for
two very different readers:

- **Security / audit** asks: *was every check satisfied?*
- **Finance / billing** asks: *what exactly did the agent do, and when?*

One URL answers both, and every party — buyer, seller, security reviewer, finance team,
regulator — reads it identically, without privileged access. Not a log line. Not "the job
ran." A record a human can open and verify.

## 2. Why this exists

The dominant question a CISO asks about an agent vendor is *"show me your evals — how do
you know the agent did the right thing?"* The dominant question a CFO asks about
per-action agent billing is *"when an agent transacts, what's the proof of what it did?"*
These are the same question in two different ledgers. A receipt is the one answer.

## 3. What's inside a receipt

Every successful call fires **six supervision checks**, bucketed into three phases:

| Phase | Checks |
|---|---|
| **Admission gates** | input validation · rate limiting · daily cost ceiling |
| **Processing** | lead capture (CRM) · download-token mint (JOSE HS256, 24h expiry) |
| **Fulfillment** | fulfillment email dispatch |

The audit trail is **honest about partial failures** — a failed call still produces a
receipt showing exactly which check stopped it. Here's a complete one, all six checks
green across the three phases:

![Full audit-trail receipt page with all 6 checks bucketed into 3 phases](../public/img/sop/claude_desktop_9_success_Full_EmailRecpt.png)

## 4. See one right now (no signup, no token)

Two live receipts, produced by two different clients against the same endpoint — click
either and read it:

- **Claude Desktop** (hosted): <https://mcp.adotob.com/a2a/receipt/rcpt_2026-05-16_0a96ef3d>
- **LM Studio + a local model** (no cloud at all): <https://mcp.adotob.com/a2a/receipt/rcpt_2026-05-16_7f1fd149>

Same endpoint, same six checks, same receipt format — different clients. That's the
protocol-neutrality claim made concrete.

## 5. Make your own in two minutes

The endpoint is a **public demo**: `authentication: none`, rate-limited (12/hr, 30/24h
per IP) and daily-cost-ceiling gated. There is **nothing to sign up for**.

### Option A — zero-code smoke test

Safe by default (it uses no real email, so it exercises discovery + controlled-failure
receipts without sending fulfillment):

```bash
git clone https://github.com/fabianwilliams/adotob-mcp.git
cd adotob-mcp
node scripts/smoke-agent-storefront.mjs
```

To exercise the **full** path (real fulfillment email + a live receipt URL), run it with
an inbox you control — see [SME-TESTING.md](./SME-TESTING.md) for the exact env vars.

### Option B — from your own MCP client

Point any MCP-capable client — Claude Desktop, LM Studio (local), Copilot CLI, Codex,
opencode — at the endpoint. **No headers, no token:**

```jsonc
{
  "mcpServers": {
    "adotob": {
      "type": "http",
      "url": "https://mcp.adotob.com/api/a2a/mcp"
    }
  }
}
```

The client discovers one tool, `purchase_free_bundle`:

![purchase_free_bundle tool discovered in the MCP client config](../public/img/mcp-tool-config-example.png)

Then just ask, in natural language:

> *"Request the free-trial bundle of the Adotob Agent Reliability Kit for
> first_name=Alex, email=alex@example.com, and return the audit-trail receipt URL."*

The agent invokes the tool and hands back a receipt URL. Here it is landing inline in a
hosted client (Claude Desktop) and in a fully-local client (LM Studio + Qwen):

![Receipt summary rendered inline in the Claude Desktop conversation](../public/img/sop/claude_desktop_6_success.png)

![Tool call result in LM Studio — receipt URL + download URL, running on a local model](../public/img/sop/LMStudio_QWEN3-6_LocalModel_5_Success.png)

> **Tip — idempotency.** Supply an `idempotency_key` (or send an `Idempotency-Key` HTTP
> header). If a call times out and you retry, you get the **original** receipt back
> instead of double-issuing the bundle.

That's the whole loop: an agent takes an action, and the action ends in a verifiable,
human-clickable receipt.

## 6. Free vs. licensed

| | Free | Licensed (partner) |
|---|---|---|
| Read any public demo receipt | ✅ | ✅ |
| Produce a receipt via the public endpoint | ✅ | ✅ |
| This guide + the [Happy-Path SOP](./HAPPY-PATH-SOP.md) + [SME guide](./SME-TESTING.md) | ✅ | ✅ |
| **Reference implementation** — this repo, Apache-2.0 | ✅ | ✅ |
| The non-sanitized **Agent Reliability Kit** (production configs, supervision patterns) | | ✅ |
| Scoped authentication + production deployment support | | ✅ |

The public endpoint is a **reference implementation** you can read, run, and copy. The
methodology behind it — the wrapper pattern, the LLM-as-judge architecture, the eval
framework, the supervision-layer configs — is the **Agent Reliability Kit**, licensed for
partner consultancies.

- **Store (kits + Stripe):** <https://estore.adotob.com/store>
- **Partner license / production access:** <https://estore.adotob.com/partners>

## 7. Where things live

| Surface | URL |
|---|---|
| Storefront source (this repo, Apache-2.0) | <https://github.com/fabianwilliams/adotob-mcp> |
| Live MCP endpoint | `https://mcp.adotob.com/api/a2a/mcp` |
| Agent card (A2A) | `https://mcp.adotob.com/.well-known/agent.json` |
| AI Catalog (discovery) | `https://mcp.adotob.com/.well-known/ai-catalog.json` |
| Public demo receipts | `https://mcp.adotob.com/a2a/receipt/<id>` |
| Full 16-screenshot walkthrough | [docs/HAPPY-PATH-SOP.md](./HAPPY-PATH-SOP.md) |
| Store / partners | <https://estore.adotob.com/store> · <https://estore.adotob.com/partners> |

---

*The endpoint above is a public demo: no authentication, rate-limited, and daily-cost
gated. Production deployments via a partner license use scoped authentication — see
[/partners](https://estore.adotob.com/partners).*
