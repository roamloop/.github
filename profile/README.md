# RoamLoop · 漫游回路

**Did the tool actually do the job?** We publish small tests you can run on your own machine. Each starts with a result that looks plausible.

[Replay an MCP search](https://roamloop.github.io/en.html) · [中文入口](https://roamloop.github.io/index.html) · [Compare two releases](https://roamloop.github.io/release-test/index.html?view=versions#en) · [Download the Agent Skill](https://roamloop.github.io/downloads/roamloop-skill.zip) · [Compare two exports](https://roamloop.github.io/orders/index.html#en)

| What passed? | What is still missing? |
|---|---|
| [Memory MCP returned one result.](https://github.com/roamloop/roamloop) | It skipped the first matching city. Compare the tool response with the expected name. |
| [Two simulated moves completed.](https://github.com/roamloop/hardware-anything) | Only one reached the virtual switch. Check the sensor, then the receipt. |
| [The shop and warehouse agreed on the total.](https://github.com/roamloop/roamloop-reconcile) | The item counts in each box changed. Compare both parcel allocations before confirming a cancellation. |
| [A rule chose the expected action on all 32 tickets.](https://github.com/roamloop/roamloop-lab) | It overpaid 15 of them. Run the synthetic ticket set with the remaining balance instead of the cumulative total. |

From a source checkout of [RoamLoop](https://github.com/roamloop/roamloop) with Node.js 22+, try one live local MCP lookup comparison.

```sh
node bridge/examples/verify-return.mjs
```

The local server returns one suggestion each time. One suggestion names a delete action when the request is to read. The test does not run any spreadsheet operation. No account or model required.

**Contribute one case.** Pick a released version, the smallest synthetic input, what you expected and what came back. A working control makes a report useful on the next release. [How to contribute](https://github.com/roamloop/roamloop/blob/main/CONTRIBUTING.md).

我们做能在本地复跑的测试。先看实际结果，再决定该用哪个工具。可以带来一个你愿意公开的合成例子。请勿提交订单、设备标识、个人信息或密钥。
