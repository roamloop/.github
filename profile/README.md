# RoamLoop · 漫游回路

**Give AI agents direct tools for the physical and visual world.**

### [CreaseRay](https://github.com/roamloop/creaseray) — Put any photo or OBJ on a corner screen in one file

Drag in a photo to lift the subject past the rim of an L-corner screen, fill the corner with a 2.5D relief panorama, or print a foldable A4/Letter illusion — browser studio, CLI, stdio MCP server (`creaseray_render`), and Agent Skill in one zero-dependency Node.js file.

[![CreaseRay corner screen and folded print preview](https://raw.githubusercontent.com/roamloop/creaseray/main/docs/fold.gif)](https://roamloop.github.io/creaseray/#en)

[**Try CreaseRay in your browser →**](https://roamloop.github.io/creaseray/#en) · [**中文转角影棚 →**](https://roamloop.github.io/creaseray/#zh) · [Source & MCP setup](https://github.com/roamloop/creaseray)

```sh
node creaseray.mjs --wall --open
```

拖入一张照片，直接生成探出转角巨幕的裸眼 3D 破框或深景窗，也可以导出 6 秒三镜短片、A4/Letter 折纸卡或双屏 LED 展开片源。浏览器本地处理，零依赖单文件，支持 MCP 按已测场地一键换图。

### [Agent Storefront](https://github.com/roamloop/agent-storefront) — Price any catalog across UCP, ACP, and MCP

Import a CSV or catalog JSON (up to 5,000 variants), verify per-variant pricing, stock, delivery, and tax in the browser or CLI, and expose the exact same storefront over stdio/HTTP MCP, UCP catalog search, and ACP checkout preview — zero third-party runtime dependencies.

[**Try Agent Storefront in your browser →**](https://roamloop.github.io/storefront/) · [Six-shop UCP/ACP/MCP field study](https://github.com/roamloop/agent-storefront/blob/main/BENCHMARK_2026_12.md) · [Source & wheel](https://github.com/roamloop/agent-storefront)

### Other projects

- [**Hardware-Anything (`hw`)**](https://github.com/roamloop/hardware-anything) · [Live Modbus Meter Decoder](https://roamloop.github.io/meter/) — Pure-Python CLI, MCP server, and OpenMHS bridge for real hardware, Modbus TCP, MQTT, SCPI, and USB serial.
- [**RoamLoop Marketplace & UCP Offers**](https://github.com/roamloop/roamloop) — Claude Code plugin marketplace, Shopify UCP per-variant quoting (`ucp-offers/requote.py`), and [upstream issue replays](https://roamloop.github.io/replay/).
- [**RoamLoop Reconcile**](https://github.com/roamloop/roamloop-reconcile) · [**RoamLoop Lab**](https://github.com/roamloop/roamloop-lab) — Cross-system fulfillment state reconciliation and physical calibration environments.
