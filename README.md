<div align="center">

<h1>陈明欢 · chenminghuan-cn</h1>

<p><b>Agent 工程（Harness · 多端运行时 · 评测闭环） · AI 产品 0→1</b><br>
产品出身，以 AI Coding 驱动研发交付 —— 独立主导需求拆解、架构取舍、评测验收与线上排障。</p>

<p><sub><i>Product manager turned Agent engineer. I built pi-cloud solo across Web cloud sandboxes (Kubernetes) and a cross-platform Electron desktop client (macOS/Windows) with dual-track hot/in-place self-updates. Credentials never enter the runtime, risky actions (including fund transfers) are refused at the API layer, and production quality is governed by an L0–L3 eval warehouse, dual-engine diagnostics, overlay-mounted sandbox verification, and a 170-case regression bank. Before that, I designed the BI, attribution and live-streaming systems of a game publisher.</i></sub></p>

<p>
  <a href="mailto:me@chenminghuan.com"><img src="https://img.shields.io/badge/me@chenminghuan.com-1664FF?logo=gmail&logoColor=white" alt="email"></a>
  <a href="https://chenminghuan.com"><img src="https://img.shields.io/badge/blog-chenminghuan.com-4f46e5" alt="blog"></a>
  <img src="https://img.shields.io/badge/武汉-555" alt="location">
</p>

</div>

## 我擅长的事

