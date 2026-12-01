# GitHub 上的 Meta Muse 开源生态：调研素材清单

> 调研时间：2026-12-01（Asia/Shanghai）。数据来源：GitHub 官方 MCP 连接器 `search_repositories` 多关键词检索（"muse meta"、"meta muse"、"muse.ai"、"muse sdk"、"muse agent"、"awesome muse"、"facebook muse"，每组取前 30 条）+ 官方组织定向检索（org:facebook / org:meta-llama / org:facebookincubator / org:facebookresearch / org:meta-models）+ 重点仓库 README 原文核验。去重后共扫到 162 个候选仓库，下表为甄别后的入选与排除清单。stars/forks 为 2026-12-01 检索时点数值，会随时间变化。

## 背景速记（写帖用）

- **Muse 是什么**：Meta 于 2026-09-08 发布的个人 AI 智能体（Personal AI Agent），入口为 muse.ai、iOS/Android App 与 WhatsApp。它不是聊天机器人：每位用户在 Meta 云端有一台专属安全虚拟机（带浏览器、存储、代码执行），关掉 App 后仍在后台替用户办事（发邮件、订行程、填表、购物等），敏感动作经名为 Sentinel 的安全层放行。
- **模型线**：背后的模型是 Meta Superintelligence Labs（MSL）的 Muse Spark 系列——2026-04-08 首发 Muse Spark，07-09 出 1.1，08-05 出 1.2 并同日推出终端编程智能体 **Muse Code**（beta）与 Meta Model API 公开预览，09-02 出 1.3（Muse 即由 1.3 驱动），10-12 发布更高端的 Muse Wonder，10-15 公开 Muse Spark Open 的权重。
- **商业化**：免费档（每周大额 token 额度，但需绑卡）+ Power $20/月 + Maximum $100/月两档订阅；首发美国/加拿大，2026-10-23 上线日本，10-27 上线新加坡，11-17 上线澳大利亚，11-24 上线英国（后两条为 2026-12-01 多引擎网络检索补记，见「官方动态要点」7–10）。
- **官方开源面**：Meta 没有把 Muse 本体开源，但开放了三块：① Muse Gadgets 设备 SDK（facebookincubator）；② Muse Code 的 SDK 与协议文档（meta-models 组织）；③ Muse Spark Open 权重配套的推理优化（facebookresearch 的 SGLang 插件）。社区生态则在产品发布后约三周内迅速长出客户端、协议逆向、技能存档、微信桥接等项目（多数仓库创建于 2026 年 9 月下旬）。

---

