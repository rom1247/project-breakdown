# EasySwap 合约项目解析

## 项目简介
- 基于订单簿模型的 NFT 去中心化交易合约，支持挂单出售(List)与出价购买(Bid)，并通过独立金库托管资产确保撮合与取消的结算安全。
- 采用可升级合约架构，模块化拆分订单存储、参数校验、协议费管理与资产金库，价格维度使用红黑树维护，保证插入/删除/查询的效率。
- 典型链上/链下协同：链上完成订单与资产的真实状态与结算，链下可通过微服务检索集合、订单、活动等数据以构建完整市场体验。

## 合约组成
- 订单簿逻辑：[EasySwapOrderBook.sol]
- 资产托管：[EasySwapVault.sol]
- 存储结构：[OrderStorage.sol]
- 参数校验：[OrderValidator.sol]
- 协议费管理：[ProtocolManager.sol]
- 基础库：
  - [LibOrder.sol] 定义订单/资产结构、哈希与队列
  - [RedBlackTreeLibrary.sol] 价格红黑树
  - [LibTransferSafeUpgradeable.sol] 安全转账封装
  - [LibPayInfo.sol] 费用基点常量

## 核心功能说明
- 订单创建 `makeOrders`
  - List：预先对 Vault 进行 `setApprovalForAll`，创建时将 ERC721 转入金库；仅支持单件数量 `amount == 1`
  - Bid：按 `price * amount` 托管 ETH 至金库；`maker == msg.sender`，`price > 0`，`salt != 0`，`expiry == 0 或 > block.timestamp`
  - 批量创建支持多退少补：`msg.value` 多于所需将原路返还
- 订单取消 `cancelOrders`
  - 仅订单 `maker` 可取消，且订单未被完全成交；List 取回 NFT，Bid 取回剩余 ETH
- 订单编辑 `editOrders`
  - 旧/新订单需在 `saleKind/side/maker/nft{collection,tokenId}` 完全一致，仅允许修改 `price/amount/expiry/salt`
  - Bid 编辑自动处理差额：余额增加需补足 ETH，减少则返还给 `maker`
- 撮合成交 `matchOrder` 与批量撮合 `matchOrders`
  - 卖方接受 Bid：从买方订单托管 ETH，扣除协议费后转给卖方，再转移 NFT 给买方
  - 买方接受 List：若买方无挂单需携带足额 `msg.value`；若有挂单则从金库扣留并多退少补
  - 批量撮合通过 `delegatecall` 内联复用逻辑，统一处理买方多余 ETH 的返还
- 查询能力（在 `OrderStorage` 中）
  - `getBestPrice`/`getNextBestPrice`：按方向返回当前最佳/次优价格
  - `getBestOrder`：结合价格树与队列选取符合条件的第一笔有效订单
  - `getOrders`：跨多个价位分页遍历队列，自动跳过过期与不匹配的订单

## 订单与数据模型
- 方向 `Side`：`List`(出售) / `Bid`(出价)
- 类型 `SaleKind`：`FixedPriceForCollection`(集合出价) / `FixedPriceForItem`(单件固定价)
- 结构 `Order`：`side`、`saleKind`、`maker`、`nft{collection,tokenId,amount}`、`price(Price)`、`expiry(uint64)`、`salt(uint64)`
- 键 `OrderKey`：订单哈希，唯一标识并作为价格队列节点键值
- 价格树：每个 `collection + side` 一棵红黑树，节点为 `Price`
- 价格队列：同价位订单按插入顺序链式维护 `head/tail` 与 `next`

## 订单生命周期
- 创建：校验参数 → 资产入库(Vault) → 入队列与价格树 → 事件 `LogMake`
- 编辑：校验旧/新订单匹配 → 取消旧单并迁移资产/处理差额 → 新单入库 → `LogMake`
- 取消：校验 `maker` 与未完全成交 → 从队列与价格树移除 → 资产出库 → `LogCancel`
- 撮合：校验两单可匹配 → 结算 ETH 与协议费 → 转移 NFT → 更新填充量 → `LogMatch`

