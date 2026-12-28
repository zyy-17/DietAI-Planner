<div align="center">

# 🥗 DietAI-Planner — AI 智能膳食规划与营养管理平台

<p>
  <b>基于 Spring Boot 4（Java 25）+ Vue 3 + FastAPI 的全栈膳食规划与健康管理系统</b><br/>
  科学热量与营养评估 · 多轮流式 AI 饮食助手 · 三层食物库与组合食谱 · N 天食谱规划与广场审核 · 体重体脂追踪
</p>

<p>
  <img src="https://img.shields.io/badge/Java-25_LTS-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=flat-square&logo=spring-boot&logoColor=white" alt="Spring Boot 4.1.1" />
  <img src="https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3.5" />
  <img src="https://img.shields.io/badge/Element_Plus-2.8-409EFF?style=flat-square&logo=element&logoColor=white" alt="Element Plus 2.8" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL 8" />
  <img src="https://img.shields.io/badge/FastAPI-0.135+-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/LLM-API_%2F_Ollama-6366F1?style=flat-square" alt="LLM API / Ollama" />
</p>

<p>
  <a href="#-项目简介">项目简介</a> •
  <a href="#-系统架构">系统架构</a> •
  <a href="#-技术栈">技术栈</a> •
  <a href="#-功能模块">功能模块</a> •
  <a href="#-数据库设计">数据库设计</a> •
  <a href="#-api-接口">API 接口</a> •
  <a href="#-ai-饮食助手与营养算法详解">AI 与算法</a> •
  <a href="#-快速开始">快速开始</a>
</p>

</div>

---

## 📖 项目简介

**DietAI-Planner** 是一套面向日常饮食记录与减脂/增肌/维持目标的全栈智能膳食管理平台，打通 **「个人身体档案与目标推算 → 每日三餐/加餐记录与三层食物库 → 营养评估与 ECharts 可视化 → 多轮流式 AI 饮食助手 → N 天食谱生成、执行与广场审核 → 后台动态配置与 AI 日志治理」** 完整业务闭环。

### 核心特性
- 🤖 **上下文感知的流式 AI 饮食助手**：支持 OpenAI 兼容云端 API（DeepSeek / 豆包 / 通义千问 / 智谱 / Kimi）与本地 Ollama 双后端自动切换（失败自动降级），每次对话自动注入个人健康档案、忌口/疾病/用药、每日营养缺口、今日三餐、近 7 天饮食记录及近 90 天体重体脂趋势；支持 SSE 流式输出与首轮对话两段式自动命名（≤12 字）。
- 🧮 **科学营养计算与多因素推荐**：基于 Mifflin-St Jeor 公式计算 BMR 与 5 档活动系数 TDEE；支持按目标体重与达成日期推算每日热量缺口（安全夹取 TDEE 的 60%–130%，校验减脂/增肌方向冲突）；营养评估与食物推荐分别采用独立权重模型打分。
- 🍽️ **三层食物库与组合食谱**：内置 **47 条基础食材 + 24 道成品菜肴 = 71 条系统食物**（支持按份/个/杯换算及 Caffeine 缓存），同时支持用户物理隔离的私有自定义食物与多食材组合食谱（自动累加营养素）。
- 📋 **N 天食谱规划、执行追踪与广场审核**：支持手动新建或 AI 一键生成 N 天食谱、单条食物手选/AI 智能替换（AI 不可用时降级为算法排序）、`idle / active / paused / archived` 状态机执行打卡；发布到食谱广场需经管理员审核并保留审核历史，复用他人食谱保留原作者溯源且禁止二次发布。
- 📊 **体重体脂追踪与营养报告**：支持每日体重/体脂记录（同日覆盖并同步更新用户资料）、趋势折线图与目标进度计算，以及多维度历史记录、周/月/年统计与综合营养报告。
- ⚙️ **数据库驱动的动态管理后台**：提供 9 个管理页面，覆盖数据看板、用户与角色管理、食物审核、分类维护、饮食记录、营养标准、档案选项动态配置、食谱广场审核及 AI 生成日志异常标记。

---

## 🌍 解决的业务痛点

