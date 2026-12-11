# 外部依赖兼容性验证

验证 BSC 上的 PancakeSwap 是否满足 `core/src/Stake.sol` 对 Uniswap V2 的依赖。
结论与完整证据见 [`results/compatibility-report.md`](results/compatibility-report.md)。

本工程为在分叉网络上部署真实的 `Stake.sol` 并运行回放测试，**单向**引用 `core/src`。
业务代码仓库不会导入本工程，本工程也不改动业务规格。

## 文档入口

| 目标 | 权威入口 |
| --- | --- |
| 兼容性行为要求 | [本仓兼容性规格](SPEC.md) |
| 已测网络、区块与实测结果 | [兼容性报告](results/compatibility-report.md) 与 `results/<profile>/` 证据 |
| 被测 Core 规则与实现 | [Core 开发规格](https://github.com/LOVE20BSC/core/blob/main/docs/specs/README.md) · [本次基准的 Stake 源码](https://github.com/LOVE20BSC/core/blob/b544b1163207f932a1cb267f9d402a7feb24b04c/src/Stake.sol) |
| 测试如何运行 | [首次检出](#首次检出) · [用法](#用法) · [运行脚本](script/run.sh) |

## 首次检出

准备 Git、Python 3.9 或更新版本，以及 Foundry `1.8.1` 或更新版本。Foundry 按 [foundry.toml](foundry.toml) 使用 Solidity `0.8.37`、`0.5.16` 和 `0.6.6`。BSC 源码核验还会按矩阵尝试 Solidity `0.4.26`，并从 `$HOME/.foundry/bin/` 调用 `forge` 和 `cast`。首次准备依赖和编译器需要网络。[候选源码配置](config/source-candidates.json)

### Core 和 Uniswap V2

以下命令以 `compatibility/` 为当前目录，`core/` 与它相邻。首次准备 Core 时，检出此次本地回放验证所用的提交 `b544b1163207f932a1cb267f9d402a7feb24b04c`。若已有 Core 工作副本，先核对其提交版本和子模块状态。复核其他 Core 版本时，也要记录相应提交。

```bash
git clone https://github.com/LOVE20BSC/core.git ../core
git -C ../core checkout --detach b544b1163207f932a1cb267f9d402a7feb24b04c
git -C ../core submodule update --init --recursive
mkdir -p lib
ln -s ../../core lib/core
```

以下函数将指定的源码提交取到新目录，并核对检出后的 SHA。已有源码目录时先核对版本，只准备缺少的依赖。Uniswap 通用库使用固定版本 Periphery 中 `@uniswap/lib@4.0.1-alpha` 对应的提交，提供该 Periphery 所引用的 `FullMath.sol`。[Uniswap V2 Periphery 依赖声明](https://github.com/Uniswap/v2-periphery/blob/ed24991304291297c3b4a52818d02f46a17aa9a2/package.json)

```bash
fetch_source() {
  test ! -e "$1" && test ! -L "$1" &&
    git init -q "$1" &&
    git -C "$1" fetch -q --depth 1 "$2" "$3" &&
    git -C "$1" checkout -q --detach FETCH_HEAD &&
    test "$(git -C "$1" rev-parse HEAD)" = "$3"
}

fetch_source lib/uni-v2-core https://github.com/Uniswap/v2-core.git \
  4dd59067c76dea4a0e8e4bfdda41877a6b16dedc
fetch_source lib/uni-v2-periphery https://github.com/Uniswap/v2-periphery.git \
  ed24991304291297c3b4a52818d02f46a17aa9a2
fetch_source lib/uniswap-lib https://github.com/Uniswap/uniswap-lib.git \
  c01640b0f0f1d8a85cba8de378cc48469fcfd9a6
python3 script/fetch_reference.py
```

生成脚本将官方 npm 包 `@uniswap/v2-core@1.0.1` 和 `@uniswap/v2-periphery@1.1.0-beta.0` 的创建字节码写入 `src/fixtures/ReferenceCode.sol`。本地探针使用其中的 Factory 和 Router 字节码，并由该 Factory 创建 Pair，以满足 Router 中固定的 Pair 创建代码哈希。`run.sh anvil` 会先按 `ref-uni-core`、`ref-uni-periphery` 和 `ref-weth` 三个 Foundry 配置编译参考源码至 `out/`。本地探针使用 `vm.getCode` 读取其中的 WETH9 产物。[生成脚本](script/fetch_reference.py) · [本地参考实现](src/CompatBase.sol)

### BSC 源码核验的额外依赖

运行 BSC 源码核验前，继续用同一个 `fetch_source` 函数准备以下三个候选源码目录。PancakeSwap Core 原仓地址目前返回 404，命令通过公开 Git 镜像取回配置指定的原始提交，并核对提交 SHA 与源码树 SHA。PancakeSwap Periphery 和 BNB Chain Genesis 从各自的官方仓库取得。[候选源码配置](config/source-candidates.json) · [PancakeSwap Core 固定提交的镜像](https://github.com/plusdefi/plus-swap-core/commit/3b214306770e86bc3a64e67c2b5bdb566b4e94a7)

```bash
fetch_source lib/pcs-core https://github.com/plusdefi/plus-swap-core.git \
  3b214306770e86bc3a64e67c2b5bdb566b4e94a7
test "$(git -C lib/pcs-core rev-parse 'HEAD^{tree}')" = a983f6434b9920dfa2c207958267100f70e4064f
fetch_source lib/pcs-periphery https://github.com/pancakeswap/pancake-swap-periphery.git \
  d769a6d136b74fde82502ec2f9334acc1afc0732
fetch_source lib/bsc-genesis https://github.com/bnb-chain/bsc-genesis-contract.git \
  84641812a013eda1593e058aeed4dc116c7746eb
```

源码核验读取 `lib/pcs-core/contracts/`、`lib/pcs-periphery/contracts/` 和 `lib/bsc-genesis/wbnb/`，并使用上一步准备的 Uniswap 参考源码。Git 会忽略 `lib/` 和 `src/fixtures/ReferenceCode.sol`。[候选源码配置](config/source-candidates.json)

## 用法

```bash
export PATH="$HOME/.foundry/bin:$PATH"
./script/run.sh anvil --no-verify --match-contract '^CompatibilityProbe$'
```

`anvil` 配置会在 Foundry 测试 EVM 中部署参考实现和测试夹具，并直接运行 11 项常规兼容性探针。使用 `run.sh` 可依序生成所需编译产物并运行测试；清理 `out/` 后，也可用相同命令重新构建。[本地配置](config/networks/anvil.json) · [常规探针](test/CompatibilityProbe.t.sol)

运行脚本会覆盖 `results/<profile>/forge-test.log`，探针则会将新证据追加至对应文件。若要保留仓库中的现有结果，可从已准备好依赖的工作目录另建运行目录。

```bash
compat_repo="$PWD"
compat_run=$(mktemp -d)
cp -R foundry.toml config script src "$compat_run/"
mkdir "$compat_run/test"
cp test/CompatibilityProbe.t.sol "$compat_run/test/"
ln -s "$compat_repo/lib" "$compat_run/lib"
(cd "$compat_run" && ./script/run.sh anvil --no-verify --match-contract '^CompatibilityProbe$')
```

BSC 网络配置使用文件中的首个 RPC 端点和 `forkBlock`，运行本地分叉探针。默认也会执行源码核验。可以通过 `--no-verify` 跳过源码核验，或单独使用 Python 运行该步骤。[运行脚本](script/run.sh) · [源码核验脚本](script/verify_source.py)

```bash
./script/run.sh bsc56_public --match-contract '^CompatibilityProbe$'
python3 script/verify_source.py bsc56_public
```

源码核验会从 RPC 读取 `latest` 区块上的运行时代码，将候选编译产物与链上代码比较，并把结果写入 `results/<profile>/source-verification.json`。证据中的 `observedBlock` 表示核验时观测到的区块，`pinnedBlock` 表示探针使用的固定区块。验收时检查目标项的 `agreementAcrossRpc`、`match` 和接口检查结果，并结合源码核验证据与探针结果作出判断。[源码核验脚本](script/verify_source.py) · [兼容性报告](results/compatibility-report.md)

## 接一个新网络

在 `config/networks/` 添加网络配置。

```json
{
  "profile": "my_chain",
  "mode": "fork",
  "chainId": 56,
  "rpc": ["https://...", "https://..."],
  "forkBlock": 122503000,
  "addresses": {
    "wbnb": "0x...",
    "factory": "0x...",
    "router": "0x...",
    "pair": "derive"
  }
}
```

- `mode: "fork"` 要求 RPC 能读取目标 `forkBlock` 区块的状态。可以参照现有网络配置。
- `pair: "derive"` 会让源码核验调用 `factory.allPairs(pairProbeIndex)` 获取一个代表性 Pair，默认索引为 `0`。
- 源码核验至少使用两个返回相同运行时代码的端点，以确认多个端点的结果一致。证据与部署接入条件见本仓[兼容性规格](SPEC.md)。

## 结构

| 路径 | 作用 |
| --- | --- |
| `config/networks/` | 每个网络一份配置：链 ID、RPC、区块、地址 |
| `config/source-candidates.json` | 候选源码单元、编译矩阵、Stake 依赖的函数签名清单 |
| `script/verify_source.py` | 按编译矩阵生成候选运行时代码，与链上代码比较，并记录元数据和函数选择器检查结果 |
| `script/fetch_reference.py` | 获取官方 Uniswap V2 构建产物，并生成 `src/fixtures/ReferenceCode.sol` |
| `src/CompatBase.sol` | 探针基座：网络配置装配、断言和恒定乘积公式 |
| `test/CompatibilityProbe.t.sol` | 唯一的参数化探针，包含 11 项检查，一次运行得出判定 |
| `results/<profile>/` | 各网络配置对应的证据文件与日志 |

## 许可

参考源码采用各自上游许可证。由 Uniswap V2 构建产物生成的 `src/fixtures/ReferenceCode.sol` 使用 `GPL-3.0`。[候选源码许可证](config/source-candidates.json)