## 协议费与安全
- 协议费 `protocolShare` 以基点计，最大值由 [LibPayInfo] 限定，所有者可通过 `setProtocolShare` 更新
- 可升级与权限：`Initializable` 初始化流程；`Ownable` 管理协议费、Vault 与合约级 ETH 提取
- 运行时保护：`Pausable` 暂停开关；`ReentrancyGuard` 防重入；批量撮合限定 `matchOrderWithoutPayback` 仅可 `delegatecall`
- 传输安全：`LibTransferSafeUpgradeable` 封装 ERC20/ETH/ERC721 的安全传输，兼容无返回值场景

## 性能与复杂度
- 红黑树维护价格有序，插入/移除 `O(log n)`；同价队列遍历 `O(k)`（k 为该价位队列长度）
- 批量撮合统一退款降低多次返还的 Gas 开销

## 使用与集成要点
- List 前需对 Vault 执行 `setApprovalForAll` 或单笔授权；Bid 需确保 `msg.value` 充足
- 编辑 Bid 订单可能触发补充或返还 ETH；编辑 List 订单迁移的是绑定关系，NFT 不出库
- 集合出价与单件出价在查询和撮合上存在过滤差异；建议读取接口优先结合价格树分页避免线性扫描

## 合约具体分析

### LibOrder 
- 定义订单领域模型：`Side`(List/Bid) 与 `SaleKind`(集合出价/单品固定价)，以及 `Asset`、`NFTInfo`、`Order` 等核心结构。
- `OrderKey` 为订单内容的哈希，用作唯一标识与队列节点键；提供哨兵常量 `ORDERKEY_SENTINEL` 与 `isSentinel/isNotSentinel` 辅助判断队列边界。
- 通过 EIP712 类型哈希（`ASSET_TYPEHASH`、`ORDER_TYPEHASH`）与 `hash(asset)`、`hash(order)` 生成稳定的订单键，便于校验与存储。
- `DBOrder` 与 `OrderQueue` 用于维护同价位的链式队列（`head/tail/next`），保证同价订单按插入顺序依次处理。

### LibTransferSafeUpgradeable
- 封装 ETH 与 ERC20、ERC721 的安全转账：`safeTransferETH`、`safeTransfer/safeTransferFrom/safeApprove`、`safeTransferNFT/safeTransferNFTs`。
- 兼容“无返回值”的代币实现，避免因返回值缺失导致的转账失败；批量 NFT 安全转移降低多次调用的复杂度。
- 在撮合与退款流程中用于安全返还 ETH、在金库与用户/NFT 合约之间安全转移资产。

### LibPayInfo
- 以“基点”计的份额常量：`TOTAL_SHARE=10000`(100%) 与 `MAX_PROTOCOL_SHARE=1000`(10%)，用于计算与限制协议费占比。
- `PayInfo{receiver, share}` 描述收款人和份额，提供 `TYPE_HASH` 与 `hash(payInfo)` 便于链上校验或扩展。
- 被协议管理模块用于校验协议费上限；订单簿中通过份额计算实际费用金额。

### RedBlackTreeLibrary
- 使用 `Price(uint128)` 作为键，维护一棵支持 `first/last/next/prev/exists/insert/remove` 的红黑树，有序存储价格。
- 插入/删除/检索均为 `O(log n)` 复杂度；通过 `EMPTY` 哨兵与节点颜色位维护树的平衡与边界。
- 每个集合按买卖方向维护一棵价格树，便于快速获取“最佳价”和“次优价”，与同价位队列配合选择有效订单。

