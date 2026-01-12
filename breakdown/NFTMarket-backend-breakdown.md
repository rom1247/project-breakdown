# NFTMarket 后端项目解析与核心功能说明

## 项目简介

- 本项目为 NFT 市场的后端服务，提供统一的 REST API，聚合多链数据（如以太坊等）与多市场订单（如 OpenSea、LooksRare、X2Y2 等），向前端与应用方输出集合、NFT 项、订单、出价、活动日志以及用户资产组合等信息。
- 技术栈以 Go 为主，基于轻量高性能的 Web 框架构建（Gin），通过数据库与缓存（Redis）加速查询，并内置链上数据服务模块以获取链上真实状态（例如 NFT 持有者）。
- 面向 Solidity 初学者：你可以将此后端理解为“把多链、多市场的链上与链下数据汇总，并以易用的 JSON 接口提供出来”，方便 DApp 或前端直接消费。

## 架构概览

- **API 层**：定义路由与入参校验，按领域划分（用户、集合、NFT 项、订单、投资组合、活动、排行榜），统一返回 JSON。
- **Service 层**：封装业务逻辑与聚合查询，负责并发拉取各类信息（订单、图片、成交、出价、统计等），并合并为领域对象。
- **DAO 层**：负责数据库与缓存的读取写入，提供集合、Item、订单、活动、Trait 等查询，同时与 Redis 协作缓存热点数据。
- **中间件**：日志、崩溃恢复、跨域、接口级缓存、会话校验等，保障服务稳定与性能。
- **配置模块**：统一管理 API 端口、数据库、Redis、支持链配置（链名、ChainID、RPC 端点）与元数据解析规则（字段名映射）。
- **链上服务**：内置节点服务用于读取链上真实状态（如 NFT 所有者），并处理 EVM 地址校验与大小写转换（EIP 标准）。

## 核心功能说明

### 1. 用户认证与登录

- **登录消息生成**：后端为指定地址生成“欢迎消息 + 随机 Nonce”；客户端用钱包对消息进行签名（常见是 `personal_sign` 或 EIP-191 文本签名）。
  - 接口：`GET /api/v1/user/:address/login-message`
- **登录校验与会话发放**：后端校验消息中的 Nonce 与缓存的一致性后，为用户地址生成会话 Token（加密后透出为十六进制字符串），并在缓存中记录有效期（默认 30 天）。
  - 接口：`POST /api/v1/user/login`
- **会话验证**：后续请求将会话 Token 放入请求头（`session_id`，可支持多个 Token），后端解密并从缓存验证有效性。
  - 说明：该能力由统一鉴权中间件作用于需要保护的业务接口（不是独立的业务接口）。

> 提示：签名验真（从签名恢复地址并比对）在代码中已预留逻辑骨架，实际接入时建议启用地址恢复校验，避免仅校验 Nonce 带来的安全风险。

### 2. 集合与 NFT 项查询

- **集合详情**：返回集合的图片、名称、地址、链 ID、地板价、24 小时成交量与成交数、总成交量、上架数量、总供给与持有者数等；当地板价变化时会生成价格更新事件。
  - 接口：`GET /api/v1/collections/:address`
- **集合 Item 列表（含过滤）**：支持按价格、时间、状态（有挂单/有出价）与市场来源过滤与分页；聚合 Item 基础信息、订单信息、图片/视频、最近成交价、最高出价等。
  - 接口：`GET /api/v1/collections/:address/items`
- **单个 NFT 项详情**：并发查询集合、Item 基础、挂单、最近成交、图片/视频、最高出价（Item 级与集合级比较取优），并返回订单元信息（时间、过期、盐值、Maker、剩余量等）。
  - 接口：`GET /api/v1/collections/:address/:token_id`
- **NFT 图片/视频**：返回单个 Item 的图片/视频链接；优先使用对象存储（OSS）已上传的资源，否则回退到原始链接。
  - 接口：`GET /api/v1/collections/:address/:token_id/image`
