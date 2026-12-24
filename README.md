# 你好，我是陈富 👋

**重庆邮电大学 · 自动化 · 2024 级** ｜ C / C++ / Python ｜ 后端与 AI 应用

---

## 精选项目

### 1 · 好巧（HeyChance）— 全栈社交应用（已上线）

Flutter 客户端 + Vue 3 网页端 + Django 5.2 业务后端 + 自建 C++20 长连接服务（imserver）：三个进程、两个数据库、一套契约。

**在线体验**：<https://chat.shiliu153.cn>

- **AI 搭子 Agent**：LangGraph `StateGraph` 编排每轮对话，LangChain（`ChatOpenAI`、`StructuredTool`、`QdrantVectorStore`）接入模型、工具与向量检索；近轮上下文 / 会话摘要 / Qdrant 长期记忆三层记忆，开关与删除递增 `memory_revision`，读取前、出站前与返回后各复查一次
- **可引用的产品帮助（RAG）**：帮助文章按发布版本切片，TEI bge-m3 向量写入 Qdrant；模型只返回片段编号，由后端校验并拼出「依据《标题》· 小节」；46 题固定评测集分调参集与留出集，留出集 Recall@3 **12/12**、拒答 **12/12** 后放行
- **工具与安全**：只认原生 `tool_calls`，网关校验工具登记、Schema 与用户意图后执行 `date_diff`，每轮至多一次；危机与试探命中固定文案、不调用模型，输出侧过滤自曝特征、链接与联系方式
- **工程规模**：77 条 API 路径 / 94 个接口操作、37 道工程门禁；响应路径零第三方调用，跨系统副作用经 `transaction.on_commit` 交给 Celery

→ [shiliu153/chatapp](https://github.com/shiliu153/chatapp)

### 2 · TC264 智能车 — 2026 疯狂电路赛道

英飞凌 TC264 双无刷电机智能车，**10,019 行自研 C**，另有 PyQt5 上位机实时可视化。

- **30 种电路元素识别**：16 路灰度阵列 + 分叉/转弯变体判定
- **双核 10kHz FOC**：CPU1 独享控制中断，ISR 代码与数据置于 scratchpad RAM 保最坏执行时间
- 遥测发送从阻塞 **608µs** 降到 **<5µs**（主循环占用 30% → 0.3%），靠 256 字节软件 FIFO + TX 中断 + RTS 反压

→ [shiliu153/TC264-public](https://github.com/shiliu153/TC264-public)

### 3 · 学习通作业中心 — 自托管待办聚合

登录一次，自动汇总全部课程的未交作业与待参加考试，按 72h / 24h / 3h 分级提醒，附一个能点开看题目的网页面板。

- 双来源（学习通 + 雨课堂）合并到同一看板，支持多用户与每人独立采集
- 多渠道推送：企业微信 / 钉钉 / Server 酱 / PushPlus / Webhook / SMTP
- 纯 Python 内核 + FastAPI 面板，38 个内核单测 + 7 个多用户接口测试

→ [shiliu153/chaoxing-homework-hub](https://github.com/shiliu153/chaoxing-homework-hub)

### 4 · DSH MCP 管理器

DeepSeek Harness 的 MCP 服务器管理插件：从粘贴的地址安装、探测、启停、改配置、轮换凭据，并接入官方 MCP Registry 搜索与安装。

- 写入走官方 `dsh-mcp-client` 契约，经加载器 + 字段规则 + 密钥扫描 + 重名四重校验后才落盘
- 296 个测试，`lib/` 零外部依赖，命令行与面板共用同一套引擎

→ [shiliu153/dsh-mcp-manager](https://github.com/shiliu153/dsh-mcp-manager)

---

## 技术栈

`C` `C++20` `Python` `Dart` `SQL`
`Django` `DRF` `Flutter` `Vue 3`
`LangGraph` `LangChain` `Qdrant` `TEI bge-m3`
`MySQL` `Redis` `Celery` `Linux` `Nginx` `Docker`
嵌入式：`AURIX TC264` `FOC / SVPWM` `PID`

## 找到我

- 个人站点：<https://shiliu153.me>
- 邮箱：2015747655@qq.com
