# TriWeb4 Agent Rules

## Module Role

- TriWeb4 预留为 Web3 / Web4、钱包与合约相关功能模块。
- 当商业模式涉及钱包、合约交互、Web3 / Web4 能力时，需要考虑本模块。

## Current Status

- 当前仓库为空目录，占位中。
- 在真实代码、协议文档或 README 出现前，所有能力都应标记为 `待初始化`。

## Strategy Delegation

- 总商业模式、当前商业实验、TriWeb4 是否进入当前路径，先咨询 `TriMetaverse/BusinessStrategy`。

## Current Registries

- `TriWeb4BusinessStrategyRegistry`
- `TriWeb4ProductRegistry`
- `TriWeb4CodeRegistry`

当前 registry agent canonical discovery 位于 `TriWeb4/.github/agents/`。同名中央 discovery 文件不应在 `TriMetaverse/.github/agents/` 并行保留；中央只通过 manifest 和 registry closeout 工作流路由本模块 registry。

## Update Discipline

- 禁止虚构钱包方案、协议栈或当前开发进度。
