# pledgeV2 contract

- 合约：实现“固定期限、抵押支持”的撮合式借贷。出借人存入稳定币（lendToken），借款人存入抵押资产（borrowToken）。在结算时依据抵押率与价格决定实际撮合规模；到期按固定利率计算本息并通过路由兑换；若抵押物价值跌破阈值则清算。双方的收益与剩余抵押物通过 SP/JP 凭证按份额结算。
- 关键参与者与资产
  - 出借人：存入 lendToken，获得 SP 凭证。
  - 借款人：存入 borrowToken（抵押物），获得 JP 凭证与贷款资金（lendToken）。
  - 预言机：提供价格，驱动结算与清算判断。
  - 路由：借/贷资产之间的兑换。
- 关键状态
  - MATCH：撮合期，允许双方入池。
  - EXECUTION：结算后执行期，等待到期或清算。
  - FINISH：按期完成，出借人提取本息，借款人提取剩余抵押物。
  - LIQUIDATION：清算完成，双方按清算结果提取。
  - UNDONE：极端场景（单边为 0）下的紧急退出。

## 合约分析

- multiSignatureClient 是一个可被其他合约继承的“客户端”基类，通过 validCall 修饰器在关键函数执行前检查是否已获得多签批准。
- multiSignature 是一个多签管理合约，维护签名者列表与阈值，并记录针对特定“申请”所收集的签名，用于批准需要多签的操作。

### multiSignatureClient 合约

- 使用固定存储槽位 multiSignaturePositon 中保存多签合约地址，避免与其他状态变量冲突
- 提供 validCall 修饰器，向多签合约查询是否存在已满足阈值的申请

### multiSignature 合约

multiSignature 是一个多签管理合约，维护签名者列表与阈值，并记录针对特定“申请”所收集的签名，用于批准需要多签的操作

```mermaid
graph TD
  A["发起人决定调用受保护函数"] --> B["发起人在 multiSignature 上<br>createApplication<br>(to=客户端合约)"]
  B --> C["生成 msgHash =<br>keccak256(from=发起人,<br>to=目标合约)"]
  C --> D["开始收集签名"]
  D --> E["多签所有者 owner<br>调用 signApplication(msghash)"]
  E --> D
  D --> F{"签名数 >= 阈值<br>threshold ?"}
  F -- 否 --> D
  F -- 是 --> G["审批就绪<br>getValidSignature<br>(msghash,0) > 0"]
  G --> H["发起人调用客户端合约受保护函数<br>(validCall 前置校验)"]
  H --> I["客户端计算<br>keccak256<br>(msg.sender, address(this))"]
  I --> J{"multiSignature 校验<br>通过?"}
  J -- 是 --> K["函数继续执行"]
  J -- 否 --> L["回退：审批未达阈值"]
  K --> M["可选：某 owner 撤销签名<br>revokeSignApplication<br>(msghash)"]
  M --> N{"撤销后签名数<br>仍达阈值?"}
  N -- 是 --> K
  N -- 否 --> L
```

### AddressPrivileges 合约

- 角色管理基类，维护可执行敏感操作的 minter 地址集合，并向子合约提供 onlyMinter 修饰器以限制铸造、销毁等关键函数
- 与 multiSignatureClient 组合使用，所有写入类操作需通过多签审批（validCall 校验），避免单点权限变更

**核心存储与依赖**

- 使用 OpenZeppelin EnumerableSet.AddressSet 管理 \_minters，集合自动去重、可按索引访问
- 构造函数接收多签合约地址并存入固定槽位，复用 multiSignatureClient 的 validCall 修饰器

**外部接口**

- addMinter(address): 通过多签审批后添加 minter，拒绝零地址，返回是否成功新增
- delMinter(address): 通过多签审批后移除 minter，拒绝零地址，返回是否成功移除
- getMinterLength(): 返回 minter 地址数量
- getMinter(uint256): 按索引获取 minter，越界回退
- isMinter(address): 判断某地址是否为 minter
- onlyMinter 修饰器: 要求 msg.sender 在 minter 集合中，常用于受限业务函数

**典型用法**

- 子合约继承 AddressPrivileges，并在受限函数使用 onlyMinter 修饰器。例如债务凭证合约的铸造/销毁：
  - DebtToken.sol
  - AddressPrivileges.sol
  - multiSignatureClient.sol

