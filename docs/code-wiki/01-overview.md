# 01. 仓库总览

## 1. 项目定位

本仓库是一个 GEO 监测相关的 monorepo，核心目标是采集大模型搜索结果、提取引用来源、沉淀任务记录，并为桌面端或报告端提供可视化能力。

从代码结构看，它同时支持两种产品形态：

- 桌面端形态：用户直接使用 `geo_client2` 在本地创建任务、登录平台、执行搜索和发文
- 服务端形态：通过 `llm_sentry_monitor` 提供 API 或配置文件任务执行能力，并将结果写入 `geo_db`

## 2. 顶层目录地图

```text
/workspace
├── geo_client2/          # 桌面客户端，Wails + Go + React
├── llm_sentry_monitor/   # 服务端监控服务，FastAPI + Playwright
├── geo_db/               # PostgreSQL 容器与迁移脚本
├── report/               # 独立报告展示站点
├── docs/                 # 方法论、实施方案、结构化数据文档
├── scripts/              # 根目录共享脚本
├── README.md             # 仓库总说明
├── MONOREPO.md           # monorepo 说明
├── Makefile              # 根级统一命令入口
└── pyproject.toml        # uv workspace 配置
```

## 3. 核心子项目职责

### `geo_client2`

桌面客户端，负责：

- 本地账号管理
- 平台登录授权
- 搜索任务创建、执行、取消、重试
- 发文任务和长任务管理
- 本地日志与设置持久化

它是当前仓库中业务组织最完整的部分，形成了：

`React 页面 -> Wails API -> Go App -> Service/Manager -> Provider/Repository -> SQLite`

### `llm_sentry_monitor`

服务端监控模块，负责：

- 接收关键词与平台组合
- 调用 Provider 执行真实搜索
- 提取 AI 回答、引用、拓展词
- 写入 PostgreSQL
- 通过 API 返回任务状态和聚合结果

它形成了：

`FastAPI -> task_jobs/task_query -> task_executor -> Provider -> PostgreSQL`

### `geo_db`

数据库子项目，负责：

- 启动 PostgreSQL 容器
- 初始化数据表
- 维护迁移脚本
- 为 `llm_sentry_monitor` 提供持久化底座

### `report`

独立前端报告站点，负责：

- 从 `src/config/report.json` 读取内容配置
- 将分析结果渲染为可视化报告页面

它不是主业务执行链的一部分，更像成果展示层。

## 4. 运行拓扑

### 4.1 桌面本地链路

```text
React UI
  -> Wails 绑定接口
  -> Go backend.App
  -> Service / Manager
  -> Provider(go-rod)
  -> SQLite + 本地浏览器数据目录 + 本地日志
```

这个链路的特点是：

- 不依赖 PostgreSQL
- 更偏最终用户产品
- 本地化程度高，登录状态与浏览器 profile 落在用户机器

### 4.2 服务端监控链路

```text
HTTP Request / config.yaml
  -> llm_sentry_monitor(api.py 或 main.py)
  -> task_executor
  -> Provider(Playwright / API)
  -> PostgreSQL
  -> 统计查询 / 报表输出
```

这个链路的特点是：

- 更适合脚本化、接口化调用
- 依赖 PostgreSQL
- 结果结构更适合聚合查询和服务端扩展

## 5. 技术栈全景

### 桌面端

- 后端：Go
- 桌面壳：Wails v2
- UI：React 18 + Vite + TypeScript + Tailwind + Zustand
- RPA：go-rod
- 数据库：SQLite

### 服务端

- 语言：Python 3.12+
- API：FastAPI + Uvicorn
- 浏览器自动化：Playwright
- 数据库：PostgreSQL 15

### 报告端

- React + Vite + TypeScript + Tailwind

## 6. 仓库中的关键设计分界

### 6.1 桌面端与服务端并不是简单前后端关系

`geo_client2` 不是 `llm_sentry_monitor` 的前端壳。它拥有独立的本地数据库、独立的任务管理逻辑、独立的 Provider 和发布系统，是一套单独的客户端产品。

### 6.2 Provider 是核心抽象层

不论是 Go 侧还是 Python 侧，Provider 都是执行实际平台操作的关键抽象：

- Go 侧 Provider 更偏本地桌面产品和账号持久化
- Python 侧 Provider 更偏服务端抓取执行

### 6.3 数据模型分成两套

- `geo_client2` 使用 SQLite，本地表结构围绕任务、账号、登录、日志、发布任务组织
- `llm_sentry_monitor + geo_db` 使用 PostgreSQL，表结构围绕任务批次、查询、搜索记录、引用和域名统计组织

## 7. 优先阅读建议

如果你需要快速定位代码入口，建议按下面顺序：

1. 看 `geo_client2/backend/app.go`，理解桌面端后端如何装配
2. 看 `geo_client2/backend/task/executor.go`，理解桌面端搜索任务主循环
3. 看 `geo_client2/backend/provider/base.go`，理解平台适配抽象
4. 看 `llm_sentry_monitor/api.py`，理解服务端任务 API
5. 看 `llm_sentry_monitor/core/task_executor.py`，理解服务端执行链
6. 看 `geo_db/init_v3.1.sql`，理解服务端数据模型

## 8. 当前仓库的实际重心

虽然根目录 README 同时介绍了数据库服务和监控服务，但从目录体量、模块细分和功能闭环程度看，当前代码重心更偏向 `geo_client2`：

- 后端包拆分更细
- 前端页面与交互更完整
- 除搜索外还扩展到登录管理、日志、发文、长任务等能力

因此，本套 Wiki 也会把 `geo_client2` 作为最重点的说明对象。
