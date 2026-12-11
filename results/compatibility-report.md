# PancakeSwap × Uniswap V2 兼容性分析（BSC）

> **历史报告，不能作为当前 Stake 行为结论。** 本报告在 2026-11-12 建档时记录了若干 BSC 固定区块的 DEX 探针结果，但未记录当时使用的 Core 提交，因此无法证明历史 `stake.replay` 使用了哪个版本的 `Stake.sol`。报告中“协议费稀释质押者、少记增长”及基于该行为得出的提现偏差只描述当时的旧实现。Core 在 `e9af8ba`（2026-11-14）加入待铸协议费 LP 预测和 `effectiveSupply`，当前 Compatibility 工作区锁定的 Core 为 `b544b1163207f932a1cb267f9d402a7feb24b04c`。当前行为应以[该 Core 版本的 Stake 源码](https://github.com/LOVE20BSC/core/blob/b544b1163207f932a1cb267f9d402a7feb24b04c/src/Stake.sol)和[协议费回归测试](https://github.com/LOVE20BSC/core/blob/b544b1163207f932a1cb267f9d402a7feb24b04c/test/StakeProtocolFee.t.sol)为准。下文保留历史链上观测与旧探针数据供追溯，不将其视为当前 Stake 回归结果。

本报告记录了当时针对 `core/src/Stake.sol` 所依赖的 DEX 表面（Pair / Factory / Router / 父币）进行的 Uniswap V2 兼容性验证，覆盖 BSC 主网（56）与测试网（97），并以本地部署的官方 Uniswap V2 构建作为对照基线。

结论先行：

| | 结论 |
| --- | --- |
| Stake 用到的每个接口与参数在两条链上都可用 | ✅ 是 |
| 是否存在会破坏 Stake 的差异 | ❌ 未发现阻断项 |
| 是否存在需要知晓并记录的数字差异 | ⚠️ 有 3 处（费率、协议费、源码版本），见下 |

## 1. 被测对象

| 配置 | 链 | Factory | Router | WBNB |
| --- | --- | --- | --- | --- |
| `anvil`（基线） | 31337 | 官方 Uniswap V2 build @1.0.1 | 官方 Router02 @1.1.0-beta.0 | 参考 WETH9 |
| `bsc97_dev` | 97 | `0x6725F303…7a17` | `0xD99D1c33…50D1` | `0xae13d989…a7cd` |
| `bsc56_public` | 56 | `0xcA143Ce3…0c73` | `0x10ED43C7…024E` | `0xbb4CdB9C…095c` |
| `bsc56_public_test` | 56 | 同上（配置隔离） | 同上 | 同上 |

三个地址在每个网络上交叉核验：`router.factory() == factory`，`router.WETH() == wbnb`，两条链均一致。

## 2. 实测结果（11 项探针 × 4 个 profile，全部通过）

| 探针 | 覆盖内容 |
| --- | --- |
| `wrapper` | 存款/取款闭环、小数位、`approve` 返回单字布尔 |
| `factory` | `getPair` 顺序无关且未注册返回 0、`createPair` 登记、重复创建回滚、token0 按地址排序 |
| `pair.mint` | 首次铸造锁定 MINIMUM_LIQUIDITY、二次铸造按稀缺侧计价 |
| `pair.burn` | **`Stake._canBurn` 守卫边界：lp=31 回滚、lp=32 两侧都付出**（逐位对齐） |
| `pair.protocolFee` | 协议费铸造量（记录） |
| `pair.erc20` | LP 代币布尔返回、可转给自身 |
| `router.quote` | 报价与恒定乘积模型逐位比对 |
| `router.swap` | **以报价作为 `amountOutMin` 仍精确成交**；`deadline == block.timestamp` 被接受 |
| `router.failures` | `amountOutMin` 过高/过期 deadline/未注册池均回滚，且状态不变 |
| `stake.replay` | 真实 `Stake.sol` 端到端：首次/二次质押、结算销毁两侧、每轮一次、提取比例 |
| `slippage` | 偏离回滚且资金不动 |

### 三项历史实测的数字差异

**① 交易费率：主网是 0.25%，不是 Uniswap V2 的 0.30%**

同一组储备下，路由器报价与三个模型的逐位比对：

| 配置 | 实测报价 | 0.30%（997/1000） | 0.25%（9975/10000） | 0.20%（998/1000） | 判定 |
| --- | --- | --- | --- | --- | --- |
| anvil | 99690060900928 | ✅ 命中 | — | — | 30 个基点 |
| bsc97_dev | 99790040953912 | — | — | ✅ 命中 | 20 个基点 |
| bsc56_public | 99740050929919 | — | ✅ 命中 | — | **25 个基点** |

对 Stake 无影响：Stake 不自己算报价，它读 `getAmountsOut` 并把它当作 `amountOutMin`；实测主网与测试网都**精确交付报价**（`probe=router.swapDeliversTheQuote PASS`）。0.25% 只意味着手续费积累比 Uniswap V2 假设的慢一些，不改变任何代码路径。

**② 链上协议费：两条链的 `feeTo` 都不为零，流动性事件会向国库铸 LP**

| 配置 | feeTo | 单次向国库铸造 | 占当时总供应 |
| --- | --- | --- | --- |
| anvil | 未配置 | 0 | 0 |
| bsc97_dev | 已配置 | 1,824,706,796,726,387 | 约 0.0058% |
| bsc56_public | 已配置 | 2,919,716,218,400,518 | 约 0.0092% |

上表是相应历史固定区块的 Pair 实测值。原报告将其解释为 **Stake 会被稀释**，并推断 Stake 会少记 sqrt(k) 增长、少销毁费用。该推断只适用于未计入待铸协议费 LP 的旧 Stake 实现，不适用于当前 Core。Core 当前在读取 Pair 储备与 `totalSupply` 时预测待铸协议费 LP，并使用 `effectiveSupply = pairTotalSupply + pendingProtocolFeeLp` 进行流动性重分类、手续费结算单位、可烧检查和 LP 价值换算。[当前实现](https://github.com/LOVE20BSC/core/blob/b544b1163207f932a1cb267f9d402a7feb24b04c/src/Stake.sol) · [当前协议费回归测试](https://github.com/LOVE20BSC/core/blob/b544b1163207f932a1cb267f9d402a7feb24b04c/test/StakeProtocolFee.t.sol)

旧探针还记录了提现报价与到手量的差值。该差值建立在当时 `Stake` 实现和对应固定区块状态上，不能据此描述当前 Core 的提现结果：

| 配置 | 报价与到手的差（代币侧） | 相对偏差 |
| --- | --- | --- |
| anvil | 0 | 0 |
| bsc97_dev | 28,737,758,986,766 / 1.1497e21 | 2.5e-8 |
| bsc56_public | 45,975,618,632,934 / 1.1496e21 | 4.0e-8 |

旧探针以“报价与到手差距不超过百万分之一”为判据通过。此处只保留其历史探针记录，不把该差异归因于所有启用协议费的 Uniswap V2 分叉，也不作为当前 Core 的误差结论。

**③ 链上合约与 GitHub 源码不是同一份（主网与测试网都不是）**

`script/verify_source.py` 从多个 RPC 获取代码，并要求端点间的结果一致。剥离 Solidity 编译器 `solc` 的元数据尾部后，再将链上字节码与候选源码在 `solc` 版本、优化器运行次数（`optimizer runs`）和 EVM 版本矩阵下编译出的结果逐字节比较：

| 配置 | 合约目标 | 剥离元数据后大小 | 字节码匹配 | Stake 依赖的函数选择器 |
| --- | --- | --- | --- | --- |
| bsc56_public | pair | 14929 字节 | ❌ 未匹配 | ✅ 全部存在 |
| bsc56_public | factory | 18898 字节 | ❌ 未匹配 | ✅ 全部存在 |
| bsc56_public | router | 21883 字节 | ❌ 未匹配 | ✅ 全部存在 |
| bsc56_public | wbnb | 3124 字节 | ❌ 未匹配 | ✅ 全部存在 |

**四类合约没有一个与 GitHub 源码逐字节一致。**

候选源码覆盖 `PancakeFactory`/`PancakePair`/`PancakeRouter`（pancake-swap-core@3b21430、periphery@d769a6d）
与 `UniswapV2Factory`/`UniswapV2Pair`/`UniswapV2Router01|02`（v2-core@v1.0.1、v2-periphery）、
以及官方 WBNB（`bnb-chain/bsc-genesis-contract@8464181`）与参考 WETH9；
编译矩阵 solc × optimizer runs ∈ {1, 200, 1000, 5000, 999999} × 关优化 × evm ∈ {默认, istanbul}。
受本地环境限制，测试只能使用已缓存的编译器；WBNB 声明 `^0.4.18`，本次只能测试 0.4.26。

对照源码：[pancake-swap-core@3b21430](https://github.com/pancakeswap/pancake-swap-core)、[pancake-swap-periphery@d769a6d](https://github.com/pancakeswap/pancake-swap-periphery)、[Uniswap/v2-core@v1.0.1](https://github.com/Uniswap/v2-core)、[Uniswap/v2-periphery](https://github.com/Uniswap/v2-periphery)。

源码差异和链上行为相互印证了这一点：GitHub master 中的 `PancakePair` 使用 2/1000（0.20%），而**主网实测费率为 0.25%**，测试网才是 0.20%；Factory 暴露的 `INIT_CODE_PAIR_HASH = 0x00fb7f63…` 也与 master 中 `PancakeLibrary` 硬编码的 `0xd0d4c4cd…` 不同。这说明链上运行的是**更新过的一版 Pair / Factory**，但无法证实“GitHub 源码与链上部署相同”。

因此本报告的结论**不依赖源码比对**，而建立在两层链上证据之上：

1. **接口层**：Stake 实际调用的函数（`token0`、`getReserves`、`totalSupply`、`mint`、`burn`、
   `getPair`、`createPair`、`getAmountsOut`、`swapExactTokensForTokens`、ERC20 三个方法、
   `deposit`、`withdraw`）在四类合约上**选择器全部存在**——上表最后一列，四类全 ✅。
   这排除了“函数签名不同导致调用落到 fallback”这一类失败。
2. **行为层**：11 项探针在 4 个 profile 上实测全部通过（数值、状态变化、回滚语义）。

“源码是否一致”回答的是“我读的代码对不对”，“接口与行为是否一致”回答的是“能否接入”。
后者才是决定性的，且已被正面证实；前者目前为否，需要 BscScan API key 才能查到链上部署的确切版本。

## 3. 历史判定与当前状态

以下判定是本报告旧版 Stake 探针基线的结论。因为该次探针没有记录 Core 源码提交，且 Core 后续已修改协议费处理，不能将其解释为当前 Core 的兼容性结论。

按[本仓 Compatibility 规格](../SPEC.md)的判定表，当时记录为：

- **通过**：Stake 依赖的接口、状态变化、数值、回滚语义在两条链上全部满足 —— ✅ 可部署
- **有记录的差异**：费率 0.25% 与旧版 Stake 的协议费处理结果 —— 已记录
- **阻断**：无

当前 Core 的协议费处理已由 `effectiveSupply` 逻辑及回归测试覆盖，其中 `testProtocolFeeNoLongerDilutesExistingStakers` 验证既有质押者收益不再因国库铸 LP 被稀释，`testPrincipalRoundTripFeeOnVsFeeOff` 验证开启协议费时本金仍可完整往返。当前 Compatibility 锁定的 Core 版本为 `b544b1163207f932a1cb267f9d402a7feb24b04c`。本报告没有在该 Core 版本上重跑 BSC fork 探针，因此不对当前版本作新的 BSC 部署判定。

## 4. 复现

```bash
export PATH="$HOME/.foundry/bin:$PATH"
./script/run.sh anvil              # 本地 Uniswap V2 基线
./script/run.sh bsc97_dev          # BSC 测试网
./script/run.sh bsc56_public       # BSC 主网
python3 script/verify_source.py bsc56_public   # 源码与链上对拍
```

新增一个网络：在 `config/networks/` 放一份 JSON（链 ID、RPC、区块、三个地址），无需改代码。

每份 profile 的证据在 `results/<profile>/probe.evidence.txt`（逐条 `probe=… status=…` 与实测数值），源码对拍在 `results/<profile>/source-verification.json`。
