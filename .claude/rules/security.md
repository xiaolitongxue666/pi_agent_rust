<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 仓库不放 API Key、token、私钥。
- 禁止 `unsafe`。
- 禁止未授权的 `git reset --hard`、`git clean -fd`、`rm -rf`。
- 扩展运行时走 QuickJS 与 capability policy，不要绕过策略。

