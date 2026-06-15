# hestiaOS

> **Governance-first runtime for controlled agent execution.**
>
> Modular. Intelligent. Governed. — Infrastructure you can trust.

hestiaOS is a pre-alpha governance-first runtime in active validation. Our public evidence surfaces document what is implemented today, what is experimental, and where human approval remains required.

---

## Architecture

```
Layer 8  │  AI Agent Space       — probabilistic, untrusted, volatile
─────────┼────────────────────────────────────────────────────────
Layer 7.5│  hestiaOS Kernel      — deterministic, governed, auditable
─────────┼────────────────────────────────────────────────────────
Layer 7  │  Application Space    — typed contracts, MCP tools, OS
```

The architectural boundary is enforced structurally: agents cannot directly access system interfaces. All cross-layer communication passes through governed bridges with declared capability scopes.

---

## Evidence Status

| Component | Description | Tests | Status |
|-----------|------------|-------|--------|
| **DSGK** | Deterministic Semantic Governance Kernel — Fail-Closed gating, 6 Invariants | 195+ | Due Diligence |
| **CEG** | Change Execution Graph — Intent Lifecycle, R1–R4 Gate Pipeline | 110/110 | Due Diligence |
| **CausalTraceGraph** | SHA-256 audit records, replayable causal traces | Implemented | Due Diligence |
| **Moirai** | Non-Gradient Pattern Reuse — SHA-256 PRF, Laplace Confidence | 28/28 in 1.33s | **Verified** |
| **Science Edition** | Containerized reproducibility in Podman | 98 / 0 / 1 | **Verified** |
| **Memory System** | Event-Sourced Vault, Write Gate Pure Function, 10 Invariants | Implemented | Due Diligence |

Full evidence: [evidence repository](https://github.com/hestiaOS/evidence)

---

## Repositories

| Repo | Description |
|------|-------------|
| **[evidence](https://github.com/hestiaOS/evidence)** | Public evidence package — claim, evidence, scope, limitation per card |
| **[moirai](https://github.com/hestiaOS/moirai)** | Non-gradient pattern reuse engine — SHA-256 PRF, Laplace confidence |
| **[website](https://github.com/hestiaOS/website)** | Landing page and documentation — [hestiaos.org](https://hestiaos.org) |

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

## Brand Keywords

**Governed.** **Modular.** **Auditable.** **Traceable.** **Local-first.**

We don't claim "enterprise-ready," "AI Act compliant," or "trustworthy AI." We show what is implemented, what is experimental, and where human approval is required.

---

## Trust & Limitations

| State | Scope |
|-------|-------|
| ✓ Implemented | DSGK, CEG, CausalTraceGraph, Moirai, Memory System |
| ⚡ Experimental | Full integration pipeline, production deployment, AI Act tooling |
| 👤 Human Gate | Critical actions gated; novel patterns fall through to human review |

Full disclosure: [hestiaos.org#trust](https://hestiaos.org#trust)

---

## Contact

- **Website:** [hestiaos.org](https://hestiaos.org)
- **LinkedIn:** [linkedin.com/company/hestiaos](https://linkedin.com/company/hestiaos)
- **X:** [@hestiaos](https://x.com/hestiaos)
- **Email:** [christian.walter@hestiaos.org](mailto:christian.walter@hestiaos.org)
- **SPRIND:** Next Frontier AI Challenge — Submission 2026-06-01
