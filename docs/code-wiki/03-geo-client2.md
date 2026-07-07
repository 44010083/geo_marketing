# 03. `geo_client2` 桌面客户端

## 1. 模块定位

`geo_client2` 是一个基于 `Wails + Go + React` 的桌面应用，是当前仓库中最完整的业务客户端。

它解决的不是纯展示问题，而是完整的本地业务闭环：

- 管理平台账号
- 发起登录授权
- 创建搜索任务
- 执行本地搜索采集
- 记录日志与设置
- 管理发布任务和长任务

## 2. 总体架构

```text
React 页面
  -> wails-api.ts
  -> Wails 绑定
  -> backend.App
  -> Service / Manager
  -> Provider / Repository
  -> SQLite + 浏览器 profile + 日志
```

### 前端职责

- 路由与页面组织
- 表单交互和状态展示
- 订阅 Wails runtime events
- 通过 `wails-api.ts` 调用 Go 方法

### Go 后端职责

- 装配数据库、仓储、服务、任务管理器
- 暴露给前端的 API
- 编排搜索任务、登录检查、发文和长任务
- 统一发出事件和日志

## 3. 目录结构与职责

```text
geo_client2/
├── main.go
├── backend/
│   ├── app.go
│   ├── account/
│   ├── auth/
│   ├── database/
│   ├── logger/
│   ├── provider/
│   ├── publisher/
│   ├── scrape/
│   ├── search/
│   ├── settings/
│   └── task/
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── stores/
│       └── utils/
└── wails.json
```

## 4. 启动流程

### 4.1 应用入口

`main.go` 是 Wails 入口，负责创建应用实例并把 `backend.App` 绑定给前端。

### 4.2 后端装配核心

`backend/app.go` 中的 `App.Startup` 是最重要的装配点，它完成：

1. 初始化 SQLite 数据库
2. 创建 Repository
3. 创建 `account/auth/settings` 等 Service
4. 创建 `provider.Factory`
5. 创建 `publisher.Manager` 和 `LongTaskManager`
6. 创建 `task.Executor` 和 `task.Manager`
7. 创建 `search.Service`

因此，`App` 本质上是桌面端的应用服务门面。

## 5. 后端核心模块

### 5.1 `backend/app.go`

这是前端可见的统一 API 层，职责是：

- 暴露 Wails 可绑定的方法
- 串联多个 service/manager
- 处理 JSON 参数编解码
- 向前端推送运行事件

#### 关键方法

- `CreateLocalSearchTask`
  - 创建本地搜索任务
  - 前端提交的关键词和平台先被 JSON 解码，再交给 `taskManager`

- `GetAllTasks` / `GetTaskDetail`
  - 返回任务列表和详情

- `BatchCheckLoginStatus`
  - 批量检查各平台账号登录状态
  - 过程中会发出事件给前端更新进度

- `StartPublish`
  - 启动多平台发布

- `StartLongTask`
  - 创建顺序执行的发文长任务

- `RestartLongTask`
  - 从持久化状态恢复长任务执行

### 5.2 `backend/task`

这是本地搜索任务的核心。

#### `task.Manager`

职责：

- 创建任务记录
- 查询任务
- 重试任务
- 继续任务
- 删除任务
- 调用执行器异步运行

关键点：

- `CreateLocalSearchTask` 先落库，再触发执行
- `RetryTask` 和 `ContinueTask` 依赖数据库中的已有任务状态进行恢复

#### `task.Executor`

这是搜索执行主循环，职责最重。

核心流程大致如下：

```text
遍历 round
  -> 遍历 keyword
  -> 遍历 platform
  -> 获取活跃账号
  -> 获取或复用 Provider
  -> 执行 Search
  -> 保存 search_records / citations / search_queries
  -> 更新任务统计
  -> 发出 search:taskUpdated 事件
```

执行器的几个重要特征：

- 支持 `query_count` 多轮执行
- 使用 `runningTasks` 保存取消函数，支持取消任务
- 使用 `accountLocks` 规避同账号并发问题
- 执行结束后更新整体状态为 `completed`、`failed` 或 `partial_completed`

### 5.3 `backend/search`

`search.Service` 负责搜索任务创建前后的业务校验，而不是具体执行。

主要职责：

- 校验平台是否存在活跃账号
- 读取设置
- 检查平台登录状态
- 将任务创建委托给 `task.Manager`

它相当于任务执行前的一层“业务门禁”。

### 5.4 `backend/provider`

这是平台适配抽象层，是执行真实搜索和登录的关键。

#### `Provider` 接口

Go 侧 Provider 统一抽象为：

- `Search`
- `CheckLoginStatus`
- `GetLoginUrl`
- `StartLogin`
- `Close`

#### `BaseProvider`

它负责公共逻辑：

- 组织用户浏览器数据目录
- 启动和连接 rod 浏览器
- 处理 profile 锁文件
- 打开登录页

#### `Factory`

`Factory.GetProvider` 按平台名返回具体 Provider 实例，当前支持的类型包括：

- AI 搜索类：`deepseek`、`doubao`、`yiyan`、`yuanbao`
- 发布平台类：`zhihu`、`csdn`、`juejin`、`cnblogs`、`toutiao`、`sohu`、`baijiahao`、`qie`、`xiaohongshu`

这说明 `geo_client2` 不只做搜索，还承担发文和平台账号管理。

