<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- Pi Agent 的 Rust 移植：CLI（clap）→ Agent Session → Provider 层 → Tool Registry / QuickJS 扩展 → TUI 或 RPC → JSONL 会话（可选 SQLite）。
- 入口 `src/main.rs`。关键模块见根 `AGENTS.md` 的 Key Files 表。
- 默认分支是 `main`，不要把 `master` 当工作分支。
- 上游规则真源是根 `AGENTS.md`。决策只写 `.agent/memory/decisions.md`。
- Drop-in 替换措辞受 `docs/dropin-certification-contract.json` 与 `docs/dropin-certification-verdict.json` 约束。

