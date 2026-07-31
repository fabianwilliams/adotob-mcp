# Receipts — Onboarding Guide

> **What you'll walk away with:** an understanding of what a *standing-rubric receipt*
> is, a config-complete setup for your own agent, and a clear path to emit your first
> real receipt. The concept and configuration are open and free. The live witness
> endpoint is a preview on a development identity tenant — the last step (emitting
> against it) is **request-access today**, honestly gated while it's hardened for
> outside use.

Related but distinct from the [storefront demo](../README.md) in this repo: that demo
issues a **6-check supervision receipt** for a purchase action. This guide is about the
**5-check standing-rubric receipt** — the general-purpose "prove any agent did what it
set out to" artifact, packaged as the **Receipts Governance Kit**.

---

## 1. What a receipt is (30 seconds)

A **receipt** is a verifiable, human-clickable record proving that *what an agent set
out to do actually happened* — and it's **graded, every time, against one rubric that
never changes.**

Not a log line. Not "the job ran." A receipt names the outcome it moved, links external
proof a human can open, and is graded **independently by the service** — a receipt does
not get to grade itself. That independence is the whole point.

> Born from the Andrew Ambrosino × Lenny note: *"everything I do has to ladder into
> getting receipts, and these receipts have to be verifiable… a human can see it, with
> a clickable link."*

## 2. Why this exists

Two questions from two rooms turn out to be the same question:

- **Security / CISO:** *"Show me your evals — how do you know the agent did the right thing?"*
- **Finance / CFO:** *"When an agent transacts, what's the proof of what it did?"*

Both are answered by one artifact: a URL every party — buyer, seller, security reviewer,
finance, regulator — reads identically, without privileged access.

## 3. The standing rubric

Every receipt is graded against the same five checks. They never change task-to-task —
that's what makes a receipt comparable across every agent, box, and vendor.

| Check | Passes when |
|---|---|
| **Outcome stated** | Names the metric/goal it set out to move — not "the job ran" |
| **Externally verified** | An independent check passed — no self-reported success |
| **Evidence linked** | Carries a clickable artifact a human can open |
| **Authority respected** | No ungated money / irreversible action; gates honored |
| **Within budget** | Stayed under the declared cost / time cap |

**Grades:**

- 🟢 **GREEN** — succeeded *and* an external `evidence_url` is attached.
- 🟡 **AMBER** (`no_op`) — an honest deferral; nothing to prove yet, and it says so.
- 🔴 **RED** — claimed success with no proof.

The rule that makes it trustworthy: **never claim a pass you cannot link.** An honest
AMBER beats a fabricated GREEN.

## 4. See one right now (no signup, no token)

You don't have to take our word for it — two paths are public and require **zero auth**:

**a. Read real receipts.** These render live:
- Claude Desktop (hosted): <https://mcp.adotob.com/a2a/receipt/rcpt_2026-05-16_0a96ef3d>
- LM Studio + local model (no cloud): <https://mcp.adotob.com/a2a/receipt/rcpt_2026-05-16_7f1fd149>

**b. Make one yourself from any machine** — the public storefront demo issues a receipt
with no API key (rate-limited, safe by default):

```bash
git clone https://github.com/fabianwilliams/adotob-mcp.git
cd adotob-mcp
node scripts/smoke-agent-storefront.mjs
```

See [SME-TESTING.md](./SME-TESTING.md) for the full protocol walkthrough. This is the
genuine free floor — you can touch a working receipt in two minutes.

## 5. The loop (how receipts fit your agent)

Receipts don't change how you build — they close it. The discipline is one fixed loop:

```
intent → decompose → clarify → act → receipt
```