- **持有者查询（链上）**：从节点读取指定集合与 TokenID 的持有者地址，返回校验和格式，并尝试回写数据库用于加速后续查询。
  - 接口：`GET /api/v1/collections/:address/:token_id/owner`
- **Item Traits**：返回该 Item 的 Trait 列表，并计算每个 Trait 在集合中的占比（百分比）。
  - 接口：`GET /api/v1/collections/:address/:token_id/traits`
- **最高价值 Trait（按 Token 列表）**：对指定若干 TokenID，计算并返回每个 Token 的“最高价值 Trait”及其参考价格。
  - 接口：`GET /api/v1/collections/:address/top-trait`
- **历史成交**：支持 `24h/7d/30d` 区间，返回成交记录（价格、TokenID、时间戳），便于绘制曲线。
  - 接口：`GET /api/v1/collections/:address/history-sales`

### 3. 订单与出价聚合

- **单用户批量出价查询**：输入链 ID、用户地址、集合地址与若干 TokenID，返回每个 Token 的最佳出价，并与集合级出价对比后择优展示。
  - 接口：`GET /api/v1/bid-orders`
- **集合出价视图**：分页返回集合范围的聚合出价（价格、规模、总价、出价者数）。
  - 接口：`GET /api/v1/collections/:address/bids`
- **Item 出价视图**：分页返回指定 Token 的出价列表，并对出价类型进行规范化（统一枚举值）。
  - 接口：`GET /api/v1/collections/:address/:token_id/bids`
- **挂单订单元信息**：用于呈现挂单订单的事件时间、过期时间、盐值、Maker 等字段（通常随列表/详情一起返回，而不是独立查询）。
  - 常见承载接口：`GET /api/v1/collections/:address/items`、`GET /api/v1/portfolio/items`、`GET /api/v1/portfolio/listings`

### 4. 用户投资组合（Portfolio）与多链视图

- **用户集合（多链）**：查询用户在各链拥有的集合，计算每条链持仓总数量与估值（持仓数量 × 地板价），并返回每个集合的持仓数量、上架数量、地板价等。
  - 接口：`GET /api/v1/portfolio/collections`
- **用户持有 Item（多链）**：分页返回用户的 NFT Item 列表（可按链/集合过滤），并发聚合集合级与 Item 级最佳出价、图片、挂单状态/价格、订单信息、地板价等。
  - 接口：`GET /api/v1/portfolio/items`
- **用户挂单（多链）**：返回用户所有链上的挂单条目，并附带集合信息、挂单与出价明细（含订单元信息与剩余量等）。
  - 接口：`GET /api/v1/portfolio/listings`
- **用户出价（多链）**：汇总用户在多链上的出价，按集合地址、价格、市场、过期时间、类型等进行合并与规范，并补充集合名称与图片信息。
  - 接口：`GET /api/v1/portfolio/bids`

### 5. 活动（Activity）与排行榜（Ranking）

- **活动日志**：按链、集合地址、TokenID、用户地址、事件类型与分页过滤，返回跨链活动记录（买卖、挂单、取消等），包含价格、Maker/Taker、TxHash、市场、链 ID 等。
  - 接口：`GET /api/v1/activities`
- **排行榜**：按时间区间（15m/1h/6h/1d/7d/30d）聚合集合指标，生成榜单，返回条数可限制。
  - 接口：`GET /api/v1/collections/ranking`

### 6. 元数据刷新与接口级缓存

- **元数据刷新**：把单个 NFT Item 加入“元数据刷新队列”，由后端异步处理刷新（适合新铸造、元数据更新等场景）。
  - 接口：`POST /api/v1/collections/:address/:token_id/metadata`
- **接口级缓存**：对热点接口设置短期缓存以降低高并发下的数据库压力。
  - 典型接口：`GET /api/v1/collections/ranking`、`GET /api/v1/collections/:address/:token_id/image`
