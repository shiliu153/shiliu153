# 你好，我是陈富 👋

**重庆邮电大学 · 自动化 · 2024 级** ｜ C / C++ / Python ｜ 后端与 AI 应用

---

## 精选项目

### 1 · 好巧（HeyChance）— 交友 App（已上线）

滑卡配对、实时聊天、动态广场，外加一个会记住你的 AI 搭子。

**在线体验**：<https://chat.shiliu153.cn>

- **发现与配对**：手机号邀请制登录，填资料、兴趣标签与择偶偏好；滑卡推荐、互相喜欢即配对、收到的喜欢、访客记录（可隐身）
- **实时聊天**：文字 / 图片 / 语音 / 表情贴纸，已读回执、撤回、消息搜索定位、在线状态；消息走自建的 C++20 长连接服务
- **广场与治理**：发动态、点赞、楼中楼评论；举报、拉黑、两级封禁与运营审核台
- **AI 搭子**：住在会话列表里的聊天搭子——记得近几轮、会话摘要和长期记忆；回答产品问题会给可核对的帮助依据；能算日期间隔；遇到危机与试探固定回应、不调用模型
- **工程规模**：77 条 API 路径 / 94 个接口操作、37 道工程门禁；前后端、App 与 IM 全覆盖测试

→ [shiliu153/chatapp](https://github.com/shiliu153/chatapp)

### 2 · TC264 智能车 — 2026 疯狂电路赛道

英飞凌 TC264 双无刷电机智能车，**10,019 行自研 C**，另有 PyQt5 上位机实时可视化。

- **识别与循迹**：16 路灰度阵列，识别 30 种电路元素（含分叉 / 转弯变体）并做循迹决策
- **电机控制**：双无刷电机，CPU1 独享 10kHz FOC 控制中断，CPU0 负责显示、按键与遥测
- **无线遥测与在线调参**：UART-WiFi 上报遥测帧，可在线改参并写入 Flash；发送从阻塞 **608µs** 降到 **<5µs**

→ [shiliu153/TC264-public](https://github.com/shiliu153/TC264-public)

### 3 · 学习通作业中心 — 自托管待办聚合

登录一次，自动汇总全部课程的未交作业与待参加考试，按 72h / 24h / 3h 分级提醒，附一个能点开看题目的网页面板。

- 双来源（学习通 + 雨课堂）合并到同一看板，支持多用户、每人独立采集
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