- **Agent Harness 与多端运行时**：Web 侧每人一个隔离 K8s 云沙箱，按“申请 → 运行 → 空闲回收 → 自动唤醒”管理生命周期，Operator 式唯一调和器驱动状态；桌面侧补齐 Electron 跨端客户端（macOS arm64/x64 & Windows x64 纯本地工作区 + Runtime/Shell 双轨热更）；凭据零进沙箱，所有工具调用经网关按技能逐个鉴权。见 [pi-cloud](https://github.com/chenminghuan-cn/pi-cloud)
- **Agent 评测数仓与闭环治理**：按 L0–L3 四档保真度建 `dim→dwd→dws/ads` 评估数仓与独立评估微应用，双引擎线上诊断近 3 周覆盖 7,137 会话 / 1.1 万轮 / 9 万+ 工具调用；问题台账 267 条 → 只读覆盖层隔离沙箱模拟验收 → 闭环上线 76 条，沉淀 170 道长期回归题。技能配对 A/B 评测将客服请求从 24～90 次降到约 2.6 次，token 从约 20.8 万降到约 8.5 万
- **把 AI 用进真实业务**：做过游戏发行的 [BI](https://github.com/chenminghuan-cn/bi-platform)、[创意中台](https://github.com/chenminghuan-cn/creative-hub)、[直播中台](https://github.com/chenminghuan-cn/live-ops-hub) 的产品经理；转工程后独立交付[付费预测回传](https://github.com/chenminghuan-cn/sps-postback)（纯 numpy 推理 AUC 0.807）、[人和 Agent 都能问数的数仓](https://github.com/chenminghuan-cn/keeper)、[抖音自动化平台](https://github.com/chenminghuan-cn/opspanda)与[投放资金风控](https://github.com/chenminghuan-cn/ad-monitor)。从需求收敛到上线运维，一个人走完

## 主力项目：pi-cloud

<a href="https://github.com/chenminghuan-cn/pi-cloud"><img src="https://raw.githubusercontent.com/chenminghuan-cn/pi-cloud/main/assets/banner.svg" alt="pi-cloud" width="100%"></a>

### [pi-cloud](https://github.com/chenminghuan-cn/pi-cloud) · 多端企业级 AI 工作站（Web 云沙箱 + macOS / Windows 桌面端）
`TypeScript` `Node` `React` `Electron` `Kubernetes` `PostgreSQL` · 闭源，仓库里是介绍文档

把 coding agent 搬到云上，给团队里每个人一台自己的沙箱。团队里大部分人（运营、分析、策划）不会装 Agent，也没有模型 key。在 pi-cloud 里，他们打开网页登录，就有一台环境装好的云端机器：左边和 Agent 对话，右边是终端、文件和完整的 Chrome，Agent 和人用的是同一台机器。

平时的用法：让它拉一份数据，算一算，画个图，出一份 Excel 或 PDF；或者让它写一个小工具页面，直接发布成内部应用。下面的工具类项目，大部分就是这样跑在它上面的微应用。

<img src="https://raw.githubusercontent.com/chenminghuan-cn/pi-cloud/main/assets/architecture-v2.png" alt="pi-cloud 架构" width="100%">

**工作台里有什么**

| | |
|---|---|
| 对话 | 切换模型、贴图片，技能可以直接引用进输入框；产出的文件自动变成卡片，可以预览、下载 |
| 终端 · 文件 · 浏览器 | 真正的 PTY，关掉网页进程还在；沙箱里跑完整的 Chrome，登录态一直保留，Agent 也能操作 |
| 技能市场 | 数据查询、报表、Office 文档、画图，装上就能用；技能上架要审核，分测试和正式两个通道 |
| 跨平台桌面端 | Electron 客户端（macOS arm64/x64 & Windows x64）纯本地工作区，零云算力直连本机目录，支持 Runtime 热更 + Shell 原地自更新 |
| 定时任务 | 写一句要做的事，再设一个时间，到点自动开一个会话去执行 |
| 微应用 | Agent 写好的应用一键发布，每个应用一个 git 仓库，只能从主干发布 |
| 管理后台 | 人员、角色权限、模型和积分计费、调用日志；全站带姓名水印 |

**让企业内网能接受 Agent，靠的是三件事**

- **凭据不出平台**：模型 key、内部系统签名、媒体账户密钥都不进沙箱。沙箱只拿一个会过期的会话令牌，所有调用由控制面转发，按应用和技能分别鉴权
- **权限可收敛**：销毁沙箱、删人、改权限、调积分及资金划转这类高风险操作，在接口层直接拒绝 Agent；Agent 要写数据库，得先提交，等人点同意后才执行
- **成本可归集**：对外只开 OpenAPI，个人密钥加白名单准入，每次调用和花费都能追溯

**几个做对了的决定**

- **沙箱状态改成调和模式**：数据库只记“想要什么”，集群里实际是什么每次现查，由一个调和器统一执行。触发入口再多，状态也不会对不上
- **不用就休眠，盘留着**：空闲时释放算力，只保留云盘；下次打开自动唤醒，文件和浏览器登录态都在
- **镜像拆成三层**：运行时、应用代码、重依赖分开，平时只发很薄的应用层；样式改成在反向代理时注入，几秒钟全量生效
- **把可靠性下沉为确定性运行时护栏**：产物基于工具轨迹和文件 diff 确定性生成；脚本自测真执行、报错原样回显、交付卡合规与单轮步数耗时全部在运行时校验，未通过自动打回
- **评测与治理闭环**：L0–L3 保真度评估数仓 + 双引擎线上诊断 + 只读覆盖层隔离沙箱模拟验收（免重建镜像）+ 170 道长期回归题库，每次改动都有客观度量和回归兜底

**测出来的数据与演进**（详见 [pi-cloud README](https://github.com/chenminghuan-cn/pi-cloud#评测与闭环治理从离线-ab-到线上诊断与自动回归)）

- **线上评测与闭环治理**：15 条零成本链路规则与卡片校验近 3 周覆盖 **7,137 会话 / 1.1 万轮 / 9 万+ 工具调用**（工作日 DAU/月活黏性 **52%+**、三周活跃 **80.9%**、工具成功率 **96.3%**）；累计沉淀 **267 条**问题台账、**168 单**优化工单、经隔离沙箱模拟验收并上线 **76 条**、自动沉淀 **170 道**回归题；补齐输入完整性硬门禁（防孤儿链路误判毒性）与 PII 排除内部路径（修前 35 条误中 27 条）
- **跨平台桌面端与双轨热更**：支持 `mac-arm64` / `mac-x64` / `win-x64`，Runtime 秒级热替换 + Shell SHA256 原地自更新；解决 macOS 固定自签证书防重弹系统权限、Windows 卸载项缺 `InstallLocation` 致 per-machine 双装升级失效等深坑
- **跑在生产上**：技能网关每天约 **72 万次**调用（托管 48 个业务技能，含微应用后台任务），每次均有审计留痕；看门狗分空闲 / 单工具 / 单轮三档（5 / 10 / 20 分钟）
- **多 Agent 目标模式（已下线）**：实测同一条调研需求比普通会话慢 **4.7 倍**、贵 **2.5 倍**，2026 年 12 月底基于实测 ROI 正式下线并清理代码，聚焦多端主干与确定性护栏

我一个人 4 个月独立完成 0→1（AI Coding 驱动研发），公司内部使用：61 人月活（工作日平均 DAU 33 人），用户自己发布了 70 个在线微应用。

## 业务系统与工具

都是工作中真实在用的系统，闭源，仓库里只有介绍文档。

### [OpsPanda](https://github.com/chenminghuan-cn/opspanda) · 私域运营的抖音自动化平台
`Python` `FastAPI` `React` `PostgreSQL` `DrissionPage`

一个运营团队要同时管很多个抖音号，原来是散落在各人电脑上的一堆浏览器窗口。OpsPanda 把账号托管到云电脑上，每台机器上跑探针：打开持久登录的 Chrome，直接从页面自己的网络请求和 WebSocket 消息里读数据入库；发私信这类动作，通过本机接口下发到对应的 iframe 里执行。团队之间数据隔离，成员分角色授权，私信、入群欢迎语、直播监控、跟播录制、创作数据和 DOU+ 分析都在一个网页里完成。

### [SPS 策略回传](https://github.com/chenminghuan-cn/sps-postback) · 游戏新用户付费预测与分层回传
`Python` `LightGBM` `FastAPI` `React` `ECharts`

付费往往发生在注册几天之后，等真实数据回来，投放的最佳时机已经过了。SPS 每 5 分钟取一批刚注册的用户，按早期行为打分、分档，提前回传给广告平台；之后再回填每个人真实的付费，持续算各档位的准确率和召回率。模型离线训练，线上推理用纯 numpy 实现，部署包里不带 lightgbm、sklearn、pandas。

### [Keeper](https://github.com/chenminghuan-cn/keeper) · 人和 Agent 都能直接问数的事件数仓
`Node` `ClickHouse` `React` `AntV G6`

游戏的原始事件日志只保留有限天数，字段都是 JSON 字符串，维度又散在别的系统里。Keeper 把它们分层收进 ClickHouse（stg → dwd → dws，外加一层维度和口径），全程幂等、可断点续跑。“口径也是数据”：事件定义、指标模板，连容易踩的坑都存在表里，Agent 查询前先读这些，再通过三个只读接口问留存、漏斗、付费。

<br>

| 项目 | 一句话 | 值得一提的地方 |
|---|---|---|
| [流失预警流水线](https://github.com/chenminghuan-cn/churn-pipeline) | 每天给付费玩家算一份未来 7 天的流失名单，推到飞书 | 取数、训练、漂移闸门、入库、推送全是配置；严重漂移时结果不入库 |
| [自动盯盘助手](https://github.com/chenminghuan-cn/ad-monitor) | 广告指标一触发阈值，就自动暂停计划、调预算、调拨资金 | 应用里不存任何数据平台凭证，取数统一走平台网关；按角色做数据分级 |
| [飞书数据同步](https://github.com/chenminghuan-cn/feishu-data-sync) | 六类数据源按计划同步进飞书表格 | 老系统迁到 serverless，业务代码基本不动，只换了数据库、配置、身份三层 |
| [客服效能监测看板](https://github.com/chenminghuan-cn/cs-performance-dashboard) | 排班、绩效、会话、质检集中到一个看板，环比异常自动提醒 | 看板应用没有外部凭证，取数交给沙箱里的守护脚本，只有它一个写入口 |

**小工具**：[指标目录助手](https://github.com/chenminghuan-cn/metric-catalog)（BI 指标整理成 Agent 可读的目录）· [微信公众号数据](https://github.com/chenminghuan-cn/wechat-mp-data) · [妙记助手](https://github.com/chenminghuan-cn/minutes-assistant) · [抖音浏览器池](https://github.com/chenminghuan-cn/douyin-browser-pool)（多开 Chrome，登录态通过 CDP 复用）· [水印解析](https://github.com/chenminghuan-cn/watermark-reveal)

## 产品经理时期的项目

转写代码之前，我在游戏发行公司做产品经理，负责过投放、归因、BI、直播四套系统的产品方案、指标口径和验收标准，研发由团队实现：投放系统从 1.0 做到 3.0，支撑年消耗 10 亿以上；归因系统做了方案设计和一次大的重构；BI 从 1.0 做到 3.0；直播中台从 0 到 1。投放和归因没有单独整理介绍，下面是能整理出来的几套。

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chenminghuan-cn/multi-tenant-platform"><img src="https://raw.githubusercontent.com/chenminghuan-cn/multi-tenant-platform/main/assets/architecture.png" alt="多租户业务平台"></a><br><b><a href="https://github.com/chenminghuan-cn/multi-tenant-platform">多租户业务平台</a></b><br><sub>十几个业务系统共用一套账号、门户、组织和权限</sub></td>
<td width="50%" valign="top"><a href="https://github.com/chenminghuan-cn/bi-platform"><img src="https://raw.githubusercontent.com/chenminghuan-cn/bi-platform/main/assets/architecture.png" alt="BI 系统"></a><br><b><a href="https://github.com/chenminghuan-cn/bi-platform">BI 系统</a></b><br><sub>统一口径，固定看板 + 自助看板，订阅推送到群</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chenminghuan-cn/creative-hub"><img src="https://raw.githubusercontent.com/chenminghuan-cn/creative-hub/main/assets/architecture.png" alt="创意中台"></a><br><b><a href="https://github.com/chenminghuan-cn/creative-hub">创意中台</a></b><br><sub>素材从生产、审核、入库、投放到数据回流的闭环</sub></td>
<td width="50%" valign="top"><a href="https://github.com/chenminghuan-cn/live-ops-hub"><img src="https://raw.githubusercontent.com/chenminghuan-cn/live-ops-hub/main/assets/architecture.png" alt="直播中台"></a><br><b><a href="https://github.com/chenminghuan-cn/live-ops-hub">直播中台</a></b><br><sub>直播间的互动数据和真实转化放在一块屏幕上</sub></td>
</tr>
</table>

几套系统里反复用到的产品方法：

- **先把“谁能看什么”抽成平台能力。** 权限拆成功能权限和数据权限两层，以项目为授权单位，再开放给合作企业，就成了多租户。业务应用只管业务
- **口径先统一，再拆开给人看。** 同一个指标在任何看板里都是一个算法；但“留存”按账号、设备、角色算差别很大，就拆成单独的入口，不让人猜
- **把割裂的数据接成闭环。** 素材的标签和投放数据接上，设计师就知道哪类素材在跑量；直播间的前端互动和后端付费放到一起，运营在直播中就能判断该不该加投

## 开源项目

π 生态的小工具：[pi-web](https://github.com/chenminghuan-cn/pi-web)（Codex 风格的 Web UI）· [pi-session-index](https://github.com/chenminghuan-cn/pi-session-index)（会话列表 5.9s → 8ms，只读元信息、增量更新）

## 技术栈

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/ClickHouse-FFCC01?logo=clickhouse&logoColor=black">
  <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white">
  <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black">
</p>

## 一点背景

- **2026**：从 AI 产品交付转到独立开发 Agent 中台；期间做过一款面向日语和繁中市场的 AI 产品，从立项一直做到投放验证
- 最喜欢的活：让 Agent 自己长出能部署的应用，生成、预览、版本化、回滚、自检全流程

<div align="center">
<sub>想聊 Agent 平台 / AI 应用落地，邮件最快</sub>
</div>