| 传统饮食记录痛点 | 本系统解决方案 |
| :--- | :--- |
| 通用热量表脱离个人体质、忌口与慢病情况 | 完整注入身高/体重/目标/忌口/疾病/用药与近期体重趋势，生成个性化建议与食物推荐 |
| 仅有基础生食材，外食与自制组合菜难以估算 | 构建「基础食材 + 成品菜肴估算库 + 私有自定义组合食谱」三层体系，支持常用单位换算 |
| AI 生成食谱与实际记录割裂，难以持续执行 | 打通 N 天食谱执行状态机、周期打卡、计划 vs 实际对比及一键应用到指定餐次 |
| 强依赖单一云端大模型，断网或无 Key 即不可用 | FastAPI 支持 OpenAI 兼容 API 与本地 Ollama 双模式切换，替换候选失败自动降级算法排序 |
| 后台选项与营养标准写死代码，维护成本高 | `profile_option` 与 `nutrition_standard` 全部落库动态配置，`ProfileOptionSeeder` 幂等初始化 |

---

## 🏗️ 系统架构

```mermaid
flowchart LR
    U["浏览器 (用户端 / 管理端)"] --> FE["Vue 3 + Vite 前端\n(开发端口 3000)"]
    FE -->|"/api/* & /avatars/*"| BE["Spring Boot 4.1.1 业务后端\n(Java 25, 端口 8080)"]
    FE -->|"/ai-api/* (代理重写 /api)"| AI["FastAPI AI 微服务\n(127.0.0.1:8000)"]
    BE -->|"Spring Data JPA / Caffeine"| DB[("MySQL 8.0\ndiet_ai_planner")]
    BE -->|"HTTP (超时 300s / 连接池)"| AI
    BE --> FS["本地上传目录\nuploads/avatars · meal-plan-covers"]
    AI --> LLM["OpenAI 兼容云端 API\n或本地 Ollama (11434)"]
```

---

## 🛠️ 技术栈

### 后端（根目录 `src/`）
| 技术 | 版本 | 说明 |
| :--- | :--- | :--- |
| Java | 25 LTS | 开发与运行环境 |
| Spring Boot | 4.1.1 | 核心应用框架（WebMVC / Security / Validation / Cache） |
| Spring Data JPA | — | 持久层 ORM 框架 |
| MySQL | 8.0 | 关系型数据库（`diet_ai_planner`，`utf8mb4`） |
| JJWT | 0.12.6 | 无状态 JWT 签发与校验（HS256，默认 24h） |
| Caffeine | — | 公共食物列表本地缓存（10 分钟，最大 500 条） |
| Apache HttpClient 5 | — | 连接池调用 Python AI 微服务 |
| Lombok | — | 简化实体与 DTO 代码 |

### 前端（`frontend/`）
| 技术 | 版本 | 说明 |
| :--- | :--- | :--- |
| Vue | 3.5.x | 组合式 API（`<script setup>`） |
| Vite | 5.4.x | 构建与开发代理 |
| Vue Router | 4.4.x | 路由与管理端角色守卫 |
| Pinia | 2.2.x | 用户状态管理 |
| Element Plus | 2.8.x | UI 组件库（`unplugin` 按需自动引入） |
| ECharts | 5.5.x | 营养趋势、热量与体重体脂图表 |
| Axios | 1.7.x | 统一拦截与 JWT 注入 |
| marked / DOMPurify | 18.0 / 3.4 | AI 回复 Markdown 渲染与 XSS 清洗 |
| Day.js | 1.11.x | 日期计算与格式化 |

### AI 服务（`ai-service/`）
| 技术 | 版本 | 说明 |
| :--- | :--- | :--- |
| FastAPI | 0.135+ | AI HTTP / SSE 流式服务（v5.1.0） |
| Uvicorn | 0.30.6+ | ASGI 服务器（默认监听 `127.0.0.1:8000`） |
| Pydantic | 2.12+ | 请求与响应结构校验 |
| HTTPX | 0.27+ | 异步调用云端大模型 OpenAI 兼容接口 |
| Ollama | 可选 | `LLM_BACKEND=ollama` 或无 `API_KEY` 自动兜底本地模型 |

