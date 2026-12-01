# Memultra™

**The verification gate for agent memory.**

Your AI agents act on what they remember. Memultra stands between your memory
system and your agents, and refuses to let unverified memory through.

Deterministic. Model-free. Zero network. A frozen output contract.

```bash
pip install memultra
memultra verify --offline   # 41/41 conformance checks, runs anywhere
```

---

## What executives need to know

### If you run security (CISO)
Your agents act on memory your systems cannot currently verify. We measured a
live memory system whose relevance score for the same query moved 0.28 → 3.32
within minutes — on an unbounded scale nobody had defined. Every one of those
recalls would have been acted on. Memultra's gate rejected each one and named
the exact rule violated. **The gate fails closed**: when memory cannot be
verified, the agent is told to verify, not to guess. Verification runs inside
your environment — nothing about your data leaves it.

### If you run engineering (CTO / VP Eng)
Memultra is a deterministic verification layer with a frozen output contract —
the same input bytes always produce the same verdict. No models, no API keys,
no network calls, no runtime dependencies. It ships with a public conformance
suite (41 checks, pass/fail you can run yourself before you trust it), a CLI
(`memultra verify`, `memultra route`), and an MCP server mode so agents can
consult it natively. It gates **any** memory backend — yours, ours, or grep.

### If you own the P&L (CEO / CFO)
Agent decisions are becoming audit events. The unguarded link in that chain is
the memory layer — and every serious memory stack today ships uncalibrated
scores as a normal condition. A gate that converts "the agent probably
remembered right" into "here is the verifiable verdict, rule by rule" is
priced like infrastructure, not like another seat license. One install, no
per-call fees, no telemetry.

### If you own compliance and risk (CCO / General Counsel / Audit)
When an auditor asks "what did your agent rely on, and can you prove that
memory was verified?", the honest answer today is usually no. Memultra
produces the artifact: every decision records what memory was considered, its
bounded provenance, and the verdict that let it through — or the exact rule
that stopped it. That is audit-ready plumbing. (It is not a certification,
and we do not claim one; independent review is scheduled and will be
published when it exists.)

---

## The contract, in one paragraph

Memultra's output is governed by a frozen, version-locked schema
(`v1.0.0`, hash-pinned in every release). Inside that contract, 163,291
mutation cases and 448 targeted checks ran clean before freeze. When a memory
payload arrives, the gate returns one of a small set of verdicts — pass,
borderline, reject — with a prescribed next action, bounded provenance, and a
fail-closed degraded mode for anything it cannot fully verify. The contract
does not change under you.

## What Memultra is not

- Not a memory store — it verifies the memory other systems produce
- Not a model — there is nothing to prompt, nothing to fine-tune
- Not a cloud service — it runs where your agents run
- Not certified by anyone yet — the conformance suite is public so you can
  test that claim yourself, today

## Links

- **PyPI:** https://pypi.org/project/memultra/
- **Site:** https://memultra.com
- **Install:** `pip install memultra`

---

MEMULTRA™ is a trademark of Cheval-Volant LLC.

Apache-2.0. © Cheval-Volant LLC.
