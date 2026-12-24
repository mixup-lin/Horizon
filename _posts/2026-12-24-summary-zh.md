---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 39 条内容中筛选出 16 条重要资讯。

---

**AI 与开发**
1. [使用普通 Rust 超越优化后的 CUDA](#item-ai-dev-1) ⭐️ 8.0/10
2. [Paged Out Issue \#10 \[pdf\]](#item-ai-dev-2) ⭐️ 8.0/10
3. [Inferrax – Rust 和 Metal 4.1 LLM 引擎在 23 GiB 中运行 95B MoE](#item-ai-dev-3) ⭐️ 7.0/10
4. [Shellvetica](#item-ai-dev-4) ⭐️ 7.0/10
5. [Moonshot Kimi 3.2 Flash](#item-ai-dev-5) ⭐️ 7.0/10
6. [Datasette Edit \(Datasette Advent Day 23\)](#item-ai-dev-6) ⭐️ 7.0/10
7. [引用 Boris Cherny](#item-ai-dev-7) ⭐️ 7.0/10
8. [25 years of iterables and iterators in Python](#item-ai-dev-8) ⭐️ 7.0/10
9. [Larson: How does your timezone affect CVE dwell times?](#item-ai-dev-9) ⭐️ 7.0/10
10. [智谱 GLM-5.4 开源：智能对标 2-3 万亿参数](#item-ai-dev-10) ⭐️ 7.0/10

**科技新闻**
1. [OpenAI 筹备 ChatGPT Business 数据共享计划](#item-tech-news-1) ⭐️ 7.0/10
2. [北京互联网法院：AI 带货标注“AI 生成”不能免责](#item-tech-news-2) ⭐️ 7.0/10
3. [PS5 越狱攻至 14.23 固件](#item-tech-news-3) ⭐️ 7.0/10
4. [苹果发布 iOS/macOS 重要更新，修复网络流量截获漏洞](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [新兴网络安全公司在对抗 AI 驱动的网络攻击中可能获得优势](#item-finance-news-1) ⭐️ 7.0/10
2. [Pimco 认为固定收益 ETF 是应对市场波动的重要工具](#item-finance-news-2) ⭐️ 6.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [使用普通 Rust 超越优化后的 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

一篇博客文章讨论了如何使用 Rust 代码超越优化后的 CUDA，文章涉及 GPU warps 和 CPU 向量单元等技术细节。社区讨论提供了额外的技术视角和基准测试数据，对开发者有价值。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景信息」** 本文讨论了使用 Rust 语言优化代码，以超越优化的 CUDA 性能。文章中提到了 GPU warps（线程束）与 CPU 向量单元的相似性，以及如何通过理解这些概念来优化程序性能。此外，社区讨论中提到了使用 Fable 5.2 对 CUDA 代码进行优化的案例，以及 C++和 Rust 在 SIMD（单指令多数据）方面的比较。这些讨论为开发者提供了关于如何利用 Rust 和 C++进行 GPU 优化的额外见解。

**「开发者要点」** 开发者可以尝试使用 Rust 优化 GPU 代码，特别是关注 GPU warps 与 CPU 向量单元的映射关系。注意 Rust 的 SIMD 需要 nightly 版本支持，而 C++ 在标准化方面领先。避免过度创建线程导致上下文切换开销，可参考 Fable 5.2 对 CUDA 代码的优化策略。

**「社区讨论」** Hacker News 评论中，开发者讨论了 GPU warps 与 CPU 向量单元的映射关系，以及 Rust SIMD 的 nightly 特性 vs C++ 标准化问题。JonChesterfield 指出 GPU warp 即 CPU vector unit 的观点，npalli 对比了 Rust 与 C++26 std::simd 的性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vector_processor">Vector processor - Wikipedia</a></li>
<li><a href="https://sampooni.github.io/nvme_spec_evolution_for_gpus/appendix/a/appendix_a1_architecture.html">Appendix A.1: CPU vs GPU Architecture | NVMe Deep Dive</a></li>
<li><a href="https://open-exam-prep.com/study-guides/nca-aiio/gpu-architecture-cuda-fundamentals/gpu-vs-cpu-architecture">GPU vs. CPU Architecture &amp; Parallel Execution | Free Guide</a></li>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2">Prompting Claude Fable 5.2 - Claude Platform Docs</a></li>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">Introducing Claude Fable 5.2 and Claude Mythos 5.2</a></li>
<li><a href="https://platform.claude.com/docs/en/release-notes/system-prompts/claude-fable-5-2">Claude Fable 5.2 system prompts - Claude Platform Docs</a></li>
<li><a href="https://en.cppreference.com/cpp/numeric/math/log">std ::log, std ::logf, std ::logl - cppreference.com</a></li>
<li><a href="https://cpprefjp.github.io/reference/simd/assoc_legendre.html">std :: simd ::assoc_legendre - cpprefjp C++日本语リファレンス</a></li>
<li><a href="https://ja.cppreference.net/cpp/numeric/valarray/mask_array.html">std ::mask_array - ja.cppreference.net</a></li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#Optimization`, `#GPU`, `#Community Insights`

---

<a id="item-ai-dev-2"></a>
### [Paged Out Issue \#10 \[pdf\]](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 8.0/10

一份技术简报，包含关于 Windows 命名空间、世嘉 Genesis 版《Monopoly》中的损坏伪随机数生成器（PRNG）以及命令行解析的文章，获得了积极的社区反馈。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**「背景」** Paged Out 是一份技术简报，定期发布深入的技术文章。此期包含对 Windows 命名空间、命令行解析和世嘉游戏 PRNG 的深入探讨，这些内容对开发者具有实际意义。

**「开发者收获」** 开发者可以尝试阅读关于 Windows 命名空间和命令行解析的文章，以加深对这些主题的理解。对于世嘉游戏的 PRNG 问题，可以关注其在实际应用中的影响。避免在依赖 PRNG 的系统中忽略此类问题。

**「社区讨论」** Hacker News 上的评论表明，社区对这份简报的内容给予了高度评价，认为其提供了宝贵的开发见解。例如，有开发者提到从 Windows 命名空间的文章中学到了很多，并计划应用命令行解析的知识。

**标签**: `#technical deep dive`, `#developer insights`, `#Windows namespaces`, `#command line parsing`, `#Sega Genesis`, `#PRNG`, `#technical newsletter`

---

<a id="item-ai-dev-3"></a>
### [Inferrax – Rust 和 Metal 4.1 LLM 引擎在 23 GiB 中运行 95B MoE](https://github.com/erfanzar/inferrex) ⭐️ 7.0/10

Inferrax 是一个基于 Rust 的 LLM 引擎，能够在消费级硬件上高效运行大型模型，特别是在 Metal 4.1 上运行 95B MoE 模型仅需 23 GiB 内存。这对开发者来说是一个重要的技术突破，尤其是在处理大型语言模型时。

hackernews · erfanzar · 12月23日 13:43 · [社区讨论](https://news.ycombinator.com/item?id=51022963)

**「背景信息」** Inferrax 是一个用 Rust 和 Metal 4.1 构建的 LLM 引擎，专门为苹果硅片设计，能够高效运行 95B MoE 模型。该引擎由 erfanzar 开发并于 2026 年 12 月 23 日开源，支持在消费级硬件上运行大型模型。Inferrax 的目标是提供高性能的推理体验，特别是在苹果硅片上。

**「开发者要点」** 开发者可以尝试使用 Inferrax 来运行大型模型，特别是在消费级硬件上。需要注意模型格式和硬件兼容性，例如在 M5 Max 64GiB 上运行 Qwen4-35B-A3B 模型。同时，要关注社区讨论中提到的基准测试的合理性。

**「社区讨论」** Hacker News 上的社区讨论提供了关于 Inferrax 的实用建议和反馈，例如如何下载和运行模型，以及硬件兼容性问题。开发者可以参考这些讨论来更好地使用 Inferrax。

<details><summary>参考链接</summary>
<ul>
<li>Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B MoE in 23 GiB RAM on Apple Silicon - DEV Community</li>
<li>erfanzar/inferrax | DeepWiki</li>
<li>Inferrax vs MLX vs llama.cpp: MoE Models on Apple Silicon - DEV Community</li>

</ul>
</details>

**标签**: `#LLM`, `#Rust`, `#Metal`, `#Inference`, `#Open Source`, `#Community Feedback`

---

<a id="item-ai-dev-4"></a>
### [Shellvetica](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个将 Shell 脚本与字体渲染结合的项目，展示了响应式数据模型，并引发了相当大的社区关注。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景信息」** Shellvetica 是一个将 shell 脚本与字体渲染相结合的项目，展示了反应式数据模型，并在社区中引发了相当大的兴趣和讨论。该项目作为一个现代、便携的类 Unix 操作系统，通过 TrueType 勾画技术在字体文件中运行，允许用户在兼容的文本编辑器中直接输入 Unix 风格的命令。开发者 Nolen Royalty 发布了该项目，并提供了一个在 Apple Pages 和浏览器中运行的演示视频，声称该演示不使用 JavaScript。Shellvetica 适用于基本数据处理（如 cut、grep）和文本编辑（使用标准 Unix 文本编辑器 ed）。

**「开发者启示」** 开发者可以尝试探索这种将 Shell 脚本与字体渲染结合的创新方式，但需要注意其在实际应用中的限制，例如不使用 Harfbuzz 和 WebAssembly。同时，可以关注社区对支持 Python 等功能的讨论，以及如何在实际项目中实现类似的功能。

**「社区讨论」** 在 Hacker News 上，社区成员对 Shellvetica 的创新性表示赞赏，并讨论了其在实际应用中的可能性和局限性。例如，有讨论指出该项目在不使用 Harfbuzz 和 WebAssembly 的情况下实现了字体渲染，但同时也存在一些技术限制，如不支持普通换行符等。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/shellvetica-the-unix-like-os-that-runs-entirely-inside-a-font-file">Shellvetica: The Unix-like OS That Runs Entirely Inside a ...</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>

</ul>
</details>

**标签**: `#shell scripting`, `#font rendering`, `#reactive data model`, `#community engagement`, `#hackernews`

---

<a id="item-ai-dev-5"></a>
### [Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

Kimi 3.2 Flash 模型的快速入门指南，社区讨论了其性能和潜在限制。这对开发者来说是 AI 领域的实用资源，但缺乏深度架构细节或基准测试。

hackernews · ma2kx · 12月23日 06:27 · [社区讨论](https://news.ycombinator.com/item?id=51019176)

**「背景」** Kimi 3.2 Flash 是由 Kimi AI 平台发布的 AI 模型，该平台专注于提供高效的 AI 解决方案。开发者可能需要了解其发布背景和功能以评估其价值。

**「开发者收获」** 开发者可以尝试使用 Kimi 3.2 Flash 模型进行快速开发，但需注意其潜在的性能限制。建议关注社区讨论以了解实际应用中的表现和优化建议。

**「社区讨论」** Hacker News 上有关于 Kimi 3.2 Flash 性能和潜在限制的讨论，开发者可以参考这些讨论以获取更多实际应用信息。

**标签**: `#AI`, `#Kimi 3.2 Flash`, `#Quickstart Guide`, `#Developer Resource`, `#Community Discussion`

---

<a id="item-ai-dev-6"></a>
### [Datasette Edit \(Datasette Advent Day 23\)](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Datasette Edit 是一个基于浏览器的 SQLite 数据库操作工具，支持可选的 AI 功能，由 Datasette Lite 发展而来。它使用 WebAssembly 和 Pyodide 技术，对开发者处理数据库很有价值。

rss · Simon Willison · 12月23日 23:55

**「背景」** Datasette Edit 是一个浏览器端的 SQLite 数据库操作工具，由 Simon Willison 开发。它基于 Datasette Lite，使用 WebAssembly 和 Pyodide 在浏览器中运行，支持 AI 功能通过 Datasette Agent 和 OpenRouter 实现。

**「开发者建议」** 开发者可以尝试使用 Datasette Edit 来在浏览器中操作 SQLite 数据库，特别是需要 AI 功能时。注意它依赖于 OpenRouter 账户，且目前没有社区讨论提供额外信息。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#Datasette`, `#WebAssembly`, `#Pyodide`, `#AI`, `#SQLite`, `#Browser Tools`, `#OpenRouter`

---

<a id="item-ai-dev-7"></a>
### [引用 Boris Cherny](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

作者讨论了 Claude Code 对软件开发带来的变革性影响，强调了其效率的提升以及传统路线图的放弃，转而采用迭代过程改进。

rss · Simon Willison · 12月23日 10:29

**「背景」** Claude Code 是 Anthropic 公司开发的一款 AI 编程工具，自 2025 年 2 月推出以来，其代码生成能力显著提升。Boris Cherny 是 Claude Code 团队的创始成员，他在文章中分享了 Claude Code 的发展历程和对软件开发方法的影响。

**「开发者启示」** 开发者可以关注 Claude Code 的最新进展，并考虑将其集成到开发流程中以提高效率。同时，应关注从传统路线图转向迭代过程改进的开发方法。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#coding-agents`, `#anthropic`, `#claude`, `#generative-ai`, `#boris-cherny`, `#ai`, `#llms`, `#ai-assisted-programming`

---

<a id="item-ai-dev-8"></a>
### [25 years of iterables and iterators in Python](https://lwn.net/Articles/1115141/) ⭐️ 7.0/10

本文回顾了 Python 迭代器协议的历史及其对 Python 设计的影响，包括其权衡。

rss · LWN.net · 12月23日 14:38

**「背景」** 迭代器协议随 Python 2.2 于 2001 年 12 月发布，是 Python 中 \`for\` 循环、列表推导式等结构的基础。尽管对 Python 用户至关重要，但初学者课程很少教授它。

**「开发者启示」** 开发者应了解迭代器协议的历史和设计权衡，以更好地理解 Python 的循环辅助函数（如 \`enumerate\(\)\` 和 \`reversed\(\)\`）的工作原理。虽然不需要深入实现，但了解其基础有助于调试和优化。

**「社区讨论」** 无社区讨论。

**标签**: `#Python`, `#iterator protocol`, `#technical deep dive`, `#historical overview`

---

<a id="item-ai-dev-9"></a>
### [Larson: How does your timezone affect CVE dwell times?](https://lwn.net/Articles/1116171/) ⭐️ 7.0/10

Seth Larson 探讨了时区差异如何影响 CVE 停留时间，建议最佳和最差的发布漏洞的时间。

rss · LWN.net · 12月23日 14:37

**「背景」** Seth Larson 是 Python 软件基金会的一名安全开发者，他撰写了一篇关于 CVE 停留时间的博客文章。CVE 停留时间是指从发布 CVE 到下一个工作日的时间。

**「开发者收获」** 开发者应考虑时区差异，避免在周五或周六发布 CVE，因为这时时区差异最大。最佳发布时间是周一、周二、周三和周四，因为这些天时区差异较小。

**「社区讨论」** 没有社区评论可用。

**标签**: `#CVE`, `#timezone`, `#security`, `#developer advice`, `#Python Software Foundation`

---

<a id="item-ai-dev-10"></a>
### [智谱 GLM-5.4 开源：智能对标 2-3 万亿参数](http://z.ai/) ⭐️ 7.0/10

智谱宣布开源 GLM-5.4 模型，该模型基于 Loop Transformer 架构，智能水平对标 2-3 万亿参数模型，支持本地部署和 Hugging Face 集成，适合泛化编程任务。

telegram · zaihuapd · 12月23日 14:53

**「背景」** 智谱（Z.ai）是一家专注于 AI 模型研发的公司，GLM-5.4 是其基于 Loop Transformer 架构的旗舰模型。Loop Transformer 是一种新型的 Transformer 架构，旨在提高模型的效率和性能。

**「开发者启示」** 开发者可以尝试在本地部署或 Hugging Face 上使用 GLM-5.4 模型，支持 SGLang、vLLM、TokenSpeed 和 Transformers 等框架。该模型适合用于泛化编程任务，如代码生成和多种任务的解决。需要注意模型参数量较大，可能需要较高的计算资源。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#Open-source`, `#AI model`, `#Loop Transformer`, `#Hugging Face`, `#Developer tool`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 筹备 ChatGPT Business 数据共享计划](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

OpenAI 正在筹备 ChatGPT Business 数据共享计划，用户可以通过共享数据换取积分，用于模型训练等开发目的。积分的计算基于付费席位数、每席费率和参与周数，且仅限 ChatGPT 使用，不可转让或兑现。内容授权在计划结束后仍永久有效，但敏感、机密及专有信息须先脱敏处理。

telegram · zaihuapd · 12月23日 04:09

**「背景」** 该计划是 OpenAI 在 AI 和软件工程领域的一项新举措，旨在为 ChatGPT Business 用户提供一个数据共享机制。此前，OpenAI 已经通过 ChatGPT Business 提供了多种高级功能，此次数据共享计划的推出将进一步增强用户的数据利用能力。

**「影响」** 该计划将直接影响 ChatGPT Business 用户，特别是那些需要大量数据进行模型训练的开发者。用户可以通过共享数据获得积分，从而降低开发成本，提高工作效率。同时，内容授权的永久有效性也意味着用户在计划结束后仍能继续使用共享内容。

**「社区讨论」** 由于没有社区评论可用，因此无法提供相关讨论信息。

**标签**: `#OpenAI`, `#ChatGPT Business`, `#Data Sharing`, `#AI Development`, `#Software Engineering`

---

<a id="item-tech-news-2"></a>
### [北京互联网法院：AI 带货标注“AI 生成”不能免责](https://finance.sina.com.cn/china/2026-12-23/doc-inkfcifa7694218.shtml) ⭐️ 7.0/10

北京互联网法院法官毛春联表示，即使 AI 带货内容标注为“AI 生成”，也不能免除法律责任。标识不能替代肖像、声音授权，也不能免除商品质量和售后责任。在审理的一起 AI 伪造名人声音带货案中，商家未尽审查义务，与带货达人承担连带责任，被判道歉并赔偿 12 万元。

telegram · zaihuapd · 12月23日 09:50

**「背景」** 随着 AI 技术的发展，AI 生成内容在电商领域的应用日益增多。此前，关于 AI 生成内容的法律责任问题一直存在争议。北京互联网法院的这一判决为 AI 生成内容在电商领域的法律责任提供了明确指导。

**「影响」** 该判决要求 AI 带货商家必须确保内容合法合规，并对商品质量和售后服务负责。这将对电商行业产生深远影响，促使商家更加谨慎地使用 AI 技术进行带货。

**标签**: `#AI law`, `#e-commerce`, `#legal responsibility`, `#technology ethics`, `#AI-generated content`

---

<a id="item-tech-news-3"></a>
### [PS5 越狱攻至 14.23 固件](https://videocardz.com/newz/ps5-jailbreak-reaches-firmware-14-23-developers-claim-full-14-42-support-ahead-of-christmas) ⭐️ 7.0/10

PS5 越狱工具 ElNino 已支持 14.23 固件，破解过程约需 20 秒，同时支持 14.00、14.10、14.22 和 14.23 固件，14.20 仍在适配中。该工具可开启调试设置、运行自制软件，并在 PS5 Pro 上成功应用。开发者 Jordy 预告另一越狱工具 CLANKER 将于澳洲圣诞节发布，覆盖现有全部固件并完整支持 FPKG。

telegram · zaihuapd · 12月23日 15:34

**「背景」** PS5 越狱技术的发展已多次突破固件限制，此前已有工具支持多个固件版本。此次 ElNino 工具的发布进一步扩展了越狱支持范围，显示了破解技术的持续进步。

**「影响」** 该越狱工具的快速破解过程和广泛固件支持，为技术爱好者和开发者提供了更便捷的 PS5 修改方式，可能促进自制软件和调试应用的发展。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#PS5`, `#jailbreak`, `#firmware`, `#technical development`, `#gaming`

---

<a id="item-tech-news-4"></a>
### [苹果发布 iOS/macOS 重要更新，修复网络流量截获漏洞](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果发布了 iOS 和 macOS 的重要更新，修复了证书验证漏洞 CVE-2026-114015，该漏洞可能允许网络流量被截获，影响 iOS/macOS 版本 27.3.1 之前的系统。新版本通过改进证书验证机制解决了此问题。

telegram · zaihuapd · 12月23日 15:58

**「背景」** 此次更新针对的是一个重要的安全漏洞 CVE-2026-114015，该漏洞允许攻击者在特权网络位置截获网络流量。此前，GitHub 用户已向开源代理工具 mitmproxy 提交了支持该漏洞的拉取请求，表明该漏洞已被工具化利用。

**「影响」** 受影响的用户应尽快将系统升级至最新安全版本，以避免被利用该漏洞进行中间人攻击。此次更新对网络安全的保护至关重要，特别是对于处于特权网络位置的设备。

**标签**: `#iOS`, `#macOS`, `#security update`, `#CVE-2026-114015`, `#network security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [新兴网络安全公司在对抗 AI 驱动的网络攻击中可能获得优势](https://www.cnbc.com/2026/12/17/ai-cyberattacks-up-and-coming-cybersecurity-firms-may-help-win-fight.html) ⭐️ 7.0/10

新兴网络安全公司正在开发针对关键业务软件的解决方案，以对抗 AI 驱动的攻击，而像 CrowdStrike 和 Palo Alto Networks 这样的成熟公司则专注于基础设施防御。

rss · CNBC Finance · 12月23日 15:55

**「背景」** 根据威胁点首席密码学官 Zulfikar Ramzan 的观点，小型公司正在开发防止针对关键业务软件的漏洞攻击的解决方案，而大型公司则更关注基础设施安全。

**「影响」** 随着技术的普及，网络安全问题将变得更加突出，这对所有拥有数字足迹的企业都是一个重要的商业问题。

**标签**: `#cybersecurity`, `#AI-driven attacks`, `#emerging companies`, `#investment opportunities`, `#market trends`

---

<a id="item-finance-news-2"></a>
### [Pimco 认为固定收益 ETF 是应对市场波动的重要工具](https://www.cnbc.com/2026/12/12/pimcos-playbook-for-fighting-market-volatility-includes-bond-etfs.html) ⭐️ 6.0/10

Pimco 的短期投资组合管理负责人表示，高收益固定收益交易所交易基金是投资者应对动荡股市的战略方式。

rss · CNBC Finance · 12月23日 15:56

**「背景」** Pimco 的负责人 Jerome Schneider 认为，在当前市场环境下，主动管理的固定收益 ETF 可以帮助投资者获得收入和收益，同时具备防御性特征。

**「影响」** 主动管理的固定收益 ETF 虽然可以帮助投资者适应市场变化，但通常比被动 ETF 费用更高，这可能侵蚀投资回报。

**标签**: `#Fixed income ETFs`, `#Market volatility`, `#Pimco`, `#Investment strategies`, `#Interest rates`

---