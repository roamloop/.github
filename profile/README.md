# RoamLoop · 漫游回路

**Connect AI agents to real hardware, live protocols, and verifiable world state.** Pure-Python local tools, native MCP servers, and runnable browser/CLI demos — no account, cloud relay, or black box required.

[**Try the Modbus Meter Decoder →**](https://roamloop.github.io/meter/) · [中文入口](https://roamloop.github.io/index.html) · [Upstream Replays](https://roamloop.github.io/replay/) · [Hardware-Anything](https://github.com/roamloop/hardware-anything) · [Claude Code Marketplace](https://github.com/roamloop/roamloop)

### Start in 10 seconds

- [**Quote exact product variants via Shopify UCP**](https://github.com/roamloop/roamloop/tree/main/ucp-offers) — Keep every variant's currency, seller, options, and product link together (`exact` vs `ask_first`), and avoid cross-currency min/max collisions ([Shopify/ucp-cli#83](https://github.com/Shopify/ucp-cli/issues/83)).
- [**Read a Modbus meter frame in your browser**](https://roamloop.github.io/meter/) — Paste one labelled reading (`229.80 V`) and a raw frame (`43 66 19 9A`), decode `230.10 V` locally, and copy the exact `hw modbus` CLI or `hw_modbus_read` MCP parameters.
- [**Connect real devices with Hardware-Anything (`hw`)**](https://github.com/roamloop/hardware-anything) — One command (`pip install hardware-anything` or `uvx hardware-anything mcp`) gives Claude Code, Codex, Cursor, or OpenClaw 11 local MCP tools across Modbus TCP, MQTT 3.1.1, SCPI lab instruments, USB serial/ESP32, cameras, host power, Klipper, Shelly, and simulated actuator benches (`uvx hardware-anything==0.4.0 openenv-demo --seed 7` vs `--seed 2594`).
- [**Step through live upstream issue replays**](https://roamloop.github.io/replay/) — Inspect reproducible local tool traces paired with upstream bug reports across Excel MCP, LeRobot, and Memory MCP.

### Repositories

| Repository | What it gives your agent |
|---|---|
| [`hardware-anything`](https://github.com/roamloop/hardware-anything) | Zero-dependency Python 3.11+ CLI, 11-tool stdio MCP server, OpenMHS endpoint, and Agent Skill for real hardware & industrial protocols. |
| [`roamloop`](https://github.com/roamloop/roamloop) | Claude Code plugin marketplace, MCP version verification tools, and cross-client agent skills. |
| [`roamloop-reconcile`](https://github.com/roamloop/roamloop-reconcile) | Split-order & fulfillment state reconciliation harness across commerce and 3PL systems. |
| [`roamloop-lab`](https://github.com/roamloop/roamloop-lab) | OpenEnv / RLVR evaluation benches for physical calibration and multi-step tool recovery. |

为 AI 智能体直接接入真实物理硬件、工业协议与可验证的现实世界工具。所有演示均可在本地直接运行，无需注册账号或上传隐私日志。[在线试用 Modbus 读表工具 →](https://roamloop.github.io/meter/index.html#zh)