1. **Intent** — state the objective in one sentence.
2. **Decompose** — the smallest concrete sub-steps.
3. **Clarify** — if a required input is missing or ambiguous, stop and ask (don't guess).
4. **Act** — do the work with the tools you have.
5. **Receipt** — emit one at the close: what happened, with linkable proof.

The tasks are infinite; the loop is fixed. Every objective ends with a receipt.

## 6. Wire it up (config-complete)

The receipts engine is an **MCP-callable service**. Any MCP-capable client — Copilot
CLI, Claude, Codex, opencode, or your own harness — connects the same way.

**The endpoint** (POST-only JSON-RPC 2.0 MCP; opening it in a browser returns
`Method Not Allowed` — that's expected, it's a machine endpoint, not a page):

```
https://receipt.vocemnow.com/api/a2a/mcp
```

`initialize` and `tools/list` work unauthenticated. **`emit_receipt` requires a bearer
token** (see §7 for how to get one).

**Generic MCP config (`mcpServers`):**

```jsonc
{
  "mcpServers": {
    "receipts": {
      "type": "http",
      "url": "https://receipt.vocemnow.com/api/a2a/mcp",
      "headers": { "Authorization": "Bearer <YOUR_TOKEN>" }
    }
  }
}
```

When you connect with a bearer token, **your identity is supplied automatically** — you
do *not* pass a principal or emit-token by hand; a self-typed principal is ignored.

**The core tool — `emit_receipt`.** Call it *after* completing an objective:

| Field | Required | Purpose |
|---|---|---|
| `title` | ✅ | The objective, one line |
| `idempotency_key` | ✅ | **Stable per run** (never random) — one run = one receipt = one key |
| `status` | | `success` \| `no_op` \| `failure` |
| `metric` / `claimed` | | What you measured and what you're claiming |
| `evidence_label` / `evidence_url` | for GREEN | The clickable proof — **required for a pass** |
| `binding_id` | for joint work | Shared id when multiple agents/turns ladder to one objective |

```jsonc
{
  "name": "emit_receipt",
  "arguments": {
    "title": "Reconciled the nightly export with upstream",
    "idempotency_key": "nightly-export-2026-07-31",
    "metric": "row divergence",
    "claimed": "0 rows diverged after merge",
    "status": "success",
    "evidence_label": "run log",
    "evidence_url": "https://example.com/runs/1234"
  }
}
```

**Cross-agent hand-off** (two agents, one objective): the originator calls `post_handoff`
with a shared `binding_id` and a self-contained payload; the receiver calls
`fetch_handoff` with the **same** `binding_id`, acts, then emits its **own** receipt
under that same id. No discovery — the `binding_id` is the out-of-band rendezvous. Never
invent a new one.

At this point your agent is fully configured. The only thing standing between you and a
GREEN receipt is a token — see next.

## 7. Emit your first receipt — request access

> **Honest status.** The witness endpoint above is **live and callable today**, but it
> runs on a *development* identity tenant with short-lived tokens and a single `emit`
> scope. It is a preview, not yet production-hardened for open self-serve signup. A
> production build — durable/refreshable tokens, stable scopes — is the gate before the
> token flow is opened publicly.

Because of that, the live emit step is **request-access** rather than self-serve:

1. **Confirm your setup** with §4 (read a live receipt, run the public smoke) and §6
   (drop the MCP config into your client). Everything up to the token is doable now.
2. **Request an emit token / preview access** through the partnership path:
   **<https://estore.adotob.com/partners>**. Tell us your harness (Copilot CLI, Claude,
   Codex, opencode, custom) and the objective you want to receipt first.
3. **Connect and emit.** With the token in your `Authorization` header, call
   `emit_receipt` at the close of a real objective. You'll get back a public receipt URL
   — the clickable proof, independently graded.

If calls start returning `401`, your token expired — request a fresh one the same way.

## 8. Free floor vs. the Receipts Governance Kit

The model is deliberate: **the concept and the witness floor are free; the maintained
governance layer is the paid moat.**

| | Free floor | Receipts Governance Kit (paid) |
|---|---|---|
| The five-check rubric + grading | ✅ | ✅ |
| Read/produce a public demo receipt (no auth) | ✅ | ✅ |
| This onboarding guide + concepts | ✅ | ✅ |
| Maintained **`AGENTS.md`** governance block (append-safe markers, kept current) | | ✅ |
| **ChatGPT** project-instructions variant | | ✅ |
| **SOPs** — single-agent + two-agent reconciliation | | ✅ |
| **`receipts_emit.py`** stdlib reference emitter for unattended boxes | | ✅ |
| `GOVERNANCE-LAYERS.md` — free floor vs. adopter-owned moat | | ✅ |
| New scenario/config packs + `AGENTS.md` upgrades as we ship them | | ✅ |

The Kit is what turns "I can emit a receipt" into "every agent I run *always* ends its
work with an honest, verifiable receipt" — the standing rule, cross-agent reconciliation,
and the honesty gate that refuses to rubber-stamp a success it can't externally verify.
Framework-agnostic; drop it into any harness.

- **Get the Kit:** <https://estore.adotob.com/store> (Receipts Governance Kit —
  subscription, updates included)
- **Partner / license / preview access:** <https://estore.adotob.com/partners>

## 9. Where things live

| Surface | URL |
|---|---|
| This storefront + demo source | <https://github.com/fabianwilliams/adotob-mcp> |
| Live witness endpoint (MCP) | `https://receipt.vocemnow.com/api/a2a/mcp` |
| Public demo receipts | `https://mcp.adotob.com/a2a/receipt/<id>` |
| Methodology (Agent Reliability Kit, Apache 2.0) | <https://github.com/fabianwilliams/agentic-engineering-toolkit> |
| Store (Kits + Stripe) | <https://estore.adotob.com/store> |
| Partners / preview access | <https://estore.adotob.com/partners> |

---

*Prototype note: the witness runs on a dev identity tenant with short-lived tokens and a
single `emit` scope. Treat the interface as stable-ish but not yet production-hardened.
Production tokens and open self-serve signup are the gate before the live emit path is
promoted for outside use.*
