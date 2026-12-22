<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 实质改代码后：`cargo check --all-targets`、`cargo clippy --all-targets -- -D warnings`、`cargo fmt --check`。
- 测试：`cargo test`。分类见根 `AGENTS.md`（model、provider_streaming、tools、session、extensions、e2e）。
- 多 Agent 环境可把 `CARGO_TARGET_DIR` / `TMPDIR` 指到高容量 tmpfs，避免磁盘满。

