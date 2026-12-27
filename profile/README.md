# RoamLoop · 漫游回路

**Open-source infrastructure for AI agents that act in the real world.**

[Website](https://roamloop.github.io/) · [中文站](https://roamloop.github.io/index.html) · [Hardware-Anything](https://github.com/roamloop/hardware-anything) · [RoamLoop CLI](https://github.com/roamloop/roamloop) · [Reconcile](https://github.com/roamloop/roamloop-reconcile) · [Lab](https://github.com/roamloop/roamloop-lab)

---

## Core Projects

| Project | What it gives your AI agent | Try in 10 seconds |
|---|---|---|
| **[hardware-anything](https://github.com/roamloop/hardware-anything)** | **CLI-Anything for the physical world (`v0.3.0`, PyPI + Official MCP Registry `io.github.roamloop/hardware-anything`).** Compile OpenAPI/SCPI/LAN hardware into safety-enveloped CLI + lean MCP + OpenMHS + `SKILL.md` (`hw wrap --verify`), guard multi-frame camera liveness (`hw look`), and route physical queries wired-first or via MRTR escalations (`hw ask-world`). | `pip install hardware-anything && hw wrap --preset scpi-psu --out /tmp/psu --verify` |
| **[roamloop](https://github.com/roamloop/roamloop)** | **Cross-harness Agent Passport, Skill X-Ray & Regression Verifier (`@roamloop/cli`).** Sync portable rules across Claude Code, Codex, Cursor, and OpenClaw with explicit revocation, inspect `SKILL.md` conflicts in plain language, and run CI/browser regression checks ([live `/check/`](https://roamloop.github.io/check/)). | `npx --yes github:roamloop/roamloop verify` |
| **[roamloop-reconcile](https://github.com/roamloop/roamloop-reconcile)** | **Fail-closed execution control plane for cross-system commerce & fulfillment.** Stops AI support/ops agents from issuing double refunds or zombie shipments during Shopify + 3PL split-commit races. On live `gpt-6.3-astra`: **9/12 (3 severe violations) bare → 12/12 (0 violations, 89% fewer tokens) guarded.** | `(cd service && python3 -B -m roamloop_http demo --case swap)` |
| **[roamloop-lab](https://github.com/roamloop/roamloop-lab)** | **Stateful verifiable RL & acceptance environments** for **AAIF OpenEnv** (persistent WebSocket) and **Prime Intellect `verifiers`** — covering evidence routing, cumulative-vs-delta refund traps, and shared-inventory cutoff horizons. | `python3 -IB verify.py` |

---

## Why RoamLoop

1. **Serve AI agents, don't handicap them.** Give agents real physical eyes/hands, portable user context, and deterministic execution rails.
2. **Verify against reality.** Connected cameras can freeze; valid schemas can return wrong rows; cancelled store orders can still ship at the warehouse. Every RoamLoop runtime enforces reality checks at the boundary.
3. **Zero-bloat, local-first engineering.** Stdlib-first Python and Node 22 runtimes, native MCP + AAIF `SKILL.md` support, Apache-2.0 licensed.
