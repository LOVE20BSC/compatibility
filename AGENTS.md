# Agent 指引

- 开始前读 [本仓 README](README.md)、[Compatibility 规格](SPEC.md) 和 [现有兼容性报告](results/compatibility-report.md)。
- 本仓用于验证外部 WETH、Factory、Pair、Router 与 Core 所需行为，测试 profile 和证据以 `config/`、`results/` 与测试为准；这里的结果不定义业务合约规格。
- 保持证据可复核：对比源码或链上行为时记录 profile、区块、地址和运行提交；新增或修改探针后用 `./script/run.sh <profile>` 验证，不裸跑 `forge test`。
- 若结论影响生产地址或跨仓验收，核对 [规格文档结构与迁移规则](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/specification-structure.md) 和 [跨仓验收标准](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/acceptance.md)。
