

# Pledge Backend

Pledge Backend 是去中心化借贷质押平台（Pledge）的核心后端服务。负责链下数据的索引、聚合、实时价格推送以及系统后台管理功能，通过与 BSC（Binance Smart Chain）智能合约的深度交互，为前端提供准确、实时的业务数据。

## 系统架构

本项目采用双服务架构，分离 API 请求处理与后台定时任务，确保高并发下的系统稳定性。

- **API Service (HTTP)**: 基于 Gin 框架，对外提供 RESTful 接口，处理用户鉴权、数据查询、借贷操作等实时请求。
- **Schedule Service (Cron)**: 基于 Gocron 框架，作为守护进程运行，负责监听链上事件、同步合约状态、更新代币价格、执行清算监控等。

两者共享 MySQL 和 Redis 数据层，通过数据库和合约进行逻辑解耦。

## 目录结构说明

```
pledge-backend/
├── api/                # HTTP API 服务入口及逻辑
│   ├── controllers/    # 控制器：处理请求参数，调用 Service
│   ├── middlewares/    # 中间件：跨域处理、JWT 鉴权
│   ├── models/         # 数据模型：定义请求/响应结构体
│   ├── routes/         # 路由定义：URL 映射
│   ├── services/       # 业务逻辑：API 具体业务实现
│   └── pledge_api.go   # API 服务启动入口
├── schedule/           # 定时任务服务入口及逻辑
│   ├── services/       # 任务逻辑：链上交互、数据同步实现
│   ├── tasks/          # 任务定义：Cron 表达式与任务注册
│   └── pledge_task.go  # 定时任务启动入口
├── config/             # 项目配置文件 (TOML)
├── contract/           # 区块链合约相关
│   ├── abi/            # 合约 ABI 文件
│   └── bindings/       # Go-Ethereum 生成的 Go 绑定文件
├── db/                 # 数据库初始化与连接管理 (MySQL, Redis)
└── utils/              # 通用工具库 (加密、时间、邮件等)
```

## 核心功能说明

### API Service

  - **PoolController (借贷池业务)**

    - GET `/poolBaseInfo`: 获取池的基础配置信息（如 APY、TVL、支持的代币等）。
    - GET `/poolDataInfo`: 获取池的运行时数据（如累计借贷、累计质押等统计指标）。
    - GET `/token`: 获取平台支持的 Token 列表（含名称、Logo、精度等元数据）。
    - POST `/pool/debtTokenList`: 获取用户的债务 Token 列表（需鉴权）。
    - POST `/pool/search`: 根据条件（ChainID、Symbol、State）分页搜索借贷池（需鉴权）。

  - **PriceController (实时价格)**

    - GET `/price`: **WebSocket 升级端点**。
    - 功能: 将 HTTP 连接升级为 WebSocket 长连接，并将该连接注册到广播管理器。
    - 作用: 配合后台服务，向前端实时推送 PLGR/USDT 的最新市场价格。

  - **MultiSignPoolController (多签管理)**

    - POST `/pool/setMultiSign`: 设置多重签名钱包的参数（如 SpName, SpToken 等）。
    - POST `/pool/getMultiSign`: 查询当前配置的多重签名钱包信息。
    - 鉴权: 这两个接口属于敏感操作，强制经过 `middlewares.CheckToken()` 校验。

  - **UserController (用户认证)**
    - POST `/user/login`: 管理员登录接口，校验成功后生成 JWT Token 并存入 Redis。
    - POST `/user/logout`: 登出接口，删除 Redis 中的登录状态（需鉴权）。


### 实时价格推送服务 (WebSocket & KuCoin)

本模块负责从外部交易所获取实时价格并分发给所有在线客户端。流程包含**数据源接入**（KuCoin）与**广播分发**（WebSocket）两个主要环节。

#### 核心流程图

```mermaid
graph TD
    subgraph DataSource[数据源接入层]
        KuCoin[KuCoin Exchange API] -->|WebSocket 推送| Client[本地 KuCoin 客户端]
        Client -->|1. 更新| Redis[(Redis 缓存)]
        Client -->|2. 更新| Mem[内存变量 PlgrPrice]
        Client -->|3. 写入| Chan[Go Channel: PlgrPriceChan]
    end

    subgraph Broadcast[广播分发层]
        Chan -->|读取| Broadcaster[广播中心<br/>ws StartServer]
        Broadcaster -->|遍历| Mgr[连接管理器 Manager.Servers]
        Mgr -->|推送| ConnA[客户端连接 A]
        Mgr -->|推送| ConnB[客户端连接 B]
        Mgr -->|推送| ConnN[客户端连接 ...]
  

    User[前端用户] -->|GET /price Upgrade| ConnA
    ConnA -.->|心跳保活| User
  end
```

#### 流程总结

1.  **行情订阅**: 后端启动时通过 `kucoin.GetExchangePrice` 初始化 KuCoin WebSocket 连接，订阅 `PLGR-USDT` 交易对。
2.  **数据流转**: 收到交易所的 Ticker 数据后，系统立即更新 Redis 缓存（用于接口查询）和内存变量，并将价格注入内部通道 `PlgrPriceChan`。
3.  **实时广播**: `ws.StartServer` 协程持续监听通道，一旦捕获新价格，即遍历所有活跃的 WebSocket 连接，将 JSON 格式的价格数据并发推送给前端。

