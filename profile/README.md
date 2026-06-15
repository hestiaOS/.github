# hestiaOS

> **Governance-first runtime for controlled agent execution.**

hestiaOS is a pre-alpha governance-first runtime in active validation. Our public evidence surfaces document what is implemented today, what is experimental, and where human approval remains required.

---

## What This Is

hestiaOS makes agentic execution **classifiable, policy-evaluable, traceable, replayable and auditable** before actions affect real systems. We place a deterministic governance substrate between probabilistic AI reasoning and real-world effects.

```
Layer 8  │  AI Agent Space       — probabilistic, untrusted, volatile
─────────┼────────────────────────────────────────────────────────
Layer 7.5│  hestiaOS Kernel      — deterministic, governed, auditable
─────────┼────────────────────────────────────────────────────────
Layer 7  │  Application Space    — typed contracts, MCP tools, OS
```

---

## Evidence Status

| Component | Status | Evidence |
|-----------|--------|----------|
| **DSGK** (Deterministic Semantic Governance Kernel) | 195+ tests | INTERNAL_DUE_DILIGENCE |
| **CEG** (Change Execution Graph) | 110/110 tests | INTERNAL_DUE_DILIGENCE |
| **CausalTraceGraph** | Implemented, tested | INTERNAL_DUE_DILIGENCE |
| **Moirai** (Non-Gradient Pattern Reuse) | 28/28 tests in 1.33s | **VERIFIED** |
| **Science Edition** | 98 PASS / 0 FAIL / 1 WARN | **VERIFIED** |
| **Memory System** (Event-Sourced Vault) | 10 Invariants I1–I10 | INTERNAL_DUE_DILIGENCE |

Full evidence: [evidence repository](https://github.com/hestiaOS/evidence)

---

## Repositories

| Repo | Description |
|------|-------------|
| **[evidence](https://github.com/hestiaOS/evidence)** | Public evidence package — claim, evidence, scope, limitation per card |
| **[moirai](https://github.com/hestiaOS/moirai)** | Non-gradient pattern reuse engine — SHA-256 PRF, Laplace confidence |
| **[website](https://github.com/hestiaOS/website)** | hestiaOS landing page and documentation |

The governance core (DSGK, CEG, CausalTraceGraph) is available upon request for authorised technical review.

---

## Quick Start

```bash
# Moirai — fully public, 28/28 tests
git clone https://github.com/hestiaOS/moirai
cd moirai
python -m pytest tests/unit/ -v  # 28 tests in ~1.3s
```

---

## Principles

- **Evidence-first:** Every claim has a public evidence reference.
- **Limitation-visible:** We document what is experimental and where human approval is required.
- **No hype claims:** We don't claim "AI Act compliant", "enterprise-ready", or "trustworthy AI".
- **Governance as infrastructure:** Policy, traceability, and human gates are architectural primitives, not afterthoughts.

---

## Trust & Limitations

- **Implemented:** DSGK constraint solver, CEG intent lifecycle (QUEUED → COMMITTED), CausalTraceGraph audit records, Moirai pattern reuse engine
- **Experimental:** Full integration pipeline, production deployment, AI Act compliance tooling
- **Human approval required:** Critical actions are gated; novel action patterns fall through to human review

Full disclosure: [Trust & Limitations](https://hestiaos.org/trust) (coming soon)

---

## Contact

- **Website:** [hestiaos.org](https://hestiaos.org)
- **LinkedIn:** [hestiaOS](https://linkedin.com/company/hestiaos)
- **Email:** christian.walter@hestiaos.org
- **SPRIND:** Next Frontier AI Challenge — Submission 2026-06-01
