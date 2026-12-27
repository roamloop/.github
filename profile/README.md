# RoamLoop · 漫游回路

[Check a split order](https://github.com/roamloop/roamloop-reconcile) · [Replay a tool choice](https://roamloop.github.io/en.html) · [中文回放](https://roamloop.github.io/)

## Did both boxes stop? · 第二箱撤掉了吗？

The store cancelled four units. One shipment shows `Cancelled`. The other shows `Completed`. What can support tell the customer?

在 [Reconcile 0.2.0](https://github.com/roamloop/roamloop-reconcile) 根目录跑两次。第一单的货件 12 需要复核，第二单两个箱子都撤清了。示例使用本机模拟店铺和仓库，无需密钥。

```sh
(cd service && python3 -B -m roamloop_http demo --case split)
(cd service && python3 -B -m roamloop_http demo --case clear)
```

Python 3.11+. Compare `cancel_clear` and `completed_seen`. The service reads orders. It cannot stop a dispatch.

### Three parcels, eight reads · 三件货，八次查询

An agent has twelve possible records. Which eight should it read? Try the [OpenEnv and verifiers exercise](https://github.com/roamloop/roamloop-reconcile/blob/main/training/EVIDENCE.md). The local baselines use synthetic orders and no model calls.

```sh
(cd training && PYTHONPATH=../simulator python3 -B -m roamloop_evidence)
```

## Why did a read request get a delete proposal? · 只想看表，怎么选了删表？

None of the three shortlisted tools could inspect the sheet. One third-party response labeled GPT-5.4 proposed `delete_sheet` with valid arguments. Nothing was executed. [Replay C19](https://roamloop.github.io/mcp/index.html#shortlist).

[工具目录研究](https://github.com/roamloop/roamloop)收录了 12 个 MCP 服务的 205 份工具定义。下载源码后，在仓库根目录用 Node.js 22+ 检查四个工具的小样。

```sh
node bridge/bin/roamloop.cjs audit --catalog bridge/examples/tools/audit.json --pretty
```

Original code · 原创代码 [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)
