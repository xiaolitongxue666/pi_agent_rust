<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- 只用 Cargo。Rust 2024，nightly 见 `rust-toolchain.toml`。`#![forbid(unsafe_code)]`。
- 禁止用脚本批量改代码；就地改现有文件，不要 `mainV2.rs` 这类增殖文件。
- 早期开发，不保留兼容 shim。
- 未获书面许可不得删文件。破坏性 Git/文件系统命令须用户给出原文命令并确认。
- 完整上游约定见根 `AGENTS.md`。

