# KOL 内容上线监控工具：动态任务池版

这是一个不限制博主数量的 KOL 内容上线监控系统。团队成员可以通过飞书多维表格、飞书表单，或内置 Web 后台持续提交监控需求；系统定时同步新增记录，自动识别 YouTube、TikTok、Instagram，创建监控任务，检测新内容，去重后推送到对应项目飞书群，并把状态回写到飞书多维表格。

## 核心能力

- 动态任务池：同一项目支持多个博主，不限制项目数和博主数。
- 团队提交入口：优先飞书多维表格 / 飞书表单，也保留 Web 后台表单。
- 自动识别平台：YouTube、TikTok、Instagram。
- 自动解析账号：解析 channel id、handle、主页链接等可用账号信息。
- 状态流转：待识别、监控中、疑似上线、已上线、暂停监控、异常、已删除。
- 飞书回写：监控状态、账号信息、最近检测时间、失败原因自动回写表格。
- 项目群推送：每个任务可以配置独立飞书机器人 webhook，不同项目推不同群。
- 去重推送：按平台和平台内容 ID 做全局唯一约束，避免重复推送。
- 人工管理：后台支持暂停、恢复、删除、标记已上线。
- 检测日志：记录检测时间、检测结果、失败原因。
- 平台策略：YouTube 优先 Data API 和 WebSub；TikTok 优先官方授权 API，公开页备用；Instagram 优先 Graph API，公开页备用。

## 技术栈

- Node.js + TypeScript + Express
- Prisma + SQLite，生产环境可切换 PostgreSQL / MySQL
- Feishu OpenAPI
- node-cron 定时任务
- 原生 HTML/CSS/JS 后台页面

## 目录结构

```text
.
├── prisma/schema.prisma              # 数据库模型
├── public/                           # 后台页面
├── src/config/env.ts                 # 环境变量校验
├── src/db/prisma.ts                  # Prisma 客户端
├── src/routes                        # API / WebSub 路由
├── src/scheduler/scheduler.ts        # 定时同步和定时检测
├── src/services/feishuBitableService.ts
├── src/services/feishuPushService.ts
├── src/services/monitorService.ts
├── src/services/platformResolver.ts
└── src/services/platforms            # YouTube / TikTok / Instagram 适配器
```

## 飞书多维表格字段

请在飞书多维表格中准备下面这些列。飞书表单可以直接绑定这张表，团队成员填写表单后会进入任务池。

| 字段 | 用途 |
| --- | --- |
| 项目名称 | 项目或 campaign 名称 |
| 博主名称 | KOL 展示名 |
| 博主主页链接 | YouTube / TikTok / Instagram 主页 |
| 平台 | 可为空，系统会自动识别 |
| 预计上线时间 | 可为空 |
| 监控优先级 | 低 / 中 / 高 / 紧急，或 LOW / MEDIUM / HIGH / URGENT |
| 提交人 | 团队提交人 |
| 飞书推送群 | 当前项目群的飞书机器人 webhook，可为空 |
| 备注 | 其他说明 |
| 监控状态 | 系统回写 |
| 账号信息 | 系统回写 |
| 最近检测时间 | 系统回写 |
| 失败原因 | 系统回写 |

## 快速启动

1. 安装依赖

```bash
npm install
```

2. 配置环境变量

```bash
cp .env.example .env
```

至少需要配置：

```env
DATABASE_URL="file:./dev.db"
FEISHU_APP_ID="cli_xxx"
FEISHU_APP_SECRET="xxx"
FEISHU_BITABLE_APP_TOKEN="bascn_xxx"
FEISHU_BITABLE_TABLE_ID="tblxxx"
FEISHU_DEFAULT_WEBHOOK="https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
YOUTUBE_API_KEY="xxx"
```

3. 初始化数据库

```bash
npm run prisma:generate
npm run prisma:migrate
```

4. 启动服务

```bash
npm run dev
```

打开 `http://localhost:3000` 使用后台页面。

## API

### 创建监控任务

```http
POST /api/tasks
Content-Type: application/json

{
  "projectName": "新品发布",
  "bloggerName": "Creator A",
  "bloggerHomeUrl": "https://www.youtube.com/@creator",
  "platform": "YouTube",
  "expectedLaunchAt": "2026-06-10T12:00:00+08:00",
  "priority": "HIGH",
  "submitter": "张三",
  "feishuPushGroup": "https://open.feishu.cn/open-apis/bot/v2/hook/xxx",
  "remark": "重点监控"
}
```

### 查询任务

```http
GET /api/tasks
GET /api/tasks?projectName=新品
```

### 人工操作

```http
POST /api/tasks/:id/pause
POST /api/tasks/:id/resume
POST /api/tasks/:id/live
DELETE /api/tasks/:id
GET /api/tasks/:id/logs
```

### 手动触发

```http
POST /api/sync/feishu
POST /api/sync/monitor
```

## 定时任务

通过 `.env` 配置：

```env
FEISHU_SYNC_CRON="*/2 * * * *"
MONITOR_CRON="*/5 * * * *"
```

默认每 2 分钟同步一次飞书新增记录，每 5 分钟检测一次监控任务。

## YouTube WebSub

系统提供 YouTube WebSub 回调入口：

```text
GET/POST /webhooks/youtube
```

部署到公网后，把 `.env` 中的 `YOUTUBE_WEBHOOK_CALLBACK_URL` 配成公网地址。订阅 channel feed 时使用：

```text
https://www.youtube.com/feeds/videos.xml?channel_id=<CHANNEL_ID>
```

当前代码已实现订阅发起、回调接收、内容去重、任务匹配和飞书推送。生产环境需要保证回调地址公网可访问，并定期续订 WebSub。

## 平台说明

- YouTube：优先 YouTube Data API；如果任务有 channel feed，会走 RSS/WebSub 能力。
- TikTok：官方 API 需要应用审核和授权范围，代码中保留了官方接口接入位；当前会用公开页面检测作为备用。
- Instagram：如果任务有 Graph API accountId，会走 Graph API；否则使用公开页面检测备用。

公开页面检测受平台反爬、登录态、地区和页面结构影响，建议生产环境优先完成官方 API 授权。

## 生产部署建议

- 数据库切换为 PostgreSQL，并把 `schema.prisma` 的 datasource provider 改成 `postgresql`。
- 把定时任务和 Web 服务拆成两个进程，避免检测任务阻塞 API。
- 给飞书 webhook 做加密或项目级配置表，不建议长期明文放在表格里。
- 给 `/api/*` 后台接口加登录鉴权。
- 为 YouTube WebSub 增加订阅续期任务。
- 对 TikTok / Instagram 公开页面检测加代理池、限速和失败重试。

## 飞书推送内容

每次检测到新内容后，会推送以下字段：

- 项目名称
- 平台
- 博主名称
- 内容标题
- 发布时间
- 内容链接
- 检测时间
- 提交人
- 当前状态