### EasySwapOrderBook
- 职责：订单的创建、取消、编辑与撮合；与金库协作完成资产托管与结算；提供事件 `LogMake/LogCancel/LogMatch` 便于前端与索引服务监听。
- 初始化：设置协议费与金库地址，初始化 EIP712 域名/版本；支持 `pause/unpause`、`withdrawETH` 与 `setVault`（仅所有者）。
- 核心流程：
  - `makeOrders`：校验 `maker/price/salt/expiry`，List 托管 NFT，Bid 托管 `price * amount` 的 ETH；批量创建支持多退少补。
  - `cancelOrders`：仅 `maker` 可取消且订单未完全成交；List 取回 NFT，Bid 取回剩余 ETH；状态记为已取消，后续不可重开。
  - `editOrders`：仅允许修改 `price/amount/expiry/salt`，并在金库侧迁移绑定或处理 Bid 余额差额（补足或返还）。
  - `matchOrder/matchOrders`：校验两单可匹配（方向、类型、资产一致且未关闭），结算协议费后转移 NFT 与 ETH；批量撮合通过 `delegatecall` 复用逻辑并统一退款。
- 重要内部函数：`_makeOrderTry/_cancelOrderTry/_editOrderTry/_matchOrder/_isMatchAvailable/_shareToAmount/_checkDelegateCall`，分别负责单笔容错创建/取消/编辑、核心撮合校验与结算、份额转金额与批量撮合的安全限制。

### EasySwapVault
- 职责：托管与订单关联的 ETH 与 ERC721，仅订单簿可调用关键方法，确保资金与 NFT 的安全流转。
- 存储：`ETHBalance`、`NFTBalance` 映射到 `OrderKey`；`balanceOf` 可查询某订单键的托管余额。
- 方法：
  - 存取：`depositETH/withdrawETH`、`depositNFT/withdrawNFT`。
  - 编辑：`editETH`（迁移旧键余额并按需补足或返还差额）、`editNFT`（迁移绑定关系）。
  - 转移：`transferERC721`（撮合成交时在任意两地址间转移）、`batchTransferERC721`（开放的批量安全转移）。
- 权限与兼容：`setOrderBook` 绑定调用方；实现 `onERC721Received` 以支持 `safeTransfer` 收取 NFT。

### OrderStorage
- 职责：维护每个集合的价格红黑树与同价位订单队列，提供最佳价/次优价与订单分页/最佳订单检索。
- 数据结构：`orders`（详细订单与队列 `next`）、`priceTrees`（每集合+方向一棵树）、`orderQueues`（每集合+方向+价格一个队列）。
- 能力：
  - `getBestPrice/getNextBestPrice`：按方向返回当前最佳与次优价格。
  - `_addOrder`：若价位不存在则插入到价格树，并将订单追加到该价位队列尾；拒绝重复订单键。
  - `_removeOrder`：从同价队列中顺序匹配并移除；当队列清空时同步从价格树移除此价格。
  - `getOrders/getBestOrder`：跨价位分页或选取符合条件的第一笔有效订单，自动跳过过期或不匹配的订单。

### OrderValidator
- 职责：订单参数合法性校验与状态管理（已填充量与取消标记）。
- 核心字段：`filledAmount` 记录订单的已成交数量；使用 `CANCELLED` 作为“已取消”哨兵值，阻止后续匹配。
- 能力：`_validateOrder`（校验 `maker/expiry/salt`，并对 List/Bid 做专项检查）、`_getFilledAmount`（读取并保证未取消）、`_updateFilledAmount` 与 `_cancelOrder`（更新状态）。
- 继承 EIP712 上下文，保证订单哈希与签名校验的域一致性。

### ProtocolManager
- 职责：管理协议费占比 `protocolShare`（基点），仅所有者可更新。
- 约束：设置时校验不超过 `MAX_PROTOCOL_SHARE`，以保护用户免受过高费用；变更将触发事件以便外部监听。
- 初始化：在初始化流程中设置默认协议费，预留存储槽位支持合约升级。

## 撮合的逻辑

### 总览
- 撮合由卖方或买方发起，分别对应“卖方接受买单（Bid）”与“买方接受卖单（List）”。系统先进行基础校验（方向、类型、资产一致、不同订单键、未过期且未关闭），再结算协议费并转移 NFT 与 ETH，最后更新订单的成交状态并记录事件。

