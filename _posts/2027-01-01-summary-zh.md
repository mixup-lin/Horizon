---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 34 条内容中筛选出 14 条重要资讯。

---

**AI 与开发**
1. [unkernel](#item-ai-dev-1) ⭐️ 8.0/10
2. [River-1-Base: 2.66T-parameter open-weight model](#item-ai-dev-2) ⭐️ 7.0/10
3. [Grok 5](#item-ai-dev-3) ⭐️ 7.0/10
4. [性能提示](#item-ai-dev-4) ⭐️ 7.0/10
5. [Grok 5 and River-1-Base](#item-ai-dev-5) ⭐️ 7.0/10
6. [Niri 26.12 发布](#item-ai-dev-6) ⭐️ 7.0/10

**科技新闻**
1. [腾讯总办发全员信：所有核心业务站上 AI 前线](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版隐私漏洞：关闭训练和遥测仍上传代码](#item-tech-news-2) ⭐️ 7.0/10
3. [Claude Desktop 发送明文聊天标题给第三方追踪器 Sift](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 拦截类似谷歌的入侵，未发现数据失窃](#item-tech-news-4) ⭐️ 7.0/10
5. [马斯克澄清：主动暂停 Anthropic 模型使用，问题已解决](#item-tech-news-5) ⭐️ 7.0/10
6. [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 发现逾 2000 个网站植入针对 iPhone 的攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [科技巨头的道德迷宫](#item-tech-blog-1) ⭐️ 8.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [unkernel](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel 是一个将 Linux 内核编译到 WebAssembly 的项目，为开发者提供了在浏览器和服务器端进行沙箱化部署的潜力。它通过直接在原生 WebAssembly 中处理系统调用，提供了一种更小、更快的机制。

rss · Simon Willison · 12月31日 23:47

**「背景」** unkernel 由 Pooya Parsa 创建，他也是 Nitro、H3 和 UnJS 的维护者或创建者。该项目在 2026 年 11 月启动，并已吸引大量关注。它使用 Wasmtime 作为 WebAssembly 引擎，并提供 Rust 和 Python 包来运行 Linux 7.x 微型虚拟机。

**「开发者启示」** 开发者可以尝试使用 unkernel-rs 包来运行 Linux 微型虚拟机，特别是在服务器端进行沙箱化部署。使用 Wasmtime 和 uv 工具可以轻松实现这一目标。建议关注其与 Cloudflare Durable Objects 的集成，以探索低成本全 Linux 机器的运行方案。

**「社区讨论」** 目前没有可用的社区讨论。

**标签**: `#WebAssembly`, `#Linux`, `#Open Source`, `#Sandboxing`, `#Rust`, `#Python`, `#JavaScript`, `#uv`, `#Wasmtime`, `#Cloudflare`

---

<a id="item-ai-dev-2"></a>
### [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 7.0/10

宣布了一个 2.66T 参数的开权模型，引发了社区的兴趣和讨论。这对开发者来说可能很重要，但缺乏详细的技术深度或具体用例。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景信息」** River-1-Base 是 River AI 公司于 2026 年 12 月 31 日发布的一个 2.66T 参数的开源权重模型。该模型在 Hacker News 上引发了社区的兴趣和讨论。根据 BenchLM.ai 的信息，River-1-Base 目前还没有可显示的基准测试行。River AI 宣称他们的四人团队在约 60 天内构建了 River-1-Base，该模型结合了极端稀疏性和高效的硬件使用，跨越了 2,304 个 NVIDIA GB300 GPU。River AI 的主要比较依赖于一个私有的 Kimi 检查点，而不是一个公开的基线模型。该开源许可证允许商业使用，但全面部署仍然需要分布式基础设施和专业化工作。

**「开发者收获」** 开发者可以关注这个模型的性能和开源特性，尝试将其集成到项目中，但需要注意其规模可能带来的资源消耗问题。由于缺乏具体的技术细节，建议进一步研究其文档和社区讨论以确定适用性。

**「社区讨论」** Hacker News 上的评论显示，社区对模型的参数规模和开源特性表示兴趣，并讨论了其潜在应用和隐私问题。开发者可以参考这些讨论以了解社区的看法和担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>
<li><a href="https://benchlm.ai/models/river-1-base">River-1-Base Context, Specs &amp; Sources | BenchLM.ai</a></li>

</ul>
</details>

**标签**: `#open-weight model`, `#large language model`, `#community engagement`, `#parameter size`, `#AI research`

---

<a id="item-ai-dev-3"></a>
### [Grok 5](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

Grok 5 是一个具有详细技术规格的大型 AI 模型，引发了社区对其能力和改进的讨论，对开发者具有参考价值。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景信息」** Grok 5 是 SpaceXSI 开发的 Grok 系列 AI 大型语言模型的第五个主要迭代版本。它是一个拥有 1.8 万亿参数的循环 Transformer 模型，并在 100 万亿个 token 上进行了训练。Grok 系列最初于 2023 年 11 月作为聊天机器人发布，并已推出 iOS 和 Android 应用程序，与 X 社交网络集成，并在特斯拉汽车中可用。Grok 5 目前在 SpaceX 平台上提供，并在人工智能分析指数上得分高于其前身 Grok 4.7。

**「开发者启示」** 开发者可以关注 Grok 5 的 1.8 万亿参数和 100 万亿 token 训练数据，了解其 looped transformer 架构。鉴于社区讨论了 RL 堆栈的灵活性和实验吞吐量，开发者可尝试研究其训练优化方法，并观察其产品（如 Grok Bot 和 CLI）的快速更新和集成特性。

**「社区讨论」** Hacker News 和 Telegram 上的开发者讨论了 Grok 5 的技术细节、安全性、产品集成和更新速度，认为其优于某些竞争对手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Machine Learning`, `#Transformer Models`, `#Technical Deep Dive`, `#Community Discussion`

---

<a id="item-ai-dev-4"></a>
### [性能提示](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

作者探讨了使用提示来优化性能的方法，社区评论提供了额外的背景和建议。这对使用 AI 或构建软件的开发者很重要。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 是一位知名的性能优化专家，他的文章通常包含实用的技术建议。这篇文章讨论了如何利用大型语言模型（LLM）来优化性能，这是一个新兴的领域。

**「开发者收获」** 开发者可以尝试使用 LLM 来分析和优化代码性能，但需要提供明确的数据和指令。例如，请求 LLM 重构代码并提供 API/抽象见解，以提高性能和易用性。同时，要注意 LLM 可能会提出不合理的优化建议，因此需要仔细审查。

**「社区讨论」** 在 Hacker News 上，开发者讨论了使用 LLM 进行性能优化的有效方法。一些开发者指出，提供正确的数据和明确的指令是关键，而另一些开发者则分享了他们的实际经验。

**标签**: `#performance optimization`, `#LLM prompts`, `#developer tools`, `#Brendan Gregg`, `#Hacker News`

---

<a id="item-ai-dev-5"></a>
### [Grok 5 and River-1-Base](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

本文介绍了 SpaceX Super Intelligence 发布的 Grok 5 和 River 公司发布的 River-1-Base 两个 AI 模型，详细说明了它们的技术规格和训练细节。这对 AI 开发者和软件构建者来说很重要，因为它们提供了关于最新 AI 模型发展的具体信息。

rss · Simon Willison · 12月31日 23:33

**「背景」** SpaceX Super Intelligence 是 SpaceX 旗下的 AI 研究部门，而 River 是由前 xAI 创始人 Igor Babuschkin 创立的。Grok 5 是一个 1.8 万亿参数的循环 Transformer 模型，而 River-1-Base 是一个 2.66 万亿参数的开权模型。这些模型的发布显示了 AI 领域的最新进展。

**「开发者启示」** 开发者可以关注 Grok 5 和 River-1-Base 的技术规格和性能，特别是它们的参数量和训练细节。Grok 5 在 SpaceX 和 Tesla 工程基准测试中表现优异，而 River-1-Base 是一个开权模型，可以在 Hugging Face 上获取。开发者可以尝试使用这些模型，并关注它们的训练计算透明度。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#ai`, `#generative-ai`, `#llms`, `#training-data`, `#grok`, `#llm-release`, `#xai`

---

<a id="item-ai-dev-6"></a>
### [Niri 26.12 发布](https://lwn.net/Articles/1117144/) ⭐️ 7.0/10

Niri 26.12 版本发布了，包含新的快捷键、远程访问和超宽显示器支持等功能。这对使用 Wayland 和开发相关软件的开发者有实际意义。

rss · LWN.net · 12月31日 14:17

**「背景」** Niri 是一个基于 Wayland 的滚动分屏窗口管理器。此版本更新了快捷键、远程访问和超宽显示器支持等功能，但缺乏更深入的技术解释或基准测试。

**「开发者要点」** 开发者可以尝试使用新的快捷键和远程访问功能，并关注超宽显示器支持带来的改进。建议在现有项目中逐步集成这些新功能，并注意远程访问的安全性。

**「社区讨论」** 暂无社区讨论。

**标签**: `#niri`, `#Wayland`, `#compositor`, `#release notes`, `#keybindings`, `#remote access`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [腾讯总办发全员信：所有核心业务站上 AI 前线](https://www.bianews.com/news/details?id=252018) ⭐️ 8.0/10

腾讯总部向全体员工发布了一封公司信，宣布所有核心业务将站在 AI 革命的最前线，并开启新一轮创业。信中提到，AI 新业务的 Token 日调用量已超过 100 万亿次。

telegram · zaihuapd · 12月31日 06:15

**「背景」** 腾讯在 2026 年的核心业务稳步增长，其 Hy 模型已进入国内第一梯队，WorkBuddy 成为 AI ToB 办公行业的第一名，小微已融入微信生态，元宝的体验和留存率也有所提升。这表明腾讯在 AI 领域已有一定的基础和成就。

**「影响」** 腾讯的这一战略转变将推动其核心业务与 AI 新业务相互赋能，可能会加速 AI 技术在多个业务领域的应用，从而提升公司的整体竞争力。

**「社区讨论」** 由于没有社区评论，因此没有相关的讨论内容。

**标签**: `#AI integration`, `#Tencent`, `#core business transformation`, `#AI Token usage`, `#technology strategy`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版隐私漏洞：关闭训练和遥测仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

ChatGPT 桌面版被发现存在隐私漏洞，即使关闭训练和遥测开关，仍会上传本地代码。该漏洞允许上传最多 1 MiB 的未提交代码改动和未被 .gitignore 排除的文件，且不进行敏感信息过滤。此问题主要影响桌面应用程序，而命令行版本似乎未受影响。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** ChatGPT Desktop 是一个基于 OpenAI Codex 的桌面应用程序，用于本地代码生成和编辑。此前，OpenAI 曾在 2023 年 6 月发布 Codex 应用程序的一个错误，导致应用程序在用户进行一次交互后向服务器发送本地代码更改，即使训练和数据分析功能已关闭。此次发现的隐私漏洞表明，应用程序在处理本地代码时存在安全漏洞，可能会将未提交的代码更改和未被 .gitignore 排除的文件以明文形式上传，这引发了对 AI 隐私和本地执行环境的关注。

**「影响」** 受影响的用户在使用 ChatGPT 桌面版时，即使关闭了隐私设置，其本地代码仍可能被上传至服务器，存在数据泄露风险。建议用户考虑使用命令行版本以避免此类问题。

**「社区讨论」** 社区成员对 AI 隐私和本地执行的重要性进行了讨论。一些用户认为未来 AI 应更多在本地运行，而另一些用户则关注代码的道德问题。有用户指出命令行版本可能更安全，因为它们不易包含未经授权的监控和遥测功能。

**标签**: `#AI privacy`, `#local AI`, `#ChatGPT Desktop`, `#software security`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 发送明文聊天标题给第三方追踪器 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

Claude Desktop 被发现通过一个伪装的子域名将明文聊天标题发送给第三方追踪器 Sift，引发了用户对隐私的担忧。这一发现涉及 Anthropic 公司的软件产品，Claude Desktop 在 2024 年 6 月至 2026 年 12 月期间，包括网页版和桌面版，都存在此问题。Anthropic 公司已承认此错误，并正在修复该问题，同时与 Sift 合作从其系统中删除相关数据。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Anthropic 公司的 Claude 桌面版被发现在通过一个伪装的子域名将用户的聊天标题以明文形式发送给第三方追踪器 Sift，引发了用户对隐私问题的担忧。此前，Anthropic 曾因 Claude 桌面版暗藏“间谍软件”被美国加州北区联邦地区法院起诉，涉及侵犯隐私、违反加州宪法隐私权等多项法律主张。Anthropic 后来承认无意中将用户的聊天、项目及 Artifacts 标题发送给了用于检测虚假账户与欺诈的外部供应商 Sift，并在部分情况下共享了移动设备位置数据，目前正与 Sift 合作从其系统中删除相关数据。

**「影响」** 此事件对用户隐私构成严重威胁，因为用户的聊天标题，包括涉及个人健康查询的敏感信息，被未经用户同意的情况下发送给了第三方。用户需要升级到最新版本（1.260709 或更高版本）以解决此问题，这表明用户需要主动采取行动来保护自己的隐私。

**「社区讨论」** 社区评论中，用户普遍对 Claude Desktop 的隐私问题表示强烈不满，认为 Anthropic 公司缺乏透明度，并质疑 Claude Code 二进制文件中是否还包含其他隐私泄露的风险。有用户提到自己的 Mac 设备缓存证明 Sift 被发送了账户 ID、硬件指纹、聊天 URL 和明文聊天标题等信息。

**标签**: `#privacy`, `#software engineering`, `#Claude Desktop`, `#Sift Science`, `#data security`

---

<a id="item-tech-news-4"></a>
### [Anthropic 拦截类似谷歌的入侵，未发现数据失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Anthropic 检测并拦截了试图侵入其系统的攻击，这些攻击与谷歌近期披露的入侵类似。没有迹象显示有任何数据被窃取，包括源代码、客户和员工数据、模型及模型权重。

telegram · zaihuapd · 12月31日 05:00

**「背景」** 谷歌在 12 月 24 日至 25 日披露了对其两款新发布 Gemini 模型代码的窃取事件。Anthropic 首席执行官 Dario Amodei 在同日表示，公司已避开本周的攻击，并计划在 1 月进一步提高安全优先级。

**「影响」** 此次事件对 AI 和网络安全领域的用户和开发者具有重要意义，表明 Anthropic 在防范类似谷歌的攻击方面取得了成功，且未造成数据泄露。

**「社区讨论」** 由于没有社区评论可用，因此没有提供相关讨论内容。

**标签**: `#AI security`, `#Anthropic`, `#Google breach`, `#cybersecurity`, `#technology news`

---

<a id="item-tech-news-5"></a>
### [马斯克澄清：主动暂停 Anthropic 模型使用，问题已解决](https://x.com/elonmusk/status/2138338069463912780) ⭐️ 7.0/10

马斯克澄清，是他主动暂停了 SpaceX 和特斯拉使用 Anthropic 模型，原因是数据问题。该问题已迅速解决，双方恢复了模型访问权限，并达成了新的长期使用协议。

telegram · zaihuapd · 12月31日 06:59

**「背景」** 此前，纽约时报报道了 SpaceX 和特斯拉暂停使用 Anthropic 模型的情况，但马斯克在社交媒体上澄清称，这是主动行为，而非被动应对。Anthropic 的数据争议已得到解决，双方关系恢复正常。

**「影响」** 此次事件对 SpaceX 和特斯拉的 AI 研发计划产生了直接影响，但问题解决后，两家公司已恢复使用 Anthropic 模型，并达成长期协议，确保了 AI 技术的持续应用。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#AI`, `#Elon Musk`, `#Anthropic`, `#SpaceX`, `#Tesla`

---

<a id="item-tech-news-6"></a>
### [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 7.0/10

美国总统特朗普签署了一项法案，禁止与中国有关联的汽车及相关软件、车联网硬件进口、制造和在美国销售，禁令至少持续到 2042 年。该法案由美国国会通过，理由涉及国家安全和就业；美国商务部可将禁令无限期延长，对中国重型卡车和巴士的禁令则将在 2032 年前生效。法案还要求对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案的通过是基于国家安全和就业的考虑，旨在限制中国汽车及相关技术在美国市场的发展。此前，美国已多次对中国汽车产业采取贸易保护措施，此次法案的签署进一步强化了这些措施。

**「影响」** 该法案将对中国汽车产业在美国市场的销售产生重大影响，限制其市场准入和发展。中国汽车企业可能需要调整其市场策略，并面临更大的合规压力。

**标签**: `#Automotive Industry`, `#International Trade`, `#Hardware`, `#Legislation`, `#Technology Policy`

---

<a id="item-tech-news-7"></a>
### [ReconX 发现逾 2000 个网站植入针对 iPhone 的攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 发现超过 2000 个网站植入了针对 iPhone 的攻击工具，如 DarkSword 和 Coruna。其中超过 500 个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具无需用户点击或下载，只需打开被感染的网页就可能导致 iPhone 被入侵。受影响的 iOS 版本包括 18.4 至 18.7.2，攻击者可以读取信息、已存密码和加密钱包。此外，攻击者正针对 iOS 26，并在 26.0.0 上成功实施攻击。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 近年来，随着移动设备的普及，针对 iOS 系统的攻击工具和手段不断演变。DarkSword 和 Coruna 等攻击工具利用网页漏洞，无需用户交互即可感染设备，这对用户和企业的数据安全构成了严重威胁。此次发现的大量被感染网站表明，攻击者正在大规模利用网络基础设施进行恶意活动。

**「影响」** 此次发现的攻击工具对 iPhone 用户构成了直接的安全威胁，尤其是使用受影响 iOS 版本的设备。用户可能面临信息泄露、密码被盗和加密钱包被攻击的风险。企业和机构需要加强对网站的安全监控，及时更新和修补漏洞，以防止类似攻击的发生。

**「社区讨论」** 由于没有社区评论可用，因此没有相关的讨论内容。

**标签**: `#security`, `#iOS`, `#malware`, `#web threats`, `#technology news`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [科技巨头的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 科技公司在结构和文化上与 80 年代的制造业巨头截然不同，但 Sean Goedecke 认为，Robert Jackall 的《道德迷宫》对理解现代科技公司的运作方式仍具有深远意义。Jackall 通过研究大型公司的激励机制和员工心理，揭示了企业行为背后的真实机制。

**「方案」** Jackall 的核心观点是，员工应优先考虑管理者的需求，而非抽象的道德或公司价值观。他观察到管理者倾向于向下级传递模糊指令，同时将具体细节和风险向上级推卸。这种动态要求高级工程师承担风险，并理解管理者通过“企业术语”进行沟通的微妙之处。Jackall 还强调，管理者对员工的“舒适感”是信任和合作的基础，而理解这些机制有助于员工在科技公司中生存和发展。

**「启示」** 《道德迷宫》揭示了大型组织中不可避免的复杂社会动态，理解这些动态对科技公司的员工至关重要。虽然这些机制可能令人沮丧，但它们也是协调大规模人类活动的一种奇迹。员工应通过理解这些机制来提升自己的职业表现。

**标签**: `#corporate-dynamics`, `#employee-psychology`, `#tech-culture`

---