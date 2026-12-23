---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 47 条内容中筛选出 22 条重要资讯。

---

**AI 与开发**
1. [使用 OpenTelemetry 跟踪 Datasette 中的慢 SQL 查询](#item-ai-dev-1) ⭐️ 8.0/10
2. [sgl-project/sglang 发布了 v1.0.1 版本](#item-ai-dev-2) ⭐️ 7.0/10
3. [The Blood 编程语言](#item-ai-dev-3) ⭐️ 7.0/10
4. [datasette-export-database 0.3a3 发布](#item-ai-dev-4) ⭐️ 7.0/10
5. [asgi-gzip 0.4 发布](#item-ai-dev-5) ⭐️ 7.0/10
6. [Zotero 11 发布](#item-ai-dev-6) ⭐️ 7.0/10
7. [Stenberg: curl 2026 unwrapped with graphs](#item-ai-dev-7) ⭐️ 7.0/10
8. [Anthropic 试点为 AI 自我改进设“速度限制”](#item-ai-dev-8) ⭐️ 7.0/10
9. [Git 2.98 发布，从 2.56.1 跳号为 3.0 版铺路](#item-ai-dev-9) ⭐️ 7.0/10
10. [MiniMax 与四家国产 EDA 龙头达成战略合作，M4 模型完成百万门级芯片全流程设计](#item-ai-dev-10) ⭐️ 7.0/10

**科技新闻**
1. [星舰实现历史性双着陆](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux 在 Apple Silicon M1-M6 上的进展](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral Discovery: 为科学家提供前沿 AI](#item-tech-news-3) ⭐️ 8.0/10
4. [Samba 修复严重 CVSS 9.8 漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 的密码学笔记](#item-tech-news-5) ⭐️ 7.0/10
6. [Forgejo Actions 系统存在未修复漏洞](#item-tech-news-6) ⭐️ 7.0/10
7. [德累斯顿工业大学提议弃用 TLS 1.2](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenWrt 发布 25.12.7 修复 13 年漏洞](#item-tech-news-8) ⭐️ 7.0/10
9. [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](#item-tech-news-9) ⭐️ 7.0/10
10. [内蒙古数据中心承诺容量达 34GW，已交付约 4GW](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [保险业 2027 年展望：飓风、战争和厄尔尼诺的影响](#item-finance-news-1) ⭐️ 7.0/10
2. [圣诞树销售显示消费者支出谨慎](#item-finance-news-2) ⭐️ 6.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [使用 OpenTelemetry 跟踪 Datasette 中的慢 SQL 查询](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 8.0/10

本文展示了如何使用 OpenTelemetry 在 Datasette 中识别和解决慢 SQL 查询，包括自定义插件用于跟踪调试和导出。

rss · Simon Willison · 12月22日 23:58

**「背景」** Datasette 是一个轻量级数据库工具，支持 OpenTelemetry 用于性能监控。Alex Garcia 添加了 OpenTelemetry 支持，并通过自定义插件实现了跟踪和导出功能。

**「开发者要点」** 开发者可以尝试使用 OpenTelemetry 和相关插件（如 datasette-otel-viewer、datasette-otel-otlp-exporter 和 datasette-otel-file-exporter）来调试和解决 Datasette 中的慢 SQL 查询问题。这些工具可以帮助识别性能瓶颈并优化查询。

**「社区讨论」** 无社区讨论。

**标签**: `#OpenTelemetry`, `#Datasette`, `#Debugging`, `#SQL`, `#Performance`, `#Development Tools`

---

<a id="item-ai-dev-2"></a>
### [sgl-project/sglang 发布了 v1.0.1 版本](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

sgl-project/sglang 发布了 v1.0.1 版本，包含新模型、服务器和路由器功能的改进，以及多位开发者的贡献。这些更新提升了性能和功能，但缺乏深入的技术解释。

github · Fridge003 · 12月22日 05:08

**「背景」** sgl-project/sglang 是一个开源的 AI 框架，专注于大型语言模型（LLM）和视觉语言模型（VLM）。该框架使用 Rust 编写，支持多种模型和功能，如推理、扩散和视频处理。v1.0.1 版本引入了多个新模型和性能改进。

**「开发者 takeaway」** 开发者可以尝试使用 v1.0.1 版本中的新模型，特别是 Qwen4-35B-A3B、Mistral-Large-4 和 Inkling-2-Small 等。服务器和路由器功能的改进可以提高推理性能和效率。建议使用 PyTorch 2.15 和 CUDA 13.4 运行 SGLang。如果使用 Rust 服务器，可以利用新的音频手交功能和改进的多模态处理能力。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#Open-source`, `#LLM`, `#VLM`, `#Rust`, `#Router`, `#Development`

---

<a id="item-ai-dev-3"></a>
### [The Blood 编程语言](https://github.com/anomalyco/blood) ⭐️ 7.0/10

The Blood 编程语言是一个新项目，旨在通过其独特特性和社区讨论引起开发者兴趣，但目前没有重大发布或新颖开发。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「背景信息」** The Blood 编程语言是一个由 anomalyco 维护的安全系统编程语言项目，于 2026 年 12 月 12 日在 GitHub 上发布。该语言具有零不安全操作、类型化效果、值语义和自托管编译器等特点，旨在构建快速且内存安全的程序。此外，该项目还包括一个原生 UI 库。据 Essamamdani 的博客文章介绍，Blood 语言采用了存储后端编译、生命周期无所有权、类型化效果等技术，并进行了基准测试和早期权衡分析。

**「开发者收获」** 开发者可以尝试探索这个语言的文档和仓库，了解其特性，但需要注意其自托管编译器的依赖性。如果对语言设计感兴趣，可以关注其后续发展。

**「社区讨论」** Hacker News 上有开发者对 The Blood 编程语言进行了讨论，有人对其设计表示赞赏，并建议尝试使用；也有人对其自托管编译器的依赖性提出了疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blood-lang.org/">Blood: a stupidly fast language for building anything</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco/blood: A safe systems programming language ...</a></li>
<li><a href="https://essamamdani.com/blog/blood-programming-language-deep-dive-2026">Blood Programming Language Deep Dive: Memory, Effects</a></li>

</ul>
</details>

**标签**: `#programming language`, `#developer tool`, `#open-source`, `#community feedback`

---

<a id="item-ai-dev-4"></a>
### [datasette-export-database 0.3a3 发布](https://simonwillison.net/2026/Dec/22/datasette-export-database/) ⭐️ 7.0/10

datasette-export-database 0.3a3 版本发布，修复了恶意文件名处理的安全漏洞。

rss · Simon Willison · 12月22日 23:57

**「背景」** datasette-export-database 是一个用于导出数据库的工具。此次发布修复了一个严重的安全漏洞，该漏洞允许通过恶意文件名触发代码执行。

**「开发者建议」** 开发者应立即更新到 0.3a3 版本以修复安全漏洞。检查项目中是否使用了旧版本，并尽快进行迁移。

**「社区讨论」** 无社区讨论。

**标签**: `#software release`, `#bug fix`, `#security`, `#datasette`, `#GitHub`

---

<a id="item-ai-dev-5"></a>
### [asgi-gzip 0.4 发布](https://simonwillison.net/2026/Dec/22/asgi-gzip/) ⭐️ 7.0/10

本文宣布了 asgi-gzip 0.4 的发布，详细介绍了其实现和与 Starlette 的兼容性。

rss · Simon Willison · 12月22日 23:49

**「背景」** asgi-gzip 是一个用于 ASGI 应用的 gzip 压缩库，模仿了 Starlette 的 gzip 压缩支持。0.4 版本更新以匹配 Starlette 的最新实现，包括在单独线程中处理大型响应的压缩任务（Pyodide 除外，因为该平台不支持额外线程）。

**「开发者要点」** 开发者可以尝试使用 asgi-gzip 0.4 来为 ASGI 应用添加 gzip 压缩支持，特别是如果他们已经在使用 Starlette。需要注意 Pyodide 平台不支持多线程压缩。

**标签**: `#ASGI`, `#Starlette`, `#gzip`, `#Python`, `#library release`

---

<a id="item-ai-dev-6"></a>
### [Zotero 11 发布](https://lwn.net/Articles/1115788/) ⭐️ 7.0/10

Zotero 11 发布，包含多窗口、高级搜索、日期扩展和性能提升等新功能，对开发者有实际参考价值。

rss · LWN.net · 12月22日 16:14

**「背景」** Zotero 是一款开源的参考文献管理工具，此前版本在 2025 年 2 月被 LWN 报道过。此次发布主要提升了多窗口支持、高级搜索和性能表现。

**「开发者启示」** 开发者可尝试使用 Zotero 11 的新功能，特别是多窗口和高级搜索，以提升工作效率。关注性能提升部分，评估是否适合集成到项目中。避免在旧版本上直接迁移，需检查新功能兼容性。

**「社区讨论」** 无相关社区讨论。

**标签**: `#open-source`, `#reference-management`, `#performance-improvement`, `#release-notes`

---

<a id="item-ai-dev-7"></a>
### [Stenberg: curl 2026 unwrapped with graphs](https://lwn.net/Articles/1115783/) ⭐️ 7.0/10

Daniel Stenberg 对 curl 项目的 30 年历史进行了反思，讨论了其增长、漏洞趋势和未来前景。这对关注 curl 项目健康和未来的开发者具有重要价值。

rss · LWN.net · 12月22日 14:20

**「背景」** curl 是一个广泛使用的开源库和命令行工具，用于在网络上传输数据。Daniel Stenberg 是 curl 的创建者，他在博客中回顾了 curl 的发展历程，包括其在不同操作系统上的运行情况、每年的发布数量、提交活动以及漏洞数据。

**「开发者启示」** 开发者可以关注 curl 项目的漏洞趋势和未来发展方向。Stenberg 提出的漏洞平均年龄下降理论可以帮助开发者评估项目的安全性。建议开发者定期查看 curl 的发布日志和漏洞报告，以了解最新的安全动态。

**「社区讨论」** 暂无社区讨论。

**标签**: `#curl`, `#open-source`, `#vulnerability`, `#project history`, `#developer insights`

---

<a id="item-ai-dev-8"></a>
### [Anthropic 试点为 AI 自我改进设“速度限制”](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 对新 AI 模型实施了 14 天的“速度限制”，以在自我改进过程中留出人类监督时间。初步结果显示，此限制对研究使用的影响很小。

telegram · zaihuapd · 12月22日 03:43

**「背景」** Anthropic 是一家专注于 AI 安全和可解释性的公司。该公司的新模型 Model 8 在上线后 14 天内暂停用于能力研究，以测试人类监督的效果。

**「开发者启示」** 开发者可以关注 Anthropic 的这一试点，了解如何在 AI 自我改进过程中实施人类监督。此方法可能有助于减少 AI 模型的潜在风险，但需要权衡研究和开发效率。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#AI governance`, `#Anthropic`, `#model deployment`, `#human oversight`, `#self-improvement`

---

<a id="item-ai-dev-9"></a>
### [Git 2.98 发布，从 2.56.1 跳号为 3.0 版铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 版本发布，提升了向大型仓库推送的速度和通过 alternates 共享对象的仓库性能，并新增了 &\#x27;squash&\#x27; 子命令。此版本意在为 Git 3.0 的发布铺路，后者将默认使用 SHA-256 和 reftable。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 是一个广泛使用的版本控制工具。2.98 版本是一个重要的跳号版本，旨在为即将到来的 3.0 版本做准备，后者将引入 SHA-256 和 reftable 支持。

**「开发者要点」** 开发者应关注 Git 2.98 的性能改进和新功能，特别是 &\#x27;squash&\#x27; 子命令。同时，准备适应 Git 3.0 的变化，包括默认使用 SHA-256 和 reftable。在 2.99 版本之后，新仓库将默认使用 SHA-256 和 reftable，而源码构建可能需要 Rust。

**「社区讨论」** 目前没有可用的社区讨论。

**标签**: `#Git`, `#Open Source`, `#Version 2.98`, `#Performance Improvement`, `#Technical Deep Dive`

---

<a id="item-ai-dev-10"></a>
### [MiniMax 与四家国产 EDA 龙头达成战略合作，M4 模型完成百万门级芯片全流程设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 与四家国产 EDA 企业达成战略合作，利用 M4 模型完成百万门级芯片全流程设计，展示了 AI 在芯片设计领域的应用潜力。

telegram · zaihuapd · 12月22日 10:15

**「背景」** MiniMax 是一家专注于 AI 的公司，此次合作的对象包括华大九天、概伦电子、鸿芯微纳和芯和半导体，这些企业是中国 EDA 领域的领先者。合作旨在推动 AI 在芯片设计中的应用。

**「开发者启示」** 开发者可以关注 MiniMax 与国产 EDA 工具的合作，探索 AI 在芯片设计中的应用。尝试使用 M4 模型结合国产 EDA 工具进行芯片设计，关注百万门级芯片设计的完整流程。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#AI`, `#EDA`, `#MiniMax`, `#Chinese EDA`, `#chip design`, `#M4 model`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [星舰实现历史性双着陆](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

SpaceX 的星舰在第 16 次试飞中成功实现了历史性的双着陆，包括上面级和超级重型助推器的完整回收。这是轨道发射系统首次实现全回收，标志着可重复使用火箭技术的重大进步，可能降低太空旅行的成本并推动工程创新。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景」** SpaceX 星舰第 16 次试飞于 2026 年 12 月 21 日从得克萨斯州 Starbase 的 2 号发射台升空，12 月 22 日返回上面级，实现轨道发射系统首次完整回收。超级重型助推器在 33 台猛禽发动机推动下升空，完成热分离和返航流程，并被 2 号塔的机械臂捕获，成为首枚完成发射与返回的 V3 助推器。星舰在轨部署 24 颗 Starlink V3 卫星，在太空飞行约 22 小时后点火再入，最终同样被发射塔机械臂捕获。

**「影响」** 此次成功着陆显著降低了 SpaceX 发射卫星的成本，预计未来可重复使用火箭的可靠性提升将使每公斤将物体送入低地球轨道的费用大幅下降，可能重塑太空探索的经济模式。

**「社区讨论」** 社区评论强调此次成就的历史意义，认为其与莱特兄弟首次飞行具有同等重要性。有评论指出，若可重复使用火箭的可靠性与航空业相当，太空旅行的成本将大幅降低，但也有人质疑除燃料外其他成本是否能进一步削减。

**标签**: `#SpaceX`, `#Starship`, `#Space Exploration`, `#Reusable Rockets`, `#Technology Industry`

---

<a id="item-tech-news-2"></a>
### [Linux 在 Apple Silicon M1-M6 上的进展](https://aurorasilicon.org/) ⭐️ 8.0/10

Linux 在 Apple Silicon M1-M6 处理器上的运行显示出积极的进展，并获得了积极的社区反馈。这表明在软件工程和硬件兼容性方面具有很高的价值。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Linux 在 Apple Silicon M1-M6 处理器上的运行是一个重要的开发领域，显示出显著的进步和社区兴趣。这为那些对软件工程和硬件兼容性感兴趣的人提供了新的可能性。

**「影响」** 对于那些对软件工程和硬件兼容性感兴趣的用户和组织来说，Linux 在 Apple Silicon M1-M6 处理器上的运行提供了新的选择和可能性，可能会影响他们的硬件选择和软件开发策略。

**「社区讨论」** 社区成员对 Linux 在 Apple Silicon M1-M6 处理器上的运行给予了积极的反馈，特别是在性能和可用性方面。一些用户表示已经能够在他们的设备上顺利运行 Linux，并对其速度和电池寿命表示满意。

**标签**: `#Linux`, `#Apple Silicon`, `#M1-M6`, `#Community Feedback`, `#Hardware Compatibility`

---

<a id="item-tech-news-3"></a>
### [Mistral Discovery: 为科学家提供前沿 AI](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral Discovery 是一个受到科学家关注的开源 AI 模型，因其潜在的科学研究能力和对地缘政治影响的中立立场而备受瞩目。该模型采用开放（部分开放）的权重，不偏向美国或中国阵营，为科学研究提供了新的工具和选择。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral Discovery 是一个开源的 AI 模型，它因在科学研究中的潜在应用及其对地缘政治影响的中立立场而受到关注。该模型具有开放（部分开放）的权重，并且不偏向美国或中国阵营。这使其在 AI 领域成为一个重要的开发，特别是对于科学家来说。

**「对科学研究的实际影响」** Mistral Discovery 作为一个开源 AI 模型，为科学家提供了新的研究工具，特别是在计算化学和结构生物领域。该模型的中立立场和开放权重使其成为替代现有模型（如 Qwen 3.8 Flash Next）的有力选择，从而推动了科学研究的多样化和创新。

**「社区讨论」** 社区对 Mistral Discovery 表现出高度兴趣，讨论主要集中在技术性能和其对研究工具的潜在影响上。一些用户表示，Mistral Discovery 是一个重要的替代方案，因为它不偏向任何大国阵营，为全球科学界提供了更多选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026">State of Open Source on Hugging Face: Fall 2026</a></li>
<li><a href="https://openai.com/science/">AI for Scientific Research and Discovery | OpenAI</a></li>
<li><a href="https://bytez.com/">Bytez - open source AI</a></li>

</ul>
</details>

**标签**: `#AI`, `#Open Source`, `#Scientific Research`, `#Mistral AI`, `#Model Performance`

---

<a id="item-tech-news-4"></a>
### [Samba 修复严重 CVSS 9.8 漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布了更新版本 4.25.4、4.24.11 和 4.23.15，以修复 CVSS 9.8 分的严重漏洞 CVE-2026-125632。该漏洞允许匿名攻击者无需认证即可每次请求读取最多 8 KiB 服务器内存，从而窃取密码哈希，甚至可能导致域控制器被接管。

telegram · zaihuapd · 12月22日 06:31

**「漏洞背景」** 该漏洞影响 Samba 3.4.0 及后续所有版本。攻击者无需认证即可利用该漏洞读取服务器内存中的数据，进而窃取密码哈希，对系统安全构成严重威胁。

**「影响与建议」** 已泄露的密码在更新后仍然有效，因此建议管理员更换相关密码。设置“restrict anonymous = 2”可以阻止匿名攻击，但无法完全解决该漏洞。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#Samba`, `#CVE-2026-125632`, `#security vulnerability`, `#password hash theft`

---

<a id="item-tech-news-5"></a>
### [Anthropic 的密码学笔记](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 的 Crypto-Notes 是一个关于密码学的笔记集合，重点关注加密函数的可验证下界。这些笔记讨论了加密函数的可验证下界，这是密码学中的一个重要主题，与软件工程相关。社区评论表明存在实质性的讨论和潜在的独创性，但技术深度和影响在未进一步阅读的情况下并不完全清楚。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 可验证下界是密码学中的一个重要概念，它指的是在特定条件下，某个密码学函数或问题至少需要多少计算资源才能被破解。Anthropic 的 Crypto-Notes 项目收集了关于密码学的笔记，重点关注可验证下界这一主题，这与软件工程领域密切相关。这个项目可能为密码学研究者提供了新的思路和工具，但具体的技术深度和实际影响还需要进一步阅读和分析。

**「影响」** 目前没有提供具体的影响信息，需要进一步阅读才能确定其具体影响。

**「社区讨论」** 社区评论中，用户 samuelknight 讨论了关于公共密钥加密方案的可验证下界，并指出当前密码学由于缺乏验证下界而存在脆弱性。用户 retrac 提到这些笔记的内容与他们的研究接近，并讨论了学习带噪声的并置（LPN）等概念。用户 madars 提供了笔记的可搜索索引链接。这些讨论表明社区对 Crypto-Notes 的内容有实质性的兴趣和讨论。

**标签**: `#cryptography`, `#security`, `#public-key encryption`

---

<a id="item-tech-news-6"></a>
### [Forgejo Actions 系统存在未修复漏洞](https://lwn.net/Articles/1115798/) ⭐️ 7.0/10

Forgejo 项目的 Actions 系统存在一个未修复的漏洞，该漏洞可被登录用户利用。项目建议在修复发布前禁用 Forgejo Actions 功能，但修复时间尚不明确。

rss · LWN.net · 12月22日 21:55

**「背景」** Forgejo 是一个代码协作项目，其 Actions 系统用于持续集成。此次漏洞报告对软件工程和开源社区具有重要影响，因为 Forgejo 常用于开源项目的代码管理和自动化构建。

**「影响」** 受影响的用户应立即禁用 Forgejo Actions 系统，以避免潜在的安全风险。项目团队尚未提供具体的修复时间表，用户需保持关注以获取最新更新。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#vulnerability`, `#Forgejo`, `#open source`, `#security`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [德累斯顿工业大学提议弃用 TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

德累斯顿工业大学的研究者向 IETF 提交了一份草案，提议弃用 TLS 1.2 协议，并要求新应用改用支持后量子密码的 TLS 1.3。该提议基于近期密码分析进展和 NSA 的公告，TLS 工作组将不再为 TLS 1.2 提供紧急安全修复。

telegram · zaihuapd · 12月22日 07:10

**「背景」** TLS 1.2 协议自 2015 年发布以来，已成为广泛使用的安全传输层协议。然而，随着密码分析技术的进步，TLS 1.2 的安全性逐渐受到质疑，因此需要向更安全的协议过渡。

**「影响」** 该提议将要求所有新应用停止使用 TLS 1.2，并迁移到 TLS 1.3。这一变化将影响大量依赖 TLS 1.2 的应用和服务，需要及时更新以符合新的安全标准。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#TLS`, `#Cryptography`, `#Post-Quantum Security`, `#IETF`, `#Networking`

---

<a id="item-tech-news-8"></a>
### [OpenWrt 发布 25.12.7 修复 13 年漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt 发布了 25.12.7 版本，修复了 uhttpd 中存在 13 年的严重命令执行漏洞。该漏洞允许未登录用户以 root 身份执行命令，CVSS 评分为 9.8。受影响的版本包括所有带有 uhttpd-mod-ubus 的版本，相关代码可追溯到 2013 年。默认防火墙配置下，攻击者需在可访问网页界面的网络中才能利用该漏洞。目前只在特定构建上进行了 root 命令执行的演示，24.10 版本已停止支持且未提供专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 中用于提供 HTTP 服务的轻量级服务器，常用于路由器管理界面。该漏洞的存在意味着攻击者可以通过简单的 HTTP 请求以 root 身份执行任意命令，对系统安全构成严重威胁。OpenWrt 25.12.7 的发布是对这一长期未修复漏洞的紧急响应。

**「影响」** 受影响的 OpenWrt 系统面临未授权 root 命令执行的风险，可能导致系统被完全控制。用户应立即升级到 25.12.7 版本以消除漏洞。对于仍在使用 24.10 版本的用户，由于该版本已停止支持且无修复，建议更换设备或采取其他安全措施。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论信息。

**标签**: `#OpenWrt`, `#uhttpd`, `#security`, `#vulnerability`, `#network security`

---

<a id="item-tech-news-9"></a>
### [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利于 12 月 21 日宣布该州进入灾难紧急状态，并签署行政令，临时放宽失业金补报期限，以应对迫使失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定。此次攻击影响了 30 多个州的失业保险系统。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 该事件涉及一个使用 AI 技术的网络攻击，针对的是堪萨斯州的失业保险系统。此前，失业保险系统曾因技术升级或维护而面临过类似的安全挑战，但此次攻击的规模和影响更为严重，导致州政府不得不采取紧急措施。

**「影响」** 此次攻击导致堪萨斯州失业保险系统下线，影响了大量失业金申领者的正常操作。州政府不得不临时放宽失业金补报期限，以缓解受影响人群的困难。此外，攻击还可能导致大量敏感个人信息外泄，需要进一步调查和补救。

**「社区讨论」** 由于没有社区评论可用，因此没有具体的社区讨论内容。

**标签**: `#cybersecurity`, `#AI`, `#unemployment insurance`, `#state emergency`, `#network attack`

---

<a id="item-tech-news-10"></a>
### [内蒙古数据中心承诺容量达 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告称，内蒙古数据中心承诺容量达 34GW，其中乌兰察布约 25GW，已交付和在建容量各约 4GW。预计在运容量将在 2026 年至 2028 年间增至三倍。电力输送是扩张的主要瓶颈，当地发电充足但难以送达园区，预计 2027 年供电偏紧。

telegram · zaihuapd · 12月22日 13:43

**「背景」** 内蒙古作为中国重要的数据中心建设区域，其电力基础设施和容量扩张一直是关注焦点。SemiAnalysis 的报告提供了该地区数据中心发展的最新动态，特别是承诺容量和已交付容量的对比，以及电力输送的挑战。

**「影响」** 对于数据中心投资者和运营商而言，内蒙古的电力输送瓶颈可能影响其扩张计划。预计 2027 年的供电偏紧将需要额外的电力基础设施投资来解决。

**「社区讨论」** 由于没有社区评论，因此没有相关的讨论内容。

**标签**: `#data centers`, `#Inner Mongolia`, `#power infrastructure`, `#technology industry`, `#China`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [保险业 2027 年展望：飓风、战争和厄尔尼诺的影响](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

2026 年自然灾害和地缘政治动荡频发，但保险业 2027 年的前景因灾害损失降低、战争风险保费上升和区域保险趋势而变化。

rss · CNBC Finance · 12月22日 05:53

**「背景」** 2026 年，全球自然灾害的保险损失降至 900 亿美元，较 2025 年的 1120 亿美元下降，主要原因是北大西洋飓风季节异常平静，同时地缘政治紧张导致战争风险保费上升。

**「影响」** 亚洲商业保险保费在第三季度下降 1%至 10%，竞争加剧和保险能力增加使买方受益，但战争风险保费上升对特定行业构成压力。

**标签**: `#insurance`, `#catastrophe losses`, `#war-risk premiums`, `#geopolitical tensions`, `#market trends`

---

<a id="item-finance-news-2"></a>
### [圣诞树销售显示消费者支出谨慎](https://www.cnbc.com/2026/12/21/christmas-tree-sales-holiday-spending-2026.html) ⭐️ 6.0/10

美国圣诞树销售不畅，显示消费者在假日季节前支出谨慎，预计今年将花费约 64 亿美元购买圣诞树，反映出家庭财务状况。

rss · CNBC Finance · 12月22日 15:27

**「背景」** 华尔街分析师长期以来将圣诞树销售视为衡量家庭健康状况的早期指标，但今年销售数据混合，部分原因是今年 10 月份个人消费支出价格指数同比增长 3.8%。

**「影响」** 消费者支出谨慎可能对零售业和假日经济产生直接影响，尤其是装饰品和礼品销售可能受到影响。

**标签**: `#Consumer Spending`, `#Holiday Economy`, `#Christmas Tree Sales`, `#Market Trends`, `#Retail Indicators`

---