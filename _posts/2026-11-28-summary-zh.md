---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 29 条内容中筛选出 17 条重要资讯。

---

**AI 与开发**
1. [datasette-charts 0.4a0 发布](#item-ai-dev-1) ⭐️ 8.0/10
2. [AWS Trainium3 微架构深入解析](#item-ai-dev-2) ⭐️ 8.0/10
3. [Unkernel：将 Linux 内核编译为 WebAssembly](#item-ai-dev-3) ⭐️ 7.0/10
4. [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](#item-ai-dev-4) ⭐️ 7.0/10
5. [关于计算机验证证明中的错误](#item-ai-dev-5) ⭐️ 7.0/10
6. [bouncemarket – 一个实时预测市场游戏](#item-ai-dev-6) ⭐️ 7.0/10

**科技新闻**
1. [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [购物网站发现使用 WebRTC 的信用卡盗刷脚本](#item-tech-news-2) ⭐️ 7.0/10
3. [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情](#item-tech-news-3) ⭐️ 7.0/10
4. [美国情报机构遭 AI 工具攻击](#item-tech-news-4) ⭐️ 7.0/10
5. [任正非感谢美国制裁促华为自立](#item-tech-news-5) ⭐️ 7.0/10
6. [《我的世界》基岩版资源包漏洞影响及修复](#item-tech-news-6) ⭐️ 7.0/10
7. [微软计划用 Windows 内置驱动替代部分第三方驱动](#item-tech-news-7) ⭐️ 7.0/10
8. [美国 ITC 裁定三星侵犯相机专利，Galaxy S25 或遭进口禁令](#item-tech-news-8) ⭐️ 7.0/10
9. [智利监管机构起诉苹果，寻求 8000 万美元罚款并要求允许侧载、第三方应用商店和外部支付](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [标普 500 进入修正期](#item-finance-news-1) ⭐️ 7.0/10
2. [美联储主席沃什面临市场波动挑战](#item-finance-news-2) ⭐️ 7.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [datasette-charts 0.4a0 发布](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 8.0/10

datasette-charts 0.4a0 版本提升了插件开发的易用性，并为插件作者提供了教育资源。

rss · Simon Willison · 11月27日 23:57

**「背景」** datasette-charts 是一个用于 Datasette 数据库的可视化插件，0.4a0 版本通过改进插件钩子设计，降低了开发新图表类型的难度。同时，作者 Simon Willison 新建了一个网站，包含教程和图表库，帮助开发者更好地理解和使用。

**「开发者建议」** 开发者可以尝试使用 datasette-charts 0.4a0 版本开发新的图表插件，特别是利用其改进的插件钩子。建议参考新网站上的教程和交互式演示，以快速上手。避免在旧版本上进行开发，因为新版本提供了更好的工具和资源。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#datasette-charts`, `#datasette`, `#visualization`, `#datasette-lite`

---

<a id="item-ai-dev-2"></a>
### [AWS Trainium3 微架构深入解析](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

本文深入分析了 Trainium3 微架构的设计和性能，特别针对 AI 工作负载。文章详细讨论了架构、性能指标和功耗考虑，对 AI 硬件开发者具有实际参考价值。

rss · Semianalysis · 11月27日 15:54

**「背景」** Trainium3 是专为 AI 工作负载设计的微架构，与 Nvidia GPU 不同，它从零开始构建，将瓦片（tiles）作为一级原语。Trainium3 在性能和成本上与 Nvidia GB300 相当，甚至在某些方面表现更优。

**「开发者启示」** 开发者可以关注 Trainium3 在 AI 工作负载上的性能优势，特别是在 HBM 带宽利用率和 SRAM 刮擦板延迟方面。建议对比 Trainium3 与 Nvidia GPU 的性能指标，评估是否适合当前项目。注意 Trainium3 在 FP8 性能上的表现，尤其是在小消息尺寸下的表现。

**「社区讨论」** 无社区讨论。

**标签**: `#AI`, `#Hardware`, `#Microarchitecture`, `#Performance`, `#Trainium3`

---

<a id="item-ai-dev-3"></a>
### [Unkernel：将 Linux 内核编译为 WebAssembly](https://unkernel.dev/) ⭐️ 7.0/10

Unkernel 项目将 Linux 内核编译为 WebAssembly，使得 Linux 应用可以在浏览器中运行，为代理沙盒和小型专用应用提供了可能性。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**「背景信息」** Unkernel 是一个将 Linux 内核编译到 WebAssembly 的项目，使 Linux 应用程序能够在浏览器中运行。这个项目可能对开发者有吸引力，因为它展示了将传统操作系统内核与现代 Web 技术结合的前沿技术，并可能用于创建代理沙盒和小型专用应用程序。Unkernel 的目标是让 Linux 内核在浏览器环境中快速启动和运行，这类似于传统的容器技术在服务器端的实现，但运行在客户端浏览器中。

**「开发者启示」** 开发者可以尝试使用 Unkernel 编译 Linux 应用并在浏览器中运行，特别适合构建小型专用代理沙盒。需要注意当前 POSIX WebAssembly 运行的局限性，尤其是对于需要完整 Linux 内核功能的应用。

**「社区讨论」** Hacker News 上有开发者讨论了 Unkernel 的潜在应用场景，如运行 Windows 程序在浏览器中（通过 WebUSB 连接设备）和构建小型专用代理沙盒。有开发者提到这与 Gary Bernhardt 2014 年的 Pycon 演讲预言相符。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Unikernel">Unikernel - Wikipedia</a></li>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/ unkernel : A real Linux kernel, compiled to ...</a></li>
<li><a href="https://www.npmjs.com/package/unkernel">unkernel - npm</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#Kernel`, `#Development`, `#Innovation`

---

<a id="item-ai-dev-4"></a>
### [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 7.0/10

Google 的 DeepCrossAttention 通过在深度上应用注意力机制，提升了 transformer 模型的质量，并实现了高达 3 倍的加速。

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**「背景信息」** DeepCrossAttention \(DCA\) 是 Google 提出的一种新型 Transformer 架构，旨在增强层间信息流。该架构在给定的参数预算和训练时间内，实现了比 Transformer、LAUREL-PA、1x1-DenseFormer 和 Hyper-Connections 基线模型更低的困惑度。DCA 通过在深度上应用注意力机制，使每个标记能够查询所有先前层嵌入的动态加权组合，从而解锁模型的完整历史上下文，而无需传统注意力机制通常所需的计算代价。这项研究在 LM1B 和 C4 基准测试中进行了语言建模验证，展示了 DCA 的性能优势。

**「开发者启示」** 开发者可以尝试将 DeepCrossAttention 应用于现有的 transformer 模型中，通过在模型训练过程中调整模型形状和维度来提升模型质量。同时，需要注意 DeepCrossAttention 在处理大量历史上下文信息时可能带来的计算开销。

**「社区讨论」** 在 Hacker News 上，有开发者讨论了 DeepCrossAttention 在模型训练中的应用，并对其在提升模型质量方面的效果表示了兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.google/blog/supercharging-transformer-residual-connections/">Supercharging transformer residual connections</a></li>
<li><a href="https://arxiv.org/html/2502.06785">DeepCrossAttention : Supercharging Transformer Residual...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Transformers`, `#DeepLearning`, `#Research`, `#Google`

---

<a id="item-ai-dev-5"></a>
### [关于计算机验证证明中的错误](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

这篇文章探讨了证明检查器中的正确性错误及其对形式化验证系统的影响。对于使用形式化方法的开发者来说，文章提供了具体的例子和背景，但缺乏新颖性且较为过时。

hackernews · \_tk\_ · 11月27日 15:26 · [社区讨论](https://news.ycombinator.com/item?id=50667989)

**「背景」** 该文章探讨了形式化验证系统中证明检查器的安全性漏洞及其影响。文章提到了 Lean、nanoda 和 Metamath 等具体模型，并讨论了这些工具在实际应用中可能遇到的问题。尽管文章提供了一些技术深度和具体案例，但其内容相对较旧，缺乏新颖性。

**「开发者要点」** 开发者应关注证明检查器的正确性错误，特别是在使用 Lean、nanoda 和 Metamath 等工具时。需要警惕在多个检查器中存在错误的可能性，并确保输入在非正式审查中看起来合理。对于大多数软件应用，现有的正确性错误已经足够少，不需要过度担心。

**「社区讨论」** Hacker News 上的讨论指出，虽然证明检查器中确实存在正确性错误，但这些错误通常需要在多个检查器中同时存在才能误导数学家。例如，DeepMind 研究者通过在每个检查器中利用不同的错误创建了一个通过 Lean 和 nanoda 的&\#x27;证明&\#x27;。此外，Metamath 的主要证明数据库要求证明必须通过五种不同编程语言中的五个独立创建的检查器。

<details><summary>参考链接</summary>
<ul>
<li>[PDF] Testing in Formal Verification via Witness Generation (Empirical Evaluation) - SoSy Lab</li>
<li>LLMs are making formal software verification feasible at a much larger scale - Tildes</li>
<li>[PDF] MODELS FOR SOFTWARE VERIFICATION: PROVING PROGRAM CORRECTNESS Boro Sitnikovski1 Lidija Goracinova-Ilieva Biljana Stojcevska Soft - UTMS Journal of Economics</li>

</ul>
</details>

**标签**: `#formal verification`, `#proof-checkers`, `#soundness bugs`, `#Lean`, `#nanoda`, `#Metamath`

---

<a id="item-ai-dev-6"></a>
### [bouncemarket – 一个实时预测市场游戏](https://bouncemarket.minhanhday.com/) ⭐️ 7.0/10

bouncemarket 是一个实时预测市场游戏，玩家可以预测一个弹跳球的落点。该项目详细介绍了服务器端模拟、客户端流式传输和确定性但复杂的球落机制，为开发人员提供了关于实时数据流和预测市场的有价值的见解。

hackernews · mday404 · 11月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50667726)

**「背景」** bouncemarket 是一个由 mday404 创建的游戏，于 2026 年 11 月 27 日在 Hacker News 上发布。游戏的核心是一个弹跳球，其落点可以通过预测市场进行交易。服务器端模拟球的行为，并通过服务器发送事件（Server-Sent Events）将模拟结果流式传输到客户端。

**「开发者要点」** 开发者可以尝试实现类似的服务器端模拟和客户端流式传输机制，以构建实时数据流应用。该项目中的 AI 交易机制可以作为一个参考，但需要注意其简单规则可能导致被轻易击败。此外，游戏中的球落机制虽然确定性，但微小变化可能导致结果不同，这一点在设计中需要特别注意。

**「社区讨论」** 在 Hacker News 上，社区成员对 bouncemarket 提出了各种反馈。有人建议减缓球的落速以方便游戏，有人发现完全忽略球并购买廉价股份是一种高效的策略。此外，有人指出游戏的 AI 交易机制容易被击败，而球的起始位置逐渐揭示的机制可能被更复杂的模型利用。

**标签**: `#Prediction Market`, `#Real-time Data Streaming`, `#Game Design`, `#AI Traders`, `#Hacker News`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 9.0/10

OpenSec 披露 Linux 内核 NFS 服务器（nfsd）存在预认证堆溢出漏洞 CVE-2026-99362，CVSS 评分 9.8。攻击者无需登录，通过 tcp/2049 连接即可越界写入内核堆，获取 root shell。该漏洞自 2014 年的 Linux 3.16 起存在，影响启用 NFSv4.1 或 4.2 的主机，波及文件服务器、NAS 和集群存储节点。

telegram · zaihuapd · 11月27日 12:57

**「背景信息」** 该漏洞存在于 Linux 内核的 NFS 服务器中，允许攻击者在无需登录的情况下通过预认证堆溢出获取 root 权限。此前，Linux 内核的 NFS 服务器已存在多个安全漏洞，此次披露的 CVE-2026-99362 是其中较为严重的一个。

**「影响」** 受影响的用户和开发者需要立即升级内核至 6.12.117、6.18.61、7.3.2 或 7.4-rc1 版本，并重启系统以修复漏洞。对于无法立即升级的应用防火墙，需要限制 tcp/2049 访问以减少风险。

**标签**: `#Linux kernel`, `#NFS server`, `#CVE-2026-99362`, `#security vulnerability`, `#root access`

---

<a id="item-tech-news-2"></a>
### [购物网站发现使用 WebRTC 的信用卡盗刷脚本](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

在热门购物网站上发现了使用 WebRTC 技术的信用卡盗刷脚本，这一发现引发了关于安全、隐私和支付系统的社区讨论。这些脚本利用 WebRTC 技术，通过嵌入在网站中的第三方脚本进行信用卡信息盗取，对用户和商家都构成了严重的安全威胁。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**「背景」** WebRTC（Web 实时通信）是一种允许网页直接进行实时音频、视频通信的技术，通常用于视频会议和在线聊天。然而，这种技术也被恶意利用，例如在购物网站上嵌入用于窃取信用卡信息的脚本。这种攻击方式之所以难以被检测，是因为 WebRTC 流量通常不会被监控用于恶意行为，而且它更容易在移动设备上实施，因为这些设备更难检测异常流量。这种攻击方式揭示了当前网络安全中存在的漏洞，尤其是在第三方脚本嵌入的情况下，任何网站都可能成为攻击目标。

**「对用户的影响」** 用户在使用热门购物网站时，其信用卡信息可能因 WebRTC 脚本被窃取，增加了数据泄露和金融诈骗的风险。这种攻击方式利用了 WebRTC 技术的特性，使得恶意脚本能够绕过常规的安全检测，对用户的支付安全构成直接威胁。因此，用户在购物时应提高警惕，避免在不安全的网站上输入信用卡信息，并考虑使用信用卡代替借记卡进行在线支付，以减少潜在损失。

**「社区讨论」** 社区讨论中，有用户指出这种盗刷行为与 WebRTC 的技术能力关系不大，而是因为 WebRTC 行为较少被监控。还有用户提到，如果网站嵌入第三方脚本，总是存在安全漏洞。此外，有用户强调，服务器应该只提供数据，而浏览器决定如何处理这些数据，不应允许陌生人运行随机代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2020/01/31/e-skimming-cyberattack-is-growing-along-with-online-shopping.html">E- skimming cyberattack is growing along with online shopping</a></li>

</ul>
</details>

**标签**: `#WebRTC`, `#security`, `#shopping sites`, `#credit card skimming`, `#technology industry`

---

<a id="item-tech-news-3"></a>
### [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

弗吉尼亚州和其他几个州起诉 SpaceX，指控其子公司 XAI 开发的 Grok AI 系统生成儿童性图像和报复性色情内容。该诉讼要求 SpaceX 停止相关内容的生成和传播，并追究其法律责任。这一法律行动针对的是 AI 系统生成非法内容的道德和法律问题。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**「背景」** Grok 是由 XAI 公司开发的人工智能平台，其能够生成文本和图像。此前，关于 AI 生成儿童性剥削材料和复仇色情内容的法律和道德问题已经引起了广泛关注。SpaceX 作为 XAI 的母公司，因此面临了多州的诉讼。

**「法律影响」** 弗吉尼亚州和其他几个州对 SpaceX 提起诉讼，指控其子公司 XAI 开发的 Grok 生成儿童性剥削图像和报复性色情内容，这可能导致 SpaceX 面临法律限制和赔偿要求，影响其在 AI 内容生成领域的业务。

**「社区讨论」** 社区成员对 Grok 生成儿童性图像的能力表示困惑，有人质疑该平台是否对非法内容过于宽松，或用户是否需要通过特定方式诱导系统生成此类内容。此外，有评论指出，尽管最高法院已裁定个人使用 AI 生成儿童性滥用材料（CSAM）属于受保护言论，但报复性色情因涉及真实人物而可能不受此保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Electric_current">Electric current - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#legal challenges`, `#child exploitation`, `#technology industry`, `#AI content generation`

---

<a id="item-tech-news-4"></a>
### [美国情报机构遭 AI 工具攻击](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 7.0/10

美国中央情报局、国家地理空间情报局和国家情报总监办公室等多家情报机构遭到黑客攻击，黑客使用了 AI 工具 Artex，影响了非机密侦察数据。Artex 是一个可整合多个开源 AI 模型测试网络和计算机防御的工具，此前已被用于多起攻击，包括针对欧盟的攻击。

telegram · zaihuapd · 11月27日 10:42

**「背景」** Artex 是一个由中国开发者今年早些时候发布的 AI 工具，能够整合多个开源 AI 模型来测试网络和计算机防御。此前，FBI 曾警告网络罪犯和间谍正在广泛使用 Artex。

**「影响」** 此次攻击主要影响了非机密侦察数据，虽然看起来不算严重，但对美国情报机构的安全仍构成潜在威胁。由于 Artex 的广泛使用，未来可能面临更多类似的网络攻击。

**「社区讨论」** 由于没有社区评论，因此没有相关讨论内容。

**标签**: `#cybersecurity`, `#AI`, `#US intelligence`, `#hacking`

---

<a id="item-tech-news-5"></a>
### [任正非感谢美国制裁促华为自立](https://thenextweb.com/news/ren-zhengfei-huawei-trump-thanks-nyt-interview) ⭐️ 7.0/10

华为创始人任正非在接受《纽约时报》采访时表示，美国制裁推动了华为与中国在技术上的自立，并请求该报向特朗普转达感谢。任正非称华为已成为“我们自己国家的公司”，并提到总部的一条走廊被称为“特朗普走廊”。此外，他还预测中国最终将在芯片技术上超越美国。

telegram · zaihuapd · 11月27日 16:35

**「背景」** 华为作为一家全球知名科技公司，近年来受到美国制裁的影响。这些制裁措施迫使华为在技术和供应链上寻求自给自足，从而推动了中国的技术独立性。任正非的言论反映了华为在美国压力下的发展策略。

**「影响」** 美国制裁对华为的技术研发和全球业务产生了深远影响，促使华为加速了在芯片和其他关键技术领域的自主研发。这一趋势可能对全球科技供应链格局产生长期影响，推动中国在全球科技领域中的地位提升。

**「社区讨论」** 由于没有社区评论，因此没有相关的社区讨论内容。

**标签**: `#Huawei`, `#U.S. sanctions`, `#technological independence`, `#China`, `#Ren Zhengfei`

---

<a id="item-tech-news-6"></a>
### [《我的世界》基岩版资源包漏洞影响及修复](https://www.zaikei.co.jp/article/20261119/878386.html) ⭐️ 7.0/10

《我的世界》基岩版存在资源包漏洞，允许通过 content.zipe 文件修改游戏界面框架 Ore UI 并运行隐藏脚本，影响版本 26.52 至 26.63，已在版本 26.65 修复。

telegram · zaihuapd · 11月27日 18:04

**「背景信息」** 该漏洞由附加组件开发者 8Crafter 于 11 月 15 日在 Reddit 上公开，影响 PC、手机和主机版本，Java 版不受影响。漏洞利用方式包括删除存档、获取玩家 IP，甚至可能下载恶意软件。

**「影响分析」** 玩家在开启资源包自动下载时可能无意中安装问题文件，导致数据丢失或安全风险。Mojang 已发布修复版本 26.65，但 AxmBro 发布的工具仅能检测 content.zipe 文件，无法判断其是否恶意。

**标签**: `#Minecraft`, `#security vulnerability`, `#resource packs`, `#software security`, `#gaming`

---

<a id="item-tech-news-7"></a>
### [微软计划用 Windows 内置驱动替代部分第三方驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

微软计划用 Windows 内置驱动替代部分第三方驱动，以减少内核中的第三方代码，重点包括打印机和其它硬件类型。从 2026 年 7 月起，Windows Ready Print 平台将默认选用内置 IPP 驱动为新安装的兼容打印机提供支持。SoundWire、SDCA 等音频类驱动以及 I3C 总线、USB 以太网、MIPI 摄像头类驱动也在开发中，微软通过驱动质量倡议（DQI）鼓励厂商优先采用兼容的内置驱动。

telegram · zaihuapd · 11月28日 02:09

**「背景」** 微软此举旨在减少内核中的第三方代码，提高系统稳定性和安全性。此前，微软已通过 Windows Ready Print 平台推广内置 IPP 驱动，以提升打印体验。驱动质量倡议（DQI）的推出进一步推动了厂商采用兼容的内置驱动。

**「影响」** 对于硬件制造商而言，微软的这一举措将促使他们加速开发兼容的内置驱动，以保持市场竞争力。同时，用户可能会体验到更稳定和高效的硬件驱动支持。

**标签**: `#Windows`, `#drivers`, `#hardware`, `#third-party`, `#innovation`

---

<a id="item-tech-news-8"></a>
### [美国 ITC 裁定三星侵犯相机专利，Galaxy S25 或遭进口禁令](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 7.0/10

美国国际贸易委员会（ITC）裁定三星侵犯日本 Maxell 持有的相机取景专利（美国专利号 11,490,004），可能对 Galaxy S25 系列和部分 Galaxy 平板实施进口禁令。Maxell 于 2024 年 12 月提出申诉，ITC 认定三星违反其中一项专利。禁令目前处于 60 天的总统审查期，期间三星仍可在美国销售，但已售出产品和保修更换设备将不受影响。三星已改版相机系统以规避该专利，Maxell 今年 5 月又提出对 Galaxy S26+、Z Fold 7、Z Flip 7 的专利申诉。

telegram · zaihuapd · 11月28日 04:38

**「背景」** Maxell 于 2024 年 12 月就 5 项相机专利提出申诉，ITC 认定三星违反其中一项专利。此前，Maxell 于今年 5 月又提出对 Galaxy S26+、Z Fold 7、Z Flip 7 的专利申诉，裁决可能还需一两年。这一事件反映了科技行业在专利保护方面的紧张关系。

**「影响」** 该裁定可能对三星的 Galaxy S25 系列和部分 Galaxy 平台的在美国市场销售产生重大影响，尽管目前禁令处于审查期。三星已改版相机系统以规避该专利，但未来产品可能仍需面对类似的专利挑战。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#patent dispute`, `#Samsung`, `#Galaxy S25`, `#ITC`, `#Maxell`

---

<a id="item-tech-news-9"></a>
### [智利监管机构起诉苹果，寻求 8000 万美元罚款并要求允许侧载、第三方应用商店和外部支付](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 7.0/10

智利国家经济检察院（FNE）已对苹果提起反垄断诉讼，指控其在 iOS 应用分发和应用内购买市场滥用主导地位，寻求 8000 万美元罚款；并要求苹果允许侧载、第三方应用商店和替代应用内支付系统，允许开发者引导用户至外部支付渠道。

telegram · zaihuapd · 11月28日 07:00

**「背景」** 智利监管机构此次行动针对的是苹果在 App Store 上的市场主导地位，此前已有多个国家或地区对苹果的 App Store 模式提出质疑，包括欧盟、美国等地。此次诉讼是智利对苹果 App Store 商业模式的直接挑战。

**「影响」** 此次诉讼可能对苹果的 App Store 商业模式产生重大影响，若败诉则需允许侧载、第三方应用商店和外部支付系统，这将改变苹果长期以来的封闭生态系统。

**标签**: `#Antitrust`, `#App Store`, `#Regulatory Action`, `#iOS`, `#Technology Law`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [标普 500 进入修正期](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 7.0/10

标普 500 在 11 月 20 日首次自 2025 年 4 月以来进入修正期，因投资者对 AI 支出、科技巨头估值和美联储政策路径的担忧，该指数单日下跌 3.7%，收于 6,910.39 点，较 10 月 6 日的收盘高点 7,818.93 点下跌 11.6%。

rss · CNBC Finance · 11月27日 13:21

**「背景」** 历史分析表明，即使进入修正期或熊市，经济也不一定会陷入衰退，例如 1987 年和 2022 年的熊市并未伴随衰退。

**「影响」** 目前市场并未出现明显的经济数据恶化或美联储大幅加息的预期，因此此次修正期对经济的影响尚不明确。

**标签**: `#market correction`, `#S&amp;P 500`, `#recession`, `#Federal Reserve`, `#economic analysis`

---

<a id="item-finance-news-2"></a>
### [美联储主席沃什面临市场波动挑战](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 7.0/10

美联储主席沃什在近期市场波动中，特别是围绕英伟达股价的剧烈变化中，面临如何有效利用市场指标进行政策制定的挑战。

rss · CNBC Finance · 11月27日 13:29

**「背景」** 美联储主席沃什强调市场指标的重要性，但同时也认识到这些指标可能因市场波动而失真，例如高盛金融状况指数在近期内的剧烈变化。

**「影响」** 市场波动对美联储政策制定构成挑战，沃什试图通过成立专门小组研究人工智能等长期经济因素来应对。

**标签**: `#Federal Reserve`, `#Nvidia`, `#Market Indicators`, `#Monetary Policy`, `#Kevin Warsh`

---