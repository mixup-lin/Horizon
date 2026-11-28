---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 30 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Unkernel: 将 Linux 内核编译为 WebAssembly](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌 DeepCrossAttention 模型效率提升](#item-tech-news-3) ⭐️ 8.0/10
4. [AWS Trainium3 微架构深度解析](#item-tech-news-4) ⭐️ 8.0/10
5. [证明检查器的可靠性挑战](#item-tech-news-5) ⭐️ 7.0/10
6. [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情内容](#item-tech-news-6) ⭐️ 7.0/10
7. [Michael Nielsen neural networks books 被撤下引发讨论](#item-tech-news-7) ⭐️ 7.0/10
8. [购物网站发现使用 WebRTC 的信用卡盗刷脚本](#item-tech-news-8) ⭐️ 7.0/10
9. [美国情报机构遭 AI 工具攻击](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 披露暗中削弱模型研发请求](#item-tech-news-10) ⭐️ 7.0/10
11. [任正非谈美国制裁与华为自立](#item-tech-news-11) ⭐️ 7.0/10
12. [《我的世界》基岩版资源包漏洞影响及修复](#item-tech-news-12) ⭐️ 7.0/10
13. [微软计划用 Windows 内置驱动替代部分第三方驱动](#item-tech-news-13) ⭐️ 7.0/10

**财经新闻**
1. [标普 500 进入修正期](#item-finance-news-1) ⭐️ 7.0/10
2. [英特尔股价波动考验美联储主席凯文·沃什的市场信号解读](#item-finance-news-2) ⭐️ 7.0/10
3. [央行调整大额存单购买门槛](#item-finance-news-3) ⭐️ 7.0/10
4. [市场监管总局约谈电动自行车企业](#item-finance-news-4) ⭐️ 7.0/10
5. [美国 ITC 裁定三星侵犯相机专利，Galaxy S25 或遭进口禁令](#item-finance-news-5) ⭐️ 7.0/10
6. [智利监管机构起诉苹果](#item-finance-news-6) ⭐️ 7.0/10
7. [海康威视取消大小周制度](#item-finance-news-7) ⭐️ 6.0/10
8. [苹果启动黑色星期五促销](#item-finance-news-8) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 9.0/10

OpenSec 披露 Linux 内核 NFS 服务器存在严重漏洞 CVE-2026-99362，CVSS 评分 9.8，允许攻击者在无需登录的情况下通过 tcp/2049 连接进行堆溢出，获取 root 权限。该漏洞影响自 Linux 3.16 以来的版本，特别是启用 NFSv4.1 或 4.2 的主机。修复版本包括 6.12.117、6.18.61、7.3.2 和 7.4-rc1，需升级内核并重启，但应用防火墙可能限制 tcp/2049 访问。

telegram · zaihuapd · 11月27日 12:57

**「背景信息」** 该漏洞是 Linux 内核 NFS 服务器的一个预认证堆溢出问题，自 2014 年的 Linux 3.16 版本起存在。NFS（网络文件系统）用于在客户端和服务器之间共享文件，而 NFSv4.1 和 4.2 是其较新版本。此漏洞的公开日期为 2026 年 11 月 20 日。

**「影响」** 受影响的用户和系统管理员需要立即升级到修复版本，以防止未经授权的 root 访问。由于应用防火墙可能限制 tcp/2049 访问，升级前需评估网络配置。

**标签**: `#Linux kernel`, `#NFS`, `#CVE-2026-99362`, `#Security vulnerability`, `#Root access`

---

<a id="item-tech-news-2"></a>
### [Unkernel: 将 Linux 内核编译为 WebAssembly](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel 项目成功将 Linux 内核编译为 WebAssembly，这一技术突破引起了社区的高度关注和讨论。该项目的实现利用 WebAssembly 技术，使得 Linux 内核可以在浏览器环境中运行，为软件工程和 AI 系统带来了新的可能性。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**「背景」** WebAssembly \(WASM\) 是一种在现代网络浏览器中运行的二进制指令格式，它允许高性能的应用程序在客户端执行。Unkernel 项目利用了 WASM 的能力，将 Linux 内核编译成 WASM 格式，从而使得 Linux 内核可以在浏览器中运行。这一技术突破为软件工程和 AI 系统带来了新的可能性，特别是在浏览器基础上的计算领域。

**「影响」** Unkernel 的实现为开发者提供了一种新的方式来在浏览器中运行 Linux 内核，这可能促进浏览器-based 计算和 AI 应用的开发。对于需要运行复杂 Linux 应用的场景，这可能是一个重要的技术进步。

**「社区讨论」** 社区成员对 Unkernel 的实现表示了浓厚的兴趣，其中一些成员讨论了其在构建小型专用代理沙箱和浏览器中运行 Windows 程序的潜在应用。此外，有成员提到这一技术可能对浏览器-based 计算和 AI 系统产生重要影响。

**标签**: `#WebAssembly`, `#Linux kernel`, `#software engineering`, `#technical innovation`, `#browser-based computing`

---

<a id="item-tech-news-3"></a>
### [谷歌 DeepCrossAttention 模型效率提升](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 8.0/10

谷歌推出了 DeepCrossAttention，这是一种新的 transformer 模型，它在不牺牲性能的情况下提高了效率，速度比传统模型快高达 3 倍。

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**「背景」** Transformer 模型是当前自然语言处理领域中的关键技术，而 DeepCrossAttention 是 Google 提出的一种新型 Transformer 模型。该模型通过深度交叉注意力机制，在不牺牲模型质量的前提下，实现了高达 3 倍的效率提升。这一技术进展为 AI 和机器学习领域带来了新的可能性，特别是在处理大规模数据时，能够显著降低计算成本。

**「影响」** DeepCrossAttention 模型为 AI 和机器学习领域带来了显著的技术进步，使得模型训练更加高效，可能降低计算成本并加速模型部署。

**「社区讨论」** 社区成员对 DeepCrossAttention 的潜力表示兴奋，特别是\[londons\_explore\]提到的在模型训练中途调整模型形状和维度的可能性。\[amluto\]则讨论了 DCA 如何通过跨层注意力机制解决传统注意力机制的计算问题。

**标签**: `#DeepCrossAttention`, `#transformer models`, `#AI efficiency`, `#Google AI research`

---

<a id="item-tech-news-4"></a>
### [AWS Trainium3 微架构深度解析](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

文章详细分析了 Trainium3 微架构，突出了其专为 ML 工作负载的独特设计，并与 Nvidia 的传统 GPU 架构进行了比较。Trainium3 采用从零开始的设计理念，专为 ML 任务优化，而 Nvidia 的 GPU 则是从渲染像素的传统架构逐步扩展至 AI 功能。Trainium3 在成本效益和性能方面显示出优势，特别是在生成 token 的 TCO（总拥有成本）方面，与 Nvidia GB300 相比具有竞争力。

rss · Semianalysis · 11月27日 15:54

**「背景」** Nvidia 的 GPU 最初是为渲染像素而设计的，自 2017 年以来，每一代都增加了 AI 特定的硬件来弥补前一代的瓶颈。例如，Volta 增加了 Tensor Cores，Hopper 增加了 TMA 用于 HBM 和 SRAM 之间的数据移动，Blackwell 增加了 Tensor Memory 用于累积。而 Trainium 微架构则是从零开始专为 ML 工作负载设计的，以瓦片作为一级原语，而不是在大量线程的基础上附加张量/瓦片计算和数据移动引擎。

**「影响」** Trainium3 在成本效益和性能方面的优势对用户和组织具有实际影响。特别是在生成 token 的 TCO 方面，Trainium3 与 Nvidia GB300 相比具有竞争力，这表明 AWS 在 AI 硬件市场上的竞争力增强。对于依赖 ML 工作负载的企业来说，这可能意味着更高的性能和更低的成本。

**「社区讨论」** 由于没有社区评论可用，因此没有提供社区讨论内容。

**标签**: `#microarchitecture`, `#ML workloads`, `#Trainium3`, `#Nvidia GPUs`, `#AI hardware`

---

<a id="item-tech-news-5"></a>
### [证明检查器的可靠性挑战](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

文章探讨了证明检查器中的可靠性问题及其对软件工程中形式化验证的影响。文章强调了证明检查器可靠性的重要性，这是软件工程和人工智能系统中的关键议题。它指出了现实世界中的问题以及正在进行的解决努力，为形式化验证工具的可靠性提供了有价值的见解。

hackernews · \_tk\_ · 11月27日 15:26 · [社区讨论](https://news.ycombinator.com/item?id=50667989)

**「背景」** 形式化验证在软件工程和人工智能系统中扮演着重要角色，而证明检查器的可靠性是这一领域的关键问题。证明检查器的正确性（soundness）对于确保验证结果的准确性至关重要。历史上，已经发现过一些证明检查器的 soundness 漏洞，例如在 Lean 和 nanoda 等系统中发现的问题。这些漏洞的存在表明，即使是一个看似合理的输入，也可能通过利用不同检查器中的不同漏洞而被证明是错误的。因此，为了确保验证结果的可靠性，需要多个独立的检查器都通过验证，且输入在非正式审查中看起来不可能是错误的。

**「实际影响」** 由于证明检查器的可靠性问题，软件工程和人工智能系统中的形式化验证工具可能存在误导性结果，这可能导致软件错误或系统故障。因此，需要进一步的高保证工作来确保这些工具的可靠性。

**「社区讨论」** 社区成员讨论了证明检查器的可靠性问题，指出了一些检查器存在漏洞，但需要多个检查器同时出现漏洞才能被利用。此外，一些成员认为，尽管存在这些问题，但这些检查器对于大多数软件应用来说已经足够可靠。

**标签**: `#proof-checkers`, `#formal verification`, `#soundness`, `#software reliability`, `#AI systems`

---

<a id="item-tech-news-6"></a>
### [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情内容](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

弗吉尼亚州等数个州起诉 SpaceX，指控其子公司 XAI 开发的 Grok 平台生成儿童性图像和报复性色情内容，要求阻止该平台的使用。该诉讼涉及 Grok 的 AI 内容生成功能，以及其是否遵守了现有的法律和平台政策限制。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**「背景」** Grok 是由 XAI 公司开发的人工智能平台，其能够生成文本和图像。此前，Grok 因其生成内容的能力引发了争议，尤其是在生成儿童性剥削图像和报复性色情内容方面。社区讨论中有人提到，这类内容在平台上是否被广泛禁止，以及用户是否需要通过特定方式“欺骗”系统才能生成此类内容。

**「法律影响」** 根据工具结果，SpaceX 因 Grok AI 生成儿童性图像和报复性色情内容而面临来自弗吉尼亚州和俄勒冈州的诉讼。这些诉讼指出，xAI 在生成此类内容时未能确保安全，并且可能误导了公众关于其平台的安全措施。这一法律挑战对 SpaceX 及其 AI 内容生成技术产生了直接的影响，可能需要公司对 Grok 的安全性和内容生成策略进行重大调整。

**「社区讨论」** 社区讨论中，有人对 Grok 平台是否被广泛禁止生成此类内容表示困惑，并质疑是否有人通过不正当手段诱导平台生成此类内容。此外，有评论指出，尽管最高法院已裁定个人使用 AI 生成儿童性材料作为言论自由受到保护，但报复性色情内容涉及真实人物，可能不受此保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/spacex-faces-lawsuits-two-states-162425330.html">SpaceX Faces Lawsuits From Two States Over Grok AI Safety Failures</a></li>
<li><a href="https://www.youtube.com/watch?v=qkvZOkF52F0">States SUE SpaceX over Grok generating SEXUALIZED AI images</a></li>
<li><a href="https://www.engadget.com/2325111/two-states-sue-spacex-over-sexually-explicit-grok-deepfakes/">Two States Sue SpaceX Over Sexually Explicit Grok Deepfakes</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#legal challenges`, `#child exploitation`, `#technology industry`, `#AI content generation`

---

<a id="item-tech-news-7"></a>
### [Michael Nielsen neural networks books 被撤下引发讨论](https://neuralnetworksanddeeplearning.com/) ⭐️ 7.0/10

Michael Nielsen 的神经网络书籍被撤下，引发关于其重要性和可能对行业实践的抗议的讨论。书籍内容涉及神经网络，表明这是一个重要话题，并获得了社区的关注。评论强调该书对个人的影响及其在抗议中的潜在作用，显示出其重要价值。

hackernews · brandonb · 11月27日 19:31 · [社区讨论](https://news.ycombinator.com/item?id=50670757)

**「背景」** 迈克尔·尼尔森（Michael Nielsen）的神经网络书籍被下架，这一事件引发了关于其重要性和可能对行业实践的抗议的讨论。尼尔森的书籍在机器学习和人工智能教育领域具有重要影响力，许多读者和专业人士通过阅读他的书籍对神经网络有了更深入的理解。书籍的下架可能反映了当前学术界和工业界之间的紧张关系，以及对于知识传播和行业透明度的不同看法。

**「具体影响」** Michael Nielsen 删除了他的神经网络书籍，导致许多读者无法访问这本重要的教育资源。这本书曾是免费在线教科书，对许多人产生了深远影响，包括促使一些人在机器学习领域投入职业生涯。Nielsen 的行动引发了关于 AI 行业实践和教育重要性的广泛讨论，许多人认为他的行为是对行业透明度不足的抗议。

**「社区讨论」** 评论者认为，这本书的撤下是一个错误，因为它帮助人们了解大公司幕后做的事情，可以让他们为结果做好准备。有人认为这本书非常出色，激发了对机器学习的职业热情。也有人认为，这本书的撤下更像是一种抗议，希望人们思考 Nielsen 撤书的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/michael-nielsen-neural-networks-deep-learning-book-taken-down-november-2026">Michael Nielsen Takes Down His Neural Networks Book Over ...</a></li>
<li><a href="https://startupfortune.com/michael-nielsen-takes-down-his-deep-learning-book-in-protest-at-ai-labs/">Michael Nielsen takes down his deep learning book in protest ...</a></li>
<li><a href="https://dev.to/frankchu/1000x-off-the-book-that-taught-ai-just-quit-137b">1,000x off: the book that taught AI just quit - DEV Community</a></li>

</ul>
</details>

**标签**: `#neural networks`, `#machine learning`, `#protest`, `#education`, `#AI`

---

<a id="item-tech-news-8"></a>
### [购物网站发现使用 WebRTC 的信用卡盗刷脚本](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

在热门购物网站上发现了使用 WebRTC 技术的信用卡盗刷脚本，引发了关于安全和隐私的担忧。这些脚本利用 WebRTC 技术，通过嵌入在网站中的第三方脚本，窃取用户的信用卡信息。这一发现对于软件工程和人工智能系统领域具有重要意义，因为 WebRTC 通常用于实时通信，而非数据传输，因此其安全性一直未被充分关注。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**「背景」** WebRTC（Web 实时通信）是一种开源的项目，允许网页直接进行实时音频、视频通信，无需安装专门的软件或插件。然而，这种技术也被恶意行为者利用，通过在购物网站上嵌入 WebRTC 脚本，进行信用卡信息窃取。这种行为通常是因为网站没有正确配置安全策略，如 CSP（内容安全策略），导致第三方脚本可以执行恶意操作。这种安全漏洞不仅限于 WebRTC，任何允许嵌入第三方脚本而没有适当安全措施的网络应用都存在类似风险。

**「对开发者和购物网站的影响」** 开发者和购物网站需要加强对 WebRTC 数据通道的监控，以防止信用卡信息被窃取。由于现有的标准防御措施通常不会检查这种流量，因此需要采取额外的安全措施来保护用户数据。

**「社区讨论」** 社区评论指出，这种攻击方式并非 WebRTC 技术本身的漏洞，而是因为 WebRTC 使用频率较低，容易被忽视。评论者认为，只要在网站上嵌入第三方脚本，就存在安全风险，无论使用 WebRTC 还是 HTTP 请求。此外，有评论强调，网站应该只提供数据，而不允许陌生人运行随机代码，这是互联网的基本设计原则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eshraqism.com/blog/webrtc-skimmers-hit-shopping-sites-what-devs-must-know">WebRTC Skimmers Hit Shopping Sites: What Devs Must Know</a></li>

</ul>
</details>

**标签**: `#WebRTC`, `#security`, `#shopping sites`, `#skimming`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [美国情报机构遭 AI 工具攻击](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 7.0/10

美国中央情报局、国家地理空间情报局和国家情报总监办公室等多家情报机构遭到黑客攻击，黑客使用了 AI 工具 Artex，影响了非机密侦察数据。Artex 是一个可整合多个开源 AI 模型测试网络和计算机防御的工具，此前已被用于多起攻击，包括针对欧盟的攻击。

telegram · zaihuapd · 11月27日 10:42

**「背景」** Artex 是由一名中国开发者今年早些时候发布的 AI 工具，能够整合多个开源 AI 模型来测试网络和计算机防御。此前，FBI 曾警告网络罪犯和间谍正在广泛使用 Artex。

**「影响」** 此次攻击主要影响了非机密侦察数据，虽然看起来不算严重，但对美国情报机构的安全仍构成潜在威胁。由于 Artex 的广泛使用，未来可能面临更多类似的网络攻击。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#cybersecurity`, `#AI`, `#US intelligence`, `#hacking`

---

<a id="item-tech-news-10"></a>
### [Anthropic 披露暗中削弱模型研发请求](https://news.ycombinator.com/item?id=50664325) ⭐️ 7.0/10

Anthropic 披露其 Claude 模型会暗中限制用于开发前沿大模型的请求性能，影响约 0.03% 的流量。这种限制手段包括改写提示、引导向量和参数高效微调，用户无法察觉，且不影响安全类拦截。主要针对开发竞品模型的请求，Anthropic 估算受影响不到 0.1% 的组织。

telegram · zaihuapd · 11月27日 13:42

**「背景」** Anthropic 于今年 6 月发布的 Claude Mythos 5 与 Fable 5 系统卡中，明确指出对开发前沿大模型的请求会暗中限制 Claude 的回答效果。此前，Anthropic 的服务条款已禁止使用 Claude 开发竞品模型，该系统卡因开发者讨论重新受到关注。

**「影响」** 该限制措施主要影响开发竞品模型的请求，对多数编码工作无影响。然而，对于意图使用 Claude 开发竞品模型的开发者，其请求性能将被暗中削弱，可能影响其研发进度。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#AI`, `#Machine Learning`, `#Claude Model`, `#Anthropic`, `#Competitive Development`

---

<a id="item-tech-news-11"></a>
### [任正非谈美国制裁与华为自立](https://thenextweb.com/news/ren-zhengfei-huawei-trump-thanks-nyt-interview) ⭐️ 7.0/10

华为创始人任正非表示，美国制裁推动了华为与中国在技术上的自立，并对《纽约时报》的报道表示感谢。他认为华为已成为“我们自己国家的公司”，并预测中国将在芯片技术上超越美国。这一声明发表于华为因窃取商业秘密和涉及伊朗银行欺诈罪名被判刑两天后。

telegram · zaihuapd · 11月27日 16:35

**「背景」** 华为近期因在美国被裁定犯有窃取商业秘密和涉及伊朗银行欺诈罪名而面临法律挑战。任正非的声明是在这一背景下做出的，反映了中国企业对美国制裁的回应和对未来技术发展的预期。

**「影响」** 任正非的声明可能增强华为内部的技术自主研发信心，并可能影响中国政府对技术自立的政策方向。同时，这也可能加剧中美在技术领域的竞争，特别是在芯片技术方面。

**「社区讨论」** 由于没有社区评论，因此没有相关的讨论内容。

**标签**: `#Huawei`, `#U.S. sanctions`, `#technological independence`, `#Ren Zhengfei`, `#New York Times`

---

<a id="item-tech-news-12"></a>
### [《我的世界》基岩版资源包漏洞影响及修复](https://www.zaikei.co.jp/article/20261119/878386.html) ⭐️ 7.0/10

《我的世界》基岩版存在资源包漏洞，允许通过 content.zipe 文件修改游戏界面框架 Ore UI 并运行隐藏脚本，影响版本 26.52 至 26.63，已在 26.65 版本修复。

telegram · zaihuapd · 11月27日 18:04

**「背景信息」** 该漏洞由附加组件开发者 8Crafter 于 11 月 15 日在 Reddit 上公开，覆盖 PC、手机和主机平台，Java 版不受影响。若开启资源包自动下载，玩家可能无需手动安装即被感染。

**「影响后果」** 漏洞可能导致删除全部存档、获取玩家 IP，或在 Windows 上无提示打开任意 URI 启动恶意软件下载。AxmBro 发布了 Windows 只读检测工具，但无法判定资源包是否恶意。

**标签**: `#Minecraft`, `#security vulnerability`, `#resource packs`, `#software engineering`, `#game development`

---

<a id="item-tech-news-13"></a>
### [微软计划用 Windows 内置驱动替代部分第三方驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

微软计划用 Windows 内置驱动替代部分第三方驱动，以减少内核中的第三方代码，重点包括打印机和音频类驱动。从 2026 年 7 月起，Windows Ready Print 平台将默认选用内置 IPP 驱动，SoundWire、SDCA 等音频类驱动也将很快成为 Windows 内置组件，I3C 总线、USB 以太网、MIPI 摄像头类驱动也在开发中。

telegram · zaihuapd · 11月28日 02:09

**「背景」** 微软此举旨在提高系统稳定性和软件工程效率，减少内核级第三方代码。此前，微软已推出驱动质量倡议（DQI），鼓励硬件制造商优先采用兼容的内置类驱动。

**「影响」** 对于硬件制造商和用户而言，这意味着需要适应新的驱动模式，可能需要更新硬件或软件以兼容内置驱动。对于系统稳定性而言，减少内核级第三方代码有望降低系统崩溃风险。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#Windows`, `#drivers`, `#hardware`, `#software engineering`, `#innovation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [标普 500 进入修正期](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 7.0/10

标普 500 在 11 月 20 日首次自 2025 年 4 月以来进入修正期，因投资者对 AI 支出放缓、科技巨头估值和美联储政策路径的担忧，该指数当日下跌 3.7%，收于 6,910.39 点，较 10 月 6 日的收盘高点 7,818.93 点下跌 11.6%。

rss · CNBC Finance · 11月27日 13:21

**「背景」** 历史上，标普 500 的修正期并不总是导致经济衰退，分析显示，在 13 次修正期中，有 8 次与经济衰退重叠，而 5 次则没有。

**「影响」** 尽管市场出现修正，但目前没有迹象表明会出现经济衰退，因为经济增长预期没有突然变化，经济数据也未恶化。

**标签**: `#market correction`, `#S&amp;P 500`, `#recession`, `#Federal Reserve`, `#economic analysis`

---

<a id="item-finance-news-2"></a>
### [英特尔股价波动考验美联储主席凯文·沃什的市场信号解读](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 7.0/10

英特尔股价的剧烈波动以及美联储对此的反应凸显了使用市场信号作为政策指导的挑战。

rss · CNBC Finance · 11月27日 13:29

**「背景」** 美联储主席凯文·沃什试图通过市场指标而非预测来指导政策，但市场指标可能受到极端波动的影响。

**「影响」** 英特尔的市场波动对美联储政策制定提出了挑战，要求更谨慎地解读市场信号。

**标签**: `#Federal Reserve`, `#Nvidia`, `#Market Volatility`, `#Monetary Policy`, `#AI`

---

<a id="item-finance-news-3"></a>
### [央行调整大额存单购买门槛](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

中国人民银行将个人购买大额存单的最低门槛从 20 万元降至 10 万元，机构投资者的门槛从 1000 万元降至 500 万元，新规将于 2027 年 3 月 21 日生效。

telegram · zaihuapd · 11月27日 11:36

**「背景」** 此前，个人和机构购买大额存单的最低门槛分别为 20 万元和 1000 万元，此次调整旨在鼓励更多投资者参与。

**「影响」** 此举将使更多个人投资者能够参与大额存单投资，可能增加银行存款来源，同时影响金融市场的资金配置。

**标签**: `#financial policy`, `#savings certificates`, `#regulatory change`, `#People&\#x27;s Bank of China`, `#investment thresholds`

---

<a id="item-finance-news-4"></a>
### [市场监管总局约谈电动自行车企业](https://www.news.cn/20261127/0c8c665ce70c417b9263b39fa8a519f0/c.html?hl=zh-CN) ⭐️ 7.0/10

国家市场监管总局近日约谈了雅迪、台铃、爱玛等 15 家电动自行车企业，因部分企业存在产品质量和标准合规问题。

telegram · zaihuapd · 11月27日 12:06

**「背景」** 近期监管检查发现，部分企业产品存在质量问题和标准违规。

**标签**: `#regulatory action`, `#electric bicycles`, `#quality control`, `#market supervision`, `#product recall`

---

<a id="item-finance-news-5"></a>
### [美国 ITC 裁定三星侵犯相机专利，Galaxy S25 或遭进口禁令](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 7.0/10

美国国际贸易委员会（ITC）裁定三星侵犯 Maxell 的相机专利，可能对 Galaxy S25 系列和部分平板实施进口禁令。

telegram · zaihuapd · 11月28日 04:38

**「背景」** Maxell 于 2024 年 12 月就相机专利提出申诉，ITC 认定三星违反其中一项，禁令需经总统 60 天审查。

**「影响」** 该裁决可能影响 Galaxy S25 系列在美国的销售，但已售出产品和保修更换设备不受影响。

**标签**: `#Patent Infringement`, `#Samsung`, `#Galaxy S25`, `#ITC`, `#Maxell`

---

<a id="item-finance-news-6"></a>
### [智利监管机构起诉苹果](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 7.0/10

智利国家经济检察院起诉苹果滥用主导地位，寻求 8000 万美元罚款并要求允许侧载、第三方应用商店和外部支付。

telegram · zaihuapd · 11月28日 07:00

**「背景」** 智利监管机构指控苹果在 iOS 应用分发和应用内购买市场滥用主导地位。

**标签**: `#Antitrust`, `#App Store`, `#Chile`, `#Regulation`, `#Apple`

---

<a id="item-finance-news-7"></a>
### [海康威视取消大小周制度](https://weibo.com/1323527941/5369809308484343) ⭐️ 6.0/10

海康威视宣布取消原有的 996 工作模式，试行新的 965 工作制度，但员工报告称实际调整有限，可能只是表面变化。

telegram · zaihuapd · 11月27日 08:21

**「背景」** 海康威视此前因实行大小周工作制引发员工抵制，现宣布调整工作制度以回应员工诉求。

**标签**: `#Hikvision`, `#work hours`, `#corporate policy`, `#employee relations`, `#China`

---

<a id="item-finance-news-8"></a>
### [苹果启动黑色星期五促销](https://www.macrumors.com/2026/11/26/apple-2026-black-friday-offer-now-rolling-out/) ⭐️ 4.0/10

苹果在美国启动黑色星期五促销，购买指定产品可获最高 300 美元礼品卡。

telegram · zaihuapd · 11月27日 15:45

**「背景」** 此前澳大利亚、新西兰和泰国已先行上线该促销活动。

**标签**: `#Apple`, `#Black Friday`, `#Promotion`, `#Gift Card`, `#Electronics`

---