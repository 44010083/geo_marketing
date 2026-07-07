# Code Wiki

本目录是对当前仓库的结构化代码说明，目标是帮助新成员快速回答下面几个问题：

- 这个仓库整体是怎么分层的
- 哪些子项目真正参与运行时
- 核心模块分别负责什么
- 关键类、函数和数据表在哪里
- 应该怎样启动、构建和排查项目

## 阅读建议

按下面顺序阅读可以最快建立全局认知：

1. [`01-overview.md`](./01-overview.md)：先看仓库整体结构、主链路和架构图
2. [`02-runtime-and-deps.md`](./02-runtime-and-deps.md)：再看运行方式、依赖、配置和命令
3. [`03-geo-client2.md`](./03-geo-client2.md)：重点了解桌面端主业务
4. [`04-llm-sentry-monitor.md`](./04-llm-sentry-monitor.md)：了解服务端监控链路
5. [`05-geo-db-and-report.md`](./05-geo-db-and-report.md)：补齐数据库、报告站点和跨项目关系

## 仓库一句话总结

这是一个围绕 GEO/LLM 搜索监测构建的 monorepo，包含两条主要运行链路：

- 本地桌面链路：`geo_client2` 使用 `Wails + Go + React + SQLite + go-rod`
- 服务端监控链路：`llm_sentry_monitor + geo_db` 使用 `FastAPI + Playwright + PostgreSQL`

另外，仓库中还包含：

- `report`：独立报告展示站点
- `docs`、`why`：方法论、实施方案和业务背景文档
- `scripts`：根目录共享脚本

## 文档覆盖范围

本套 Wiki 重点覆盖以下内容：

- 项目整体架构和运行拓扑
- 主要模块职责与目录映射
- 关键类、核心函数和调用链
- 数据模型与模块依赖关系
- 启动、构建、测试与部署方式
- 现有代码中的设计特点与需要注意的偏差

## 结论先看

如果只记住三个结论，可以先记这三点：

1. `geo_client2` 是当前最完整的产品化入口，业务闭环最完整。
2. `llm_sentry_monitor` 是另一套服务端执行形态，核心目标与桌面端一致，但运行方式不同。
3. `geo_db` 主要服务于 Python 监控链路，而不是桌面客户端；桌面端使用本地 SQLite。