**安全性质**

- 权限变更采用多签审批链路，避免单账号直接授予或撤销 minter 权限
- 零地址与索引越界检查，降低常见输入错误导致的状态污染
- 基于集合实现的去重与存在性判断，保证 onlyMinter 判定的确定性

### BscPledgeOracle 合约

- 职责：统一资产/标的价格查询，优先使用 Chainlink Aggregator；未配置聚合器时回退到手工维护价格
- 依赖与权限：继承多签客户端，所有写操作均需通过 validCall 审批
- 核心存储
  - assetsMap: underlying(uint256) → Chainlink AggregatorV3Interface（资产或标的的价格源）
  - decimalsMap: underlying(uint256) → tokenDecimals（资产自身精度，用于归一到 18 位）
  - priceMap: underlying(uint256) → 手工价格（无聚合器时的回退值）
  - decimals: 全局价格精度除数（例如 1e8 表示 Chainlink 返回值按 8 位小数）
- 读接口
  - getPrice(address asset): 将地址转为 uint256 作为键，返回价格 [getPrice]
  - getUnderlyingPrice(uint256 underlying): 读取聚合器价格并归一化到 18 位；若无聚合器则读回退价 [getUnderlyingPrice]
  - getPrices(uint256[] assets): 批量返回各 underlying 的价格 [getPrices]
- 配置接口（多签保护）
  - setAssetsAggregator(asset, aggregator, \_decimals): 为资产地址配置聚合器与精度
  - setUnderlyingAggregator(underlying, aggregator, \_decimals): 为标的索引配置聚合器与精度
  - setPrice(asset, price) / setUnderlyingPrice(underlying, price): 设置手工价格
  - setPrices(assets[], prices[]): 批量设置手工价格（当前实现按索引写入 priceMap，而非使用 assets[i]）
  - setDecimals(newDecimals): 设置全局价格精度除数（例如 1e8）
- 价格归一化策略
  - 若存在聚合器：读取最新轮次价格 latestRoundData()，先除以全局 decimals，再按 tokenDecimals 归一到 18 位
  - 若 tokenDecimals < 18：乘以 10^(18 - tokenDecimals) 提升到 18 位
  - 若未配置聚合器：直接返回手工价格 priceMap[underlying]
- 接入接口
  - IBscPledgeOracle: 供其他合约通过标准接口查询价格
  - 前端服务：调用 getPrice/getPrices 获取展示与业务判断所需价格

### DebtToken 合约

- 职责：作为池内债务/收益凭证的标准 ERC20 代币，实现受控的铸造与销毁，用于标记出借端 SP 与借入端 JP 的份额与清算权利
- 继承与权限：继承 OpenZeppelin ERC20 与 AddressPrivileges，仅允许被授权的 minter 调用 mint/burn，minter 的增删由多签审批（validCall）

**实现概览**

- 构造函数：传入 name、symbol 以及多签地址；分别初始化 ERC20 与多签客户端基类
  - DebtToken.sol
- 受控铸造：mint(address to, uint256 amount) 仅 minter 可调用，增加总供应与账户余额
  - DebtToken.sol:mint
- 受控销毁：burn(address from, uint256 amount) 仅 minter 可调用，减少总供应与账户余额
  - DebtToken.sol:burn
- 角色控制：依赖 AddressPrivileges 的 onlyMinter 与多签审批链路管理 minter 集合
  - AddressPrivileges.sol
- 接口规范：对外通过 IDebtToken 暴露 balanceOf、totalSupply、mint、burn
  - IDebtToken.sol

**与 PledgePool 的集成**

- 每个池维护两类凭证：spCoin（出借端份额）与 jpCoin（借入端份额），均为 DebtToken 实例
  - PledgePool.sol:PoolBaseInfo.spCoin/jpCoin
- 在结算后，用户按份额领取对应凭证：
  - 出借人领取 SP：铸造 spCoin
  - 借款人领取 JP：铸造 jpCoin
- 在提取阶段按份额销毁凭证：
  - 出借人提取：销毁 spCoin
  - 借款人提取：销毁 jpCoin

**安全与约束**

