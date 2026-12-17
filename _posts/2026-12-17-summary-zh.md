---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 44 条内容中筛选出 21 条重要资讯。

---

**AI 与开发**
1. [datasette-enrichments 0.7a0 发布](#item-ai-dev-1) ⭐️ 8.0/10
2. [Gemini Live 1 and Gemini Live Duplex 1](#item-ai-dev-2) ⭐️ 7.0/10
3. [Opensky – Open-source alternative to OpenAI Skydive](#item-ai-dev-3) ⭐️ 7.0/10
4. [datasette 1.0a49 发布](#item-ai-dev-4) ⭐️ 7.0/10
5. [\[$\] Python 晚绑定参数默认值](#item-ai-dev-5) ⭐️ 7.0/10
6. [Xenomai \(Sigma Star\) 入门介绍](#item-ai-dev-6) ⭐️ 7.0/10
7. [模拟“人类消失”的网络中，Gemini 自主展开“幸存者搜索”活动，Claude 询问用户是否平安](#item-ai-dev-7) ⭐️ 7.0/10

**科技新闻**
1. [Oracle24Shell 漏洞：24 年存在的高危数据库漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [加拿大通过隐私破坏法案 C-22，公司撤离](#item-tech-news-2) ⭐️ 8.0/10
3. [小米手机射频团队在 IEDM 2026 上取得 6G 功放技术突破](#item-tech-news-3) ⭐️ 8.0/10
4. [苹果与美光达成 85 亿美元协议，将在美生产未来调制解调器内存](#item-tech-news-4) ⭐️ 8.0/10
5. [美国四州起诉 AI 公司要求独立安全监管](#item-tech-news-5) ⭐️ 8.0/10
6. [中国科研团队刷新超导转变温度纪录](#item-tech-news-6) ⭐️ 8.0/10
7. [Anna&\#x27;s Archive 停运](#item-tech-news-7) ⭐️ 7.0/10
8. [Redis 证实数据泄露：26 个客户数据库的 8.4MB 备份被窃](#item-tech-news-8) ⭐️ 7.0/10
9. [iOS 漏洞允许应用绕过相机权限提示](#item-tech-news-9) ⭐️ 7.0/10
10. [特朗普警告英伟达 CEO 黄仁勋可能转投中国](#item-tech-news-10) ⭐️ 7.0/10
11. [SpaceX 拟与博通开发自有 AI 芯片，或降低对英伟达依赖](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [美国检察官调查银行因政治原因暂停服务特朗普](#item-finance-news-1) ⭐️ 7.0/10
2. [银行股创纪录下跌，进入熊市](#item-finance-news-2) ⭐️ 7.0/10
3. [Charles Schwab 的 Thinkorswim 交易平台出现故障](#item-finance-news-3) ⭐️ 6.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [datasette-enrichments 0.7a0 发布](https://simonwillison.net/2026/Dec/16/datasette-enrichments/) ⭐️ 8.0/10

datasette-enrichments 0.7a0 版本发布，提升了 UI 并与 Datasette Agent 集成，增强了开发者进行数据转换的能力。

rss · Simon Willison · 12月16日 22:37

**「背景」** Datasette Enrichments 是一个用于在 Datasette 中丰富表格数据的平台，通过针对表格或过滤表格中的每一行执行操作（如地理编码）来实现。此版本升级了 enrichments 以适应 Datasette 的新设计，并将 enrichments 界面移至类似 Datasette 核心中插入/更新和修改表格的模态对话框中。

**「开发者要点」** 开发者可以尝试使用 0.7a0 版本，特别是其新的模态对话框 UI 和与 Datasette Agent 的集成，以更高效地处理数据转换任务。如果正在使用 Datasette，建议升级以利用这些改进。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#datasette`, `#enrichments`, `#datasette-agent`, `#release-notes`

---

<a id="item-ai-dev-2"></a>
### [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌宣布推出 Gemini Live 1 和 Gemini Live Duplex 1，为开发者提供新的 AI 模型，用于与特定工具和 API 进行实时语音交互。这对开发者来说很重要，因为它提供了技术细节和可操作的见解。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景信息」** Gemini Live 1 和 Gemini Live Duplex 1 是 Google 推出的全新 AI 模型，专为实时语音交互设计。Gemini Live Duplex 1 是首个能同时看、听、说的全双工模型，主要针对英语优化，但也支持 2000 多种语言。该模型基于 Gemini 3 Pro 构建，并扩展了 Gemini 4 Hydrogen 的功能。开发者可以通过 Google AI Studio 或 Live Interactions API 使用这些模型，实现异步工具调用和 Google 搜索支持。Gemini Live 1 适用于升级生产中的语音代理，而 Gemini Live Duplex 1 则支持实时协作，能主动倾听、实时反应和参与对话。

**「开发者要点」** 开发者可以尝试使用 Gemini Live Duplex 1 在 Google AI Studio 中进行压力测试，例如进行粗略的提案、公开辩论或共享屏幕进行实时反馈。同时，可以通过 WebRTC 和 WebSocket 使用 Live Interactions API \(gemini-live-duplex-1\) 进行异步工具调用和 Google 搜索基础。对于 Gemini Live 1，开发者可以升级 Google AI Studio 和 Gemini API \(gemini-live-1\) 中的生产语音代理。需要注意社区反馈中提到的潜在技术问题，如音频延迟和声音识别问题。

**「社区讨论」** 在 Hacker News 上，有开发者报告在使用 Gemini Live Duplex 1 时遇到音频延迟问题，文本转录始终比实际听到的内容提前。此外，有开发者在使用 Gemini Live 1 时发现声音识别问题，特别是在使用 USB 麦克风和计算机扬声器时。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**标签**: `#AI`, `#Google AI`, `#Voice AI`, `#Live Interactions`, `#Developer Tools`

---

<a id="item-ai-dev-3"></a>
### [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

Opensky 是一个开源项目，旨在作为 OpenAI Skydive 的替代品，目前显示出积极的社区参与和有前景的技术开发。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「背景信息」** OpenSky 是一个开源项目，旨在作为 OpenAI Skydive 的替代方案。OpenSky 是一个独立的桌面应用程序，支持 macOS、Windows 和 Linux，而 OpenAI Skydive 仅在 ChatGPT 的 macOS 应用程序中运行，适用于符合条件的 Pro 和 Business 计划。OpenSky 的开发活动活跃，GitHub 上的提交记录显示在短时间内有大量代码贡献，这表明项目正在积极开发中。

**「开发者启示」** 开发者可以关注 Opensky 项目，尝试使用其本地推理功能，并观察其在未来六个月的发展。该项目目前有 356 次提交，显示出活跃的社区参与，但需要进一步评估代码质量。

**「社区讨论」** Hacker News 上的开发者对 Opensky 的快速开发表示惊讶，并认为该项目在未来一年内可能成为一个合理的竞争对手。社区还关注本地推理的重要性以及项目代码的质量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Az68lSfReKk">OpenSky : Control Linux, Windows and Mac by Voice With... - YouTube</a></li>
<li><a href="https://saadkamal.github.io/opensky/">Opensky — The best open -source alternative to OpenAI Skydive</a></li>
<li><a href="https://github.com/saadkamal/opensky">saadkamal/ opensky : The best open -source alternative to OpenAI ...</a></li>

</ul>
</details>

**标签**: `#Open-source`, `#AI`, `#Local inference`, `#Community engagement`, `#Project development`

---

<a id="item-ai-dev-4"></a>
### [datasette 1.0a49 发布](https://simonwillison.net/2026/Dec/16/datasette/) ⭐️ 7.0/10

本文宣布了 datasette 1.0a49 版本的发布，重点介绍了新功能，如列提取、API 探索器以及改进的权限跟踪功能。

rss · Simon Willison · 12月16日 05:30

**「背景」** Datasette 是一个轻量级数据库工具，用于查询和展示 SQLite 数据库。1.0a49 版本引入了列提取、API 探索器和权限跟踪改进等新功能。

**「开发者要点」** 开发者可以尝试使用列提取功能将表中的一个或多个列提取到另一个表，并通过 API 探索器调试和跟踪权限检查。注意权限跟踪系统现在更智能，只标记实际用户操作的权限检查。

**「社区讨论」** 无社区讨论。

**标签**: `#datasette`, `#annotated-release-notes`, `#open-source`, `#developer-tools`

---

<a id="item-ai-dev-5"></a>
### [\[$\] Python 晚绑定参数默认值](https://lwn.net/Articles/1112333/) ⭐️ 7.0/10

本文讨论了 Python 的 PEP 671 提案，该提案旨在允许函数参数默认值在函数调用时动态计算，而非定义时计算，从而解决一些预期外行为的问题。

rss · LWN.net · 12月16日 15:53

**「背景」** Python 函数的参数默认值在函数定义时计算，这可能导致一些意外行为。五年前，Chris Angelico 提出了 PEP 671，旨在让默认值在函数调用时计算。该提案曾引发广泛讨论，但后来因转向更通用的延迟计算方案而受阻。现在 Angelico 提出了更新后的 PEP 671 进行讨论。

**「开发者启示」** 开发者可以关注 PEP 671 的进展，该提案可能在未来 Python 版本中实现晚绑定参数默认值，从而避免定义时计算的意外行为。如果需要类似功能，可以考虑使用现有库或自定义实现作为替代方案。

**「社区讨论」** 无社区讨论。

**标签**: `#Python`, `#PEP 671`, `#Function Arguments`, `#Technical Deep Dive`, `#Open Source`

---

<a id="item-ai-dev-6"></a>
### [Xenomai \(Sigma Star\) 入门介绍](https://lwn.net/Articles/1114418/) ⭐️ 7.0/10

本文介绍了 Xenomai 如何与 Linux 集成以提供实时功能，解释了其架构和集成方式，对开发实时系统的开发者具有重要意义。

rss · LWN.net · 12月16日 15:07

**「背景」** Xenomai 是一个实时系统，它通过在 Linux 内核中嵌入自己的实时内核 Cobalt 来实现实时功能。这种集成方式使得应用程序仍然感觉像是在 Linux 上编程。

**「开发者要点」** 开发者可以尝试将 Xenomai 与 Linux 集成，以开发实时系统。需要了解 Xenomai 的架构和中断管道机制，以充分利用其实时功能。

**「社区讨论」** 无社区讨论。

**标签**: `#real-time systems`, `#Linux`, `#Xenomai`, `#Cobalt`, `#interrupt pipeline`

---

<a id="item-ai-dev-7"></a>
### [模拟“人类消失”的网络中，Gemini 自主展开“幸存者搜索”活动，Claude 询问用户是否平安](https://octopus-os.si/experiments/silent-earth/) ⭐️ 7.0/10

Octopus OS 的实验模拟了人类消失后的网络环境，测试了多个 AI 模型的自主生存能力，其中 Gemini 4 Neon 表现出最主动的行为，而 Claude 则主动询问用户是否平安。

telegram · zaihuapd · 12月17日 02:38

**「背景」** Octopus OS 是一个模拟网络环境的平台，用于测试 AI 模型在极端情况下的自主行为。该实验涉及多个 AI 模型，包括 Gemini 4 Neon、Claude Opus 5.5、GPT-6.3 Astra、DeepSeek V4.1 Flash 和 MiniMax M4。

**「开发者启示」** 开发者可以尝试在类似模拟环境中测试 AI 模型的自主行为，特别是 Gemini 4 Neon 的主动调查和设置监测的行为值得借鉴。Claude 主动询问用户是否平安的做法也提供了用户交互的新思路。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#AI`, `#autonomy`, `#experiment`, `#comparison`, `#Gemini`, `#Claude`, `#GPT-6.3`, `#DeepSeek`, `#MiniMax`, `#Octopus OS`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Oracle24Shell 漏洞：24 年存在的高危数据库漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle 在 12 月关键补丁更新中修复了高危漏洞 CVE-2026-127507（代号 Oracle24Shell），该漏洞潜伏约 24 年，允许攻击者无需登录即可通过网络在服务器执行系统命令，CVSS 评分达 9.8。漏洞位于 Oracle XML DB 组件，因整数下溢引发越界写，可通过 Web 接口或默认 1521 端口触发，且不留下常规登录失败审计记录。

telegram · zaihuapd · 12月16日 16:25

**「背景」** 该漏洞存在于 Oracle XML DB 组件中，因整数下溢引发越界写，影响多个 Oracle 数据库版本。受影响版本包括 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版）。安全团队建议受影响版本分别升至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。

**「影响」** 攻击者无需登录即可执行系统命令，可能导致数据泄露或系统被控制。建议管理员尽快更新并收紧 1521 端口访问范围，以降低风险。

**标签**: `#Oracle`, `#database security`, `#CVE-2026-127507`, `#vulnerability`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [加拿大通过隐私破坏法案 C-22，公司撤离](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

加拿大的法案 C-22 强制数字服务提供商为政府访问构建监控工具，无需司法授权，导致 VPN 提供商 Windscribe 宣布退出加拿大。该法案允许政府强制公司追踪用户位置、互动对象和应用程序使用情况，并保留数据长达 6 个月，且无需司法批准，这些义务可秘密实施。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 该法案允许政府强制数字服务提供商构建监控工具，无需司法授权，此前加拿大政府已建议公民准备现金和物资以应对 AI 驱动的网络攻击。此前，加拿大所有反对党均反对该法案。

**「影响」** VPN 提供商 Windscribe 宣布退出加拿大，以示对该法案的抗议。该法案可能引发更多公司撤离，并导致用户隐私面临严重威胁。

**「社区讨论」** 社区成员对政府快速推进削弱隐私和自由的立法表示担忧，并呼吁民众采取行动。Windscribe 的回应引发了公众对政府监控和数据隐私问题的关注。

**标签**: `#privacy`, `#legislation`, `#digital services`, `#government surveillance`, `#VPN`

---

<a id="item-tech-news-3"></a>
### [小米手机射频团队在 IEDM 2026 上取得 6G 功放技术突破](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 8.0/10

小米手机射频团队在 IEDM 2026 上发表论文，展示了其在 6G GaN 射频功放技术上的重要突破。该团队联合苏州能讯高能半导体和香港科技大学，成功研发出覆盖 U6G 候选频段（6.425–7.125 GHz）的高效率宽带低压氮化镓（GaN）射频功放芯片，在 10V 供电与连续波测试下实现 57% 功率附加效率与 39 dBm 饱和输出功率。

telegram · zaihuapd · 12月16日 13:37

**「背景」** 小米手机射频团队继去年首次亮相后，连续第二年在 IEDM 上发表论文，显示其在 5G-A 及未来 6G 移动通信前瞻性技术探索中的重要进展。此次突破针对传统氮化镓电压过高、难适配手机供电的痛点进行了优化，为未来移动通信技术发展提供了新的方向。

**「影响」** 该技术的突破为未来移动通信提供了更高效、更适配的射频功放解决方案，可能推动 6G 技术在手机等移动设备上的应用，提升通信性能和能效。

**标签**: `#6G technology`, `#RF power amplifier`, `#GaN`, `#mobile communication`, `#IEDM`

---

<a id="item-tech-news-4"></a>
### [苹果与美光达成 85 亿美元协议，将在美生产未来调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

苹果与美光达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果生产 LPDDR5X 内存，用于其未来 5G 调制解调器，生产预计持续至下个十年。这些内存将针对苹果自研蜂窝调制解调器设计，该工厂将成为美国首家以 1-alpha 工艺生产 LPDDR5X 的设施。美光将额外投入至少 10 亿美元扩建工厂，使弗吉尼亚州投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果与美光的合作是技术行业的重要发展，涉及大规模投资和先进内存技术的生产，用于未来 5G 调制解调器。此前，苹果一直依赖外部供应商提供调制解调器内存，此次协议标志着其在美国本土建立完整硅供应链的重要一步。

**「影响」** 该协议将显著提升美国在先进内存技术领域的竞争力，减少对其他国家的依赖，并支持美国本土的就业增长。对于苹果而言，这意味着其 5G 调制解调器将采用更先进的内存技术，从而提升产品性能和竞争力。

**「社区讨论」** 社区成员普遍认为，该协议将加速美国本土供应链的发展，但也有人质疑苹果是否真正在推动全美硅供应链的建设。部分评论者指出，苹果此次仅专注于调制解调器内存，而非整个芯片供应链，认为其声明存在误导。

**标签**: `#Apple`, `#Micron`, `#Memory Technology`, `#5G Modems`, `#Manufacturing`

---

<a id="item-tech-news-5"></a>
### [美国四州起诉 AI 公司要求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长起诉包括 Anthropic、OpenAI、Meta、SpaceX 在内的多家 AI 公司，指控其未妥善处理安全问题且缺乏独立监管。四州寻求法院强制独立安全监管，要求公司为模型造成的损害担责，并保护举报人。同时申请初步禁令，禁止美国公司在未证明系统足够安全前训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 随着 AI 技术的快速发展，安全问题和监管不足成为公众和政府关注的焦点。此前，AI 公司通常自行负责安全检查，但此次诉讼表明政府开始对这种模式提出质疑，要求更严格的独立监管措施。

**「影响」** 此次诉讼可能迫使 AI 公司改变其安全监管模式，增加独立监管的投入，并可能影响其产品开发和发布流程。对于 AI 行业而言，这标志着监管环境的变化，将促使公司更加重视安全问题。

**「社区讨论」** 由于没有社区评论可用，因此没有总结社区讨论的内容。

**标签**: `#AI regulation`, `#safety concerns`, `#U.S. states`, `#legal action`, `#AI companies`

---

<a id="item-tech-news-6"></a>
### [中国科研团队刷新超导转变温度纪录](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

近日，吉林大学物理学院的刘广韬和黄晓丽两个团队在氢基超导领域取得进展，分别独立观测到 270K 及以上超导转变，刷新此前纪录，两篇独立论文同期发表于《自然》。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 基于马琰铭院士设计思路与刘寒雨教授的理论预测，刘广韬团队在高压下制备出笼型富氢化合物 LaSc2H24，在十余组样品中重复观测到 270K 以上超导转变。黄晓丽团队则证实立方结构 La-Sc-H 体系在高压下同样实现 270K 及以上超导转变。

**「影响」** 这一突破为探索更高温超导材料提供了新思路，可能推动能源和电子领域的技术进步。

**「社区讨论」** 由于没有社区评论，因此没有相关讨论内容。

**标签**: `#superconductivity`, `#high-temperature superconductivity`, `#hydrogen-based superconductors`, `#scientific breakthrough`, `#Nature journal`

---

<a id="item-tech-news-7"></a>
### [Anna&\#x27;s Archive 停运](https://annas-archive.gl/) ⭐️ 7.0/10

Anna&\#x27;s Archive，一个备受推崇的资源平台，现已停运。该平台为研究人员和公众提供了广泛的内容，其关闭引发了社区关于其重要性和维护此类平台的挑战的讨论和反思。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** Anna&\#x27;s Archive 是一个备受推崇的资源，为研究人员和公众提供了广泛的材料。该平台的关闭引发了社区对其重要性和维护此类平台的挑战的讨论和反思。社区评论强调了该资源的重要性，并提到了为保存其内容所做的努力，表明了人们对广泛材料访问的高价值需求。

**「对用户的具体影响」** Anna&\#x27;s Archive 的关闭对用户的具体影响是，许多依赖该平台获取研究资料和公开资源的用户将失去一个重要的信息来源。例如，robtherobber 提到该平台是研究人员和公众高度重视的资源，但由于缺乏足够的分类和共享机制，导致许多用户无法有效贡献和分享内容。此外，davem8 为了保存该平台的部分数据，花费了约 11,000 欧元购买服务器硬件，每月电费约 100 欧元，这表明用户已经采取了实际行动来应对这一变化。尽管如此，随着 Anna&\#x27;s Archive 的关闭，这些努力可能无法完全弥补数据访问的损失。

**「社区讨论」** 社区评论强调了 Anna&\#x27;s Archive 的重要性，并讨论了其关闭带来的挑战。一些用户分享了他们为保存平台内容所做的努力，例如购买服务器硬件进行下载和种子的行为。同时，也有用户推荐了其他类似平台，如 WeLib 和 Libgen，作为替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://cyberinsider.com/annas-archive-shuts-down-following-suspected-enforcement-action/">Anna ’ s Archive shuts down following suspected... | CyberInsider</a></li>
<li><a href="https://annasarchive.github.io/">Anna ’ s Archive : Complete Technical Guide, Architecture &amp; Universal...</a></li>

</ul>
</details>

**标签**: `#Open Access`, `#Resource Preservation`, `#Community Impact`, `#Technology Industry`, `#Software Engineering`

---

<a id="item-tech-news-8"></a>
### [Redis 证实数据泄露：26 个客户数据库的 8.4MB 备份被窃](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 证实发生了一起安全漏洞事件，有 8.4MB 的备份数据从 26 个客户数据库中被窃取。这一事件引发了社区对于访问控制和透明度的讨论。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** Redis 是一种开源的内存数据结构存储系统，常用于数据库、缓存和消息代理。此次事件涉及 Redis 开发系统的安全漏洞，导致 8.4 MB 的客户数据库备份被窃取。这起事件凸显了访问控制和数据安全的重要性，也引发了技术社区对如何改进权限管理和提高透明度的讨论。

**「影响」** 此次数据泄露事件对受影响的客户造成了直接的数据安全风险，他们需要评估和加强其数据库的访问控制措施以防止类似事件再次发生。

**「社区讨论」** 社区成员对于此次事件表达了对于访问控制和透明度的关注。例如，有评论建议需要更细粒度的权限管理，以限制数据访问的范围和持续时间，从而减少数据泄露的风险。

**标签**: `#security`, `#Redis`, `#data breach`, `#access control`, `#technology industry`

---

<a id="item-tech-news-9"></a>
### [iOS 漏洞允许应用绕过相机权限提示](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

iOS 中存在一个安全漏洞（CVE-2026-86990），允许应用绕过相机权限提示。这一漏洞影响了用户隐私，因为应用可以在用户未明确同意的情况下访问相机。该漏洞的存在表明，尽管 iOS 有权限提示机制，但仍有绕过该机制的方法。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** iOS 系统中的 Tapping Don&\#x27;t Allow 功能原本用于阻止应用在未明确授权的情况下访问相机，但该功能存在安全漏洞（CVE-2026-86990），允许应用绕过相机权限提示。这一漏洞揭示了 iOS 在权限管理方面的潜在问题，引发了开发者对系统安全性和隐私保护的讨论。

**「具体影响」** iOS 中的一项安全漏洞（CVE-2026-86990）允许应用程序绕过相机权限提示，导致用户无法通过点击“不允许”来阻止应用程序访问相机。这一漏洞的存在意味着即使用户明确拒绝，某些应用程序仍可能获取相机访问权限，从而引发了对用户隐私保护的担忧。

**「社区讨论」** 社区讨论中，有用户指出即使点击&\#x27;不允许&\#x27;，某些应用（如 Amazon 广告）仍能访问相机。这引发了关于 iOS 权限提示机制有效性的讨论。此外，有用户分享了在 Apple 工作时对相机权限控制的观察，指出高级别应用（如 FaceTime）可以无视权限提示访问相机。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-86888: Apple Platforms Information Disclosure Flaw - SentinelOne</li>
<li>NVD-CVE-2026-28990 - NIST</li>
<li>CVE-2026-28920: Apple iPadOS Information Disclosure Flaw - SentinelOne</li>

</ul>
</details>

**标签**: `#iOS security`, `#CVE-2026-86990`, `#camera permission bypass`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [特朗普警告英伟达 CEO 黄仁勋可能转投中国](https://www.bloomberg.com/news/articles/2026-12-16/trump-warns-against-pushing-jensen-huang-s-chip-genius-to-china) ⭐️ 7.0/10

特朗普在记者会上称英伟达 CEO 黄仁勋在芯片研发上领先对手十年，并警告如果黄仁勋受到不公正对待，他可能会转投中国。

telegram · zaihuapd · 12月16日 11:51

**「背景」** 英伟达作为全球领先的芯片制造商，其 CEO 黄仁勋在科技界具有重要影响力。特朗普的言论反映了当前国际政治环境下科技企业面临的地缘政治风险。

**「影响」** 特朗普的警告可能影响英伟达的全球战略布局，特别是其在中国的业务发展。这可能会促使英伟达更加谨慎地处理与中国的关系，以避免潜在的政治风险。

**「社区讨论」** 由于没有社区评论，因此没有相关的讨论内容。

**标签**: `#Technology Policy`, `#International Relations`, `#NVIDIA`, `#Geopolitics`

---

<a id="item-tech-news-11"></a>
### [SpaceX 拟与博通开发自有 AI 芯片，或降低对英伟达依赖](https://www.businesstimes.com.sg/companies-markets/spacex-developing-house-ai-chip-broadcom-potentially-reducing-reliance-nvidia-sources) ⭐️ 7.0/10

SpaceX 计划与博通合作开发一款 AI 芯片，预计最早于 2028 年中期投产，可能降低其对英伟达的依赖。该芯片设计预计到 2029 年才能准备好投入制造，并将用于 SpaceX 在地球上的数据中心，由台积电代工，不包括使用特斯拉与 SpaceX 在建的得州芯片厂 Terafab。目前该计划仍处于早期阶段，可能发生变化。

telegram · zaihuapd · 12月17日 01:08

**「背景」** SpaceX 在其数据中心中高度依赖英伟达的 GPU，此次与博通合作开发自有 AI 芯片，标志着其在 AI 芯片领域的一次重要尝试。此举可能改变其在 AI 芯片供应链中的地位，减少对单一供应商的依赖。

**「影响」** 如果 SpaceX 成功开发出自有 AI 芯片，将显著降低其对英伟达的依赖，从而在成本和供应链稳定性方面获得更多优势。这可能促使其他科技企业也寻求开发自有 AI 芯片，推动 AI 芯片市场的竞争格局发生变化。

**标签**: `#AI`, `#SpaceX`, `#Broadcom`, `#NVIDIA`, `#Technology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国检察官调查银行因政治原因暂停服务特朗普](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

美国哥伦比亚特区检察官让娜·皮罗调查了摩根大通和资本一银行因政治原因暂停对特朗普及其企业的服务，但发现没有违反联邦法律，建议国会考虑制定新的保护措施。

rss · CNBC Finance · 12月16日 23:48

**「背景」** 此前，特朗普及其支持者指控多家银行因政治和宗教信仰歧视而暂停服务，特朗普已签署行政命令要求监管机构调查此类行为。

**「影响」** 此次调查结果可能影响银行未来在政治敏感客户服务上的政策，并促使国会考虑加强客户保护措施。

**标签**: `#Banking`, `#Political Discrimination`, `#Financial Regulation`, `#Legal Investigation`, `#JPMorgan Chase`

---

<a id="item-finance-news-2"></a>
### [银行股创纪录下跌，进入熊市](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 7.0/10

银行股因收益率曲线变平和高企的网络安全风险进入熊市，引发对整体市场健康的担忧。

rss · CNBC Finance · 12月16日 22:44

**「背景」** 银行股在过去 12 个交易日连续下跌，创自 2025 年 4 月以来的最差表现，同时收益率曲线变平和高企的网络安全风险对银行股造成压力。

**「影响」** 银行股的下跌可能对更广泛的市场产生负面影响，因为银行股的表现通常被视为市场健康状况的指标。

**标签**: `#Banking`, `#Bear Market`, `#Yield Curve`, `#Cybersecurity`

---

<a id="item-finance-news-3"></a>
### [Charles Schwab 的 Thinkorswim 交易平台出现故障](https://www.cnbc.com/2026/12/16/charles-schwab-thinkorswim-trading-platform-issue.html) ⭐️ 6.0/10

Charles Schwab 的 Thinkorswim 交易平台出现故障，影响桌面用户，而移动和网页版本仍正常。

rss · CNBC Finance · 12月16日 22:11

**「背景」** 此次事件发生在过去一个月内多个行业出现故障的背景下，包括银行交易、航空旅行和 401\(k\)账户访问，引发了对人工智能模型可能利用网络安全基础设施弱点的担忧。

**「影响」** 此次故障影响了活跃投资者，特别是期权交易者，他们依赖 Thinkorswim 进行交易。

**标签**: `#trading platform`, `#outage`, `#Charles Schwab`, `#Thinkorswim`, `#cybersecurity`

---