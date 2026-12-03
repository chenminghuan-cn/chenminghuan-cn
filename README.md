<div align="center">

<h1>陈明欢 · chenminghuan-cn</h1>

<p><b>Agent 工程（运行时 · 沙箱 · 评测） · AI 产品 0→1</b><br>
产品出身，现在自己写系统 —— 从需求、架构、前后端到 K8s 运维一个人走完。</p>

<p><sub><i>Product manager turned engineer. I built pi-cloud solo: every teammate gets a Kubernetes sandbox with an AI agent, a terminal and a real browser. Credentials never enter the sandbox, risky actions need a human to approve, and every skill change is regression-tested before release. Before that, I designed the BI, attribution and live-streaming systems of a game publisher.</i></sub></p>

<p>
  <a href="mailto:chenminghuan.cn@gmail.com"><img src="https://img.shields.io/badge/chenminghuan.cn@gmail.com-EA4335?logo=gmail&logoColor=white" alt="email"></a>
  <a href="https://chenminghuan.com"><img src="https://img.shields.io/badge/blog-chenminghuan.com-4f46e5" alt="blog"></a>
  <img src="https://img.shields.io/badge/武汉-555" alt="location">
</p>

</div>

## 我擅长的事

- **Agent 运行时与沙箱**：每人一个隔离的执行环境，按“申请 → 运行 → 空闲回收 → 自动唤醒”管理生命周期；沙箱状态由一个调和器统一驱动，工具调用都经过网关逐个鉴权，凭据不进沙箱；固定任务可以配成只有 A2A 接口的专用智能体。见 [pi-cloud](https://github.com/chenminghuan-cn/pi-cloud)
- **Agent 评测与成本**：新旧技能版本配对测评，规则评分器专门抓“假完成”和越权。一次技能升级，客服类题目的单题请求数从 24～90 次降到约 2.6 次，每次成功的 token 从约 20.8 万降到约 8.5 万。多 Agent 编排上线前，也先实测过耗时和成本
- **把 AI 用进真实业务**：做过游戏发行的 [BI](https://github.com/chenminghuan-cn/bi-platform)、[创意中台](https://github.com/chenminghuan-cn/creative-hub)、[直播中台](https://github.com/chenminghuan-cn/live-ops-hub) 的产品经理；转写代码后做了[付费预测回传](https://github.com/chenminghuan-cn/sps-postback)、[人和 Agent 都能问数的数仓](https://github.com/chenminghuan-cn/keeper)、[抖音自动化平台](https://github.com/chenminghuan-cn/opspanda)。从需求收敛到上线运维，一个人走完

## 主力项目：pi-cloud

<a href="https://github.com/chenminghuan-cn/pi-cloud"><img src="https://raw.githubusercontent.com/chenminghuan-cn/pi-cloud/main/assets/banner.svg" alt="pi-cloud" width="100%"></a>

### [pi-cloud](https://github.com/chenminghuan-cn/pi-cloud) · 一人一台云端 AI 工作站
`TypeScript` `Node` `React` `Kubernetes` `PostgreSQL` · 闭源，仓库里是介绍文档

把 coding agent 搬到云上，给团队里每个人一台自己的沙箱。团队里大部分人（运营、分析、策划）不会装 Agent，也没有模型 key。在 pi-cloud 里，他们打开网页登录，就有一台环境装好的云端机器：左边和 Agent 对话，右边是终端、文件和完整的 Chrome，Agent 和人用的是同一台机器。

平时的用法：让它拉一份数据，算一算，画个图，出一份 Excel 或 PDF；或者让它写一个小工具页面，直接发布成内部应用。下面的工具类项目，大部分就是这样跑在它上面的微应用。

<img src="https://raw.githubusercontent.com/chenminghuan-cn/pi-cloud/main/assets/architecture-v2.png" alt="pi-cloud 架构" width="100%">

**工作台里有什么**

| | |
|---|---|
| 对话 | 切换模型、贴图片，技能可以直接引用进输入框；产出的文件自动变成卡片，可以预览、下载 |
| 终端 · 文件 · 浏览器 | 真正的 PTY，关掉网页进程还在；沙箱里跑完整的 Chrome，登录态一直保留，Agent 也能操作 |
| 技能市场 | 数据查询、报表、Office 文档、画图，装上就能用；技能上架要审核，分测试和正式两个通道 |
| 目标模式 | 大任务拆成几个子会话并行跑，最后由单独一轮负责验收 |
| 定时任务 | 写一句要做的事，再设一个时间，到点自动开一个会话去执行 |
| 微应用 | Agent 写好的应用一键发布，每个应用一个 git 仓库，只能从主干发布 |
| 管理后台 | 人员、角色权限、模型和积分计费、调用日志；全站带姓名水印 |

**让企业内网能接受 Agent，靠的是三件事**

- **凭据不出平台**：模型 key、内部系统签名、媒体账户密钥都不进沙箱。沙箱只拿一个会过期的会话令牌，所有调用由控制面转发，按应用和技能分别鉴权
- **权限可收敛**：销毁沙箱、删人、改权限、调积分这类高风险操作，在接口层直接拒绝 Agent；Agent 要写数据库，得先提交，等人点同意后才执行
- **成本可归集**：对外只开 OpenAPI，个人密钥加白名单准入，每次调用和花费都能追溯

**几个做对了的决定**

- **沙箱状态改成调和模式**：数据库只记“想要什么”，集群里实际是什么每次现查，由一个调和器统一执行。触发入口再多，状态也不会对不上
- **不用就休眠，盘留着**：空闲时释放算力，只保留云盘；下次打开自动唤醒，文件和浏览器登录态都在
- **镜像拆成三层**：运行时、应用代码、重依赖分开，平时只发很薄的应用层；样式改成在反向代理时注入，几秒钟全量生效
- **产出了哪些文件，不靠模型猜**：看工具调用记录和执行前后的文件差异，再按规则过滤；模型只负责起标题
- **技能改版前先跑测评**：同一批题，新旧版本各跑一遍，按规则打分（结果对不对、有没有编造、有没有乱动数据），不让模型给模型打分

**测出来的数据**（详见 [README](https://github.com/chenminghuan-cn/pi-cloud#技能怎么测一套本地测评系统)）

- **技能测评**：新旧版本跑同一批题，评分器是纯函数，查四类问题：结果对不对、证据是不是真的、有没有越权、请求多不多。标准答案由参考查询在测试前后现场算
- **跑在生产上**：技能网关每天约 72 万次调用，每次都有审计记录。看门狗分空闲、单工具、单轮三档；硬上限曾设成 12 分钟，把调研任务整轮砍断重跑，后来才调到现在的值（[细节](https://github.com/chenminghuan-cn/pi-cloud#agent-跑起来以后超时重试和接入)）
- **多 Agent 目标模式**：同一条调研需求，比普通会话慢 4.7 倍、贵 2.5 倍，但引用来源多 2.7 倍，“未核实”的标注多 4.2 倍。所以它只给值得这个成本的任务用

一个人从 0 到 1。沙箱唤醒从 30–40 秒降到 11 秒，应用镜像从 75 MB 降到 2.9 MB。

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

**[job-hunter-hub](https://github.com/chenminghuan-cn/job-hunter-hub)** · 我自己的应聘中台 `Python` `FastAPI` `React`

8 个招聘渠道的岗位由我自己的 Agent 采集进来，中台负责幂等入库、状态机、JD 匹配预审和定制简历。对外用 A2A JSON-RPC，每个 Agent 有独立的 HMAC 签名，工具按权限分发：采集 Agent 碰不到联系人，预审 Agent 改不了原始数据。

π 生态的小工具：[pi-web](https://github.com/chenminghuan-cn/pi-web)（Codex 风格的 Web UI）· [pi-session-index](https://github.com/chenminghuan-cn/pi-session-index)（会话列表 5.9s → 8ms，只读元信息、增量更新）

## 技术栈

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black">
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
<sub>用 <a href="https://github.com/chenminghuan-cn/job-hunter-hub">job-hunter-hub</a> 管着自己的求职流程 · 想聊 Agent 平台 / AI 应用落地，邮件最快</sub>
</div>
