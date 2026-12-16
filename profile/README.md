<div align="center">

# Huizhi AI Lab
汇智 AI 创新部

**A small AI team in China, focused on vertical AI applications that work for everyone.**

我们是来自中国的 AI 应用小团队——专注让垂直领域 AI 应用发挥作用，普惠每一个人。

<img src="team-2026-v3.jpg" alt="Huizhi AI Lab team · 汇智 AI 创新部合照" width="400">

</div>

<!-- TODO: 官网 / 社交账号链接（如有）。原文和组织公开资料中都没有，暂不放。 -->

---

## Open Source Projects · 开源项目

### [Auto-Agent-Monitor](https://github.com/huizhi-ai/Auto-Agent-Monitor) · `agent-usage`

Zero-dependency (`Python >= 3.9`, stdlib only), local-first web dashboard, CLI, and MCP server (stdio + HTTP) for monitoring AI coding agent token usage, cache efficiency, 5-hour quota pace, subscription ROI, and context bloat across 11 local agent sources. Try it without any logs: `agent-usage --demo`.

零依赖（`Python >= 3.9`，仅用标准库）、本地优先的 AI 编程助手用量工具：提供 Web 看板、CLI 和 MCP 服务，统计 11 种本地 agent 的 token 用量、缓存效率、5 小时额度节奏、订阅 ROI 和上下文膨胀。没有日志也可以先用 `agent-usage --demo` 预览。

### [Agent-for-Catalog-Curation](https://github.com/huizhi-ai/Agent-for-Catalog-Curation) · OpenCurator

Safety-gated AI agent for product-catalog content curation: an LLM drafts the copy, deterministic YAML rules check it, a person approves word-level diffs in the CLI, the local Review Studio, or via MCP, and content is written back only when the live snapshot is unchanged, then verified by readback.

带安全门禁的商品目录文案治理 agent：模型出稿，确定性 YAML 规则核验，人工在 CLI、本地审核工作台或 MCP 中确认逐词 diff；只有线上内容与出稿时的快照一致才写回，写后再回读校验。

### [AI-Auto-Testcase](https://github.com/huizhi-ai/AI-Auto-Testcase)

Rules and small scripts that let an AI assistant (Cursor, Claude, ChatGPT, etc.) generate functional test cases from requirements in your own style, then lint them, convert them to XMind / xlsx, and learn from the differences between the AI draft and your final version.

一套规则加小脚本，让 AI 助手（Cursor、Claude、ChatGPT 等）按你的习惯从需求生成功能测试用例，并支持格式自查、转 XMind / xlsx，以及对比 AI 初稿和你的定稿来学习写法习惯。

[All repositories →](https://github.com/orgs/huizhi-ai/repositories)

---

## Engineering Principles · 工程原则

- **Local-first by default** · **默认本地优先**：Sensitive logs, SQLite indexes, and prompts stay on `127.0.0.1`, never shipped to a third-party SaaS. 敏感日志、SQLite 索引和提示词留在 `127.0.0.1`，不上传到第三方 SaaS。
- **Minimal dependencies** · **依赖尽量少**：Runtime tooling avoids dependency bloat — `pip`, `node_modules`, or Docker — wherever possible. 运行时工具尽量避免 `pip`、`node_modules`、Docker 等依赖负担。
- **AI-native interfaces** · **面向 AI 的接口**：Tools ship with machine-readable JSON output, MCP support, and agent-discoverable docs (`SKILL.md`, `llms.txt`). 工具提供机器可读的 JSON 输出、MCP 支持，以及 agent 能直接读取的文档（`SKILL.md`、`llms.txt`）。

<!-- TODO: 确认「工程原则」是否代表整个团队，而不只是单个项目。 -->

---

## Get Involved · 参与和反馈

Questions, bugs, and ideas are welcome as issues in the relevant repository.

有问题、发现 bug 或有想法，欢迎到对应仓库提 Issue。

<!-- TODO: 联系邮箱或其他联系方式（如有） -->
