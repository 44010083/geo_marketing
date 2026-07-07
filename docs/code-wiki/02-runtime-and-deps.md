# 02. 运行方式与依赖

## 1. 工作区与包管理

根目录 `pyproject.toml` 使用 `uv workspace` 管理 Python 子项目，当前成员只有：

- `geo_db`
- `llm_sentry_monitor`

这意味着：

- Python 链路以 `uv` 为默认包管理和运行工具
- `geo_client2` 和 `report` 不在这个 workspace 中，分别使用 Go/pnpm 独立管理

## 2. 根目录统一命令

根目录 `Makefile` 提供了统一入口，主要分为四类：

### 环境初始化

```bash
make setup
make install
make sync
make playwright-install
```

### 数据库管理

```bash
make db-up
make db-down
make db-reset
make db-upgrade
make db-logs
```

### 服务运行

```bash
make run
make dev
```

### 分析与清理

```bash
make stats
make stats-full
make status
make clean
```

## 3. 一个需要特别注意的事实

根目录 `Makefile` 中的 `run` 目标被定义了两次：

- 前一个 `run` 执行 `./scripts/run_monitor.sh`
- 后一个 `run` 实际启动 `llm_sentry_monitor/api.py`

在 Make 语义下，后面的定义会覆盖前面的定义，因此当前真正生效的 `make run` 更接近“启动 API 服务”，而不是 README 中描述的“执行配置文件任务”。

这会造成两类文档漂移：

- `README.md` 中仍写着 `make db`
- 实际命令是 `make db-up`

因此在实际运行时，应以 `Makefile` 为准。

## 4. 按子项目看运行方式

### 4.1 `geo_client2`

#### 依赖

- Go 1.21+
- Node.js 18+
- pnpm
- Wails CLI

#### 开发

```bash
cd geo_client2
make install
make dev
```

或手动执行：

```bash
cd geo_client2/frontend && pnpm install
cd ..
go mod tidy
wails dev
```

#### 构建

```bash
cd geo_client2
make build
make build-win
make build-mac
```

#### 运行期资源

桌面端会将运行数据写入用户目录：

- SQLite 数据库
- 浏览器持久化 profile
- 日志文件

其特点是本地优先，不依赖远程数据库即可运行。

### 4.2 `llm_sentry_monitor`

#### 依赖

核心 Python 依赖包括：

- `fastapi`
- `uvicorn[standard]`
- `playwright`
- `psycopg2-binary`
- `tldextract`
- `python-dotenv`
- `pyyaml`
- `requests`

#### 方式一：配置文件模式

```bash
cd llm_sentry_monitor
uv run python main.py
```

该模式会：

- 读取 `config.yaml`
- 遍历 `tasks`
- 调用 Provider
- 将结果写入数据库

#### 方式二：API 模式

```bash
cd llm_sentry_monitor
PYTHONPATH=. uv run python api.py
```

或通过根命令：

```bash
make run
make dev
```

其中：

- `make run`：默认启动 API
- `make dev`：使用 `ENV_FILE=.env.development` 启动 API

### 4.3 `geo_db`

#### 依赖

- Docker
- Docker Compose

#### 启动

```bash
cd geo_db
docker-compose up -d
```

或：

```bash
make db-up
```

#### 升级

```bash
cd geo_db
./upgrade_db.sh
```

或：

```bash
make db-upgrade
```

### 4.4 `report`

#### 依赖

- Node.js
- pnpm

#### 开发

```bash
cd report
pnpm install
pnpm dev
```

#### 构建

```bash
cd report
pnpm run build
```

## 5. 依赖分层关系

### 5.1 顶层依赖关系

```text
geo_client2
  -> Go modules
  -> frontend/package.json
  -> 本地 SQLite

llm_sentry_monitor
  -> Python dependencies
  -> PostgreSQL(geo_db)
  -> Playwright 浏览器

report
  -> 前端依赖
  -> report.json 配置
```

### 5.2 关键第三方技术选型

#### 桌面端

- `Wails`：桌面壳与前后端绑定
- `go-rod`：浏览器自动化与登录持久化
- `modernc.org/sqlite`：纯 Go SQLite 驱动
- `Zustand`：前端轻量状态管理

#### 服务端

- `FastAPI`：任务接口层
- `Playwright`：真实浏览器自动化
- `psycopg2`：PostgreSQL 访问
- `tldextract`：域名提取与引用统计

## 6. 配置文件清单

### 根目录

- `pyproject.toml`：Python workspace 配置
- `Makefile`：统一命令入口

### 桌面端

- `geo_client2/wails.json`：Wails 配置
- `geo_client2/frontend/package.json`：前端依赖与脚本
- `geo_client2/backend/config/paths.go`：本地目录规划

### 服务端

- `llm_sentry_monitor/pyproject.toml`：Python 依赖
- `llm_sentry_monitor/config.yaml`：配置文件模式任务配置
- `llm_sentry_monitor/.env.example`：环境变量示例

### 数据库

- `geo_db/docker-compose.yml`：容器编排
- `geo_db/init_v3.1.sql`：完整初始化脚本
- `geo_db/migrations/`：版本迁移脚本

### 报告站点

- `report/package.json`：构建脚本与依赖
- `report/src/config/report.json`：报告内容配置

## 7. 运行建议

### 7.1 如果你要跑桌面端

优先使用：

```bash
cd geo_client2
make install
make dev
```

适合场景：

- 本地功能联调
- UI/交互验证
- 账号登录与本地搜索任务测试
- 发文流程测试

### 7.2 如果你要跑服务端 API

优先使用：

```bash
make db-up
make run
```

适合场景：

- 通过 HTTP 创建任务
- 查询任务状态
- 使用 PostgreSQL 做统一持久化

### 7.3 如果你要改报告展示

优先使用：

```bash
cd report
pnpm install
pnpm dev
```

## 8. 测试现状

仓库中没有形成统一的测试体系，当前更偏手工验证和局部脚本验证：

- `geo_client2/scripts/test-logging.sh` 是一个偏专项检查脚本
- 没有发现统一的 `pytest`、`vitest`、`jest` 或完整 `go test` 流程

因此，实际开发中的验证策略通常是：

- 桌面端通过 `wails dev` 联调
- 服务端通过接口请求和数据库结果验证
- 报告端通过浏览器预览验证

## 9. 推荐的工程理解方式

要理解项目运行方式，不要把它当成一个单体应用，而应当把它视为“同仓库中的多套运行单元”：

- 一套是桌面本地产品
- 一套是服务端抓取服务
- 一套是数据库基础设施
- 一套是报告展示前端

这样理解后，仓库里的脚本、配置和依赖关系会清晰很多。
