<div align="center">

<h1>陈明欢 · chenminghuan-cn</h1>

<p><b>AI 应用工程师 · Agent 平台 / Product Engineer</b><br>
产品出身，现在自己写系统 —— 从架构、前后端到 K8s 运维一个人走完。</p>

<p>
  <a href="mailto:chenminghuan.cn@gmail.com"><img src="https://img.shields.io/badge/chenminghuan.cn@gmail.com-EA4335?logo=gmail&logoColor=white" alt="email"></a>
  <a href="https://chenminghuan.com"><img src="https://img.shields.io/badge/blog-chenminghuan.com-4f46e5" alt="blog"></a>
  <img src="https://img.shields.io/badge/武汉-555" alt="location">
</p>

</div>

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

一个人从 0 到 1：98 个接口、77 张表、60 个测试文件；沙箱唤醒从 30–40 秒降到 11 秒，应用镜像从 75 MB 降到 2.9 MB。

## 工具类项目

都是工作中实际在用的系统，闭源，仓库里只有介绍文档。大致按体量和复杂度排序：

| 项目 | 做什么 | 技术栈 |
|---|---|---|
| [OpsPanda](https://github.com/chenminghuan-cn/opspanda) | 私域运营团队的抖音自动化平台：云电脑托管账号，探针自动采集数据、回私信、盯直播、录跟播，团队制权限 | Python · FastAPI · React · PostgreSQL · DrissionPage |
| [SPS 策略回传](https://github.com/chenminghuan-cn/sps-postback) | 游戏新用户付费预测：注册后不久就给用户打分、分档，提前回传广告平台，再回填真实付费，持续算准确率和召回率 | Python · FastAPI · LightGBM（纯 numpy 推理）· React · ECharts |
| [Keeper](https://github.com/chenminghuan-cn/keeper) | 游戏事件日志数仓：原始日志分层收进 ClickHouse，人能查，Agent 也能通过只读接口直接问数 | Node · ClickHouse · React · AntV G6 |
| [自动盯盘助手](https://github.com/chenminghuan-cn/ad-monitor) | 广告指标触发阈值时，自动暂停计划、调预算、调拨资金，并推送飞书卡片；按角色做数据分级 | Python · FastAPI · React · 巨量 / 广点通 API |
| [飞书数据同步](https://github.com/chenminghuan-cn/feishu-data-sync) | 六类数据源按计划同步到飞书多维表格和电子表格，解决了 serverless 上后台任务被回收的问题 | Python · FastAPI · React · 飞书 API |
| [客服效能监测看板](https://github.com/chenminghuan-cn/cs-performance-dashboard) | 排班、绩效测算、会话数据、质检集中到一个看板，统一口径，环比异常自动提醒 | Node · React · PostgreSQL |
| [指标目录助手](https://github.com/chenminghuan-cn/metric-catalog) | 维护 BI 指标和维度目录，整理成 Agent 可读的接口 | Node · React · PostgreSQL |
| [微信公众号数据](https://github.com/chenminghuan-cn/wechat-mp-data) | 多个公众号的粉丝和文章数据每日同步、做阅读分析，定时推送到飞书 | Node · React · 微信 / 飞书 API |
| [妙记助手](https://github.com/chenminghuan-cn/minutes-assistant) | 集中检索、查看、导出自己的飞书妙记 | Python · FastAPI · React |
| [抖音浏览器池](https://github.com/chenminghuan-cn/douyin-browser-pool) | 多开 Chrome、持久登录态，脚本通过 cookie 或 CDP 直接复用 | Node · CDP · Playwright |
| [水印解析](https://github.com/chenminghuan-cn/watermark-reveal) | 把截图里几乎看不见的水印放大到能读出来，纯前端 | React · Vite |

## 产品经理时期的项目

转写代码之前，我在游戏发行公司做产品经理，负责下面几套内部系统的产品设计。每个仓库里都有功能地图和产品架构图。

| 项目 | 解决什么问题 | 关键设计 |
|---|---|---|
| [多租户业务平台](https://github.com/chenminghuan-cn/multi-tenant-platform) | 十几个业务系统统一登录、统一入口、统一管人和权限 | 功能权限和数据权限分两层；以项目为授权单位，可以开放给合作企业；全站水印 |
| [BI 系统](https://github.com/chenminghuan-cn/bi-platform) | 投放、归因、游戏、素材、直播的数据口径统一，各角色自己取数 | 固定看板加自助看板；留存和 LTV 拆口径展示；订阅推送到群、嵌入飞书文档；假量分析 |
| [创意中台](https://github.com/chenminghuan-cn/creative-hub) | 买量素材的生产、审核、入库、投放和复盘不再断档 | 项目规范和两道审批；素材统一编码；按标签复盘；直接从素材库批量建计划 |
| [直播中台](https://github.com/chenminghuan-cn/live-ops-hub) | 直播间的互动数据和真实转化放到一块屏幕上 | 实时流量诊断；前端、投流、后端三类指标并排；评论、场记、热词对照复盘 |

## 开源项目

- [job-hunter-hub](https://github.com/chenminghuan-cn/job-hunter-hub)：个人应聘中台。8 个招聘渠道的岗位由 Agent 采集入库，用 A2A 接口和分权限的工具做多 Agent 协作 · `Python` `FastAPI` `React`
- [pi-web](https://github.com/chenminghuan-cn/pi-web)：Codex 风格的 π Web UI，在浏览器里浏览、fork、驱动 agent 会话 · `Node`
- [pi-session-index](https://github.com/chenminghuan-cn/pi-session-index)：给 π 的会话建 SQLite 索引，406 个会话的加载从 5.9s 降到 8ms · `Node` `SQLite`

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

- **2021 - 至今**：投放 / 归因 / BI / 直播四套内部系统从 0 到 1，成为公司投放与经营数据的事实标准，支撑年消耗 10 亿+
- **2026**：从 AI 产品交付转到独立开发 Agent 中台；期间做过 AI 出海产品（日语 / 繁中）从立项到投放验证
- 擅长把模糊的业务诉求收敛成可验收的指标；习惯先验证最小闭环，再把 AI 能力翻译成企业能接受的安全边界
- 自己喜欢的活：让 Agent 自己长出可部署的应用（生成 → 预览 → 版本化 → 回滚 → 自检）

<div align="center">
<sub>用 <a href="https://github.com/chenminghuan-cn/job-hunter-hub">job-hunter-hub</a> 管着自己的求职流程 · 想聊 Agent 平台 / AI 应用落地，邮件最快</sub>
</div>
