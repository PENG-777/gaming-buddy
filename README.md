# 一起开黑吧 · 陪玩平台

一个面向游戏玩家与陪玩师的在线陪玩预约平台，提供陪玩师浏览、筛选、预约下单、钱包优惠券、评价投诉、私聊客服，以及用户端和管理端 AI 助手。

## 功能

### 用户端

- 首页轮播、热门游戏与平台数据展示
- 按游戏、服务类型、段位和价格查找陪玩师
- 查看陪玩师资料、服务项目、标签、评分与评价
- 创建预约订单，查看订单与订单详情
- 钱包余额、充值/消费/退款流水和优惠券
- 关注陪玩师、历史评价、站内私聊和官方客服
- 公告、帮助中心、意见反馈和投诉
- AI 助手支持陪玩推荐、订单/优惠券/余额查询和平台规则问答

### 管理端

- 用户、角色、菜单和权限管理
- 游戏分类、服务项目、陪玩师和首页轮播图管理
- 订单、评价、投诉、礼物、打赏、关注和钱包流水管理
- 优惠券、公告、FAQ、反馈和客服消息管理
- 经营数据看板、订单趋势、陪玩师排行、投诉统计和用户增长分析
- AI 经营分析助手支持预置指标查询和只读 SQL 查询

## 技术栈

- 前端：Vue 3、Vite 7、Vue Router、Pinia、Tailwind CSS 4、ECharts、WangEditor
- 后端：FastAPI、Uvicorn、Pydantic Settings、SQLAlchemy、PyMySQL
- 数据库：MySQL 8
- 认证：JWT
- AI：LangChain、LangGraph、LangGraph Supervisor、DeepSeek

## 项目结构

~~~text
gaming-buddy/
├── fastapi/                 # FastAPI 后端，默认 8080 端口
│   ├── main.py              # 应用入口
│   ├── core/                # 配置、数据库和异常处理
│   ├── models/              # ORM 模型
│   ├── schemas/             # 请求与响应模型
│   ├── routers/             # 业务路由
│   └── requirements.txt     # Python 依赖
├── vue/                     # Vue 3 前端，默认 90 端口
│   ├── src/views/           # 用户端与管理端页面
│   ├── src/api/             # API 请求封装
│   ├── vite.config.js       # 开发服务器和后端代理
│   └── package.json         # Node 依赖与脚本
├── Ollama/                  # AI/模型相关资源
├── gaming-buddy.sql         # MySQL 表结构与示例数据
└── .gitignore
~~~

## 环境要求

- Python 3.11+
- Node.js 20+
- MySQL 8.0+
- DeepSeek API Key（启用 AI 助手时需要）

## 快速开始

### 初始化数据库

~~~sql
CREATE DATABASE 'gaming-buddy'
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
~~~

~~~bash
mysql -u root -p gaming-buddy < gaming-buddy.sql
~~~

也可以用 Navicat 或 MySQL Workbench 导入 gaming-buddy.sql。

### 配置后端

在 fastapi/ 下创建 .env 文件。配置字段由 fastapi/core/config.py 读取。

~~~dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=请填写数据库密码
DB_NAME=gaming-buddy
TOKEN_HEADER=Authorization
TOKEN_SECRET=请替换为随机长字符串
TOKEN_EXPIRE_MINUTES=1440
DOCS_ENABLED=true
PROFILE=./file
DEEPSEEK_API_KEY=请填写你的 API Key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat
~~~

请勿提交 .env、数据库密码或 API Key。

### 启动后端

~~~bash
cd fastapi
py -3.11 -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python main.py
~~~

后端默认监听 0.0.0.0:8080。也可以使用 uvicorn main:app --host 0.0.0.0 --port 8080 --reload 启动。

### 启动前端

~~~bash
cd vue
npm install
npm run dev
~~~

前端默认运行在 http://localhost:90，并将 /base 请求代理到 http://localhost:8080。

## 常用地址

| 地址 | 用途 |
| --- | --- |
| http://localhost:90 | Vue 前端 |
| http://localhost:8080 | FastAPI 后端 |
| http://localhost:8080/docs | Swagger UI |
| http://localhost:8080/redoc | ReDoc |
| http://localhost:8080/profile/ | 上传文件静态资源 |

当 DOCS_ENABLED=true 时，Swagger、ReDoc 和 OpenAPI 描述可用。

## 常用命令

在 vue/ 目录执行：

~~~bash
npm run dev
npm run build
npm run preview
~~~

后端路由集中注册在 fastapi/routers/__init__.py，包含认证、用户、权限、游戏、服务、陪玩师、钱包、优惠券、订单、评价、投诉、聊天、客服、文件上传和 AI 助手等模块。

## 数据与安全

- gaming-buddy.sql 提供本地开发所需的表结构和示例数据。
- 运行时上传文件通常保存在 fastapi/file/，该目录已被 Git 忽略。
- 生产环境应修改演示账号密码，使用强随机 JWT 密钥，并关闭 DOCS_ENABLED。
- 生产环境应收紧 CORS 到实际前端域名，并补充限流、上传校验、支付渠道和敏感操作审计。
- AI Key、数据库密码和其他密钥只放在后端环境变量中。

## 免责声明

本项目用于学习、演示和二次开发。部署到生产环境前，请根据实际业务补充实名认证、内容审核、支付合规、隐私保护、未成年人保护和平台运营规则。

## License

仓库当前未提供明确的开源许可证。若计划公开分发、商用或接受外部贡献，请先补充 LICENSE 并明确版权与使用范围。
