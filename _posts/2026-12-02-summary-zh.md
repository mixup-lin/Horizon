---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 43 条内容中筛选出 19 条重要资讯。

---

**AI 与开发**
1. [ty 1.0 发布](#item-ai-dev-1) ⭐️ 8.0/10
2. [\[$\] Hardening system-call dispatch](#item-ai-dev-2) ⭐️ 8.0/10
3. [TinyGo 0.45.0 发布](#item-ai-dev-3) ⭐️ 7.0/10
4. [查找您的 ISP 路由器凭证](#item-ai-dev-4) ⭐️ 7.0/10
5. [Datasette 中的大型 CSV 导入功能](#item-ai-dev-5) ⭐️ 7.0/10
6. [AT Protocol: The Spaces Public Beta is Now Live](#item-ai-dev-6) ⭐️ 7.0/10

**科技新闻**
1. [美国国家安全局建议立即过渡到后量子密码学](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯拟削减英伟达预算，转向国产算力](#item-tech-news-2) ⭐️ 8.0/10
3. [中科院空天院完成国内最高速率激光通信无线实验](#item-tech-news-3) ⭐️ 8.0/10
4. [ATProto 的私有数据协议进入 Beta 测试](#item-tech-news-4) ⭐️ 7.0/10
5. [利用游戏玩家数据识别与炎症性肠病相关的细菌](#item-tech-news-5) ⭐️ 7.0/10
6. [亚马逊发布开放权重模型 Ergo，被视为中国模型的美国替代](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 发布网络安全模型 GPT-6.2 Cyber](#item-tech-news-7) ⭐️ 7.0/10
8. [可灵 AI 首次引入杜比视界](#item-tech-news-8) ⭐️ 7.0/10
9. [京东方或提前投产 11 英寸 iPad Air OLED 面板](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [沃伦·巴菲特逝世，享年 96 岁](#item-finance-news-1) ⭐️ 8.0/10
2. [中国限制人形机器人及相关技术出口](#item-finance-news-2) ⭐️ 8.0/10
3. [黄仁勋回归英伟达凸显中美 AI 人才竞争](#item-finance-news-3) ⭐️ 7.0/10
4. [中国电动汽车公司 Xpeng 称家用机器人将在 1-2 年内投入使用](#item-finance-news-4) ⭐️ 6.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [ty 1.0 发布](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 发布了 Python 类型检查器 ty 1.0 版本，并推荐其在生产环境中使用，强调了性能提升并在 OpenAI 部署。

rss · Simon Willison · 12月1日 21:53

**「背景」** ty 是一个由 Astral 开发的 Python 类型检查器，目前已成为 OpenAI 的默认和广泛部署的类型检查器，支持数百万行关键 Python 代码。内部迁移到 ty 导致中位数速度提升 24 倍，峰值内存使用减少 73%。

**「开发者要点」** 开发者可以尝试在生产环境中使用 ty 1.0，特别是如果项目中使用 Django，因为 ty 提供了内置的 Django 支持（需要安装 django-types 包）。注意其显著的性能提升和 OpenAI 的成功部署案例。

**「社区讨论」** 无社区讨论。

**标签**: `#Python`, `#type checker`, `#ty`, `#OpenAI`, `#Astral`, `#performance`, `#Django`

---

<a id="item-ai-dev-2"></a>
### [\[$\] Hardening system-call dispatch](https://lwn.net/Articles/1110591/) ⭐️ 8.0/10

本文讨论了在内核中加固系统调用分发的重要性，以增强安全性，并重点介绍了 Peter Zijlstra 的补丁系列。

rss · LWN.net · 12月2日 15:45

**「背景」** 系统调用是内核响应外部请求的主要方式，其分发过程是内核安全的关键环节。Peter Zijlstra 是 Linux 内核开发领域的知名贡献者。

**「开发者启示」** 开发者应关注内核系统调用分发的安全性，可尝试应用 Peter Zijlstra 的补丁系列来加固系统调用分发，以提升内核安全性。

**「社区讨论」** 无社区讨论。

**标签**: `#technical depth`, `#kernel security`, `#system calls`, `#hardening`, `#Peter Zijlstra`

---

<a id="item-ai-dev-3"></a>
### [TinyGo 0.45.0 发布](https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0) ⭐️ 7.0/10

TinyGo 0.45.0 版本发布，社区反馈显示其在嵌入式系统开发中的实用性，但也存在一些技术限制。

hackernews · iaaan · 12月2日 03:49 · [社区讨论](https://news.ycombinator.com/item?id=50724771)

**「TinyGo 0.45.0 背景」** TinyGo 0.45.0 是基于 LLVM 的 Go 编译器/运行时环境的一个重要更新，自 0.44.0 以来，主仓库贡献了超过 560 次提交。此版本要求 Go 1.26 或更高版本。社区反馈显示，该项目在嵌入式系统开发中具有实用价值，特别是在 MacOS、JS/WASM 支持和 BubbleTea 集成方面取得了进展。尽管如此，一些技术限制（如 maps 的性能问题）也被提及。

**「开发者启示」** 开发者可以尝试使用 TinyGo 0.45.0 进行嵌入式项目开发，特别是对于 Pi Pico 等平台。应留意 maps 功能的潜在性能问题，并关注社区对文件扩展名和 go.mod 指令的讨论以区分 Go 项目和 TinyGo 项目。

**「社区讨论」** Hacker News 上有开发者分享了对 TinyGo 的贡献经验，并讨论了其在 MacOS 和 JS/WASM 上的支持。另有开发者建议增加文件扩展名或 go.mod 指令来区分 Go 项目和 TinyGo 项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0">Release 0 . 45 . 0 · tinygo -org/ tinygo · GitHub</a></li>

</ul>
</details>

**标签**: `#Go`, `#TinyGo`, `#EmbeddedSystems`, `#Compiler`, `#OpenSource`

---

<a id="item-ai-dev-4"></a>
### [查找您的 ISP 路由器凭证](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

本文介绍了如何发现 ISP 路由器的凭证，包括历史方法和现代替代方案（如 ONT 棒），对开发者在网络安全和 ISP 路由器配置方面具有重要参考价值。

hackernews · 8organicbits · 12月2日 00:08 · [社区讨论](https://news.ycombinator.com/item?id=50723105)

**「背景」** ONT 棒是一种现代技术，允许用户通过自己的路由器连接到 ISP 网络，而历史方法如使用 Ethereal 捕获未加密的流量也提供了不同的视角。

**「开发者要点」** 开发者可以尝试使用 ONT 棒作为现代替代方案，避免使用可能存在安全风险的历史方法，并关注路由器内置的抓包功能（如 Fritzboxes）以增强安全性。

**「社区讨论」** Hacker News 上有开发者讨论了使用 Ethereal 捕获未加密流量和 ONT 棒等现代技术，以及路由器内置抓包功能的使用案例。

**标签**: `#network security`, `#ISP configuration`, `#historical tech`, `#community discussion`

---

<a id="item-ai-dev-5"></a>
### [Datasette 中的大型 CSV 导入功能](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) ⭐️ 7.0/10

Datasette 新增了导入大型 CSV 文件的功能，通过浏览器上传工具实现，支持流式解析和分批插入数据。作者通过视频演示了导入 26,000 行 iNaturalist 观察数据的过程。

rss · Simon Willison · 12月1日 23:59

**「背景」** Datasette 是一个轻量级数据库工具，支持多种数据格式和交互式查询。该功能发布于 Datasette 1.0a46 版本，旨在解决大型 CSV 文件导入的效率问题。

**「开发者启示」** 开发者可以尝试使用 Datasette 的新功能导入大型 CSV 文件，利用浏览器上传和流式解析提高效率。注意该功能目前仅在 1.0a46 版本中可用，导入过程中需要确保网络稳定。

**「社区讨论」** 无社区讨论。

**标签**: `#csv`, `#youtube`, `#datasette`, `#inaturalist`

---

<a id="item-ai-dev-6"></a>
### [AT Protocol: The Spaces Public Beta is Now Live](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.0/10

AT Protocol 推出 &\#x27;Spaces&\#x27; 公共测试版，允许在网络上进行私有和选择性数据共享。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 是一个开放协议标准和网络，Bluesky 使用该协议。此前，AT Protocol 上发布的一切内容都是公开的（并在公共网络上广泛镜像）。&\#x27;Spaces&\#x27; 引入了一个私有和选择性共享数据的模型。

**「开发者要点」** 开发者可以尝试构建允许任何人向特定人群共享数据的应用程序，而不是向整个公共互联网。需要在自己的 PDS（个人数据服务器）上托管私有数据，并将其附加到 &\#x27;space&\#x27;（空间）中，该空间是其他用户可以加入的组，并授予他们从您的 PDS 读取数据的权限。

**「社区讨论」** 无社区评论。

**标签**: `#AT Protocol`, `#Spaces`, `#Bluesky`, `#Public Beta`, `#Private Data`, `#Social Media`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国国家安全局建议立即过渡到后量子密码学](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局（NSA）建议立即过渡到后量子密码学，以保护国家免受未来量子计算威胁。这一建议强调了量子计算对现有加密技术的潜在影响，并要求行业和政府共同努力升级数字基础设施和网络安全能力。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** 量子计算的发展对现有加密技术构成了潜在威胁，因此需要采用后量子密码学来保护信息安全。后量子密码学是一种能够抵抗量子计算机攻击的新型加密技术，它通过使用新的加密算法来确保数据的安全性。

**「影响」** NSA 的建议将促使企业和政府优先实施后量子密码学，以应对潜在的量子计算威胁。这将加速后量子密码学的采用，特别是在企业服务提供商中，从而提高整体网络安全水平。

**「社区讨论」** 社区讨论中，一些评论者认为虽然当前量子计算技术尚未构成广泛威胁，但应立即开始过渡到后量子密码学。另一些评论者则强调 NSA 的语言是‘过渡’和‘必须优先实施’，而非‘立即停止使用非后量子密码学’，表明当前威胁并非迫在眉睫。

**标签**: `#cybersecurity`, `#quantum computing`, `#post-quantum cryptography`, `#NSA`, `#technology industry`

---

<a id="item-tech-news-2"></a>
### [腾讯拟削减英伟达预算，转向国产算力](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

由于美国对海外数据中心高端算力租用限制的收紧，腾讯、阿里和字节跳动计划将部分 2027 年英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元人民币采购英伟达芯片，现拟将至多一半预算转投国内；英伟达预算更高的阿里及字节亦同步推进转移。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 由于美国对高端 AI 芯片采购的限制，中国科技巨头如腾讯、阿里巴巴和字节跳动正在将部分 2027 年英伟达芯片及算力预算转向国内芯片。腾讯原本计划明年投入至少 300 亿元人民币采购英伟达芯片，现计划将最多一半的预算转投国内；阿里巴巴和字节的英伟达预算更高，也同步推进这一转移。腾讯计划增加对华为和燧原科技的采购，阿里巴巴增持自研的平头哥，字节在加码自研的同时继续采购华为及寒武纪芯片。受先进制程代工收紧和国内扩产受限的影响，国产产能短期仍难以满足需求，腾讯明年的总支出预计会回落，阿里巴巴也可能下调其 20 吉瓦数据中心的长期目标。

**「影响」** 受先进制程代工收紧与国内扩产受限制约，国产产能短期仍难满足需求，腾讯明年总支出预计回落，阿里亦可能下调 20 吉瓦数据中心长期目标。

**「社区讨论」** 由于没有社区评论，因此没有社区讨论内容。

**标签**: `#AI`, `#China tech`, `#US export controls`, `#NVIDIA`, `#domestic semiconductor`

---

<a id="item-tech-news-3"></a>
### [中科院空天院完成国内最高速率激光通信无线实验](https://www.ithome.com/1/035/627.htm) ⭐️ 8.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高实现下行 1 Tbps，刷新国内激光通信速率纪录。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 该实验在大气湍流较强的条件下进行，实现小时级稳定零误码通信，传输效率稳定在 95%以上。研究团队称，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级高速通信技术方案。

**「影响」** 该实验的成功为遥感卫星和 6G 卫星网络提供了 Tbps 级高速通信技术方案，可能推动未来卫星通信技术的发展和应用。

**「社区讨论」** 由于没有社区评论，因此没有相关讨论内容。

**标签**: `#Laser Communication`, `#High-Speed Networking`, `#Satellite Technology`, `#Research Innovation`

---

<a id="item-tech-news-4"></a>
### [ATProto 的私有数据协议进入 Beta 测试](https://atproto.com/blog/the-spaces-public-beta-is-now-live) ⭐️ 7.0/10

ATProto 的私有数据协议现已进入 Beta 测试阶段，这一变化主要影响对去中心化社交技术和开源项目感兴趣的用户和开发者。该协议的具体技术细节、可用性、兼容性或条件尚未详细说明，但社区对此表示了浓厚的兴趣和讨论。

hackernews · pfraze · 12月1日 19:07 · [社区讨论](https://news.ycombinator.com/item?id=50719485)

**「背景」** ATProto 是一个去中心化的社交技术协议，其私人数据协议的 beta 版本发布是其在隐私保护和开放源代码领域的重要进展。此前，ATProto 的 Spaces 功能已在 alpha 版本中测试，为社区提供了初步的体验。此次进入 beta 版本，意味着该协议的功能更加成熟，为开发者提供了更稳定和丰富的开发环境。

**「影响」** 对于用户和开发者而言，这一变化意味着他们可以开始测试和构建基于 ATProto 私有数据协议的应用程序，尽管目前尚不清楚这些应用程序的具体功能或兼容性问题。

**「社区讨论」** 社区成员对 ATProto 私有数据协议的潜力表示了极大的兴趣，其中一些人提出了构建新项目或改进现有项目的想法。例如，SeanAnderson 询问了基于该协议可以构建哪些新项目，而 capital\_guy 则认为这将解锁 ATProto 的完整潜力。

**标签**: `#Decentralized Social`, `#Privacy`, `#Open Source`, `#Protocol Development`, `#Community Engagement`

---

<a id="item-tech-news-5"></a>
### [利用游戏玩家数据识别与炎症性肠病相关的细菌](https://today.ucsd.edu/story/bacteria-linked-to-inflammatory-bowel-disease-identified-with-help-from-millions-of-gamers) ⭐️ 7.0/10

一项研究利用来自数千名游戏玩家的数据，识别出与炎症性肠病（IBD）相关的细菌，这一发现引发了社区讨论。该研究通过大规模项目收集数据，揭示了肠道菌群与疾病之间的关联。

hackernews · gmays · 12月1日 20:39 · [社区讨论](https://news.ycombinator.com/item?id=50720734)

**「背景」** 炎症性肠病（IBD）是一种慢性肠道炎症疾病，其病因复杂，涉及遗传、环境和肠道菌群等多方面因素。近年来，随着生物信息学和大数据技术的发展，科学家们开始利用游戏化等方式收集和分析肠道菌群数据，以揭示其与疾病的关系。

**「影响」** 该研究的发现为炎症性肠病的诊断和治疗提供了新的思路，有助于开发更精准的个性化治疗方案。同时，这也为肠道菌群研究提供了新的方法和数据来源，推动了该领域的进一步发展。

**「社区讨论」** 社区成员对研究的方法和结果进行了讨论。有用户分享了个人经验，建议进行粪便钙卫蛋白测试以确定是否患有 IBD。也有用户质疑研究的方法，认为可能涉及游戏化调查。此外，有用户指出文章中的数据来源存在误导，实际数据来自 20,000 份粪便样本。

**标签**: `#inflammatory bowel disease`, `#microbiome`, `#gamification`, `#science`, `#health research`

---

<a id="item-tech-news-6"></a>
### [亚马逊发布开放权重模型 Ergo，被视为中国模型的美国替代](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

亚马逊在 re:Invent 大会上发布了首个自研开放权重模型 Ergo，该模型拥有 1.1 万亿参数，采用 MoE 架构，每个 token 激活 550 亿参数。Ergo 已上线 Amazon Bedrock，每百万 token 输入成本为 1 美元，输出成本为 3 美元。该模型在开放权重模型中表现优异，仅次于 Kimi，但仍落后于 OpenAI 和 Anthropic 的闭源模型；其代码执行成本仅为 Claude Opus 5.5 的十分之一，比 Kimi K3.1 Pro 低 10%。

telegram · zaihuapd · 12月2日 02:00

**「背景」** 随着美方考虑限制中国模型，亚马逊发布 Ergo 模型被视为美国本土的替代选项。Ergo 模型的发布是亚马逊在 AI 领域的重要举措，其大型参数数量和代码执行性能使其在 AI 和软件工程社区中备受关注。

**「影响」** Ergo 模型的发布为 AI 和软件工程社区提供了新的选择，特别是在代码执行方面表现优异，可能降低相关任务的成本。对于开发者而言，Ergo 提供了更经济高效的代码执行解决方案。

**标签**: `#Amazon`, `#Ergo`, `#Open-weight model`, `#AI`, `#Machine learning`

---

<a id="item-tech-news-7"></a>
### [OpenAI 发布网络安全模型 GPT-6.2 Cyber](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 7.0/10

OpenAI 发布了网络安全模型 GPT-6.2 Cyber，宣称该模型的安全能力更强、Token 使用效率更高。符合条件的客户将可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用该模型。作为与 AWS 合作的一部分，OpenAI 将为关键服务行业的网络安全项目提供总额最高 2500 万美元的 AWS 云服务额度。

telegram · zaihuapd · 12月2日 02:10

**「背景」** GPT-6.2 Cyber 的发布是 OpenAI 在网络安全领域的重要进展，此前 OpenAI 已通过 GPT 系列模型展示了其在自然语言处理和 AI 领域的技术实力。此次发布强调了 OpenAI 与 AWS 的合作，以及对关键服务行业网络安全项目的支持，显示出其在 AI 技术应用方面的持续投入。

**「影响」** GPT-6.2 Cyber 的发布将显著提升网络安全领域的 AI 应用水平，特别是对于依赖 OpenAI API、Codex 和 Amazon Bedrock 的企业和开发者来说，将获得更高效、更安全的 AI 解决方案。同时，OpenAI 与 AWS 的合作也将推动更多行业项目采用先进的 AI 技术进行网络安全防护。

**「社区讨论」** 由于没有社区评论可用，因此无法提供相关讨论内容。

**标签**: `#OpenAI`, `#GPT-6.2`, `#Cybersecurity`, `#AI`, `#Token Efficiency`

---

<a id="item-tech-news-8"></a>
### [可灵 AI 首次引入杜比视界](https://36kr.com/newsflashes/4094349732872706) ⭐️ 7.0/10

可灵 AI 宣布与杜比合作，全球范围内首次将杜比视界引入 AI 视频生成工作流程。目前，海外地区用户可以通过 Kling 4.0 生成杜比视界视频，呈现更耀眼的亮部、更深的暗部、更丰富的色彩以及更生动的画面细节。

telegram · zaihuapd · 12月2日 02:48

**「背景」** 杜比视界是一种先进的视频技术，能够提供更高的对比度、更丰富的色彩和更清晰的画面细节。可灵 AI 的这一合作，标志着 AI 视频生成技术在视频质量提升方面迈出了重要一步。

**「影响」** 对于海外地区的用户来说，这一合作将显著提升他们使用 AI 视频生成平台时的视频质量体验，使他们能够享受到更高质量的视觉内容。

**标签**: `#AI video generation`, `#Dolby Vision`, `#technology industry`, `#video quality`, `#AI collaboration`

---

<a id="item-tech-news-9"></a>
### [京东方或提前投产 11 英寸 iPad Air OLED 面板](https://9to5mac.com/2026/12/02/chinas-boe-starts-making-oled-ipad-air-displays-without-waiting-for-apples-approval/) ⭐️ 7.0/10

京东方可能在获得苹果最终批准前，已启动 11 英寸 iPad Air OLED 面板的风险生产。自 10 月起投入玻璃基板，或因苹果审批推迟而提前投产，以赶上明年 1 月的出货计划。若面板未获批准，这一阶段生产的部件将报废。OLED 版 iPad Air 预计明年初推出，可能在 3 月发布。

telegram · zaihuapd · 12月2日 15:45

**「背景」** 京东方是全球主要的显示面板制造商之一，而苹果一直是其重要的客户。此前，苹果的 iPad Air 产品主要使用 LCD 显示屏，此次采用 OLED 屏幕是技术上的重大升级。苹果对供应链的控制非常严格，通常需要经过严格的审批流程。

**「影响」** 如果京东方的面板生产计划顺利进行，可能会影响 iPad Air 的发布时间，因为提前生产可能导致供应链的不稳定。此外，如果苹果最终不批准这些面板，京东方将面临生产浪费和成本损失的风险。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#OLED`, `#iPad Air`, `#BOE`, `#Apple`, `#Display Technology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [沃伦·巴菲特逝世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

世界知名投资者沃伦·巴菲特逝世，享年 96 岁，他的人生和事业对投资界产生了深远影响。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特是伯克希尔·哈撒韦的前董事长和 CEO，他通过长期的投资智慧和慈善事业，成为全球最受尊敬的商业领袖之一。

**「影响」** 巴菲特的投资哲学和慈善行为将继续影响全球投资者和慈善领域，他的遗产将长期存在。

**标签**: `#Investing`, `#Berkshire Hathaway`, `#Philanthropy`, `#Economic Impact`, `#Business Leader`

---

<a id="item-finance-news-2"></a>
### [中国限制人形机器人及相关技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

中国将从 12 月 29 日起限制出口重量至少 80 公斤的强大人形机器人及相关技术，因国家安全考虑，需公司申请许可证。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 此前中国已实施技术出口管制，此次限制措施进一步加强对人形机器人产业的监管。

**「影响」** 该政策将影响中国主要人形机器人公司，可能加速供应链多元化，并增加合规成本。

**标签**: `#China`, `#humanoid robots`, `#export restrictions`, `#national security`, `#technology policy`

---

<a id="item-finance-news-3"></a>
### [黄仁勋回归英伟达凸显中美 AI 人才竞争](https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html) ⭐️ 7.0/10

黄仁勋回归英伟达担任 CEO，凸显了中美人工智能竞争不仅涉及芯片，更关乎科技人才。

rss · CNBC Finance · 12月2日 13:21

**「背景」** 中国人工智能公司近年来在工程和研究人才方面逐渐缩小与美国同行的差距，三年内全球人工智能人才份额已超过美国。

**「影响」** 美国和中国的企业都在争夺顶尖人工智能工程师，导致美国工程师薪资是中国同行的两到三倍，这可能影响人工智能研究的全球分布。

**标签**: `#U.S.-China AI race`, `#Nvidia`, `#Tech talent`, `#Semiconductors`, `#Artificial intelligence`

---

<a id="item-finance-news-4"></a>
### [中国电动汽车公司 Xpeng 称家用机器人将在 1-2 年内投入使用](https://www.cnbc.com/2026/11/26/china-ev-xpeng-humanoid-robots-household-chores.html) ⭐️ 6.0/10

中国电动汽车公司 Xpeng 计划在 1-2 年内将人形机器人投入家用，首先从商业环境开始。

rss · CNBC Finance · 12月2日 13:22

**「背景」** Xpeng 公司成立于 2014 年，是一家电动汽车公司，已进入人形机器人领域，并计划明年第一季度开始在零售汽车店作为店员培训其最新的人形机器人 Iron。

**「影响」** 随着 Xpeng 人形机器人业务的扩展，其现有的自动驾驶技术将转化为新的产品线，预计将在明年实现盈利。

**标签**: `#humanoid robots`, `#Xpeng`, `#electric car company`, `#household chores`, `#commercial deployment`

---