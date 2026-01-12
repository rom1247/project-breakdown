# EasySwapBase 项目解析（NFT 市场基础库）

## 项目简介

EasySwapBase 是面向 EVM 兼容链的后端基础库，围绕 NFT 市场的核心需求进行了工程化封装。它统一了链上交互接口（区块、日志、合约调用），内置 ERC‑721 合约绑定与事件解析，提供 MySQL+Redis 的数据持久化与高性能缓存，并实现订单生命周期管理（过期、地板价、队列）。该库用于快速搭建稳定、可扩展的 NFT 交易类后端服务，减少重复造轮子的成本。


## 目录结构

```text
EasySwapBase/
├── chain/               # 区块链交互核心层
│   ├── chainclient/     # 通用链客户端接口与实现 (Eth, Optimism 等)
│   ├── nftchainservice/ # NFT 业务相关链上服务 (元数据, 交易日志)
│   └── types/           # 链交互通用类型定义
├── evm/                 # EVM 兼容链标准实现
│   ├── eip/             # EIP 标准支持 (如 EIP-55 地址校验)
│   └── erc/             # ERC 标准支持 (如 ERC-721 合约绑定)
├── stores/              # 数据持久化层
│   ├── gdb/             # MySQL 存储 (GORM 封装与 orderbookmodel 业务模型)
│   └── xkv/             # Redis 缓存 (Key-Value 封装与 Lua 脚本)
├── ordermanager/        # 订单生命周期管理 (时间轮、优先队列、地板价追踪)
├── kit/                 # 通用工具箱 (Math, Slice, Time, Validator)
├── xhttp/               # JSON-RPC 2.0 与 HTTP 客户端封装
├── logger/              # 结构化日志组件 (基于 Zap)
├── errcode/             # 统一错误码定义
└── retry/               # 函数重试机制策略
```

### 关键文件功能说明

```text
EasySwapBase/
├── chain/
│   ├── chainclient/
│   │   └── service.go       # 定义通用链客户端接口 ChainClient，屏蔽底层差异
│   └── nftchainservice/
│       └── service.go       # NFT 高级业务逻辑：元数据抓取、所有权查询、日志监听
├── evm/erc/erc721/
│   └── nfterc721.go         # ERC721 合约交互封装，提供 OwnerOf 等方法
├── stores/
│   ├── gdb/
│   │   └── gdb.go           # MySQL 配置入口，集成 GORM 自动建库
│   └── xkv/
│       └── xkv.go           # Redis 缓存封装，支持强类型读取与 Lua 脚本
├── ordermanager/
│   ├── service.go           # 订单服务入口，负责启动时间轮与队列监听
│   ├── floorprice.go        # NFT 集合地板价计算逻辑
│   └── queue.go             # 优先级队列实现 (Heap + Map)，维护订单簿深度
├── xhttp/
│   └── jsonrpc.go           # 通用 JSON-RPC 2.0 客户端实现
└── kit/math/
    └── math.go              # 基于 decimal 的高精度数学运算工具库
```

## 核心功能说明

- 链上交互统一层：
  - 通过 `ChainClient` 抽象屏蔽不同 EVM 链差异，支持区块号、区块时间、静态合约调用、事件日志过滤等能力。
  - 提供 `UniformAddress` 与 EIP‑55 校验，保证地址规范化。
- NFT 业务服务：
  - `nftchainservice` 封装元数据抓取、NFT 所有权查询、`Transfer` 等事件的过滤/订阅，并支持并发区块范围扫描。
  - 内置 ERC‑721 合约 Go 绑定，开箱即用的 `OwnerOf/TokenURI/Transfer` 等读写方法。
- 数据持久化与模型：
  - 基于 GORM 的 MySQL 封装（自动建库、命名策略、日志），定义订单与集合等核心业务模型（`orderbookmodel`）。
  - 基于 go‑zero 的 Redis KV 封装，支持强类型读写与 Lua 原子脚本，用于高频缓存与队列。
- 订单生命周期管理：
  - 时间轮算法管理订单过期，按秒级粒度低开销轮转。
  - 维护优先队列/集合成交活动，实时更新集合地板价与列表计数。
  - 与 Redis 队列配合，实现新订单入列、过期检测与业务事件分发。
- 基础设施组件：
  - JSON‑RPC 2.0 客户端（可自定义 HTTPClient 和 Header），适配各类节点服务商。
  - 结构化日志（Zap + Lumberjack）、统一错误码体系（业务码+HTTP 状态）。
  - 通用工具箱：高精度 `decimal` 计算、切片/时间/校验等常用函数。