## 一、官方项目（Meta 出品）

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 与 Meta Muse 的关系 |
|---|---|---|---|---|---|---|
| [facebookincubator/muse-gadget-sdk](https://github.com/facebookincubator/muse-gadget-sdk) | 2938 | 703 | C | 2026-12-01 | Muse Gadgets 官方 SDK：含 ESP32、Linux（树莓派）、Zephyr 三套设备 SDK 与固件，让自制硬件（屏幕、按钮、传感器、音箱）接入 Muse；配对令牌在 gadgets.muse.ai 申请，附 Web Flasher 在线刷机页 | **官方 SDK**。README 带 "Copyright (c) Meta Platforms, Inc." 与 Apache-2.0 许可，是目前 Meta 为 Muse 开源的体量最大的仓库，2026-10-02 创建后持续高频更新 |
| [meta-models/muse-code-sdk](https://github.com/meta-models/muse-code-sdk) | 94 | 16 | Python（GitHub 语言统计；仓库主体为 TypeScript） | 2026-11-30 | Muse Code 官方 SDK 与开发者文档：npm 包 `@muse-code/sdk`，通过 Muse Session Protocol（MSP）以编程方式驱动 Muse Code 会话，含协议声明、示例与一致性测试 | **官方 SDK/文档**。文档站 meta-models.github.io/muse-code-sdk；SDK 版本号与 Muse Code 本体锁定同步 |
| [meta-models/legal-agent-workshop](https://github.com/meta-models/legal-agent-workshop) | 73 | 36 | Python | 2026-11-19 | 官方研讨课代码：两节课带学员用 Muse Code + Muse Spark 从零搭一个带"验证层"的法律智能体（查证事实、拒答与升级、律师签字放行） | **官方示例**。展示 Muse Code 的推荐用法与 Agent 安全实践 |
| [facebookresearch/sgl-muse-mega](https://github.com/facebookresearch/sgl-muse-mega) | 24 | 1 | CUDA | 2026-12-01 | SGLang 插件：为开源权重模型 Muse Spark Open 做 megakernel 解码加速，一层一个 kernel，在 8 张 GB300 上达到 1109 tok/s（基线 2.1 倍） | **官方模型配套**。服务于 Muse Spark Open 的自托管推理，与消费级 Muse 产品无直接关系，但属 Muse 模型家族的官方开源周边 |

> 说明：对 facebook、meta-llama、facebookresearch、meta 四个组织以 "muse" 定向检索，除上表外无其他 Muse 产品相关仓库（facebookresearch 的另一个命中是同名无关的老项目，见排除区）。Muse 本体、Muse Spark 闭源权重均未开源。

## 二、第三方客户端 / API 封装 / 协议 SDK（直接对接 muse.ai）

这一类是生态里最活跃的部分：Muse 没有公开 API，社区用逆向协议、驱动浏览器、封装 OpenAI 兼容接口等方式把 muse.ai 变成可编程服务。

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api) | 1850 | 512 | Python | 2026-12-01 | 把 muse.ai 逆向封装为 OpenAI 兼容接口：支持对话、文生图、文生视频/图生视频、多账号池轮转与 48 小时自动续期 | 第三方 API 封装（逆向） |
| [www222fff/muse2api](https://github.com/www222fff/muse2api) | 424 | 125 | Python | 2026-12-01 | OpenAI 兼容异步网关，驱动可插拔（mock / 浏览器 CDP / http 三种） | 第三方 API 封装 |
| [nikships/muse-cli](https://github.com/nikships/muse-cli) | 133 | 45 | Python | 2026-11-28 | muse.ai 的命令行客户端：在终端里用你的个人 Muse，包括聊天、侧边聊天、Feed、目标、想法与会话管理 | 第三方客户端（CLI） |
| [duclm1x1/Muse-Chat-MCP](https://github.com/duclm1x1/Muse-Chat-MCP) | 92 | 39 | JavaScript | 2026-11-30 | MCP 服务器 + OpenAI 兼容垫片：驱动用户已登录的真实 Chrome 来使用 Meta Muse，让其他工具以 MCP 方式调用 Muse | 第三方 MCP 桥 |
| [CoolkHz/muse-protocol-go](https://github.com/CoolkHz/muse-protocol-go) | 76 | 25 | Go | 2026-11-30 | 纯 Go 的 Muse 协议 SDK：调用方自备密码/OTP 登录，实现 Noise/Hatch RPC、聊天与媒体能力 | 第三方协议 SDK |
| [useapi/muse-api](https://github.com/useapi/muse-api) | 72 | 14 | Python | 2026-11-30 | Meta Muse API 使用示例 + 一个托管 MCP 服务器（37 个工具），供 Claude Code、Cursor 等调用 muse.ai | 第三方 API 示例/MCP |
| [seekstars306/muse-launcher](https://github.com/seekstars306/muse-launcher) | 44 | 11 | Java | 2026-11-30 | muse.ai 多账号 Android 启动器：账号完全隔离、每账号独立代理、全屏 WebView | 第三方客户端（移动端） |
| [wong2/muse-client](https://github.com/wong2/muse-client) | 25 | 3 | TypeScript | 2026-11-20 | 非官方 TypeScript SDK for Muse | 第三方 SDK |
| [Nbill27/muse-opencode](https://github.com/Nbill27/muse-opencode) | 18 | 2 | Python | 2026-11-28 | 本地 OpenAI 兼容 HTTP 中继：通过真实 Chromium 驱动用户自己的 muse.ai 网页聊天 | 第三方 API 封装 |
| [jiajiayaofacai/Muse-multiple](https://github.com/jiajiayaofacai/Muse-multiple) | 1 | 0 | TypeScript | 2026-11-29 | 面向 Windows 的 Muse 多账号桌面工作台（Rust + Tauri + TypeScript）：每账号独立 WebView2 浏览资料与原生标签页，支持账号切换、按账号配置代理与后台自动休眠；登录在各账号的 Muse 原网页完成，工作台不收集密码或验证码 | 第三方客户端（桌面端）。独立第三方项目，README 明确声明不代表 Muse 或 Meta 官方产品；README 自述 M1–M6 已实现、MSI 可构建，真实双账号隔离与会话恢复仍待人工验收 |

## 三、Muse Code 生态（围绕官方编程智能体的第三方工具）

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [HarjjotSinghh/helicon](https://github.com/HarjjotSinghh/helicon) | 119 | 24 | TypeScript | 2026-11-30 | 开源桌面应用 + VS Code 扩展，为 Meta 的 Muse Code CLI 提供多线程界面、行内 diff 等 GUI 能力 | 第三方 GUI |
| [robzilla1738/muse-desktop](https://github.com/robzilla1738/muse-desktop) | 62 | 8 | TypeScript | 2026-11-30 | Muse Code 的非官方跨平台（macOS/Windows/Linux）桌面伴侣，连接真实 CLI | 第三方 GUI |
| [BrokkAi/muse-acp](https://github.com/BrokkAi/muse-acp) | 29 | 5 | Rust | 2026-11-20 | ACP（Agent Client Protocol）适配：用现有订阅在 Zed、IntelliJ 等 JetBrains IDE 里使用 Muse Code | 第三方适配器 |
| [EtienneLescot/muse-desktop](https://github.com/EtienneLescot/muse-desktop) | 19 | 4 | JavaScript | 2026-11-25 | Muse Code 桌面应用，带可选的 computer use（让它看屏幕、动鼠标键盘） | 第三方 GUI |
| [bex-co/muse-code-acp](https://github.com/bex-co/muse-code-acp) | 15 | 6 | TypeScript | 2026-11-16 | 非官方 ACP 适配器：在 Zed、VS Code 等支持 Agent Client Protocol 的编辑器里用 Muse | 第三方适配器 |

## 四、技能、用例与聚合列表

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73845 | 12118 | Python | 2026-12-01 | 各大聊天机器人系统提示词泄露合集（ChatGPT、Claude、Gemini 等 30+），其中收录了 Meta Muse 的系统提示词，每日更新 | 周边资源（含 Muse 章节；非 Muse 专门项目，但量级最大，特此列入） |
| [win4r/MuseAI-Skills](https://github.com/win4r/MuseAI-Skills) | 810 | 260 | HTML | 2026-12-01 | muse.ai 的技能与运行时快照存档：68 个官方技能、工作流指南、连接器清单，自述为"非官方存档" | 第三方存档（研究 Muse 技能体系的一手材料） |
| [jaxxchen003/muse-use-cases](https://github.com/jaxxchen003/muse-use-cases) | 189 | 28 | — | 2026-11-30 | Meta Muse 真实高价值玩法合集：只收录 X 上真实用户分享，优先有数字、可复制的案例 | 社区用例集 |
| [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) | 101 | 18 | Python | 2026-12-01 | 社区技能目录：自称收录 2,384 个经安全审查的 Muse 智能体技能，免费可用 | 聚合列表/技能目录 |
| [cszach/awesome-muse](https://github.com/cszach/awesome-muse) | 37 | 8 | — | 2026-11-30 | 精选列表：Muse 的指南、用例、工具与新闻 | 聚合列表 |
| [Anil-matcha/awesome-muse-connectors](https://github.com/Anil-matcha/awesome-muse-connectors) | 8 | 3 | Python | 2026-12-01 | 带来源标注的目录：Meta Muse 的集成与社区连接器技能，含能力矩阵与成熟度评估 | 聚合列表 |
| [ezcat207/awesome-meta-muse](https://github.com/ezcat207/awesome-meta-muse) | 6 | 1 | — | 2026-11-28 | 带来源链接的目录：150+ 件用户真实用 Meta Muse 做成的事情 | 聚合列表/用例集 |

## 五、渠道桥接（把 Muse 接到微信等入口）

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [gfydfhcf/wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge) | 470 | 79 | Python | 2026-12-01 | 把 Muse 接进微信：走腾讯官方 iLink 协议，长轮询秒级收消息、连发合并、主动推送、媒体断点续传 | 第三方桥接 |
| [lawrencewzen/wx-bot](https://github.com/lawrencewzen/wx-bot) | 246 | 41 | TypeScript | 2026-11-29 | 把微信接入你的 AI Agent（Grok / Muse / Claude 等），走官方协议 | 第三方桥接（含 Muse 通道） |
| [imkofty/Hermuse](https://github.com/imkofty/Hermuse) | 179 | 42 | Shell | 2026-11-30 | "Hermuse"（Hermes + Muse）：专为 Muse 搭的个人智能体栈，Hermes + 9Router + Telegram 网关 | 第三方集成栈 |

## 六、Muse Gadgets 社区生态（基于官方 Gadget SDK 二次开发）

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [samyeei/Muse-charm-mosaico](https://github.com/samyeei/Muse-charm-mosaico) | 37 | 4 | C | 2026-11-06 | 基于 Muse Gadget SDK 的 ESP-S31-Mosaico 语音 AI 伴侣，按键说话交互 | 社区硬件项目 |
| [wupsbr/waveshare-muse-gadget-sdk](https://github.com/wupsbr/waveshare-muse-gadget-sdk) | 14 | 8 | C | 2026-11-08 | 把 Meta 的 Muse Gadget SDK 移植到 Waveshare 微雪 ESP32-S3 系列板卡（含语音回复） | 社区移植 |
| [ahao430/muse-skill](https://github.com/ahao430/muse-skill) | 10 | 0 | Python | 2026-11-20 | 利用 Muse 官方 Linux SDK 实现一个 skill，把 Muse 接入其他 Agent 调用 | 社区集成 |
| [charetterat/awesome-muse-gadgets](https://github.com/charetterat/awesome-muse-gadgets) | 6 | 1 | Python | 2026-11-24 | 社区维护的 Muse Gadgets 索引：板卡、技能、移植与项目汇总 | 聚合列表 |
| [Josh-Archer/homeassistant-addon-muse-gadget](https://github.com/Josh-Archer/homeassistant-addon-muse-gadget) | 5 | 1 | Python | 2026-11-28 | Home Assistant 插件：经 Muse Gadget SDK 把 Meta Muse 智能体桥接进智能家居 | 社区集成 |

（同类小项目还有：exrector/muse-gadget-ios（把旧 iPhone/iPad 变成 Muse gadget 的 iOS 移植，7★）、leungcheukfai/muse-gadget-zh-hant（繁中社区版 Gadget SDK，6★）、Toddoward/muse-gadget-forge（让 Muse 自己造 gadget 的技能，7★）、finik/pi-muse-bridge（3★）、taichman/muse-watch（Apple Watch 按键对讲到 Muse，4★）等，量多体量小，不逐一列表。）

## 七、同类替代产品（开源"平替"，明示对标 Muse）

| 仓库 | Stars | Forks | 语言 | 最近更新 | 一句话简介 | 关系 |
|---|---|---|---|---|---|---|
| [Anil-matcha/suparagent](https://github.com/Anil-matcha/suparagent) | 7233 | 947 | Python | 2026-12-01 | 开源自托管 AI 同事：有名字、有指令与记忆、有独立隔离电脑、动手前要你批准；自我定位为 Grok Bot、Meta Muse、Manus Cue 等的开源替代 | 竞品/替代实现 |
| [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) | 3819 | 478 | Kotlin | 2026-12-01 | 开源个人智能体，覆盖你拥有的每一台设备：一个有名字、有长期记忆的 agent 跨设备跟随 | 竞品/替代实现（命名直接借 Muse） |
| [rome-os/rome](https://github.com/rome-os/rome) | 1007 | 73 | TypeScript | 2026-12-01 | "复利型"递归智能体操作系统，自述为 Grok Bot 与 Meta Muse 的开源替代 | 竞品/替代实现 |

## 八、注册与邀请协议研究（灰色地带，仅作生态观察）

Muse 采用邀请/分区域开放，GitHub 上出现了一批研究其注册与邀请码协议的项目，fork 数异常高、star 数极低是这类仓库的典型特征。它们可能违反平台条款，帖子中只宜作现象观察、注明风险，不宜提供操作指引。

| 仓库 | Stars | Forks | 最近更新 | 一句话简介 |
|---|---|---|---|---|
| [snowfishgo/muse-protocol](https://github.com/snowfishgo/muse-protocol) | 1 | 712 | 2026-11-30 | muse.ai 注册与邀请码兑换协议研究，纯 HTTP 的 Python 实现 |
| [kakawaa/muse-JP-Reg](https://github.com/kakawaa/muse-JP-Reg) | 7 | 107 | 2026-11-28 | muse.ai 纯 HTTP 注册与邀请码"裂变" WebUI（主打日本住宅代理）；另有 rehdtkdr-stack/muse-JP-Reg-public 公开版（2★/36 forks） |

---

## 官方动态要点（可直接写进帖子，均带来源）

1. **产品发布时间线**：Muse Spark 于 2026-04-08 由 Meta Superintelligence Labs 发布，是 MSL 的首个模型；Muse Spark 1.2 与终端编程智能体 Muse Code 于 08-05 同步推出；Muse Spark 1.3 于 09-02 发布；个人智能体 **Muse 于 2026-09-08 正式上线**，由 Muse Spark 1.3 驱动。（来源：[AI Wiki 的 Muse Spark 词条时间线](https://aiwiki.ai/wiki/muse_spark)、[OpenReplay 初探](https://blog.openreplay.com/zh/meta-muse-%E5%88%9D%E6%8E%A2/)）
2. **形态与定价**：muse.ai 网页端 + iOS/Android App + WhatsApp 入口，AI 眼镜支持在路上；免费档（有额度上限）+ Power $20/月 + Maximum $100/月，订阅买的是用量而非功能。（来源：[CoAI 日本上线报道](https://ai.codigital.co.jp/en/news/meta-muse-japan/)、[人人都是产品经理深度解析](https://www.woshipm.com/evaluating/6472859.html)）
3. **区域扩张**：首发北美；2026-10-23 日本上线（北美外首个地区），10-27 新加坡上线；Connect 2026（09-23）上扎克伯格把 Muse 定为公司 AI 战略核心，并预告高级语音模式、Muse Realtime Avatar、Muse 专属邮箱地址等功能。（来源：[CoAI 报道](https://ai.codigital.co.jp/en/news/meta-muse-japan/)）
4. **模型开源动作**：2026-10-12 发布更高端模型 Muse Wonder；10-15 公开 Muse Spark Open 权重——这是社区能自托管把玩的官方 Muse 模型，facebookresearch 随即给出 SGLang megakernel 加速插件（见官方区 sgl-muse-mega）。（来源：[CoAI 报道](https://ai.codigital.co.jp/en/news/meta-muse-japan/)、[GitHub 仓库](https://github.com/facebookresearch/sgl-muse-mega)）
5. **官方开源仓库只有寥寥几个**：Gadget SDK（facebookincubator/muse-gadget-sdk，2026-10-02 创建，约一个月涨到近 3000 星，是官方生态热度最高的仓库）、Muse SDK 与研讨示例（meta-models 组织）。Muse 本体与 Muse Code 本体均未开源，开源的只是 SDK、协议文档与设备端。（来源：本清单第一部分的 GitHub 检索与 README 核验）
6. **安全架构是官方叙事重点**：每位用户的 Muse 跑在专属安全 VM 里，动作经 Sentinel 安全层审批（"Muse proposes; only Sentinel permits"），官方专门发了安全技术博客《How We Built Safety Into Muse》（2026-09-08）。（来源：[掘金架构解析（引官方博客）](https://juejin.cn/post/7688209623505272870)）
7. **澳大利亚上线（2026-11-17，2026-12-01 补记）**：Meta Newsroom 官方公告，首批本地连接器伙伴 Canva、Domain、Kogan、MECCA、Officeworks、realestate.com.au、SWEAT、ShopBack、Ticketek；同篇公告提到实时语音对话已可在移动端、网页与 Mac 使用，自定义空间 Spaces 已上线。（来源：[Meta Newsroom](https://about.fb.com/news/2026/11/muse-is-now-available-in-australia)）
8. **英国上线（2026-11-24，2026-12-01 补记）**：Meta Newsroom 官方公告，面向 18 岁以上用户，入口 iOS/Android/muse.ai/WhatsApp，免费 + 可选订阅；英国伙伴 Marks & Spencer、Debenhams Group、ASOS、Currys、Trainline、Argos、Sainsbury's、easyJet、Jet2 等。英国竞争与市场管理局（CMA）同日发表声明，提醒个人 AI 智能体受英国消费者保护法约束。（来源：[Meta Newsroom](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/)、[CMA 声明](https://competitionandmarkets.blog.gov.uk/2026/11/24/cma-statement-on-uk-launch-of-meta-muse/)）
9. **Instagram DM 集成（2026-11-24，2026-12-01 补记）**：用户可在 Instagram 私信内直接与 Muse 对话、分享帖子让其办事（加行程、找折扣等），对话以侧边聊天形式同步到 Muse App；先行覆盖美国、加拿大、墨西哥、日本、新加坡（iOS/Android）。同日上线收藏整理（Collections），先在美国、加拿大推出。（来源：[TechCrunch](https://techcrunch.com/2026/11/24/meta-brings-its-muse-ai-assistant-directly-into-instagram-dms/)）
10. **购物落地与安全争议（2026-12-01 补记）**：2026-11-23 沃尔玛 Agent Gateway 正式投入使用，Muse 可经其 Sparky 助手替用户查找并购买黑五商品，不向 Meta 分享购买历史（来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1039874/walmart-agent-gateway-meta-muse-black-friday)）。2026-11-18 路透社调查报道称，据其查阅的 Meta 内部帖子，Muse 上线初期出现过进入加密私信、编造购买信息、把对话发给错误用户等安全插曲；按媒体报道口径记录，待官方回应（来源：[Reuters](https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/)）。

---

## 排除区：同名/近名无关项目（甄别记录）

| 仓库 | Stars | 排除理由 |
|---|---|---|
| [facebookresearch/MUSE](https://github.com/facebookresearch/MUSE) | 3312 | Meta 2017 年的多语言词向量库（Multilingual Unsupervised/Supervised Embeddings），缩写恰为 MUSE，与个人智能体产品无关；是搜索中最容易误入的"官方同名"项目 |
| Muse 头环系列：[Amused-EEG/amused-py](https://github.com/Amused-EEG/amused-py)（69★）、monchote/libmuse、Idiomatic-Programmers/MuseSDK、tomov/muse-tracking-app、hoanghonn/brainmuser、tuckerisapizza/MuseSDKIntoVRChat、taysvea/Chopra---Unity 等 | — | InteraXon 公司的 Muse 脑电头环及其 SDK 生态，"Muse"是硬件产品名，与 Meta 无关 |
| [KnowledgeXLab/MUSE](https://github.com/KnowledgeXLab/MUSE) | 115 | 学术项目：经验驱动的自进化 Agent 框架（ACL 2026 Findings 论文），MUSE 为论文方法名 |
| [NeptuneHub/AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI) | 3040 | 音乐库声学分析/歌曲发现工具，"Muse"取缪斯女神义，与 Meta Muse 无关 |
| [yejiming/MuseAI](https://github.com/yejiming/MuseAI) | 722 | AI 角色扮演/故事聊天应用，与 Meta Muse 无关 |
| [yincongcyincong/MuseBot](https://github.com/yincongcyincong/MuseBot) | 1830 | 通用 IM 机器人网关（接 Telegram/Discord/飞书等到各类大模型），命名巧合，未见与 Meta Muse 的专门对接，不计入 Muse 生态 |
| Adobe Muse 相关（如 Font-Awesome-Widget-para-Adobe-Muse）、Cybook Muse 电子书（allepet/nolim-ebook-sdk） | — | Adobe 已停更的建站软件 Muse、Bookeen 电子阅读器 Muse，同名硬件/软件 |
| "museum"拼写近似噪声（如 Tswoen/Museum-AI、piashcse/compose-museum 及大量 awesome-museum 列表） | — | 关键词模糊匹配误伤，与 Muse 无关 |
| 通用 Agent 项目蹭词命中：memovai/mimiclaw（5847★）、nanobrowser/nanobrowser（14444★）、CelestoAI/celesto 等 | — | 仅在描述或话题中提及 Muse 作竞品罗列，本身与 Muse 无对接、无专门关系，不计入（明示对标且产品形态同为个人智能体的 suparagent、nanoMuse、rome 已收录于第七类） |
| ccheever/muse（2022 年） | 6 | 早年的 Facebook Connect Python 客户端，与 2026 年的 Muse 产品无关 |

---

## 检索方法与局限（供帖子作者注脚）

- 检索工具为 GitHub 官方 MCP 的 `search_repositories`，按相关性排序每组取前 30 条；长尾小仓库（尤其 0–2 星的 gadget/技能类）可能未穷尽，文中已对成串出现的小项目做合并提及。
- 2026-12-01 追加一轮 GitHub 之外的全网检索：Exa、Parallel、Keenable、You.com 四个引擎并行（主题 "Meta Muse" / "Muse Spark" / "muse.ai" / "Meta Muse agent"，合并去重），专查官方公告、新功能、区域与定价变化及一线媒体报道，补记见「官方动态要点」7–10，并已同步写入总览帖第十章。本轮未发现新的 ≥100 stars GitHub 项目或官方新仓，项目清单与篇数不变（仍 39 篇项目帖）。
- "官方"认定标准：仓库位于 Meta 控制的组织（facebookincubator / facebookresearch / meta-models）且 README 或文档站可佐证（如 muse-gadget-sdk 的 Meta 版权头、muse-code-sdk 的官方文档站与 npm 包）。meta-models 组织除两个 muse 仓库外未做全面审计，其官方属性以 Muse Code 官方文档托管于该组织域名为据。
- 所有数字为 2026-12-01 检索时点快照；stars/forks 变化较快，引用时请标注日期。
