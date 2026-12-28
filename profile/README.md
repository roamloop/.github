# RoamLoop · 漫游回路

**Give AI agents direct tools for the physical and visual world.**

### [CreaseRay](https://github.com/roamloop/creaseray) — Wrap any PNG or OBJ around a corner in one file

Print one A4 sheet and fold it at 90°, or generate flat pixel strips for an L-corner LED display — CLI, browser studio, stdio MCP server (`creaseray_render`), and Agent Skill in one zero-dependency Node.js file.

[![CreaseRay folded corner preview](https://raw.githubusercontent.com/roamloop/creaseray/main/docs/fold.gif)](https://roamloop.github.io/creaseray/#en)

[**Try CreaseRay in your browser →**](https://roamloop.github.io/creaseray/#en) · [**中文工作台 →**](https://roamloop.github.io/creaseray/#zh) · [Source & MCP setup](https://github.com/roamloop/creaseray)

```sh
node creaseray.mjs --open
```

一张 A4 纸折成街角立体屏，或把图片与 3D 模型直接导出为转角 LED 展开片源。无需安装依赖，浏览器本地处理，也支持通过 MCP 让 Agent 按已测场地一键换图。

### Other projects

- [**Hardware-Anything (`hw`)**](https://github.com/roamloop/hardware-anything) · [Live Modbus Meter Decoder](https://roamloop.github.io/meter/) — Pure-Python CLI, 11-tool MCP server, and OpenMHS bridge for real hardware, Modbus TCP, MQTT, SCPI, and USB serial.
- [**RoamLoop Marketplace & UCP Offers**](https://github.com/roamloop/roamloop) — Claude Code plugin marketplace, Shopify UCP per-variant quoting (`ucp-offers/requote.py`), and [upstream issue replays](https://roamloop.github.io/replay/).
- [**RoamLoop Reconcile**](https://github.com/roamloop/roamloop-reconcile) · [**RoamLoop Lab**](https://github.com/roamloop/roamloop-lab) — Cross-system fulfillment state reconciliation and physical calibration environments.
