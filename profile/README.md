# RoamLoop · 漫游回路

**Open-source tools for AI agents and the visual, physical, and commercial world.**

### [CreaseRay v1.1.0](https://github.com/roamloop/creaseray) — Turn any photo into a 3D corner billboard

Drop in a photo to lift the subject past the rim of an L-corner display, render a 2.5D relief panorama, export 16:9 / 9:16 reels or dual-panel LED strips, or print a foldable A4/Letter illusion. Runs locally in WebGL 2 — browser studio, zero-dependency CLI, stdio MCP server (`creaseray_render`), and MCPB bundle.

[![A veiltail swims past the illuminated corner. Its rear fin stays behind the sill.](https://raw.githubusercontent.com/roamloop/creaseray/main/proof/hero-loop.gif)](https://roamloop.github.io/creaseray/)

[**Open Live Studio →**](https://roamloop.github.io/creaseray/) · [Release v1.1.0 (MCPB, reels & PDFs)](https://github.com/roamloop/creaseray/releases/tag/v1.1.0) · [Source & MCP setup](https://github.com/roamloop/creaseray)

拖入一张照片，直接生成裸眼 3D 转角破框或深景窗，导出 16:9 / 9:16 短片、A4/Letter 折纸卡或双屏 LED 展开片源。浏览器本地处理，零上传服务，支持 MCP 按已测场地一键换图。

### [Agent Storefront v1.0.1](https://github.com/roamloop/agent-storefront) — Exact SKU & variant pricing across UCP, ACP, and MCP

Import a CSV or catalog JSON, compare exact variants and stock in the browser or CLI, and expose the same storefront over an 8-tool stdio/HTTP MCP server, UCP catalog search, and ACP checkout preview — zero third-party Python runtime dependencies.

[**Open Bilingual Studio →**](https://roamloop.github.io/storefront/) · [**中文交互试算台 →**](https://roamloop.github.io/storefront/#zh) · [PyPI `1.0.1`](https://pypi.org/project/agent-storefront/1.0.1/) · [Release v1.0.1](https://github.com/roamloop/agent-storefront/releases/tag/v1.0.1)

```sh
uvx agent-storefront mcp --source demo
```

### Other repositories

- [**RoamLoop Marketplace & UCP Offers**](https://github.com/roamloop/roamloop) — Claude Code plugin marketplace, Shopify UCP per-variant quoting, and [upstream issue replays](https://roamloop.github.io/replay/).
- [**RoamLoop Reconcile**](https://github.com/roamloop/roamloop-reconcile) · [**RoamLoop Lab**](https://github.com/roamloop/roamloop-lab) — Cross-system fulfillment state reconciliation and calibration environments.
- [**Hardware-Anything**](https://github.com/roamloop/hardware-anything) — Modbus TCP, MQTT, SCPI, and USB serial experiments *(preview — `v0.5.0` deferred)*.