---

## 🧩 功能模块

```text
👤 普通用户端（14 个页面）
   ├─ 今日饮食 (/today)
   │    ├─ 概览看板（热量/营养素摄入、目标、剩余与个性化问候）
   │    ├─ 分餐明细（早/午/晚/加餐记录、自定义食物快捷录入、删除）
   │    └─ AI 今日建议（结构化膳食推荐并一键应用到指定餐次）
   ├─ 历史记录与统计 (/records)
   │    └─ 当日/近 7 天/近 30 天/日期检索与周/月/年饮食统计图表
   ├─ 营养分析与身体追踪 (/nutrition)
   │    ├─ 今日营养 / 趋势 / 营养素明细 / 热量分布 / 目标达成 / 综合报告
   │    └─ 体重体脂管理（打卡记录、折线趋势、目标体重与期限推算）
   ├─ AI 饮食助手 (/chat)
   │    ├─ SSE 流式多轮对话（完整个人健康与饮食上下文注入）
   │    └─ 历史对话会话列表、自动标题生成与会话管理
   ├─ 食谱规划与广场 (/meal-plan, /meal-plan/square)
   │    ├─ 新建/AI 生成 N 天食谱、单条编辑、复制日食谱、手选/AI 食物替换
   │    ├─ 执行状态机（开始 / 暂停 / 恢复 / 提前结束）与计划 vs 实际打卡
   │    └─ 上传封面、提交审核发布、广场热门/最新浏览、收藏与溯源复用
   ├─ 食物库 (/foods)
   │    └─ 公共食材/成品菜肴浏览搜索、分类筛选、私有自定义食物与组合食谱
   └─ 个人中心与设置 (/profile, /settings)
        └─ 基本资料、身体数据、目标、偏好、忌口、活动水平、健康信息、头像、密码与偏好设置

👑 管理端 ADMIN（9 个页面，/admin/*）
   ├─ 数据看板 (/admin/dashboard)      — 全站核心指标与趋势图
   ├─ 用户管理 (/admin/users)          — 查询、启停、角色分配、重置密码、删除
   ├─ 食物管理 (/admin/foods)          — 系统食物 CRUD 与用户提交待审核队列
   ├─ 分类管理 (/admin/categories)     — 食品分类树维护
   ├─ 饮食记录 (/admin/diet-records)   — 全站饮食记录查询与删除
   ├─ 营养标准 (/admin/nutrition-standards) — 按性别/年龄段维护推荐标准
   ├─ 档案选项 (/admin/profile-options)     — 动态维护目标/活动/偏好/忌口/疾病选项
   ├─ 食谱审核 (/admin/meal-plans)     — 广场食谱审核通过/驳回/下架及审核历史
   └─ AI 日志 (/admin/ai-logs)         — 生成日志查询与异常标记
```

---

## 📁 项目结构

```text
DietAI-Planner/
├── src/
│   ├── main/java/com/zyyqq/
│   │   ├── DietAiPlannerApplication.java
│   │   ├── config/                   # SecurityConfig、WebMvcConfig、Caffeine 等配置
│   │   ├── controller/               # 用户端 REST Controller + admin/ 9 个管理端 Controller
│   │   ├── dto/                      # request/ 与 response/ 数据传输对象
│   │   ├── entity/                   # 16 个 JPA 实体
│   │   ├── exception/                # 全局异常处理
│   │   ├── repository/               # Spring Data JPA Repository
│   │   ├── security/                 # JwtAuthenticationFilter 与 JWT 工具
│   │   └── service/                  # 营养评估、食物评分、食谱执行、AI 代理等服务
│   ├── main/resources/
│   │   ├── application.yml           # 后端主配置
│   │   └── db/init.sql               # 完整 16 表建库与初始数据脚本
│   └── test/java/com/zyyqq/          # Spring Boot 测试入口
├── frontend/
│   ├── package.json
│   ├── vite.config.js                # 端口 3000 与 /api、/avatars、/ai-api 代理
│   └── src/
│       ├── components/               # FoodQuantity.vue、RecipeSheet.vue
│       ├── layouts/                  # MainLayout.vue、AdminLayout.vue
│       ├── router/                   # 路由表与管理员权限守卫
│       ├── stores/                   # Pinia 用户状态
│       ├── utils/                    # api.js、foodUnits.js
│       └── views/                    # 14 个用户端页面 + admin/ 9 个管理端页面
├── ai-service/
│   ├── main.py                       # FastAPI 入口（127.0.0.1:8000）
│   ├── requirements.txt
│   ├── .env.example                  # LLM 后端与服务环境变量模板
│   ├── api/                          # chat、diet_plan、health、meal_plan 路由
│   ├── config/                       # settings.py
│   ├── model/                        # Pydantic 请求/响应模型
│   ├── prompt/                       # 系统提示词模板
│   └── service/                      # chat、diet_plan、meal_plan、llm 后端路由服务
├── pom.xml                           # Maven 构建（Spring Boot 4.1.1, Java 25）
└── mvnw / mvnw.cmd                   # Maven Wrapper
```

