# 智能招聘管理系统（招聘 Agent）

使用 FastAPI、LangGraph 和 Vue 3 实现候选人管理、简历解析、岗位匹配与面试协商。项目包含 Python 后端与 TypeScript 前端。

## 主要功能

- **简历解析**：提取 PDF 文本，结合 PaddleOCR 和视觉模型处理扫描简历，通过结构化输出提取候选人字段。
- **岗位管理与评分**：管理部门、员工、招聘岗位和候选人，结合岗位要求生成评分与分析。
- **招聘 Agent**：封装候选人评分、查询面试官空闲时间、发送邀约、确认预约、拒绝面试及时间查询等工具。
- **邮件与日历**：通过 IMAP 接收邮件回复，通过 SMTP 发送邮件，接入钉钉授权和日历接口，支持邀约与改期流程。
- **状态保存**：使用 PostgreSQL 保存业务数据和 Agent 检查点，Redis 用于缓存、状态和并发控制。

## 目录与技术栈

| 目录 | 内容 |
| --- | --- |
| [backend/agents](backend/agents) | LangChain / LangGraph 智能体、提示词和工具 |
| [backend/routers](backend/routers) | FastAPI 接口 |
| [backend/core](backend/core) | OCR、PDF、邮件、认证与钉钉集成 |
| [backend/models](backend/models) | SQLAlchemy 数据模型 |
| [backend/alembic](backend/alembic) | 数据库迁移 |
| [frontend/src](frontend/src) | Vue 3、TypeScript、Element Plus、Pinia 与 ECharts |

## 配置后端

需要 Python 3.13、uv、PostgreSQL、Redis，以及可用的邮箱授权码、阿里云百炼 API Key、PaddleOCR Token 和钉钉应用。

```powershell
cd backend
uv sync --locked
Copy-Item .env.example .env
```

填写 `.env` 中的数据库、Redis、模型、邮箱和钉钉配置。设置类会自动加载后端目录下的 `.env`。先在 PostgreSQL 中创建业务数据库 `hr_system` 和 Agent 数据库 `hr_system_agent`，名称应与配置一致：

```sql
CREATE DATABASE hr_system;
CREATE DATABASE hr_system_agent;
```

迁移业务表、初始化示例部门和账号，再启动服务：

```powershell
uv run alembic upgrade head
$env:HR_DEMO_PASSWORD = "replace-with-your-local-demo-password"
uv run python init_data.py
uv run uvicorn main:app --host 127.0.0.1 --port 8000
```

示例账号包括 `Boss`、`hr` 等，密码由上面的 `HR_DEMO_PASSWORD` 指定。示例邮箱均为 `example.com` 地址。启动后端时会连接配置的邮箱并轮询邮件；本地验证请使用专用测试邮箱。

钉钉授权需要为 `BACKEND_BASE_URL` 配置可访问的回调地址，并在钉钉应用中配置相应权限。接口文档默认位于 `http://127.0.0.1:8000/docs`。

## 启动前端

需要 Node.js `^20.19.0` 或 `>=22.12.0`。在另一个 PowerShell 窗口执行：

```powershell
cd frontend
Copy-Item .env.example .env.local
npm ci
npm run dev
```

`VITE_API_BASE_URL` 默认指向 `http://127.0.0.1:8000`，页面地址以 Vite 启动日志为准。构建命令为 `npm run build`，类型检查命令为 `npm run type-check`。

## 源码与资料

本仓库根据提供的 `【知了课堂】智能招聘资料.zip` 中 `hr-backend` 与 `hr-frontend-src` 整理导入，保留代码中的课程标识和第三方依赖信息。其他课程示例、课程文档、软件安装包、虚拟环境、候选人 PDF、日志及真实凭据不纳入仓库。
