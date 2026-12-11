# Agent 指引

- 开始前读 [本仓 README](README.md)，按任务查阅目标工具的 `src/`、`test/` 和 `script/`。
- 本仓只维护不依赖已部署协议合约的独立工具；若实现需要调用协议状态或合约，先核对 [仓库职责](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/repositories.md) 与相关 ADR。
- 修改 ABI、依赖、事件或错误时查阅 [规格文档结构与迁移规则](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/specification-structure.md)、[合约开发规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md)、[事件规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/event-standards.md) 和 [错误规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/error-standards.md)。
- 运行 `forge build --force --deny warnings`、`forge build --sizes`、`forge lint`、`forge test` 和 `python3 test/deploy_scripts_test.py` 验证本仓改动。
- 修改部署端到端路径时，按 [`script/e2e/README.md`](script/e2e/README.md) 执行一次性 Anvil 验收。
