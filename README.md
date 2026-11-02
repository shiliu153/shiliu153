# 你好，我是陈富 👋

**重庆邮电大学 · 自动化 · 2024 级** ｜ C / C++ / Python ｜ 嵌入式与全栈

> 做东西的习惯：先定约束，再写代码。能测的地方不靠手点，能查的数字不写估计值。

---

## 精选项目

### 1 · chat_app — 全栈交友应用（已上线）

Flutter 客户端 + Django 后端 + Vue 网页端，业务链路从短信登录、滑卡配对、IM 聊天一直走到内容审核台。

**在线体验**：<https://chat.shiliu153.cn>

- **45** 个 REST 接口、**640** 个后端用例、**431** 个 Flutter 用例、**403** 个网页端用例
- 响应路径零第三方调用：所有跨系统副作用经 `transaction.on_commit` 交给 Celery
- 统一错误契约 `{code, message, request_id}`；接口文档与路由由 `ApiDocsCoverageTests` 双向比对，改接口忘改文档会红

→ [shiliu153/chatapp](https://github.com/shiliu153/chatapp)

### 2 · TC264 智能车 — 2026 疯狂电路赛道

英飞凌 TC264 双无刷电机智能车，**10,019 行自研 C**，另有 PyQt5 上位机实时可视化。

- **30 种电路元素识别**：16 路灰度阵列 + 分叉/转弯变体判定
- **双核 10kHz FOC**：CPU1 独享控制中断，ISR 代码与数据置于 scratchpad RAM 保最坏执行时间
- 遥测发送从阻塞 **608µs** 降到 **<5µs**（主循环占用 30% → 0.3%），靠 256 字节软件 FIFO + TX 中断 + RTS 反压

→ [shiliu153/TC264-public](https://github.com/shiliu153/TC264-public)

### 3 · CYT2BL3 摄像头循迹小车

180×120 灰度、**4,129 行自研 C**，从图像到执行机构的完整链路。

- 八邻域边界追踪 + 单边冻结 + 逐行扫描兜底，边界断裂时仍能输出连续中线
- 大津法动态阈值按「降采样 2 / 每 6 帧」更新，避免阈值抖动传进控制环
- 转向 PID 的 D 项取 IMU 角速度而非误差差分——视觉误差的差分会把噪声放大

→ [shiliu153/CYT2BL3-public](https://github.com/shiliu153/CYT2BL3-public)

### 4 · 学习通作业中心 — 自托管待办聚合

登录一次，自动汇总全部课程的未交作业与待参加考试，按 72h / 24h / 3h 分级提醒，附一个能点开看题目的网页面板。

- 双来源（学习通 + 雨课堂）合并到同一看板
- 多渠道推送：企业微信 / 钉钉 / Server 酱 / PushPlus / Webhook / SMTP
- 纯 Python 内核 + FastAPI 面板，23 个单测覆盖解析与提醒决策

→ [shiliu153/chaoxing-homework-hub](https://github.com/shiliu153/chaoxing-homework-hub)

### 5 · DSH MCP 管理器

DeepSeek Harness 的 MCP 服务器管理插件：从粘贴的地址安装、探测、启停、改配置、轮换凭据。

- 写入走官方 `dsh-mcp-client` 契约，经加载器 + 字段规则 + 密钥扫描 + 重名四重校验后才落盘
- 296 个测试，`lib/` 零外部依赖，命令行与面板共用同一套引擎

→ [shiliu153/dsh-mcp-manager](https://github.com/shiliu153/dsh-mcp-manager)

---

## 技术栈

`C` `C++` `Python` `Dart` `SQL`
`Django` `DRF` `Flutter` `Vue 3`
`MySQL` `Redis` `Celery` `Linux` `Nginx` `Docker`
嵌入式：`AURIX TC264` `TRAVEO CYT2BL3` `FOC / SVPWM` `PID`

## 找到我

- 个人站点：<https://shiliu153.me>
- 邮箱：2015747655@qq.com
