# LOVE20BSC Tools

本仓只放不依赖其他已部署合约、功能单一的纯工具。当前唯一工具是 `BatchTransfer`，它不持有协议状态、不参与治理，也不需要先部署 `core`、`action`、`group-chat` 或 `dex`。

迁移来源、旧新 ABI 对账和迁移阶段的测试记录集中在 [Matt-Gov 迁移差异档案](https://github.com/LOVE20BSC/matt-gov/blob/main/.scratch/interface-diff/tools-batch-transfer.md)。本 README 只说明当前实现、接口和使用方式。

## 依赖与接口

| 子模块 | 用途 |
| --- | --- |
| `lib/forge-std` | 测试与脚本 |

本仓只声明 `lib/forge-std` 一个子模块。需要的外部 ERC20 调用面由 `src/interfaces/IERC20Minimal.sol` 声明，BatchTransfer 自有 ABI 由 `src/interfaces/IBatchTransfer.sol` 维护。`remappings.txt` 只有 `@forge-std/`，`foundry.toml` 关闭自动 remapping，未声明的依赖会在编译期失败。

依赖版本由子模块 gitlink 与 `foundry.lock` 在同一提交固定，`.gitmodules` 声明路径与 URL。跨仓工程规范见 [Matt-Gov 合约开发规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md)。

## 当前状态

- Solidity `0.8.37`，Foundry `1.8.1`，`evm_version = "osaka"`，不使用 `via_ir`。
- `BatchTransfer`、部署脚本、地址参数文件和部署回归测试已完成。CI 运行构建、尺寸、lint、测试和部署脚本回归。
- 部署入口见 [`script/deploy/README.md`](script/deploy/README.md)，端到端入口见 [`script/e2e/README.md`](script/e2e/README.md)。

## 构建与测试

```sh
git submodule update --init --recursive
forge build --force --deny warnings
forge build --sizes
forge lint
forge test
python3 test/deploy_scripts_test.py
```

`test/deploy_scripts_test.py` 不联网、不广播，会在临时工程根中验证参数载入、地址文件键集合、原子替换、keystore 密码临时文件和失败回滚。

## 部署

```sh
./script/deploy/one_click_deploy_batch_transfer.sh anvil31337_dev
```

也可以分步执行：

```sh
./script/deploy/11_deploy_batch_transfer.sh anvil31337_dev
./script/deploy/21_check_batch_transfer.sh anvil31337_dev
./script/deploy/31_verify_batch_transfer.sh anvil31337_dev
```

每个工具独立拥有一套 `11` 部署、`21` 校验、`31` 验证脚本，因此本仓不设覆盖全仓的 `one_click_deploy.sh`。地址写入 `script/network/<network>/addresses.batch-transfer.params`，键名为 `BATCH_TRANSFER_ADDRESS`。BatchTransfer 没有构造参数，`batch-transfer.params` 保留为空参数文件以保持模块目录结构一致。

## BatchTransfer API

### 写入口

- `batchTransferNative(address[] recipients, uint256[] amounts, uint256 gasLimit)` 按数组逐笔转发原生币。`msg.value` 必须等于金额总和，`gasLimit` 为每笔调用请求的 gas，传零回滚 `ZeroGasLimit()`。
- `batchTransferERC20(address tokenAddress, address[] recipients, uint256[] amounts, uint256 gasLimit)` 校验代币合约、余额和授权额度后逐笔调用 `transferFrom`，每次调用请求 `gasLimit` gas。

两条写入口均要求批次非空、数组等长、收款地址非零、金额为正。任一笔失败都会回滚整笔交易，并返回带失败下标的自定义错误。ERC20 返回空数据视为成功，短于 32 字节的非空返回视为失败，32 字节及以上只接受解码值为 `1`。

### 只读入口

- `nativeBalances(address[] accounts)` 批量读取原生币余额。
- `erc20Balances(address tokenAddress, address[] accounts)` 校验代币合约后批量读取 ERC20 余额。

合约无构造参数、owner、升级入口或资产提取入口。正常调用会在同一笔交易内把资产转给收款方。强制转入合约地址的资产没有取回路径。

### 事件

`NativeBatchTransferred` 和 `ERC20BatchTransferred` 记录发起者、总金额和收款方数量。资产的逐笔事实由 ERC20 `Transfer` 事件或交易回执提供，BatchTransfer 事件补充批次汇总信息。

## 端到端检查

```sh
script/e2e/anvil_e2e.sh
```

默认模式会在一次性 Anvil 链上部署并实际调用 BatchTransfer，完成后停止该链并尝试恢复地址与网络参数文件。`script/e2e/anvil_e2e.sh --keep` 用于调试，会保留链和部署结果。脚本会把 `broadcast/` 与 `cache/` 写入被忽略的路径。

它覆盖部署脚本链、真实字节码、原生币批量转账、ERC20 批量转账和自定义错误 selector。源码验证、非 Anvil 网络和已由单元测试覆盖的行为不在此脚本范围内。

## 已知限制

- 不支持 fee-on-transfer 或 rebasing ERC20，因为合约不做到账量校验。
- `gasLimit`、批次大小和区块 gas 上限由调用方负责。给得过低会使整批回滚。
- 合约没有 `receive` 或 `sweep`，被强制转入的原生币或 ERC20 余额无法取回。
