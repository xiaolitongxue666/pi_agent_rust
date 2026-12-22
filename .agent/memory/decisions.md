# Project Memory (Compact)

1) **记忆真源** — 决策与例外只写本文件（≤25 条）。上游规则仍以根 `AGENTS.md` 为准。
2) **本地 fork** — origin `xiaolitongxue666/pi_agent_rust`，gitea `xiaolitongxue/pi_agent_rust`。工作分支 `main`。
3) **工具链** — 只用 Cargo；Rust 2024 nightly；禁止 unsafe。
4) **架构** — Provider trait + 内置工具 + QuickJS 扩展 + JSONL 会话（可选 `sqlite-sessions`）。
5) **删文件与破坏性命令** — 删文件须书面许可；`reset --hard` / `clean -fd` / `rm -rf` 须用户给出原文命令。
6) **Drop-in 措辞** — 严格替换声明须 `docs/dropin-certification-verdict.json` 的 `overall_verdict = CERTIFIED`。
7) **检查** — 实质改动后 `cargo check`、`clippy -D warnings`、`cargo fmt --check`。