#### 技术实现细节

**1. WebSocket 服务 (`ws.StartServer`)**

- **连接管理**:
  - 路由 `GET /price` 使用 Upgrader 将 HTTP 升级为 WebSocket。
  - 每个连接（`Server` 对象）包含独立的 Socket、发送通道 `Send` 和心跳时间戳 `LastTime`。
  - 所有活跃连接注册在全局 `Manager.Servers` 中。
- **并发读写**:
  - **写协程**: 监听 `Send` 通道，将 `Message` 序列化后写入 Socket。
  - **读协程**: 处理客户端消息（主要是 Ping/Pong），更新活跃时间。
  - **心跳保活**: 每秒检查一次 `LastTime`，超时（默认配置）则主动断开连接。
- **消息协议**:
  - `Code=0`: 正常价格推送。
  - `Code=1`: Pong 心跳回应。
  - `Code=-1`: 错误或超时。
- **广播机制**:
  - 单独的广播协程从 `PlgrPriceChan` 读取数据，使用互斥锁安全地向每个客户端的 `Send` 通道分发消息。

**2. KuCoin 行情订阅 (`kucoin.GetExchangePrice`)**

- **初始化与回填**: 启动时优先读取 Redis 历史价格填充内存，确保服务启动即有数据。
- **订阅逻辑**:
  - 使用 API Key/Secret 获取 WebSocket Public Token。
  - 建立连接并订阅 `/market/ticker:PLGR-USDT` 频道。
- **消息循环**:
  - 监听消息通道：解析 `TickerLevel1` 数据，更新系统状态。
  - 监听错误通道：当前实现若遇错会停止订阅（后续可优化自动重连机制）。

### 定时任务服务功能

- 总体流程

  - 在 `schedule/pledge_task.go` 中调用 `tasks.Task()`，完成环境准备、一次性初始化任务，并注册周期性定时任务。
  - 初始化包括：加载环境变量、清空 Redis、立即执行一次各类数据同步与监控任务。

- 启动步骤

  - 加载环境变量：读取 `plgr_admin_private_key`，缺失将中止启动。
  - 清空缓存：启动时 `RedisFlushDB` 清理旧缓存，确保数据一致性。
  - 立即执行的任务：
    - `UpdateAllPoolInfo`：同步借贷池基础信息与运行数据到 MySQL，并写入 Redis 校验哈希。
    - `UpdateContractPrice`：拉取合约价格，变更则更新 Redis 与 MySQL。
    - `UpdateContractSymbol`：拉取合约 Symbol，变更则更新 MySQL。
    - `UpdateTokenLogo`：同步远端与本地 Token Logo，变更则更新 MySQL。
    - `Monitor`：监控关键地址余额，低于阈值发送邮件预警。
    - `SavePlgrPriceTestNet`：将 PLGR 价格写入测试网预言机合约并回读验证。

- 周期调度

  - 每 2 分钟：`UpdateAllPoolInfo`
  - 每 1 分钟：`UpdateContractPrice`
  - 每 2 小时：`UpdateContractSymbol`
  - 每 2 小时：`UpdateTokenLogo`
  - 每 30 分钟：`Monitor`
  - 每 30 分钟：`SavePlgrPriceTestNet`
  - 调度器使用 UTC，并通过 `NextTick()` 立即触发首轮执行（**这里和上面的立即执行是不是冲突了？**）。

- 任务详解
  - 借贷池信息同步（`UpdateAllPoolInfo`）
    - 连接链节点，绑定借贷池合约，读取 `BorrowFee`、`LendFee`、`PoolLength`。
    - 遍历所有池，读取 `PoolBaseInfo`，组合借贷 Token 相关信息为 JSON。
    - 计算 MD5 与 Redis 中缓存值比对，有变化则写入 MySQL 并更新 Redis（含过期时间，防碰撞）。
    - 读取 `PoolDataInfo`（成交、清算、结算累计量），同样走 MD5 比较与写库更新缓存。
  - 合约价格同步（`UpdateContractPrice`）
    - 遍历 `token_info` 所有 Token，按网络调用 Oracle 合约 `GetPrice`。
    - 通过 Redis 键 `token_info:{chainId}:{token}` 比对价格；有变化则更新 Redis 与 MySQL。
    - 若 `token_info` 不存在，先插入初始记录（补齐缺失元数据）。
  - 合约 Symbol 同步（`UpdateContractSymbol`）
    - 测试网直接读取；主网若缺 ABI 文件，先拉取远端 ABI，再读取 `symbol`。
    - 变更检测成功后更新 MySQL。
  - Token Logo 同步（`UpdateTokenLogo`）
    - 先拉取远端 Logo 列表，逐个 Token 比对并更新。
    - 再处理本地高优先级 Logo 配置 `LocalTokenLogo`，必要时覆盖远端结果。
  - 余额监控（`Monitor`）
    - 读取关键合约地址余额，与阈值比较；不足则生成邮件正文并发送告警（测试网启用，主网示例预留）。
  - 写入 PLGR 测试网价格（`SavePlgrPriceTestNet`）
    - 基于环境私钥创建交易上下文，调用测试网 Oracle 的 `SetPrice` 写入价格，随后回读验证。