---

## 🗄️ 数据库设计

数据库名：`diet_ai_planner`（`utf8mb4` / `utf8mb4_unicode_ci`），共 **16 张表**（脚本：`src/main/resources/db/init.sql`）。DDL 通过逻辑关联字段与索引/唯一键维护关系，未声明物理 `FOREIGN KEY` 约束。

```mermaid
erDiagram
    user ||--o{ diet_record : "记录"
    user ||--o{ weight_record : "体重体脂(同日唯一)"
    user ||--o{ user_custom_food : "自定义食物/食谱"
    user_custom_food ||--o{ user_custom_food_item : "组合明细"
    food_category ||--o{ food : "分类"
    food ||--o{ user_custom_food_item : "引用食材"
    user ||--o{ ai_chat_session : "对话会话"
    ai_chat_session ||--o{ ai_chat_message : "会话消息"
    user ||--o{ ai_generation_log : "AI 日志"
    user ||--o{ meal_plan : "创建/复用食谱"
    meal_plan ||--o{ meal_plan_item : "逐天明细"
    meal_plan ||--o{ meal_plan_review : "审核历史"
    user ||--o{ meal_plan_favorite : "收藏"
    meal_plan ||--o{ meal_plan_favorite : "被收藏"
```

| 分类 | 数据表 | 说明 |
| :--- | :--- | :--- |
| 用户与健康 | `user`、`weight_record`、`profile_option` | 账户与身体/目标/设置字段、每日体重体脂（`UK(user_id, record_date)`）、动态档案字典（30 条默认选项） |
| 食物与饮食 | `food_category`、`food`、`user_custom_food`、`user_custom_food_item`、`diet_record` | 11 个分类、71 条系统食物（47 基础食材 + 24 成品菜肴）、私有自定义与组合食谱、三餐/加餐记录 |
| 营养标准 | `nutrition_standard` | 按性别/年龄段维护的 6 条默认推荐热量与三大营养素标准 |
| 食谱与广场 | `meal_plan`、`meal_plan_item`、`meal_plan_review`、`meal_plan_favorite` | N 天食谱（含 `source_plan_id` / `origin` 溯源）、逐天条目、审核流水、收藏（`UK(user_id, plan_id)`） |
| AI 与审计 | `ai_chat_session`、`ai_chat_message`、`ai_generation_log` | 多轮会话与消息（含 `context_snapshot`）、AI 生成日志与异常标记 |

---

## 🔌 API 接口

### 1. Spring Boot 业务后端（`http://localhost:8080`）

