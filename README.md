# 校园失物招领与二手交易平台

面向高校场景的一站式失物招领与二手交易系统：用户端为移动 H5，管理端为独立后台（`/admin`）。
覆盖「发布 → 审核 → 认领 / 出价 → 交接 / 成交 → 评价 → 举报处置」完整闭环，含站内信、收藏、审计日志、数据看板与定时任务。

- 仓库：<https://github.com/xxy-1220/campus-lost-found-trade>
- 后端用例：**134 passed**（pytest，SQLite 内存库，不依赖本机 MySQL）
- 前端构建：`npm run build` 通过（Vue 3 + TypeScript 严格模式）
- 单端口运行：`python manage.py runserver` 后打开 <http://127.0.0.1:8000> 即为完整界面

---

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [系统架构](#系统架构)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [演示账号](#演示账号)
- [环境变量](#环境变量)
- [数据库与迁移](#数据库与迁移)
- [接口一览](#接口一览)
- [统一约定](#统一约定)
- [状态机与业务规则](#状态机与业务规则)
- [定时任务](#定时任务)
- [权限矩阵](#权限矩阵)
- [测试](#测试)
- [部署](#部署)
- [常见问题](#常见问题)
- [开发规范](#开发规范)
- [已实现与后续](#已实现与后续)

---

## 功能特性

### 用户端（移动 H5）

| 模块 | 能力 |
| --- | --- |
| 账号 | 学号 + 密码登录、首次登录强制改密、主动改密、令牌刷新、失败锁定与限流 |
| 发布 | 失物 / 招领 / 二手三类；草稿保存、提交审核、编辑回待审、撤回、重新发布、下架、关闭、删除 |
| 图片 | 上传自动压缩，最多 9 张；本地存储按年月分目录、UUID 命名 |
| 检索 | 关键词 + 类型 / 分类 / 校区 / 状态 / 成色筛选，最新 / 价格排序，分页与分面统计 |
| 认领 | 提交申请（防冒领问答与特征描述）、发布者通过 / 驳回、申请人撤回、双方交接确认 |
| 出价 | 提交 / 修改出价、最高价标记、卖家确认成交、非最高价需填理由、取消后顺延次高价 |
| 订单 | 买家确认收货 + 卖家确认交付 → 已完成；单方确认满 48 小时按单方结案；取消计违约 |
| 评价 | 订单完成后 7 天内、双方各一次、1—5 星 + 文字（P1） |
| 收藏 | 详情页收藏 / 取消，我的收藏列表 |
| 站内信 | 业务 / 系统分类、未读角标、单条或全部已读、点击跳转对应业务页 |
| 举报 | 6 类原因、10—500 字说明、最多 3 张证据、禁止举报自己、24 小时内同对象去重、每日 20 次上限 |
| 个人中心 | 资料查看与编辑、我的发布 / 认领 / 出价 / 订单 / 收藏、密码修改 |

### 管理端（`/admin`，Element Plus）

| 页面 | 能力 |
| --- | --- |
| 数据看板 | 发布量、成交量、成交额、失物找回率、认领成功率、举报量、平均处理时长；按日趋势、分校区对比、CSV 明细导出 |
| 待审工作台 | 按提交时间排队，查看图片 / 描述 / 敏感词命中；通过或驳回（驳回原因必选，可补说明） |
| 举报工单 | 受理（待受理 → 处理中）、处置（驳回 / 下架 / 警告 / 限制 / 封禁，结论说明必填） |
| 用户管理 | 昵称 / 学号 / 学院检索、状态筛选、按违规次数排序、管理员开户、封禁（理由 + 期限）、解封、重置密码、用户详情 |
| 字典管理 | 分类、校区、违规原因模板、敏感词（HIGH / MEDIUM / LOW）；被引用条目只能停用 |
| 审计日志 | 审核、处置、封禁、字典变更、导出等操作留痕，只读不可改 |

### 平台能力

- **鉴权**：JWT（access 2h / refresh 7d，双密钥）+ RBAC（USER / AUDITOR / ADMIN）；改密后旧令牌立即失效。
- **风控**：连续 5 次密码错误锁定 10 分钟；登录 5 次 / 分钟限流。
- **安全**：bcrypt（cost 12）存储密码；手机号 AES 加密存储、默认脱敏；敏感词高危直接拦截、中低危转人工。
- **一致性**：状态流转「白名单 + 乐观锁条件更新」，影响行数为 0 返回 `40901`；唯一索引兜底重复数据。
- **可观测**：统一响应体 + `X-Trace-Id` 链路追踪；健康检查 `/healthz`。

---

## 技术栈

| 层 | 选型 |
| --- | --- |
| 前端 | Vue 3 + Vite + TypeScript + Pinia + Vue Router；用户端移动 H5，管理端 Element Plus |
| 后端 | FastAPI + SQLAlchemy 2.0（`Mapped` 声明式）+ Alembic + Pydantic v2 |
| 数据库 | 开发 SQLite（`backend/dev.db`）；生产 MySQL 8（`utf8mb4_general_ci`） |
| 认证 | JWT（access / refresh 双密钥）+ RBAC；bcrypt 存储密码 |
| 存储 | 适配器模式：本地磁盘已实现，S3 适配器预留（需补 ADR 与 boto3） |
| 定时任务 | APScheduler，随应用启动 |
| 测试 | pytest + httpx；浏览器端可配合 Playwright 冒烟 |
| 部署 | Docker Compose（nginx + backend + mysql）；或 FastAPI 单端口托管前端 |

---

## 系统架构

```
浏览器（H5 / 管理端）
        │  /api/v1/*
        ▼
 FastAPI（中间件：trace_id → CORS）
        │
        ├─ app/api/*        路由层：参数校验、鉴权依赖、统一响应封装
        ├─ app/services/*   业务规则与状态机（不含 HTTP 细节、不拼 SQL）
        ├─ app/models/*     SQLAlchemy 模型（表名与架构 DB-01～DB-16 对齐）
        └─ app/core/*       配置、错误码、安全、限流、时间工具
        │
        ▼
 MySQL 8 / SQLite（开发）
        ▲
 APScheduler（5 个定时任务，随应用启动）
```

请求规范：

- 所有业务接口前缀 `/api/v1`，资源名用复数；接口编号写在路由注释与 Swagger summary 中。
- 统一响应 `{ code, message, data, trace_id }`；HTTP 状态码同时正确。
- 前端所有请求集中在 `frontend/src/api/client.ts`，页面不直接写 `fetch`。

---

## 目录结构

```
program5/
├── AGENTS.md                    项目规范（技术栈、风格、禁止事项、自检门槛）
├── README.md                    本文件
├── docker-compose.yml           nginx + backend + mysql
├── .env.example                 环境变量模板
├── backend/
│   ├── manage.py                开发入口：runserver / migrate / seed / test
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── alembic/versions/        0001 基础字典 → 0007 通知/举报/收藏/评价/审计
│   ├── scripts/seed_dev.py      校区、分类与演示账号
│   ├── app/
│   │   ├── main.py              应用入口：中间件、异常处理、路由、静态资源、SPA 托管
│   │   ├── core/                配置、统一响应、错误码、安全、限流、依赖、时间工具
│   │   ├── db/                  Base、会话、依赖
│   │   ├── models/              17 张业务表模型
│   │   ├── schemas/             Pydantic 请求模型
│   │   ├── services/            认证、用户、信息、认领、出价、订单、通知、举报、收藏、评价、字典、管理端、统计
│   │   ├── api/                 按模块分组的 REST 路由
│   │   └── tasks/scheduler.py   APScheduler 定时任务
│   ├── tests/                   16 个测试文件，134 条用例
│   └── uploads/                 本地上传目录（不入库、不提交）
└── frontend/
    ├── package.json
    ├── vite.config.ts           /api 代理到 127.0.0.1:8000
    └── src/
        ├── api/                 接口封装（client.ts 是唯一请求出口）
        ├── components/          ItemCard、检索面板等复用组件
        ├── layouts/             MobileLayout（底部 Tab）、AdminLayout（侧边栏）
        ├── router/              路由、登录/角色守卫
        ├── stores/              Pinia（auth）
        ├── styles/              设计变量与全局样式
        ├── utils/               时间、金额、表单格式化
        └── views/               用户端页面 + admin/ 管理端 5 个页面
```

---

## 快速开始

### 前置条件

- Python 3.11+
- Node.js 18+
- （可选）MySQL 8；不装也能用 SQLite 开发

### 方式一：单端口（推荐，最省事）

前后端只开一个 `8000` 端口，FastAPI 直接托管前端构建产物。

```powershell
# 1. 后端依赖与数据库
cd d:\ems\program5\backend
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python manage.py migrate
.\.venv\Scripts\python manage.py seed

# 2. 构建前端
cd ..\frontend
npm install
npm run build

# 3. 启动（后端会托管 frontend/dist）
cd ..\backend
.\.venv\Scripts\python manage.py runserver
```

打开 <http://127.0.0.1:8000>：

- 用户端：`/home`
- 管理端：`/admin`
- 接口文档：`/docs`（Swagger UI 资源走 CDN，网络受限时可能白屏，不影响接口）

> `frontend/dist` 不存在时后端自动跳过 SPA 托管，只提供 API；前端改动后需重新 `npm run build`。

### 方式二：前后端分离开发（热更新）

```powershell
# 终端 1：后端
cd d:\ems\program5\backend
.\.venv\Scripts\python manage.py runserver

# 终端 2：前端
cd d:\ems\program5\frontend
npm install
npm run dev        # http://localhost:5173，/api 代理到 127.0.0.1:8000
```

修改前端代码即时生效；此时访问 `5173`，不要访问 `8000`（`8000` 只有接口）。

### 方式三：MySQL

```sql
CREATE DATABASE campus_trade DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'campus'@'%' IDENTIFIED BY 'campus';
GRANT ALL PRIVILEGES ON campus_trade.* TO 'campus'@'%';
```

```powershell
cd d:\ems\program5
Copy-Item .env.example backend\.env
# 编辑 backend\.env：DATABASE_URL / JWT_SECRET / JWT_REFRESH_SECRET / PHONE_AES_KEY
cd backend
.\.venv\Scripts\python manage.py migrate
.\.venv\Scripts\python manage.py seed
.\.venv\Scripts\python manage.py runserver
```

### manage.py 子命令

| 命令 | 说明 |
| --- | --- |
| `python manage.py runserver` | 默认 `127.0.0.1:8000`，自动重载；支持 `runserver 0.0.0.0:8000`、`--port 8080`、`--no-reload` |
| `python manage.py migrate` | 执行 Alembic 迁移，默认 `head`，可跟版本号 |
| `python manage.py seed` | 写入校区、分类与演示账号（幂等，可重复执行） |
| `python manage.py test` | 运行 pytest，可追加参数：`test -q tests/test_order.py` |

未设置 `DATABASE_URL` 且没有 `.env` 时，`manage.py` 自动使用 `backend/dev.db`（SQLite）。

---

## 演示账号

`python manage.py seed` 会创建以下账号，初始密码为**学号后 6 位**，首次登录强制改密：

| 学号 | 初始密码 | 角色 | 说明 |
| --- | --- | --- | --- |
| `90000001` | `000001` | ADMIN | 管理端全部权限 |
| `20230001` | `230001` | USER | 普通用户 |
| `20230002` | `230002` | USER | 普通用户（可与 20230001 互测认领 / 出价 / 订单） |

> 本机 `dev.db` 若已手工修改过账号或密码（例如改成自己的学号），以实际数据为准；重新 `seed` 不会覆盖已存在账号。

---

## 环境变量

复制 `.env.example` 为 `backend/.env`，常用项：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `ENV` | `dev` | `prod` 时关闭 `/docs` 与 `/openapi.json` |
| `DEBUG` | `false` | 打开后日志级别为 DEBUG |
| `DATABASE_URL` | `mysql+pymysql://campus:campus@127.0.0.1:3306/campus_trade?charset=utf8mb4` | 数据库连接串；SQLite 示例 `sqlite+pysqlite:///./dev.db` |
| `JWT_SECRET` / `JWT_REFRESH_SECRET` | 开发占位值 | 生产必须替换，两个令牌使用不同密钥 |
| `PHONE_AES_KEY` | 开发占位值 | 手机号确定性加密密钥（urlsafe base64 的 64 字节） |
| `CORS_ORIGINS` | `["http://localhost:5173","http://127.0.0.1:5173"]` | 前后端分离开发时的允许来源 |
| `STORAGE_BACKEND` | `local` | 存储适配器；`s3` 预留未实现 |
| `STORAGE_LOCAL_DIR` | `./uploads` | 本地上传目录 |
| `UPLOAD_MAX_MB` | `5` | 单张图片大小上限 |
| `SCHEDULER_ENABLED` | `true` | 是否随应用启动定时任务 |
| `FRONTEND_DIST_DIR` | `../frontend/dist` | 单端口部署时的前端产物目录 |
| `ITEM_EXPIRE_DAYS_LOST` | `30` | 失物 / 招领信息有效期（天） |
| `ITEM_EXPIRE_DAYS_TRADE` | `60` | 二手信息有效期（天） |
| `SELLER_CONFIRM_HOURS` | `48` | 卖家未确认出价的自动预订时限 |
| `BID_FALLBACK_MAX_TIMES` | `3` | 取消订单后的最大顺延次数 |

---

## 数据库与迁移

### 迁移

| 版本 | 内容 |
| --- | --- |
| `0001_init_reference` | 校区、分类基础字典 |
| `0002_user` | 用户表、登录风控字段 |
| `0003_item` | 信息、图片、状态日志 |
| `0004_claim` | 认领申请与交接字段 |
| `0005_bid` | 出价、出价日志、订单 |
| `0006_order_extend` | 订单顺延次数 |
| `0007_notify_report_favorite_review` | 站内信、举报、收藏、评价、审计日志、违规记录、字典项 |

新增表结构必须 `alembic revision --autogenerate` 后人工复核，禁止直接改历史迁移。

### 业务表（17 张）

| 表 | 用途 |
| --- | --- |
| `user` | 账号、角色、状态、违规次数、处罚到期时间 |
| `campus` / `category` | 校区与分类字典 |
| `item` | 信息主表（失物 / 招领 / 二手），状态、有效期、浏览数 |
| `item_image` | 信息图片（排序、宽高） |
| `item_status_log` | 状态流转日志（操作人、来源、备注） |
| `claim_application` | 认领申请与交接确认 |
| `trade_bid` / `trade_bid_log` | 出价与改价历史 |
| `trade_order` | 预订 / 成交订单，双确认时间、成交价、顺延次数 |
| `notification` | 站内信（业务 / 系统、事件去重、已读时间） |
| `report` | 举报工单（对象、原因、状态、处置动作） |
| `favorite` | 收藏（`uk_user_item`） |
| `review` | 交易评价（`uk_order_from`） |
| `audit_log` | 后台操作日志（只追加） |
| `user_violation` | 违规明细（类型、动作、起止时间、关联工单） |
| `dict_entry` | 违规原因模板与敏感词（分级） |

金额统一 `DECIMAL(10,2)`；所有表含 `id`、`created_at`、`updated_at`；可修改业务表带 `version` 乐观锁。

---

## 接口一览

Base URL：`/api/v1`；完整参数与示例见 Swagger `/docs` 或 `/openapi.json`。

### 认证与用户

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/auth/login` | 学号 + 密码登录，返回双令牌与 `must_change_pwd` |
| POST | `/auth/change-password` | 改密（首次或主动），改密后旧令牌失效 |
| POST | `/auth/refresh` | refresh_token 换新 access_token |
| GET | `/users/me` | 本人资料（手机号脱敏） |
| PATCH | `/users/me` | 更新昵称、头像、学院、年级、校区、手机号（改手机号需当前密码） |
| GET | `/meta/dictionaries` | 校区与分类选项（公开） |

### 信息与检索

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/items` | 创建草稿或直接提交审核 |
| GET | `/items/mine` | 我的发布（按状态筛选） |
| GET | `/items/{id}` | 详情（含认领数、出价汇总、我的认领 / 出价 / 收藏 / 举报状态） |
| PATCH | `/items/{id}` | 编辑，已发布内容修改后回到待审核 |
| POST | `/items/{id}/offline` | 下架 |
| POST | `/items/{id}/close` | 关闭 |
| POST | `/items/{id}/repost` | 重新发布（重置有效期） |
| POST | `/items/{id}/withdraw` | 撤回待审核为草稿 |
| DELETE | `/items/{id}` | 删除草稿 / 驳回 / 过期信息 |
| POST | `/files/images` | 图片上传与压缩 |
| GET | `/search/items` | 关键词、多条件筛选、排序、分页、分面 |

### 认领

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/items/{id}/claims` | 提交认领申请 |
| GET | `/items/{id}/claims` | 发布者查看申请列表 |
| GET | `/claims/mine` | 我的认领 |
| POST | `/claims/{id}/approve` | 通过申请 |
| POST | `/claims/{id}/reject` | 驳回申请（理由必填） |
| POST | `/claims/{id}/withdraw` | 申请人撤回 |
| POST | `/claims/{id}/handover` | 交接确认（双方各一次） |

### 出价与订单

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/items/{id}/bids` | 提交或修改出价（同买家一条记录） |
| GET | `/items/{id}/bids` | 出价列表（金额倒序、同价先到先得） |
| GET | `/bids/mine` | 我的出价 |
| POST | `/bids/{id}/accept` | 卖家确认成交，创建预订订单 |
| GET | `/orders/mine` | 我的订单（买卖双方 / 状态筛选） |
| GET | `/orders/{id}` | 订单详情（仅交易双方） |
| POST | `/orders/{id}/confirm` | 买家确认收货 / 卖家确认交付 |
| POST | `/orders/{id}/cancel` | 取消预订并顺延次高价 |
| POST | `/orders/{id}/review` | 交易评价（完成 7 天内，双方各一次） |

### 通知、举报与收藏

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/notifications` | 通知列表（全部 / 业务 / 系统） |
| GET | `/notifications/unread` | 未读角标 |
| POST | `/notifications/read` | 批量标记已读 |
| POST | `/notifications/read-all` | 全部已读 |
| POST | `/reports` | 提交举报（24 小时同对象去重） |
| GET | `/reports/mine` | 我对某对象的举报状态 |
| GET | `/favorites` | 我的收藏 |
| POST | `/items/{id}/favorite` | 收藏 / 取消收藏 |

### 管理端

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/admin/dashboard` | 概览角标（待审、待受理工单、今日新增用户等） |
| GET | `/admin/items/pending` | 待审列表 + 今日通过 / 驳回统计 + 敏感词命中 |
| POST | `/admin/items/{id}/review` | 通过 / 驳回（驳回原因必选） |
| GET / POST | `/admin/users` | 用户检索 / 管理员开户 |
| GET | `/admin/users/{id}` | 用户详情（违规记录、最近发布） |
| POST | `/admin/users/{id}/ban` | 封禁（理由 + 期限必填） |
| POST | `/admin/users/{id}/unban` | 解封（理由必填） |
| POST | `/admin/users/{id}/reset-password` | 重置为一次性初始密码并强制改密 |
| GET | `/admin/reports` | 工单列表 |
| POST | `/admin/reports/{id}/accept` | 受理工单 |
| POST | `/admin/reports/{id}/handle` | 处置工单（动作 + 结论必填） |
| GET / POST | `/admin/dict/{type}` | 字典列表 / 新增（`categories`、`campuses`、`reasons`、`sensitive`） |
| PATCH / DELETE | `/admin/dict/{type}/{id}` | 编辑 / 停用（被引用时禁止删除） |
| GET | `/admin/audit-logs` | 审计日志（按操作人、时间检索） |
| GET | `/admin/stats/overview` | 核心指标、趋势、校区对比 |
| GET | `/admin/stats/export` | CSV 明细导出（单次上限 5 万行） |

### 健康检查

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/healthz` | 返回 `{code:0, data:{status:"ok", env, version}}` |

---

## 统一约定

### 响应体

```json
{
  "code": 0,
  "message": "ok",
  "data": {},
  "trace_id": "9d2e053e4098407197a050ce69a1d03f"
}
```

- `code=0` 成功；HTTP 状态码同步正确（201 / 400 / 401 / 403 / 404 / 409 / 422 / 429 / 500）。
- 每个响应带 `X-Trace-Id`，与响应体 `trace_id` 一致；上游传入则复用。

### 错误码（固定集合，不得自造）

| code | HTTP | 含义 |
| --- | --- | --- |
| `0` | 200 / 201 | 成功 |
| `40001` | 400 | 参数不合法 |
| `40101` | 401 | 未登录或凭证无效 |
| `40102` | 401 | 令牌过期 |
| `40301` | 403 | 无权限（水平 / 垂直越权） |
| `40302` | 403 | 账号受限（封禁 / 限制 / 未改密） |
| `40401` | 404 | 资源不存在 |
| `40901` | 409 | 状态冲突（乐观锁失败 / 重复流转） |
| `40902` | 409 | 重复数据（唯一索引冲突） |
| `42201` | 422 | 校验未通过（含业务校验） |
| `42901` | 429 | 触发限流 / 锁定 |
| `50000` | 500 | 未捕获异常 |

### 分页、时间与脱敏

- 分页统一 `page` + `page_size`（默认 20，上限 100），响应 `{ items, total, page, page_size }`。
- 时间统一 UTC 存储、ISO 8601 输出带 `Z`；前端负责本地化展示。
- 手机号默认脱敏（`***8000` 或 `138****8000`），仅在认领通过或订单成交后对交易对方展示完整号码。

### 并发一致性

- 状态变更一律「状态白名单校验 + 乐观锁条件更新」：
  `UPDATE ... WHERE id=? AND status=? AND version=?`，影响行数为 0 立即返回 `40901`，禁止先查后改。
- 「同一物品仅一条待审批认领」「同一物品仅一条有效预订」「同一订单同一方仅一次评价」由生成列或唯一索引兜底。

---

## 状态机与业务规则

### 信息状态（`item.status`）

| 状态 | 含义 | 主要出口 |
| --- | --- | --- |
| `DRAFT` | 草稿 | 提交审核 → `PENDING`；删除 |
| `PENDING` | 待审核 | 通过 → `PUBLISHED` / `ON_SALE`；驳回 → `REJECTED`；撤回 → `DRAFT` |
| `REJECTED` | 审核驳回 | 编辑后重新提交；删除 |
| `PUBLISHED` | 失物 / 招领公示中 | 收到认领 → `CLAIMING`；下架 / 关闭 / 过期 / 违规下架 |
| `CLAIMING` | 有认领申请待审批 | 通过 → `TO_HANDOVER`；驳回 / 撤回 → `PUBLISHED` |
| `TO_HANDOVER` | 待交接 | 双方确认 → `RETURNED` |
| `RETURNED` | 已归还 | 终态 |
| `ON_SALE` | 二手在售 | 卖家确认出价 → `RESERVED`；下架 / 过期 / 关闭 |
| `RESERVED` | 已预订 | 双方确认 → `SOLD`；取消 / 超时 → `ON_SALE` 或顺延 |
| `SOLD` | 已售出 | 终态 |
| `CLOSED` / `OFF_SHELF` / `EXPIRED` / `REMOVED` | 已关闭 / 已下架 / 已过期 / 违规下架 | 可重新发布（视状态） |

### 认领

`WAIT`（待审批）→ `APPROVED`（已通过，待交接）→ 双方交接确认完成；`REJECTED` / `CANCELED` / `EXPIRED` 为结束态。
发布者通过后信息进入 `TO_HANDOVER`，任一方不能单方面改成已归还。

### 出价

`ACTIVE` → `ACCEPTED`（卖家确认或系统自动预订）；其余同时置 `REJECTED`；订单取消时对应出价置 `CANCELED`；超时 `EXPIRED`。

### 订单

`RESERVED`（预订，24 小时内需推进）→ `COMPLETED`（双方确认，或单方确认满 48 小时按单方结案）；
`RESERVED` → `CANCELED`（买家免理由、卖家必填理由，取消方计 1 次违约）→ 自动顺延次高出价，最多 3 次，用尽回到 `ON_SALE`。
违约次数达到 3 次限制 7 天、5 次封禁 30 天。

### 举报

`PENDING` → `PROCESSING`（受理）→ `RESOLVED`（处置完成）/ `REJECTED`（驳回举报）。
处置动作：`DISMISS` 驳回、`REMOVE` 下架内容、`WARN` 警告、`LIMIT` 限制、`BAN` 封禁；后两者需 1—365 天期限。
处置结果写入违规记录与审计日志，并通知举报人与被处置方。

---

## 定时任务

随应用启动（`SCHEDULER_ENABLED=true`），与用户操作共用乐观锁，单条冲突只回滚该条：

| 任务 | 频率 | 作用 |
| --- | --- | --- |
| `order:release` | 每 10 分钟 | 预订 24 小时未推进自动取消，并顺延次高出价 |
| `bid:auto_confirm` | 每 10 分钟 | 卖家 48 小时未确认时按最高价自动预订 |
| `order:single_settle` | 每小时 | 单方确认满 48 小时按单方确认结案 |
| `item:expire` | 每小时 | 到期信息置为 `EXPIRED`；到期前 3 天提醒发布者 |
| `user:penalty_expired` | 每小时 | 处罚到期自动解除 `LIMITED` / `BANNED` 并通知 |

---

## 权限矩阵

| 能力 | USER | AUDITOR | ADMIN |
| --- | :---: | :---: | :---: |
| 发布 / 认领 / 出价 / 订单 / 评价 / 收藏 / 举报 | ✅ | ✅ | ✅ |
| 管理端待审与工单处置、看板查看 | ❌ | ✅ | ✅ |
| 用户管理、开户、封禁、重置密码 | ❌ | ❌ | ✅ |
| 字典管理、审计日志、CSV 导出 | ❌ | ❌ | ✅ |

实现：`require_ready_user`（登录且已改密）→ `require_writer`（非封禁）→ `require_admin`（AUDITOR / ADMIN）→ `require_super_admin`（仅 ADMIN）。

---

## 测试

```powershell
cd backend
.\.venv\Scripts\python -m pytest -q          # 或 python manage.py test

cd ..\frontend
npm run build                                # TypeScript 类型检查 + 构建
```

| 测试文件 | 覆盖内容 |
| --- | --- |
| `test_auth.py` | 登录、改密、刷新、锁定与限流、旧令牌失效 |
| `test_user.py` | 资料查看 / 更新、手机号二次验证与唯一性 |
| `test_item.py` / `test_search.py` | 发布、编辑、状态流转、检索筛选与分面 |
| `test_file.py` | 图片上传、类型与大小校验 |
| `test_claim.py` | 认领申请、审批、撤回、交接、冲突路径 |
| `test_bid.py` | 出价、改价、最高价、卖家确认、越权 |
| `test_order.py` | 双确认、取消顺延、超时释放、单方结案 |
| `test_notification.py` | 事件写入、去重、已读、隔离 |
| `test_report.py` | 举报校验、24 小时去重、受理与处置、权限 |
| `test_favorite.py` | 收藏切换与状态限制 |
| `test_review.py` | 评价窗口、重复评价、越权 |
| `test_admin.py` | 待审、用户处置、字典、审计、统计导出 |
| `test_errors.py` / `test_health.py` / `test_security.py` | 统一响应、错误码映射、trace_id、安全工具 |

测试使用 SQLite 内存库与依赖覆盖，**不依赖本机 MySQL**；状态机冲突路径（`40901`）均有对应用例。

---

## 部署

### Docker Compose

```powershell
Copy-Item .env.example .env
docker compose up -d --build
```

| 服务 | 端口 | 说明 |
| --- | --- | --- |
| frontend（nginx） | 8080 | 托管前端构建产物，反代 `/api` 与 `/uploads` |
| backend | 8000 | 启动前执行 `alembic upgrade head`，再拉起 uvicorn |
| mysql | 3306 | 数据卷持久化 |

> 本机未安装 Docker，Compose 与 Dockerfile 按架构文档编写，尚未在本机实测；首次部署需确认镜像拉取与健康检查参数。

### 单端口（无 Docker）

```powershell
cd frontend; npm run build
cd ..\backend; python manage.py runserver 0.0.0.0:8000
```

生产环境建议用 Nginx 或 systemd 托管 `uvicorn app.main:app`，并替换 `.env` 中的密钥。

---

## 常见问题

**1. 打开 `127.0.0.1:8000` 是 JSON 或空白？**

- 只启动了后端：`/` 没有页面，需先 `npm run build` 让后端托管前端，或改用 `5173` 开发服务器。
- 打开了 `/docs` 但白屏：Swagger UI 的 JS/CSS 来自 CDN，网络受限时无法加载；`/openapi.json` 与接口本身正常。

**2. `localhost:5173` 打不开？**

前端开发服务器没启动或端口被占用。执行 `npm run dev`，若 5173 被占用，Vite 会改用 5174，以终端输出为准。

**3. 修改前端后页面没变化？**

单端口模式下静态文件来自 `frontend/dist`，需要重新 `npm run build`；开发模式用 `npm run dev`。

**4. 登录返回 `42901`？**

同一学号 5 次/分钟限流；连续 5 次密码错误锁定 10 分钟。等待后重试。

**5. 数据库没有表 / `no such table`？**

执行 `python manage.py migrate`；SQLite 开发库为 `backend/dev.db`，删除后重新 `migrate + seed` 即可重置。

**6. 上传的图片在哪？**

默认 `backend/uploads/年/月/uuid.ext`，通过 `/uploads/...` 访问；该目录不入库、不提交。

**7. 端口被占用？**

后端：`python manage.py runserver --port 8080`；前端：Vite 自动切换端口。

**8. 管理端进不去？**

需要 `AUDITOR` 或 `ADMIN` 角色；用 `90000001` 登录后从「我的 → 进入管理后台」进入，直接访问 `/admin` 会被守卫重定向。

**9. 改密后旧页面报 `40102`？**

改密会使旧令牌立即失效，重新登录即可。

---

## 开发规范

详见 [AGENTS.md](AGENTS.md)，核心约束：

- 路由层不写业务规则、不拼 SQL；规则放 `app/services/`。
- 禁止绕过统一响应直接 `return dict`；错误码只用固定集合。
- 改表必须有迁移，禁止修改已发布的迁移文件。
- 状态更新必须带 `status` 与 `version` 条件，0 行返回 `40901`。
- 金额用 `DECIMAL(10,2)`，禁止 float；金额排序 `price DESC, created_at ASC`。
- 新增业务规则必须补用例；提交信息格式 `<模块>: <动作>`。
- 前端请求只写在 `src/api/`，组件用 `<script setup lang="ts">` + 严格模式。

---

## 已实现与后续

### 已实现

- [x] 工程骨架：配置、统一响应与错误码、trace_id、健康检查、Alembic、pytest
- [x] 认证与用户：登录、强制改密、刷新、限流锁定、资料维护
- [x] 信息与文件：发布、审核流转、图片压缩上传、检索筛选
- [x] 认领：申请、审批、撤回、交接确认、通知
- [x] 出价与订单：出价、确认成交、双确认、取消顺延、超时任务、评价
- [x] 通知 / 举报 / 收藏：站内信、工单、处置、收藏
- [x] 管理端：待审、工单、用户、字典、审计、统计看板与 CSV 导出
- [x] 单端口部署：FastAPI 托管前端构建产物，SPA 深链接回退

### 后续（P1 / 增强）

- [ ] 举报申诉流转（`APPEALING` → `REVOKED`）与申诉入口
- [ ] 评价展示与信用分（个人主页、信息详情聚合评分）
- [ ] S3 / 对象存储适配器（需补 ADR 与 boto3）
- [ ] 登录限流迁移到 Redis，支持多实例部署
- [ ] 短信 / 微信通知渠道（当前仅站内信）
