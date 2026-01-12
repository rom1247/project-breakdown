# EasySwapSync 项目简介与核心功能说明

## 项目简介

- EasySwapSync 是一个面向 NFT 市场的“订单簿事件同步与索引”服务。它连接到区块链节点（通过第三方节点服务），持续轮询指定去中心化交易合约的链上事件，并将解析后的订单、成交、取消等信息落库，同时维护合集（Collection）最低价数据与相关队列任务。
- 项目以守护进程形式运行：读取配置、初始化日志/数据库/缓存后，启动两个核心循环（订单簿事件同步、合集底价维护），并支持性能监控与优雅退出。
- 目标受众：后端/合约开发者，以及需要将链上订单数据用于业务的应用（行情、列表页、通知、风控等）。

## 目录结构

```
EasySwapSync/
├── cmd/                # 命令行入口 (daemon, root)
├── config/             # 配置文件模板
├── db/                 # 数据库迁移脚本 (migrations)
├── model/              # 数据库模型定义
├── service/            # 核心业务逻辑
│   ├── collectionfilter/ # 集合过滤逻辑
│   ├── orderbookindexer/ # 订单簿索引服务
│   └── ...
├── docker-compose.yml  # Docker 编排文件
├── Makefile            # 构建脚本
├── main.go             # 程序入口
└── go.mod              # 依赖管理
```

## 系统架构概览

- 配置系统：通过 `toml` 配置链信息（名称、ChainId）、合约地址（ETH/WETH/DEX）、节点接入（API Key、HTTPS/WSS）、数据库与缓存（Redis）。
- 服务启动：命令行启动守护进程，加载配置、初始化日志与存储组件，创建并启动核心服务。
- 核心模块与循环：
  - 事件监听器（Listener）：按区块窗口拉取目标合约日志。
  - 日志解析器（Parser）：用 ABI 解码 topics/data 生成订单与活动。
  - 数据校验（Validator）：校验有效性（状态、过期、数量等）。
  - 状态缓存（Redis）：读写索引进度与任务状态/队列。
  - 业务持久化（MySQL）：写入订单、活动与合集底价。
  - 底价维护（Scheduler）：周期计算合集最低价并清理过期记录。
- 辅助组件：
  - 合集过滤器：预加载已完成最低价导入的合集地址，用于快速筛选。

```mermaid
graph LR
    Node[区块链节点 RPC] -- 抓取 Logs --> SyncService[EasySwapSync 服务]

    subgraph SyncService
        Listener[事件监听器]
        Parser[日志解析器]
        Validator[数据校验]
        Scheduler[底价维护定时器]
    end

    SyncService -- 读写索引进度/队列 --> Redis[(Redis 缓存)]
    SyncService -- 持久化订单/活动/底价 --> MySQL[(MySQL 数据库)]

    MySQL -- 提供查询数据 --> APIServer[API 服务]
```

## 核心功能说明

### 1. 订单簿事件同步（LogMake / LogMatch / LogCancel）

- 同步策略：读取“索引状态”获取 `last_indexed_block`，按固定区块窗口抓取目标 DEX 合约日志；为不同链设置安全差值，避免未稳定区块；处理完成后更新索引进度，实现断点续传。
- 事件处理：用 ABI 解码日志，分发至三类处理函数并生成业务记录：
  - 挂单（LogMake）：写入订单与活动，按 `Side/SaleKind` 标记订单类型，并加入订单管理队列。
  - 成交（LogMatch）：更新买卖双方订单数量与状态，写入成交活动，更新 NFT 所有者，并推送价格更新事件。
  - 取消（LogCancel）：将订单置为取消并写入取消活动，同时推送价格更新事件。
- 数据落库：订单与活动采用幂等写入（冲突忽略），索引状态记录链 ID 与最后区块高度，确保可恢复。
- 队列推送：订单与价格更新进入 KV 队列，供异步任务处理到期与地板价等派生数据。

### 2. 合集过滤器（Collection Filter）

- 维护线程安全的合集地址集合；启动时预加载 `floor_price_status=已导入` 的合集，用作快速筛选与开关，避免对不必要合集进行底价维护。

### 3. 合集底价维护（Floor Price）

- 定时计算各合集有效的最低上架价（基于订单与持有者关系），批量写入合集底价表；若存在同记录则仅更新更新时间。每日定时清理过期底价，维持库规模与查询性能。

### 4. 多链支持与安全节奏

- 按 ChainId/名称开启多链，设置区块安全差值与错误退避；支持优雅退出以确保资源安全释放。

## 合约事件与日志解析的要点

- 日志由 `topics`（indexed 参数）与 `data`（ABI 编码数据）组成；通常按事件签名哈希识别类型，再用 ABI 解包 `data` 并结合 `topics` 还原含义，最终按业务规则生成订单/活动并落库。

## 数据模型概览（核心字段直观理解）

