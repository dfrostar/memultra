# Memultra™

[![PyPI](https://img.shields.io/pypi/v/memultra)](https://pypi.org/project/memultra/)
[![Conformance](https://img.shields.io/badge/conformance-47%2F47%20checks-brightgreen)](https://github.com/dfrostar/memultra#the-contract-in-one-paragraph)
[![Network](https://img.shields.io/badge/network-zero-teal)](https://github.com/dfrostar/memultra#what-memultra-is-not)
[![Discussions](https://img.shields.io/github/discussions/dfrostar/memultra)](https://github.com/dfrostar/memultra/discussions)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**The verification gate for agent memory.**

Your AI agents act on what they remember. Memultra stands between your memory
system and your agents, and applies fixed rules to what the memory system reports
about each recall: its confidence score, speculative flag and degraded modes.

Deterministic. Model-free. Zero network. A frozen output contract.

```bash
pip install memultra
memultra verify             # 47/47 conformance checks
memultra verify --offline   # the same with networking blocked (Linux: unshare or bwrap; macOS: sandbox-exec, from 1.1.1)
```

---

## What executives need to know

### If you run security (CISO)
Your agents act on memory your systems do not currently check. We measured a
live memory system whose relevance score for the same query moved 0.28 → 3.32
within minutes — on an unbounded scale nobody had defined. Every one of those
recalls would have been acted on. Memultra's gate rejected each one and named
the exact rule violated. **The gate fails closed**: a payload that breaks the
contract is rejected, and a low-confidence, speculative or failed-calibration
recall is sent back to be verified. The gate runs inside your environment —
nothing about your data leaves it.

### If you run engineering (CTO / VP Eng)
Memultra is a deterministic verification layer with a frozen output contract —
the same input bytes always produce the same verdict. No models, no API keys,
no network calls, no runtime dependencies. It ships with a public conformance
suite (47 checks, pass/fail you can run yourself before you trust it), a CLI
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
When an auditor asks "what did your agent rely on, and how was it checked?",
the honest answer today is usually unclear. Memultra helps: each recall payload
carries its bounded provenance, and the gate returns a repeatable verdict — or
the exact rule the payload broke. Keep both and you have a record. (It is not a certification,
and we do not claim one; independent review is scheduled and will be
published when it exists.)

---

## The contract, in one paragraph

Memultra's output is governed by a frozen, version-locked schema
(`v1.0.0`, hash-pinned in every release). Inside that contract, 163,291
mutation cases and 448 targeted checks ran clean before freeze. When a memory
payload arrives, the gate returns one of a small set of verdicts — pass,
borderline, reject — with a prescribed next action. Payloads that break the
contract are rejected. The contract
does not change under you.

## What Memultra is not

- Not a memory store — it gates the recall results other systems produce
- Not a fact checker — it does not check whether a memory is true, and a
  provenance entry marked `verified: false` does not by itself block a pass
- Not a model — there is nothing to prompt, nothing to fine-tune
- Not a cloud service — it runs where your agents run
- Not certified by anyone yet — the conformance suite is public so you can
  test that claim yourself, today

## Links

- **PyPI:** https://pypi.org/project/memultra/
- **Site:** https://memultra.com
- **Install:** `pip install memultra`

## Using memultra?

**Show your verification.** Projects that gate their agent memory with memultra
can wear the badge:

```markdown
[![memory: gated by memultra](https://img.shields.io/badge/memory-gated%20by%20memultra-2ea44f)](https://github.com/dfrostar/memultra)
```

**Building something with it?** Tell us in
[Discussions](https://github.com/dfrostar/memultra/discussions) — what memory
backend you gate, what the gate catches, what you want next. Production users
get early access to the **memultra compliance pack** (audit-ready receipt
schemas, evidence templates, and the verification report format your auditor
actually wants) before it ships publicly.

**Found a verdict you disagree with?** That is the most valuable issue you can
file. Open a [Discussion](https://github.com/dfrostar/memultra/discussions)
with the memory payload shape (no data, just shape) and the verdict — fail-closed
behavior is a feature, but a wrong *reject* is a bug we want.

---

MEMULTRA™ is a trademark of Cheval-Volant LLC.

Apache-2.0 — see [LICENSE](LICENSE). © Cheval-Volant LLC.
