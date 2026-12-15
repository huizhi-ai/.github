<div align="center">

# Huizhi AI Lab · About Us
汇智 AI 创新部 · 关于我们

**A small team in China building AI applications — focused on putting AI to work in real scenarios, for everyone. Open source, issues welcome.**

**Lightweight, local-first developer tools & AI-native instrumentation built in pure standard libraries.**

我们是来自中国的AI应用小团队——专注让AI在真实场景中发挥作用，普惠每一个人。开源项目，欢迎交个朋友。

基于纯标准库构建的轻量级、本地优先的开发者工具与AI原生仪表盘。
</div>

---

## Featured Project

### ⚡ [huizhi-ai/agent-usage](https://github.com/huizhi-ai/agent-usage)

Zero-dependency (`Python >= 3.9` stdlib only) local-first web dashboard, CLI, and stdio/HTTP MCP server for monitoring AI coding agent token usage, cache efficiency, 5-hour rolling P90 quota pace, subscription ROI, and context bloat across **11 local agent sources** (Claude Code, Codex CLI, Cursor / Grok Build, Antigravity, Gemini CLI, Devin, OpenClaw, Hermes Agent, Cline / Roo Code, Aider, and CC-Switch).

- **One-line install**:
  - macOS / Linux: `curl -fsSL https://raw.githubusercontent.com/huizhi-ai/agent-usage/main/install.sh | sh`
  - Windows (PowerShell): `irm https://raw.githubusercontent.com/huizhi-ai/agent-usage/main/install.ps1 | iex`
- **Zero-log live preview**: `agent-usage --demo`
- **AI-Native MCP & Skills**: `agent-usage --mcp`, `npx skills add huizhi-ai/agent-usage`, and bundled `SKILL.md` / `llms.txt`

---

## Engineering Principles

- **Local-first by default**: Sensitive logs, SQLite indexes, and prompts stay on `127.0.0.1` — never shipped to a third-party SaaS.
- **Zero dependency bloat**: Runtime tooling ships cleanly with zero `pip`, `node_modules`, or Docker requirements wherever possible.
- **AI-native interfaces**: Every tool ships with machine-readable JSON outputs, standard MCP primitives, and agent-discoverable documentation.