| 分组 | 方法与路径 | 权限 | 说明 |
| :--- | :--- | :--- | :--- |
| 认证 | `POST /api/auth/register` · `POST /api/auth/login` | 公开 | 注册 / 登录签发 JWT（校验角色） |
| 公共食物 | `GET /api/foods` · `/{id}` · `/search`、`GET /api/categories` · `/{parentId}/sub` | 公开 | 系统食物库与启用分类查询 |
| 个人与设置 | `GET /api/user/greeting` · `/profile` · `/settings` · `/options`、`PUT /profile` · `/settings` · `/password`、`POST /avatar` | 已登录 | 资料、偏好、改密、头像上传（≤2MB）、档案选项下发 |
| 体重与目标 | `GET /api/user/weight/records` · `/trend` · `/goal`、`POST /api/user/weight`、`PUT /goal`、`DELETE /{id}` | 已登录 | 体重体脂记录、趋势分析与身体目标设定 |
| 今日饮食 | `GET /api/diet/today` · `/today/records` · `/records` · `/records/week` · `/records/month` · `/stats` | 已登录 | 饮食概览、历史检索与周/月/年统计 |
| 饮食操作 | `POST /api/diet/today/add` · `/add-batch` · `/add-custom` · `/apply-suggestion`、`PUT /today/target`、`DELETE /record/{id}` | 已登录 | 录入饮食、应用 AI 建议、自定义目标 |
| 私有食物库 | `GET /api/foods/all` · `/my` · `/my/recipe/{id}/items`、`POST/PUT/DELETE /my`、`POST /my/recipe` | 已登录 | 自定义食物与组合食谱 CRUD |
| 推荐与分析 | `GET /api/recommendation/foods`、`GET /api/nutrition/analysis` · `/evaluate` · `/nutrients` · `/calorie` · `/goal` · `/report` | 已登录 | 个性化推荐与多维度营养评估报告 |
| 食谱规划 | `POST /api/meal-plan` · `/generate`、`GET /api/meal-plan` · `/list` · `/current` · `/favorites` · `/{id}` · `/{id}/execution` · `/{id}/reviews`、`PUT/DELETE /{id}` | 已登录 | 食谱 CRUD、AI 生成 N 天计划与执行进度 |
| 食谱执行 | `POST /api/meal-plan/{id}/apply` · `/pause` · `/resume` · `/finish` · `/copy-day` · `/items` · `/cover`、`PUT/DELETE /{planId}/item/{itemId}`、`GET /candidates` · `/alternatives` | 已登录 | 状态机控制、条目编辑与手选/AI 替换 |
| 食谱广场 | `POST /api/meal-plan/{id}/publish` · `/unpublish`、`GET /square` · `/square/{id}`、`POST/DELETE /square/{id}/favorite`、`POST /square/{id}/copy` | 已登录 | 提交审核、广场检索、收藏与溯源复用 |
| AI 对话 | `GET /api/chat/sessions` · `/{sessionId}/messages`、`POST /send` · `/sessions`、`DELETE /sessions/{sessionId}` | 已登录 | 多轮对话与会话管理 |
| 管理端 | `/api/admin/stats/*`、`/users/*`、`/foods/*`、`/categories/*`、`/diet-records/*`、`/nutrition-standards/*`、`/profile-options/*`、`/meal-plans/*`、`/ai-logs/*` | `ROLE_ADMIN` | 全站看板、用户/食物/分类/记录/标准/选项/食谱审核/AI 日志管理 |

### 2. Python FastAPI AI 服务（`http://127.0.0.1:8000`）

| 方法与路径 | 说明 |
| :--- | :--- |
| `GET /api/health` | 健康检查（返回运行状态、当前后端 `api`/`ollama` 与模型） |
| `POST /api/chat` · `POST /api/chat/history` | 单轮 / 多轮非流式对话 |
| `POST /api/chat/stream` · `POST /api/chat/history/stream` | 单轮 / 多轮 SSE 流式对话 |
| `POST /api/chat/title` | 为首轮对话生成 ≤12 字标题 |
| `POST /api/diet-plan` · `POST /api/diet-plan/structured` | 膳食规划与结构化建议 |
| `POST /api/meal-plan/generate` · `POST /api/meal-plan/replace` | AI 生成 N 天膳食计划 / 食物替换候选 |

---

## 🤖 AI 饮食助手与营养算法详解