### 5.5 `backend/publisher`

这是桌面端区别于服务端链路的一个关键扩展模块。

#### `publisher.Manager`

职责：

- 为每个平台创建发布 job
- 启动并发发布
- 恢复或取消正在人工介入的发布任务

#### `LongTaskManager` 与 `LongTaskRunner`

职责：

- 将一篇文章按平台序列持久化执行
- 支持暂停、恢复、取消、重试
- 记录每个平台的执行状态

`LongTaskRunner.runLoop` 是顺序执行主循环，`processPlatform` 则负责单平台处理，包括：

- 检查登录状态
- 选择合适的 Publisher
- 执行发布
- 落盘平台级状态

### 5.6 `backend/database`

这是桌面端本地持久化层。

#### 主要职责

- 初始化 SQLite
- 建表与索引
- 为各模块提供 Repository

#### 核心表

- `tasks`：任务主表
- `accounts`：账号主表
- `login_status`：登录状态表
- `settings`：设置表
- `logs`：日志表
- `search_records`：搜索结果主记录
- `citations`：引用表
- `search_queries`：拓展查询表
- `publish_tasks`：发布任务
- `long_tasks`：长任务持久化状态

### 5.7 其他后端模块

#### `backend/account`

负责账号增删改查、活跃账号切换和统计。

#### `backend/auth`

负责客户端认证和 token 存储，和平台登录状态不是同一个概念。

#### `backend/settings`

负责持久化运行参数，例如是否无头运行、AI 发布配置等。

#### `backend/logger`

负责结构化日志写入和日志计时能力。

#### `backend/scrape`

负责流程配置和抓取流执行，更多被 Provider 和发布系统复用。

#### `backend/aiassist`

接入 AI 工作流能力，用于发布过程中的决策辅助。

## 6. 前端结构

## 6.1 路由层

`frontend/src/App.tsx` 负责路由和全局事件订阅，当前主要页面有：

- `Dashboard`
- `Search`
- `Auth`
- `PublishTasks`
- `Tasks`
- `Logs`
- `Settings`

### 6.2 全局事件监听

前端会监听多个 Wails 事件，例如：

- `search:taskUpdated`
- `login-status-changed`
- `task-login-required`

这些事件用于把 Go 侧任务状态实时同步到 UI。

### 6.3 状态管理

主要通过 Zustand 管理：

- `accountStore`：账号、活跃账号、登录入口
- `authStore`：客户端 token 状态

### 6.4 前端桥接层

`frontend/src/utils/wails-api.ts` 是前端和 Go 后端之间的 API 包装层，屏蔽了具体的 Wails 调用细节。

## 7. 关键调用链

### 7.1 搜索任务链路

```text
Search 页面
  -> wails-api.ts
  -> App.CreateLocalSearchTask
  -> task.Manager.CreateLocalSearchTask
  -> task.Executor.ExecuteLocalTask
  -> Provider.Search
  -> TaskRepository.SaveSearchRecord / SaveCitation / SaveSearchQuery
  -> runtime.EventsEmit("search:taskUpdated")
```

### 7.2 登录检查链路

```text
Auth 页面
  -> App.CheckLoginStatus / BatchCheckLoginStatus
  -> search.Service.CheckLoginStatus
  -> Provider.CheckLoginStatus
  -> login_status 表更新
  -> 事件通知前端
```

### 7.3 登录授权链路

```text
Auth 页面
  -> App.StartLogin
  -> Factory.GetProvider
  -> Provider.StartLogin
  -> rod 打开登录页
```

### 7.4 发文长任务链路

```text
PublishTasks 页面
  -> App.StartLongTask
  -> LongTaskManager.CreateTask
  -> LongTaskRunner.runLoop
  -> LongTaskRunner.processPlatform
  -> NewPublisher / Publisher.Publish
```

## 8. 数据模型理解

### 8.1 任务与结果

- `tasks` 保存任务级状态和统计
- `search_records` 保存每一次关键词-平台-轮次的具体执行结果
- `citations` 保存引用网站
- `search_queries` 保存 AI 生成的拓展查询词

### 8.2 账号与登录

- `accounts` 维护平台账号
- `login_status` 维护账号当前是否已登录

### 8.3 发布链路

- `publish_tasks` 适合简单发布任务
- `long_tasks` 适合跨平台、可恢复、可重试的长任务

## 9. 模块依赖关系

```text
App
  -> account.Service
  -> auth.Service
  -> settings.Service
  -> provider.Factory
  -> task.Manager
  -> search.Service
  -> publisher.Manager
  -> publisher.LongTaskManager

task.Manager
  -> TaskRepository
  -> LoginStatusRepository
  -> task.Executor

task.Executor
  -> TaskRepository
  -> AccountRepository
  -> provider.Factory

search.Service
  -> task.Manager
  -> provider.Factory
  -> LoginStatusRepository
  -> AccountRepository
  -> SettingsRepository
```

## 10. 为什么说它是仓库主业务中心

`geo_client2` 比服务端链路多出了很多产品化能力：

- 本地用户体验完整
- 账号和登录体系完整
- 任务与日志管理完整
- 发布任务体系完整
- 前后端联动和状态更新完整

因此，理解这个仓库时，把 `geo_client2` 当成“核心产品”，会比把它当成“演示客户端”更接近真实代码结构。