### 多个价格的场景
- 价格有序：每个集合按方向维护价格红黑树。一般策略是：
  - 卖方接受买单：优先选择最高买价（Bid）的订单；
  - 买方接受卖单：优先选择最低卖价（List）的订单。
- 跨价位撮合：
  - 批量撮合时可按“最佳价→次优价”遍历多个价位，逐对完成成交；系统通过统一的退款逻辑处理买方多余的 ETH。
  - 当买方有挂单（Bid）时，撮合价格以卖单价为准；若买方无挂单，则需携带 `msg.value >= 卖单价`。

### 同价格的场景
- 同价队列：同一价格下的订单按插入顺序维护队列（`head/tail/next`）。检索与撮合从队首开始，逐个检查：
  - 跳过过期或不匹配的订单（集合出价/单品出价的过滤差异）；
  - 命中后进行结算与转移，并从队列中移除（必要时同步移除价格树节点）。
- 买单（Bid）数量：买单的 `amount` 表示希望购买的件数。每次成交会将该买单的“已填充量”加一；卖单（List）必须是单件（`amount == 1`），命中即完全成交。

### 其他考虑的场景
- 过期与取消：过期订单不会被撮合；取消的订单使用特殊标记记录，后续不可重开或匹配。
- 价格差额与退款：
  - 买方接受卖单且存在挂单时，若买价高于卖价，差额会退还给买方；
  - 买方无挂单时需附带足额 ETH，成交后多余部分自动返还。
- 协议费结算：按 `protocolShare` 基点计算，从成交价中扣除后转给卖方；协议费上限受全局约束。
- 金库与直接转移：
  - 若订单存在于系统存储（已托管），NFT 与 ETH 从金库出入；
  - 若订单未在系统存储（直接接受场景），NFT 可在卖方与买方之间直接安全转移，ETH 由合约安全划转。
- 批量撮合安全：批量接口内部通过受限调用方式统一复用单笔撮合逻辑，并在结束时一次性处理 ETH 返还，减少 Gas 与出错概率。

### Mermaid 流程图

```mermaid
flowchart TD
    S[开始：撮合请求] --> C{发起人是谁?}
    C -->|卖方| SL[卖方接受买单]
    C -->|买方| BL[买方接受卖单]

    %% 卖方接受买单
    SL --> V1[基础校验: 方向/类型/资产一致; 不同订单键; 未关闭]
    V1 --> SE{卖单是否在系统存储?}
    SE -->|是| SE1[移除卖单队列与价格树节点]
    SE -->|否| SE2[继续]
    SE1 --> P1[买价 = 买单价格]
    SE2 --> P1
    P1 --> W1[从金库提取买单ETH: 金额=买价]
    W1 --> F1[计算协议费=买价*protocolShare/10000]
    F1 --> T1[向卖方转账: 买价-协议费]
    T1 --> N1{卖单在存储?}
    N1 -->|是| N1a[从金库提取NFT到买方]
    N1 -->|否| N1b[直接在卖方→买方间安全转移NFT]
    N1a --> E1[记录LogMatch]
    N1b --> E1
    E1 --> END1[结束]

    %% 买方接受卖单
    BL --> V2[基础校验: 方向/类型/资产一致; 不同订单键; 未关闭]
    V2 --> BE{买单是否在系统存储?}
    BE -->|是| BE1[买价=买单价格; 从金库提取买价]
    BE -->|否| BE2[买价=卖单价格; 要求msg.value>=买价]
    BE1 --> R1[移除买单队列与价格树节点]
    R1 --> F2[计算协议费=卖价*protocolShare/10000]
    BE2 --> F2
    F2 --> T2[向卖方转账: 卖价-协议费]
    T2 --> D2{买价>卖价?}
    D2 -->|是| REF[退还差额给买方]
    D2 -->|否| NEXT
    REF --> NEXT
    NEXT --> N2[从金库提取NFT到买方]
    N2 --> E2[记录LogMatch]
    E2 --> END2[结束]
```



