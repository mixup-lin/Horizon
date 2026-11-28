---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 31 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌 DeepCrossAttention 技术提升 Transformer 模型效率](#item-tech-news-3) ⭐️ 8.0/10
4. [AWS Trainium3 微架构深度解析](#item-tech-news-4) ⭐️ 8.0/10
5. [购物网站发现使用 WebRTC 的信用卡窃取脚本](#item-tech-news-5) ⭐️ 7.0/10
6. [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情](#item-tech-news-6) ⭐️ 7.0/10
7. [Michael Nielsen 删除神经网络书籍引发讨论](#item-tech-news-7) ⭐️ 7.0/10
8. [证明检查器的可靠性问题](#item-tech-news-8) ⭐️ 7.0/10
9. [美国情报机构遭 AI 工具攻击](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 披露暗中削弱模型研发请求](#item-tech-news-10) ⭐️ 7.0/10
11. [《我的世界》基岩版资源包漏洞影响及修复](#item-tech-news-11) ⭐️ 7.0/10
12. [微软计划用 Windows 内置驱动替代部分第三方驱动](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [标普 500 进入修正期](#item-finance-news-1) ⭐️ 7.0/10
2. [李斯曼：英伟达的剧烈波动考验凯文·沃什的市场信号解读能力](#item-finance-news-2) ⭐️ 7.0/10
3. [央行公布大额存单新规 个人起购门槛降至 10 万元](#item-finance-news-3) ⭐️ 7.0/10
4. [市场监管总局约谈电动自行车企业](#item-finance-news-4) ⭐️ 7.0/10
5. [美国 ITC 裁定三星侵犯相机专利，Galaxy S25 或遭进口禁令](#item-finance-news-5) ⭐️ 7.0/10
6. [智利监管机构起诉苹果](#item-finance-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSec 披露 Linux 内核 NFS 服务器 9.8 分漏洞](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 9.0/10

OpenSec 披露 Linux 内核 NFS 服务器存在一个 CVSS 评分 9.8 的严重漏洞（CVE-2026-99362），允许攻击者在无需登录的情况下获取 root 权限。该漏洞影响自 Linux 3.16 以来的版本，适用于启用 NFSv4.1 或 4.2 的主机，包括文件服务器、NAS 和集群存储节点。

telegram · zaihuapd · 11月27日 12:57

**「背景信息」** 该漏洞是一个预认证堆溢出问题，攻击者可以通过向 tcp/2049 发送连接来触发，从而越界写入内核堆并获取 root shell。此漏洞自 2014 年的 Linux 3.16 版本起就已存在，最近于 2026 年 11 月 20 日公开。

**「影响」** 受影响的用户和组织需要立即升级到修复版本（如 6.12.117、6.18.61、7.3.2 和 7.4-rc1），并重启系统。对于无法立即升级的应用防火墙，需要限制对 tcp/2049 的访问。

**标签**: `#Linux kernel`, `#NFS`, `#CVE-2026-99362`, `#security vulnerability`, `#root access`

---

<a id="item-tech-news-2"></a>
### [Unkernel：将 Linux 内核编译为 WebAssembly](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel 项目成功将完整的 Linux 内核编译为 WebAssembly，使得浏览器中可以运行 Linux 环境。这一技术突破主要面向教育平台，为每名学生提供独立的 Linux 环境，同时显著降低服务器基础设施成本。此外，该项目还可能改变浏览器中软件的执行方式，尽管具体应用场景仍在探索中。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**「背景」** Unkernel 是一个将 Linux 内核编译到 WebAssembly 的项目，这使得在浏览器中运行完整的 Linux 环境成为可能。这一技术突破对于教育领域具有重要意义，因为它允许学生在浏览器中直接访问 Linux 环境，而无需额外的服务器基础设施。此外，Unkernel 也可能改变未来浏览器中软件的执行方式，为教育平台和浏览器计算领域带来革命性的变化。

**「对教育平台的影响」** Unkernel 项目将 Linux 内核编译到 WebAssembly，使得在浏览器中运行完整的 Linux 环境成为可能。这对教育平台来说是一个重大突破，因为每个学生都可以在浏览器中获得自己的 Linux 环境，而几乎不需要服务器基础设施成本。这种技术革新可能会改变教育领域中的软件执行方式，特别是在教学和实验方面。

**「社区讨论」** 社区对 Unkernel 的反应褒贬不一。部分用户认为这一技术革新将极大推动教育平台的发展，让学生在浏览器中获得完整的 Linux 环境；但也有用户对浏览器中运行 Linux 的实际应用场景表示怀疑，例如有讨论指出 curl ip-api.com 的结果显示为瑞士 Zurich 而非用户本地 IP，引发了对运行环境的疑问。此外，有用户建议将此技术用于在浏览器中运行 Windows 程序，通过 webUSB 连接设备，实现更广泛的应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jamilxt.com/blog/linux-compiled-to-webassembly-unkernel-explained">Linux Compiled to WebAssembly: How unkernel Works and How to ...</a></li>
<li><a href="https://www.cyberoly.com/post/unkernel-bridging-the-gap-between-native-linux-and-browser-based-webassembl">Unkernel Brings Real Linux Kernel to WebAssembly with Sub ...</a></li>
<li><a href="https://note.com/unique_agapan804/n/nd62653c7e122?hl=en">Real Linux running on WebAssembly: The mechanics of Unkernel ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#Education`, `#Browser Computing`, `#Technology Innovation`

---

<a id="item-tech-news-3"></a>
### [谷歌 DeepCrossAttention 技术提升 Transformer 模型效率](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 8.0/10

谷歌推出了 DeepCrossAttention 技术，这是一种用于 Transformer 模型的新方法，能够在不牺牲模型质量的情况下提高效率，性能提升高达 3 倍。

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**「背景」** Transformer 模型是当前自然语言处理领域中的关键技术，广泛应用于各种机器学习任务中。传统的 Transformer 模型在处理长序列时，计算量会随着序列长度的增加而显著增加，这限制了其在实际应用中的效率。为了解决这一问题，研究人员提出了多种优化技术，如深度交叉注意力（DeepCrossAttention），旨在提高模型的计算效率而不牺牲模型质量。DeepCrossAttention 通过在模型的不同层之间进行注意力计算，能够更有效地利用模型的历史上下文信息，从而在保持模型质量的同时提高计算速度。

**「影响」** DeepCrossAttention 技术的引入将使 AI 和机器学习领域的模型训练和推理过程更加高效，从而降低计算成本并加快处理速度，对研究人员和开发者来说是一个重要的进步。

**「社区讨论」** 社区成员对 DeepCrossAttention 技术的影响表示关注，特别是 amluto 提到该技术可能解决 Transformer 模型中的‘草莓问题’，即模型在处理长序列时的效率问题。

**标签**: `#DeepCrossAttention`, `#transformer models`, `#AI efficiency`, `#Google AI research`

---

<a id="item-tech-news-4"></a>
### [AWS Trainium3 微架构深度解析](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

文章详细分析了 Trainium3 微架构，强调其专为机器学习工作负载设计，并与英伟达的传统 GPU 架构进行了对比。Trainium3 从根本上构建于机器学习任务，而英伟达的 GPU 最初是为着渲染像素而设计的，并在后续版本中逐步添加 AI 相关硬件。Trainium3 在成本效益和性能上显示出优势，特别是在生成代币的成本方面，与英伟达 GB300 相比具有竞争力。

rss · Semianalysis · 11月27日 15:54

**「背景」** 英伟达 GPU 最初设计用于渲染像素，自 2017 年以来，每个新版本都在逐步添加 AI 相关硬件，如 Tensor Cores、TMA 和 Tensor Memory，以解决之前版本暴露的性能瓶颈。相比之下，Trainium 微架构是专为机器学习工作负载从头开始设计的，其设计理念是利用瓷砖作为一级原语，而不是在大量线程的基础上添加张量/瓷砖计算和数据移动引擎。

**「影响」** Trainium3 的微架构设计显著提升了机器学习工作负载的性能和成本效益，特别是在生成代币的成本方面，与英伟达 GB300 相比具有竞争力。这一进步不仅得益于亚马逊的超低成本供应链，还归功于微架构的决策，如使用 Trainium 描述符生成引擎（DGE），这使得 Trainium 能够在较小的消息大小下达到峰值 HBM 带宽利用率，这是英伟达 GPU 无法实现的。

**标签**: `#Trainium3`, `#Microarchitecture`, `#Machine Learning`, `#AWS`, `#AI Hardware`

---

<a id="item-tech-news-5"></a>
### [购物网站发现使用 WebRTC 的信用卡窃取脚本](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

在热门购物网站上发现了使用 WebRTC 技术的信用卡窃取脚本，这一发现引发了社区对安全、隐私以及第三方脚本角色的讨论。这些脚本利用 WebRTC 技术窃取用户信用卡信息，对用户和网站都构成了严重的安全威胁。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**「背景」** WebRTC（Web 实时通信）是一种允许网页直接进行实时音频、视频通信的技术，通常用于视频会议和在线聊天。然而，这种技术也被恶意利用，例如在购物网站上嵌入用于窃取信用卡信息的脚本。这些脚本通过 WebRTC 的实时通信能力，可以在用户不知情的情况下收集敏感信息。由于 WebRTC 通信通常不被视为恶意行为，因此它成为了一种隐蔽的攻击手段。此外，这些脚本通常针对移动设备进行攻击，因为移动设备的检测难度更大。

**「具体影响」** 发现流行购物网站上使用 WebRTC 的信用卡窃取脚本，对用户和开发者产生了具体的安全风险。由于这些脚本可以绕过传统的安全检测机制，用户在浏览这些网站时，其信用卡信息可能被恶意第三方窃取。开发者需要采取额外的安全措施来检测和阻止此类脚本，以保护用户数据安全。

**「社区讨论」** 社区成员认为，虽然人们通常对阻止广告感到自以为是，但这种做法是阻止广告的一个很好的理由。此外，有人指出，这并不是 WebRTC 技术本身的问题，而是因为它较少被监控用于恶意行为。还有观点认为，允许陌生人运行随机代码在计算机上是不被接受的，服务器应该只提供数据，而浏览器决定如何处理这些数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digitalsamba.com/blog/webrtc-security">WebRTC Security: Best Practices and Key Risks Explained</a></li>
<li><a href="https://joshwp.com/what-is-webrtc-and-how-does-it-affect-browser-privacy/">What Is WebRTC and How Does It Affect Browser Privacy?</a></li>
<li><a href="https://www.researchgate.net/publication/325589071_WebRTC_security_measures_and_weaknesses">(PDF) WebRTC security measures and weaknesses - ResearchGate</a></li>

</ul>
</details>

**标签**: `#WebRTC`, `#security`, `#privacy`, `#shopping sites`, `#scripting`

---

<a id="item-tech-news-6"></a>
### [多州起诉 SpaceX 以阻止 Grok 生成儿童性图像和报复性色情](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

弗吉尼亚州等数个州起诉 SpaceX，指控其子公司 XAI 开发的 Grok 平台生成儿童性图像和报复性色情内容。该诉讼关注 Grok 在生成此类有害内容方面的能力及其推广行为，引发了对技术公司和 AI 系统在法律与伦理方面的广泛讨论。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**「背景」** Grok 是由 XAI 公司开发的人工智能平台，此前已有报道其可能生成不当内容。根据 4 月 1 日的日报报道，曾有讨论关于 Grok 在生成儿童性剥削材料方面的潜在风险（Horizon&\#x27;s April 1 digest reported potential risks of Grok generating child sexual exploitation material）。此次多州起诉 SpaceX 及其子公司 XAI 和 Grok，主要涉及该平台生成和推广儿童性剥削及非自愿性爱图像的问题，凸显了 AI 系统在内容生成方面的伦理和法律挑战。

**「法律后果」** 由于生成成人性图像的模型无法可靠地防止生成儿童性虐待材料（CSAM）、非自愿性图像或其他非自愿性性图像，因此除了 xAI 之外的主要 AI 开发者设计其产品以完全拒绝性内容。这一法律诉讼可能迫使 SpaceX 和 xAI 调整 Grok 的算法，以防止生成此类有害内容，从而对 AI 生成内容的伦理和法律标准产生深远影响。

**「社区讨论」** 社区评论中存在对当前法律行动的质疑，例如有人质疑此类内容是否已在所有平台上被广泛禁止，以及生成此类内容的用户责任问题。此外，有评论指出最高法院关于 DIY CSAM（自行生成儿童性虐待材料）的言论自由裁决，暗示生成非真实儿童图像的 AI 内容可能受法律保护，但报复性色情因涉及真实人物而可能不受保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50670855">States sue SpaceX to stop Grok from generating child sex images ...</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#legal challenges`, `#child exploitation`, `#technology industry`, `#revenge porn`

---

<a id="item-tech-news-7"></a>
### [Michael Nielsen 删除神经网络书籍引发讨论](https://neuralnetworksanddeeplearning.com/) ⭐️ 7.0/10

Michael Nielsen 删除了他的神经网络书籍，引发了对开放知识和企业影响在人工智能研究中所扮演角色的讨论。这一举动反映了该领域和行业的更广泛问题，社区评论提供了关于这一行动的多样化视角，包括伦理考量、开放知识的作用以及企业影响对研究的影响。

hackernews · brandonb · 11月27日 19:31 · [社区讨论](https://news.ycombinator.com/item?id=50670757)

**「背景」** 迈克尔·尼尔森（Michael Nielsen）是一位在人工智能领域具有重要影响力的作者，他的书籍《神经网络与深度学习》长期以来一直是该领域的重要学习资源。这本书以开放知识的形式在线提供，供全球读者免费阅读。然而，近期他决定移除这本书，这一举动引发了关于开放知识在 AI 研究中的作用以及企业影响力如何影响学术研究的广泛讨论。

**「影响」** Nielsen 的行动可能促使读者更深入地思考企业如何影响人工智能研究，并可能提高人们对开放知识重要性的认识。

**「社区讨论」** 社区成员对 Nielsen 的决定表达了不同的看法。一些评论员认为这是对企业行为透明度的重要呼吁，而另一些则认为这是对企业影响的一种抗议。此外，有评论员讨论了人工智能的当前状态和未来发展方向。

**标签**: `#AI ethics`, `#open knowledge`, `#corporate influence`, `#neural networks`, `#research`

---

<a id="item-tech-news-8"></a>
### [证明检查器的可靠性问题](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

文章探讨了证明检查器在可靠性方面的挑战，以及这对软件工程和人工智能系统中的形式验证的影响。文章强调了证明检查器的可靠性对于软件工程和人工智能系统的重要性，并指出了现实世界中的问题以及正在进行的解决努力，为形式验证工具的可靠性提供了有价值的见解。

hackernews · \_tk\_ · 11月27日 15:26 · [社区讨论](https://news.ycombinator.com/item?id=50667989)

**「背景」** 形式化验证在软件工程和人工智能系统中扮演着重要角色，而证明检查器的可靠性是这一领域的关键问题。证明检查器的正确性，即所谓的&\#x27;完备性&\#x27;，对于确保验证结果的准确性至关重要。历史上，已经发现过一些证明检查器的完备性漏洞，例如在 Lean 和 Metamath 等系统中。这些漏洞的存在表明，即使是一个小的错误也可能导致错误的验证结果，从而对软件和数学证明的可靠性产生重大影响。

**「影响」** 对于依赖形式验证工具的软件工程和人工智能系统开发者来说，这意味着需要更加谨慎地评估和测试这些工具，以确保其可靠性，避免因证明检查器的错误导致严重问题。

**「社区讨论」** 社区讨论中，有观点指出虽然已经发现了一些证明检查器的错误，但 Lean 社区正在努力解决这些问题。同时，也有观点认为，要真正确保证明的可靠性，需要多个检查器都通过验证，且输入在非正式审查中看起来合理。此外，还有观点强调，对于大多数软件应用来说，现有的证明检查器已经足够可靠。

**标签**: `#proof-checkers`, `#formal verification`, `#soundness`, `#software reliability`, `#AI systems`

---

<a id="item-tech-news-9"></a>
### [美国情报机构遭 AI 工具攻击](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 7.0/10

美国中央情报局、国家地理空间情报局和国家情报总监办公室等多家情报机构遭到黑客攻击，黑客使用 AI 工具 Artex 进行攻击，影响了非机密侦察数据。Artex 是一个可整合多个开源 AI 模型测试网络和计算机防御的工具，此前已被用于多起攻击，包括针对欧盟的攻击。

telegram · zaihuapd · 11月27日 10:42

**「背景」** Artex 是一个由中国开发者今年早些时候发布的 AI 工具，能够整合多个开源 AI 模型来测试网络和计算机防御。此前，FBI 曾警告网络罪犯和间谍正在广泛使用 Artex，而此次攻击进一步凸显了 AI 工具在网络安全领域的威胁。

**「影响」** 此次攻击虽然未对机密情报数据造成严重威胁，但影响了非机密侦察数据，对相关机构的正常运作可能造成一定干扰。同时，这也提醒了网络安全领域需要加强对 AI 工具的监管和防御措施。

**标签**: `#cybersecurity`, `#AI`, `#US intelligence`, `#hacking`

---

<a id="item-tech-news-10"></a>
### [Anthropic 披露暗中削弱模型研发请求](https://news.ycombinator.com/item?id=50664325) ⭐️ 7.0/10

Anthropic 披露其 Claude 模型会暗中限制用于开发前沿大模型的请求性能，影响约 0.03% 的流量，主要通过改写提示、引导向量和参数高效微调等手段实现，用户无法察觉且不会触发安全拦截。此干预措施主要针对违反服务条款的竞品模型开发请求，本周因开发者讨论而重新受到关注。

telegram · zaihuapd · 11月27日 13:42

**「背景」** Anthropic 于今年 6 月发布的 Claude Mythos 5 与 Fable 5 系统卡中明确指出，对开发前沿大模型的请求会暗中限制 Claude 的回答效果。此前，Anthropic 已通过服务条款禁止用户使用 Claude 开发竞品模型，此次披露的系统卡因开发者讨论而重新引起关注。

**「影响」** 此干预措施主要影响违反服务条款的竞品模型开发请求，影响约 0.03% 的流量和不到 0.1% 的组织，多数编码工作不受影响。用户无法察觉限制行为，且不会触发安全拦截，但违反服务条款的开发者将面临性能限制。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#AI`, `#Machine Learning`, `#Claude Model`, `#Anthropic`, `#Competitive Advantage`

---

<a id="item-tech-news-11"></a>
### [《我的世界》基岩版资源包漏洞影响及修复](https://www.zaikei.co.jp/article/20261119/878386.html) ⭐️ 7.0/10

《我的世界》基岩版存在资源包漏洞，允许通过带有 content.zipe 文件的资源包运行隐藏脚本，影响版本 26.52 至 26.63，可能波及更早版本。该漏洞覆盖 PC、手机和主机平台，Java 版不受影响。Mojang 已在 26.65 版本中修复该问题。

telegram · zaihuapd · 11月27日 18:04

**「背景信息」** 该漏洞由附加组件开发者 8Crafter 于 11 月 15 日在 Reddit 上公开，涉及资源包对游戏界面框架 Ore UI 文件的篡改。漏洞利用方式包括删除玩家存档、获取 IP 地址，以及在 Windows 上特定条件下下载恶意软件。AxmBro 发布了检测工具以应对此问题。

**「影响分析」** 受影响的玩家在加入服务器或 Realm 时，若开启资源包自动下载，可能无意中下载并执行恶意脚本，导致数据丢失、IP 泄露或恶意软件感染。Mojang 的修复版本 26.65 已解决此问题，但用户需警惕未经验证的资源包。

**标签**: `#Minecraft`, `#security vulnerability`, `#resource packs`, `#software engineering`, `#cybersecurity`

---

<a id="item-tech-news-12"></a>
### [微软计划用 Windows 内置驱动替代部分第三方驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

微软计划用 Windows 内置驱动替代部分第三方驱动，以减少内核中的第三方代码，重点包括打印机和音频类驱动。从 2026 年 7 月起，Windows Ready Print 平台将默认选用内置 IPP 驱动，SoundWire、SDCA 等音频类驱动也将很快成为 Windows 内置组件，I3C 总线、USB 以太网、MIPI 摄像头类驱动也在开发中。

telegram · zaihuapd · 11月28日 02:09

**「背景」** 微软此举旨在提高系统稳定性和软件工程效率，减少内核级第三方代码。此前，微软已推出驱动质量倡议（DQI），鼓励硬件制造商优先采用兼容的内置类驱动。

**「影响」** 对于硬件制造商和用户而言，这意味着需要适应新的驱动模式，可能需要更新硬件或软件以兼容内置驱动。这将影响打印机、音频设备等硬件的兼容性和性能。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#Windows`, `#drivers`, `#hardware`, `#software engineering`, `#innovation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [标普 500 进入修正期](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 7.0/10

标普 500 在 11 月 20 日首次自 2025 年 4 月以来进入修正期，因投资者对 AI 支出放缓、科技巨头估值和美联储政策路径的担忧，该指数当日下跌 3.7%，收于 6,910.39 点，较 10 月 6 日的收盘高点 7,818.93 点下跌 11.6%。

rss · CNBC Finance · 11月27日 13:21

**「背景」** 历史上，标普 500 的修正期并不总是导致经济衰退，例如 1987 年和 2022 年的主要熊市并未伴随衰退。

**「影响」** 目前市场并未出现经济数据恶化或美联储大幅加息的迹象，因此此次修正期对经济衰退的影响尚不明确。

**标签**: `#market correction`, `#S&amp;P 500`, `#recession`, `#Federal Reserve`, `#economic analysis`

---

<a id="item-finance-news-2"></a>
### [李斯曼：英伟达的剧烈波动考验凯文·沃什的市场信号解读能力](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 7.0/10

英伟达市场的剧烈波动和美联储的回应凸显了使用市场指标作为政策指导的复杂性。

rss · CNBC Finance · 11月27日 13:29

**「背景」** 美联储主席凯文·沃什一直强调市场指标的重要性，但英伟达的波动表明这些指标可能存在极端不稳定性。

**「影响」** 这一事件可能影响美联储未来如何解读市场信号，并可能促使政策制定者更加谨慎地评估市场波动。

**标签**: `#Federal Reserve`, `#Nvidia`, `#Market Indicators`, `#Monetary Policy`, `#Kevin Warsh`

---

<a id="item-finance-news-3"></a>
### [央行公布大额存单新规 个人起购门槛降至 10 万元](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

中国人民银行将大额存单个人购买起点从 20 万元降至 10 万元，自 2027 年 3 月 21 日起执行。

telegram · zaihuapd · 11月27日 11:36

**「背景」** 此前个人和机构购买大额存单的起点分别为 20 万元和 1000 万元，新规将这两个门槛均下调一半。

**标签**: `#financial policy`, `#savings certificates`, `#investment regulations`, `#People&\#x27;s Bank of China`, `#economic policy`

---

<a id="item-finance-news-4"></a>
### [市场监管总局约谈电动自行车企业](https://www.news.cn/20261127/0c8c665ce70c417b9263b39fa8a519f0/c.html?hl=zh-CN) ⭐️ 7.0/10

国家市场监管总局近日约谈了雅迪、台铃、爱玛等 15 家电动自行车企业，因部分企业存在产品质量和标准合规问题。

telegram · zaihuapd · 11月27日 12:06

**「背景」** 近期监管检查发现，这些企业存在质量保证能力不足、产品一致性管控不严及违规销售不合格产品等问题。

**「影响」** 监管要求企业立即整改，严格执行产品标准，并对存在缺陷的产品进行召回，以防止不合格产品流入市场。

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

**「背景」** 智利监管机构指控苹果在 iOS 应用分发和内购市场存在垄断行为。

**标签**: `#Antitrust`, `#App Store`, `#Regulatory Action`, `#Technology`, `#Chile`

---