# 模块详解

### Chain (链上交互)

- **chainclient**: 提供统一的 EVM 链交互客户端接口，屏蔽了底层节点差异，支持多链配置（Ethereum, Optimism 等）。
- **nftchainservice**: 专注于 NFT 业务的链上服务模块。提供 `FetchOnChainMetadata`（元数据抓取）、`FetchNftOwner`（所有权查询）以及支持并发的 `GetNFTTransferEvent`（转账日志监听）功能。

### EVM (以太坊标准支持)

- **eip**: 实现了 EIP-55 规范，提供 `ToCheckSumAddress` 等函数，确保以太坊地址格式的正确性与校验。
- **erc**: 封装了标准 ERC 协议交互逻辑。目前重点集成了 `ERC721`，包含智能合约绑定、`OwnerOf` 查询等常用方法，简化与 NFT 合约的交互。

### Stores (数据存储与模型)

- **gdb**: 基于 GORM 的 MySQL 数据库封装。内置了连接池管理、自动建库功能，并提供了 `orderbookmodel` 业务模型包，涵盖 NFT 集合、订单、活动记录等核心表结构。
- **xkv**: 基于 `go-zero/core/stores` 封装的 Redis Key-Value 存储。集成 Lua 脚本支持原子操作（如 `getAndDelScript`），并提供强类型的存取接口（如 `GetInt`），适用于高频缓存场景。

### OrderManager (订单业务逻辑)

- **TimeWheel**: 实现了时间轮算法，用于高效管理海量订单的生命周期（如过期处理），相比传统定时任务不仅精度更高，且大幅降低了资源消耗。
- **PriorityQueueMap**: 结合了堆（Heap）与哈希表（Map）的混合数据结构。既保留了优先队列（按价格或时间排序）的特性，又通过 Map 实现了 O(1) 的快速查找，适用于订单簿深度的维护。
- **FloorPrice**: 提供 NFT 集合地板价的自动计算与追踪逻辑。

### Kit (通用工具库)

- **math**: 基于 `decimal` 库的高精度计算封装，防止区块链资产计算中的浮点数精度丢失问题。
- **slice**: 提供丰富的切片操作函数，包括去重 (`Unique`)、转换 (`Convert`)、洗牌 (`Shuffle`)、差集计算等。
- **time/convert/validator**: 提供时间处理、类型转换及数据校验等常用辅助函数。

### XHttp (RPC 与网络请求)

- 提供通用的 `JSON-RPC 2.0` 客户端实现。
- **RPCClient**: 定义了标准的 RPC 接口，支持 `Call`（普通调用）和 `CallFor`（泛型响应解包）。
- **Customization**: 支持自定义 HTTP Client 与 Request Header，能够灵活适应各类节点服务商（如 Infura, Alchemy）的鉴权需求。

### Logger & Errcode (日志与错误处理)

- **logger/xzap**: 基于 Uber Zap 和 Lumberjack 封装的高性能日志库。支持日志自动轮转、归档，提供 Info/Error/Severe 分级，并支持 Context 上下文注入。
- **errcode**: 统一的错误码管理体系。定义了 `Err` 结构体，将业务状态码（Code）、HTTP 状态码（HTTPCode）与错误信息（Msg）绑定，内置 `ErrInvalidParams`、`ErrTokenNotValidYet` 等通用错误，规范化错误返回。

## 核心依赖

| Dependency                                              | Version  | Description                                            |
| :------------------------------------------------------ | :------- | :----------------------------------------------------- |
| [go-ethereum](https://github.com/ethereum/go-ethereum)  | v1.12.0  | 以太坊官方 Go 实现，用于链交互与合约调用               |
| [go-zero](https://github.com/zeromicro/go-zero)         | v1.5.5   | 高性能微服务框架，提供 Redis 缓存 (xkv) 等基础组件支持 |
| [gin](https://github.com/gin-gonic/gin)                 | v1.9.1   | 高性能 HTTP Web 框架，用于构建 API 服务                |
| [gorm](https://gorm.io/gorm)                            | v1.25.2  | 对开发者友好的 ORM 库，处理 MySQL 数据持久化           |
| [zap](https://github.com/uber-go/zap)                   | v1.25.0  | Uber 开源的高性能日志库，提供结构化日志记录            |
| [decimal](https://github.com/shopspring/decimal)        | v1.3.1   | 任意精度定点十进制算术库，用于金融级金额计算           |
| [validator](https://github.com/go-playground/validator) | v10.15.0 | 强大的结构体与字段验证器                               |