- 订单（Order）：`order_id`、`collection_address`、`token_id`、`maker`/`taker`、`price`、`expire_time`、`quantity_remaining`、`order_type`、`status` 等。
- 活动（Activity）：`activity_type`（Listing/Offer/Sale/Cancel 等）、`maker`/`taker`、`collection_address`、`token_id`、`price`、`tx_hash`、`block_number`、`event_time` 等。
- 合集（Collection）：`address`、`name`、`creator`、`floor_price_status`（是否完成底价导入）等。
- 合集底价（CollectionFloorPrice）：`collection_address`、`price`、`event_time`、`create_time`/`update_time` 等。
- 索引状态（IndexedStatus）：`chain_id`、`last_indexed_block`、`last_indexed_time`、`index_type`（事件索引类型）。

## 实现要点摘要（不含代码路径）

- 服务启动：加载配置，初始化日志、数据库、KV，并预加载合集过滤器；并发启动事件同步与订单管理。
- 事件同步：按区块窗口抓取日志，解码并生成订单/活动，更新订单状态与索引进度；推送队列供异步消费。
- 底价维护：定时计算并持久化合集最低价；每日清理过期记录维持库健康。
- 并发与安全：线程安全的合集过滤器、幂等落库、错误退避与优雅退出，保证服务稳健运行。

## 定时任务数据流

- 定时器组成：
  - 每日清理定时器：按天触发，删除超出时间范围的合集底价历史记录。
  - 底价更新定时器：按秒级触发（例如 10 秒），在项目为订单簿 DEX 类型时，计算并写入最新合集底价。
- 输入数据：
  - 订单数据：状态为有效（Active）、类型为上架（Listing）、未过期（`expire_time > now`）。
  - Item 数据：持有者与合集关系，用于校验“上架者即当前持有者”（`maker = owner`）。
- 处理步骤：
  - 关联订单与 Item，按合集聚合求每个合集的最低上架价（min price）。
  - 为每条结果打事件时间与创建/更新时间戳。
  - 批量写入合集底价表；若已存在同集合与事件时间的记录，仅更新 `update_time` 保持数据新鲜。
- 输出与作用：
  - 合集底价表：提供给前端或服务端查询当前各合集的地板价，支持行情与筛选。
  - 数据清理：保证底价历史按时间窗口保留，避免库膨胀影响查询性能。
- 健壮性与流水线控制：
  - 发生错误时记录日志并等待下一轮触发；上下文取消时优雅退出。

```mermaid
flowchart TD
  A1[Ticker: 每日清理] --> B1[删除过期合集底价记录]
  A2[Ticker: 秒级底价更新] --> C1{项目为订单簿DEX?}
  C1 -- 否 --> C2[跳过本轮]
  C1 -- 是 --> D1[查询有效上架订单]
  D1 --> D2[关联当前持有者的Item]
  D2 --> D3[按合集聚合: 最低价]
  D3 --> E1[批量写入合集底价表]
  E1 --> E2[存在则更新更新时间]
  B1 --> F1[数据库规模健康]
  E2 --> F2[供前端/服务使用]
```

## SyncOrderBookEventLoop 数据流

- 入口与进度：读取“索引状态”获取 `last_indexed_block`，进入循环；支持上下文取消以优雅退出。
- 区块范围：获取当前区块高度，结合链级安全差值计算 `startBlock/endBlock`，避免同步到未稳定区块。
- 日志抓取：按合约地址与区块范围批量拉取日志；异常或未稳定时休眠并重试。
- 事件处理：按首个 `topic` 分发至挂单/成交/取消处理，流程包含 ABI 解码、订单与活动落库、状态/数量更新、NFT 所有者更新以及队列推送（订单管理与价格更新）。
- 进度更新：将 `last_indexed_block` 更新为下一起始块，实现断点续传；记录同步区间与统计日志。

```mermaid
flowchart TD
  S0[读取索引状态 - last_indexed_block] --> S1{上下文取消?}
  S1 -- 是 --> END[优雅退出]
  S1 -- 否 --> S2[获取当前区块高度]
  S2 --> S3[计算安全范围 - start/end]
  S3 --> S4[FilterLogs - 合约地址与区块范围]
  S4 -.错误/未稳定.-> S4R[休眠重试]
  S4 --> S5{遍历日志}

  S5 --> M1[LogMake]
  S5 --> C1[LogCancel]
  S5 --> T1[LogMatch]

  subgraph handleMakeEvent
    M1 --> M2[ABI解码]
    M2 --> M3[生成订单/活动]
    M3 --> M4[写入数据库]
    M4 --> M5[加入订单管理队列]
  end

  subgraph handleCancelEvent
    C1 --> C2[订单状态设为取消]
    C2 --> C3[写入取消活动]
    C3 --> C4[推送价格更新事件]
  end

  subgraph handleMatchEvent
    T1 --> T2[ABI解码]
    T2 --> T3[更新买卖订单状态/数量]
    T3 --> T4[写入成交活动]
    T4 --> T5[更新NFT所有者]
    T5 --> T6[推送价格更新事件]
  end

  S5 --> S6[更新last_indexed_block]
  S6 --> S7[记录日志并进入下一轮]
```