- 铸造与销毁均由 onlyMinter 保护，最小权限面向业务合约（如 PledgePool）或经多签授权的运营地址
- minter 的增删需要多签阈值签名通过（validCall），避免单点权限误操作
- 继承标准 ERC20，具备转账、授权等常规行为；凭证的实际经济意义由 PledgePool 的结算/清算流程定义

### PledgePool 合约

- 职责：实现“固定期限、抵押支持”的撮合式借贷池，按多签审批推进配置与状态；撮合成功后发放 SP/JP 凭证，按到期或清算结果进行份额提取
- 构造与依赖
  - 构造参数：oracle、swapRouter、feeAddress、multiSignature
  - 依赖库：ReentrancyGuard、SafeTransfer、IBscPledgeOracle、IUniswapV2Router02、multiSignatureClient
  - 全局参数：calDecimal=1e18、baseDecimal=1e8、minAmount、baseYear=365 days；全局暂停开关

**核心存储**

- 池基础信息 PoolBaseInfo（结算/结束时间、利率、抵押率、最大/当前供应、借/贷代币、状态、SP/JP、自动清算阈值）
- 池阶段数据 PoolDataInfo（结算/完成/清算阶段的 lend/borrow 实际金额）
- 用户信息：LendInfo、BorrowInfo（入池金额、退款累计、领取/退款标记）

**管理员配置**

- setFee/setSwapRouterAddress/setFeeAddress/setMinAmount：通过多签 validCall 设置费用、路由、费用地址与最小额
- setPause：切换全局暂停，影响入池/提现等操作
- createPoolInfo：创建池（时间、利率、抵押率、代币、阈值），初始状态为 MATCH

**撮合期（MATCH）**

- 出借入池：depositLend，按限额与最小额校验更新 lendSupply
- 借款入池：depositBorrow，抵押 borrowToken 更新 borrowSupply

**结算（EXECUTION 或 UNDONE）**

- 触发条件：当前时间 > settleTime
- 计算逻辑：按预言机价格将抵押物折算为 lendToken 价值，并按抵押率计算可撮合规模；据此确定 settleAmountLend/settleAmountBorrow
- 状态迁移：双方供应均>0 → EXECUTION，否则 → UNDONE

**结算后领取与退款（EXECUTION）**

- 出借人
  - refundLend：按超额份额退款
  - claimLend：按结算额铸造 SP
- 借款人
  - refundBorrow：按超额份额退款
  - claimBorrow：按总 JP 份额铸造 JP，并领取贷款资金

**到期完成（FINISH）**

- 触发条件：当前时间 > endTime 且状态为 EXECUTION
- 计算利息：timeRatio × interestRate × settleAmountLend，年化按 baseYear 折算
- 兑换与费用：按 lendFee 提高卖出额，在 DEX 将 borrowToken 兑换为 lendToken；要求 amountIn ≥ 本息；多余部分记为费用转给 feeAddress
- 借款侧：结算剩余抵押物扣除 borrowFee 得到 finishAmountBorrow
- 状态：EXECUTION → FINISH

**清算（LIQUIDATION）**

- 判定条件：borrowValueNow < settleAmountLend × (1 + autoLiquidateThreshold/baseDecimal)
- 执行流程：计算本息与卖出额，进行兑换；amountIn 可小于本息；分别记录 liquidationAmounLend/liquidationAmounBorrow 并扣费
- 状态：EXECUTION → LIQUIDATION

**提取与紧急退出**

- 出借提取：销毁 SP，按 FINISH/LIQUIDATION 阶段金额与份额赎回
- 借款提取：销毁 JP，按 FINISH/LIQUIDATION 阶段金额与份额赎回
- 极端场景 UNDONE：双方紧急退出

**价格与兑换实现**

- 价格获取：oracle.getPrices([lendToken, borrowToken])，返回两资产价格
- 路径与兑换：\_getSwapPath/\_getAmountIn/\_sellExactAmount/\_swap，支持 ETH/Token/Token 路径并记录 Swap 事件
- 手续费函数：redeemFees 扣除并将费用转给 feeAddress

**权限与限制**

- 多签审批：所有管理员操作与状态推进均用 validCall 修饰
- 防重入：所有外部资金相关函数使用 nonReentrant
- 时间与状态修饰符：notPause、timeBefore/timeAfter、stateMatch、stateNotMatchUndone、stateFinishLiquidation、stateUndone