- **双后端 LLM 路由（`LLM_BACKEND=auto|api|ollama`）**：配置 `API_KEY` 时优先调用 OpenAI 兼容云端接口（默认 `https://api.deepseek.com/v1` / `deepseek-chat`）；未配置时自动探测本地 Ollama（`http://localhost:11434`，优先 `qwen2.5:7b` 等模型）。食谱替换候选在 AI 不可用时自动降级为算法排序。
- **营养目标计算优先级**：
  1. 用户手动目标；
  2. 目标体重与达成期限推算（Mifflin-St Jeor BMR × 活动系数 `[1.2, 1.375, 1.55, 1.725, 1.9]` 得到 TDEE；按 `1 kg ≈ 7700 kcal` 计算每日缺口，无期限时按每周 `0.5 kg` 倒推，安全夹取在 TDEE 的 **`60%–130%`** 之间，并校验减脂/增肌方向不冲突）；
  3. 固定系数（减脂 `0.8` / 维持 `1.0` / 增肌 `1.15`）。
- **两套独立评分权重**：
  - **营养评估评分（`NutritionEvaluationService`）**：热量 **30%** + 蛋白质 **30%** + 碳水 **20%** + 脂肪 **20%**（推荐供能比：碳水 50% / 蛋白质 20% / 脂肪 30%）。
  - **食物推荐评分（`FoodScoreCalculator`）**：热量匹配 **40%** + 蛋白匹配 **30%** + 饮食偏好 **15%** + 饮食目标 **15%**。

---

## 🚀 快速开始

### 1. 环境要求
- JDK **25** · Maven（自带 Wrapper）· MySQL **8.0+**
- Node.js **18+** / npm · Python **3.11+**（可选本地 Ollama）

### 2. 初始化数据库
```bash
mysql -u root -p < src/main/resources/db/init.sql
```
随后按需更新 `src/main/resources/application.yml` 中的 `spring.datasource`、`jwt.secret`（切勿将真实密码或密钥提交至仓库）。

### 3. 启动三个服务
```bash
# 1) 启动 Python AI 服务（127.0.0.1:8000）
cd ai-service
pip install -r requirements.txt
cp .env.example .env    # 填写 API_KEY 或设置 LLM_BACKEND=ollama
python main.py

# 2) 新终端启动 Spring Boot 后端（localhost:8080）
./mvnw spring-boot:run  # Windows: .\mvnw.cmd spring-boot:run

# 3) 新终端启动前端开发服务（localhost:3000）
cd frontend
npm install
npm run dev
```

启动后访问 `http://localhost:3000`（AI 健康检查：`http://127.0.0.1:8000/api/health`）。

### 4. 测试与构建
```bash
# 后端测试与打包
./mvnw test
./mvnw clean package

# 前端生产构建
cd frontend && npm run build
```

---

## 🛡️ 安全与默认账号说明

- **初始管理员**：`init.sql` 内置初始管理员账号 `admin`；首次公网或团队部署前请务必修改默认口令并替换 `jwt.secret`。
- **认证与鉴权**：采用无状态 JWT（HS256，24h），`/api/admin/**` 强制要求 `ROLE_ADMIN`；仅 `ai-service` 默认监听 `127.0.0.1:8000`（无内置鉴权，仅建议由 Java 后端或本地代理调用）；前端通过 `marked` + `DOMPurify` 过滤 AI 输出防止 XSS。
- **密码编码提醒**：当前 `SecurityConfig.passwordEncoder()` 为教学演示模式使用明文存储并兼容历史 BCrypt（`$2a$`/`$2b$`/`$2y$`）校验，**生产环境部署前请务必切换为标准 `BCryptPasswordEncoder`**。
- **配置与密钥隔离**：`.env`、本地上传目录 `uploads/` 等已由 `.gitignore` 忽略，请勿提交真实 API Key 或个人隐私数据。

---

## 🤝 参与贡献

欢迎提交 Issue 与 Pull Request：
1. Fork 本仓库
2. 创建特性分支（`git checkout -b feat/your-feature`）
3. 提交更改（`git commit -m "feat:描述你的改动"`）
4. 推送分支并发起 Pull Request

## 📄 开源说明

本项目仅供学习与交流使用。如需在生产环境部署，请务必启用标准 BCrypt 密码哈希、替换默认密钥与口令，并注意饮食与健康数据的隐私保护。
