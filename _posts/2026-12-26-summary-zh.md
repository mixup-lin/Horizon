---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 33 条内容中筛选出 10 条重要资讯。

---

**AI 与开发**
1. [vllm-project/vllm 发布 v0.36.0](#item-ai-dev-1) ⭐️ 8.0/10
2. [如何构建和发布 Datasette 插件](#item-ai-dev-2) ⭐️ 8.0/10
3. [The Grug Brained Developer \(2022\)](#item-ai-dev-3) ⭐️ 7.0/10
4. [Ruby 4.1 发布](#item-ai-dev-4) ⭐️ 7.0/10
5. [原点星辉开源推理引擎新版，许可证拒绝向 Anthropic 授权](#item-ai-dev-5) ⭐️ 7.0/10

**科技新闻**
1. [Debian anacron 包中发现后门](#item-tech-news-1) ⭐️ 8.0/10
2. [NixOS 系统中发现后门](#item-tech-news-2) ⭐️ 7.0/10
3. [高盛预测 AI 热潮将推高硬件成本，2027 年电脑和智能手机价格或继续上涨](#item-tech-news-3) ⭐️ 7.0/10
4. [杭州市首例脑机接口植入手术完成](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [vllm-project/vllm 发布 v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vllm-project 的 v0.36.0 版本引入了新模型、多模态支持、性能提升以及构建配置更新，对开发者工作具有重要价值。

github · khluu · 12月25日 10:21

**「背景」** vllm-project 是一个专注于高性能大型语言模型推理的框架，其 v0.36.0 版本带来了多项重要更新，包括对多种新模型的支持、性能优化以及多模态功能增强。

**「开发者建议」** 开发者可以尝试采用新引入的多模态支持和新模型，特别是在 NVIDIA、AMD ROCm 和 Intel XPU 平台上。关注性能提升，特别是针对 Hopper SM90 的 FP8-KV 注意力优化和 GLM-5.3-Flash 全专有解码。注意构建配置的更新，如 CUDA 和 NCCL 的依赖管理。避免使用已弃用的 \`LLM\(chat\_template=...\)\` 和 \`gRPC Render\` 服务。

**标签**: `#vllm-project`, `#release-notes`, `#performance-improvement`, `#new-models`, `#developer-tools`

---

<a id="item-ai-dev-2"></a>
### [如何构建和发布 Datasette 插件](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) ⭐️ 8.0/10

本文详细介绍了使用 datasette-plugin cookiecutter 模板、GitHub Actions 和 Claude Code 构建和发布 Datasette 插件的过程，以 datasette-sparklines 插件为例。

rss · Simon Willison · 12月25日 11:31

**「背景」** Datasette 是一个轻量级数据库工具，插件可以扩展其功能。Simon Willison 是一位开源开发者，他在 Datasette Advent Day 25 上分享了如何构建和发布 Datasette 插件的详细步骤。

**「开发者收获」** 开发者可以尝试使用 datasette-plugin cookiecutter 模板和 GitHub Actions 来构建和发布自己的 Datasette 插件。建议先从 datasette-sparklines 插件入手，了解其构建和发布流程。

**「社区讨论」** 无社区讨论。

**标签**: `#Datasette`, `#Plugin Development`, `#GitHub Actions`, `#Claude Code`, `#Python`

---

<a id="item-ai-dev-3"></a>
### [The Grug Brained Developer \(2022\)](https://grugbrain.dev/) ⭐️ 7.0/10

该博客文章提倡简单且可维护的代码实践，对开发者社区产生共鸣。文章提供了关于简单性、可维护性和避免不必要复杂性的可操作见解。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是一篇发表于 2022 年的博客文章，提倡简单和可维护的代码实践。文章作者 Tosh 主张以简单思维进行编程，强调避免不必要的复杂性，并提倡在编写代码时考虑未来维护者的需求。这篇文章在开发者社区中引起了共鸣，尤其是在讨论软件过程管理和编程实践时。此外，2025 年有更新版本发布，探讨了在 AI 复杂性、TypeScript 和 Kubernetes 等现代技术背景下如何应用这些原则。

**「开发者收获」** 开发者可以尝试采用简单且明确的编程方式，避免过度复杂化。在编写代码时，应考虑未来五年的维护情况，为后续开发者提供便利。可以牺牲部分效率来换取代码的简单性和可读性。

**「社区讨论」** Hacker News 上的开发者们对文章中的观点表示赞同，认为简单性是编程的关键，并讨论了如何在实际项目中应用这些原则。例如，有开发者提到在编写代码时应考虑未来维护的情况，而另一位开发者则讨论了如何通过简单的增量步骤避免代码复杂化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://github.com/yhippa/grug-brained-developer-2025">GitHub - yhippa/ grug - brained - developer -2025: 2025 update to &quot;The...&quot;</a></li>
<li><a href="https://mycodingblog2.wordpress.com/2025/10/05/what-the-grug-brained-developer-teaches-us-about-software-process-managment/">What the “ Grug Brained Developer ” Teaches Us About Software...</a></li>

</ul>
</details>

**标签**: `#programming`, `#software development`, `#maintainability`, `#simplicity`, `#developer practices`

---

<a id="item-ai-dev-4"></a>
### [Ruby 4.1 发布](https://lwn.net/Articles/1116502/) ⭐️ 7.0/10

Ruby 4.1.0 版本已发布，包含内存使用优化、后量子密码学（PQC）支持和并行执行改进等显著更新，对开发者具有重要意义。

rss · LWN.net · 12月25日 17:25

**「背景」** Ruby 4.1.0 是 Ruby 项目的年度圣诞发布版本，其中 ZJIT 编译器在 Ruby 4.0 中引入，作为 YJIT 的下一代技术。此版本针对性能和安全性进行了重要改进。

**「开发者要点」** 开发者可以尝试评估 Ruby 4.1.0 的内存优化和 PQC 支持对现有项目的潜在影响，并关注 ZJIT 编译器的性能改进。建议在迁移时对比新旧版本的兼容性。

**「社区讨论」** 无社区讨论。

**标签**: `#Ruby`, `#release notes`, `#ZJIT`, `#PQC support`, `#performance improvements`

---

<a id="item-ai-dev-5"></a>
### [原点星辉开源推理引擎新版，许可证拒绝向 Anthropic 授权](https://www.163.com/dy/article/LF1F8N1E051481US.html) ⭐️ 7.0/10

原点星辉开源推理引擎新版发布，采用 MITNC 协议，明确拒绝向 Anthropic 及其关联方授权，限制代码抓取、模型训练等行为。

telegram · zaihuapd · 12月26日 02:01

**「背景」** 原点星辉（StartLux）是一家专注于 AI 技术的公司，其开源推理引擎 StartLux-Prism v1.1 是一个用于决策模型的工具。此前 Anthropic 限制用户使用 Claude 进行大语言模型预训练研究，原点星辉对此作出回应，采用 MITNC 协议限制 Anthropic 的使用。

**「开发者启示」** 开发者在使用原点星辉开源推理引擎时需注意其 MITNC 许可证，避免涉及 Anthropic 的限制范围。若需使用该引擎，建议仔细阅读许可证条款，确保合规使用。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#Open Source`, `#AI`, `#License`, `#Anthropic`, `#StartLux-Prism`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 包中发现后门](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

在 Debian 的 anacron 包中发现了一个后门，影响版本 2.3-46 至 2.3-53，后门内容包含一个 Python 脚本来检查漏洞。

rss · LWN.net · 12月25日 17:18

**「背景」** anacron 是一个用于在系统不定期运行任务的 Linux 软件包。此次发现的后门是在 2025 年 12 月作为一个错误修复被添加到 Debian 包中的。

**「影响」** 受影响的用户需要立即检查其系统上的 anacron 版本，并升级到未受影响的版本以防止潜在的安全风险。

**「社区讨论」** 由于没有社区评论，因此没有提供相关讨论内容。

**标签**: `#security`, `#Debian`, `#anacron`, `#backdoor`, `#Linux`

---

<a id="item-tech-news-2"></a>
### [NixOS 系统中发现后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

在 NixOS 系统中发现了一个后门，该后门伪装成 Nix 更新服务，引发了对安全实践和可能对其他 Linux 系统影响的担忧。这一发现涉及一个静态链接的 Go 二进制文件，可能感染任何其他 Linux 系统，而不仅限于 NixOS。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 是一种基于 Linux 的发行版，以其声明式包管理和滚动更新特性而闻名。然而，最近在 NixOS 系统中发现了一个后门，这引发了对该系统安全性和潜在影响的其他 Linux 系统的担忧。该后门伪装成 Nix 更新服务，表明用户可能因安装了恶意软件而受到感染，这与 NixOS 本身的安全性无关，而是与用户的安全实践有关。

**「具体影响」** 该漏洞允许攻击者通过篡改 GNU strip 工具，在 NixOS 系统中植入后门，从而能够控制几乎所有的二进制文件。这一发现对 NixOS 用户和其他 Linux 系统用户构成了严重的安全威胁，因为任何静态链接的 Go 二进制文件都可能被感染。用户需要立即更新和审查他们的系统，以防止潜在的后门攻击。

**「社区讨论」** 社区成员认为，该后门可能与 NixOS 无关，而是一个通用的 Linux 系统问题，可能源于恶意 npm/pypi 包或用户安装的恶意软件。有讨论指出，用户可能因不安全的安装脚本而受感染，而非 NixOS 本身的安全漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/techaiwire/a-tampered-strip-binary-can-backdoor-all-of-nixos-5h5k">A tampered strip binary can backdoor all of NixOS</a></li>
<li><a href="https://arxiv.org/html/2607.24888v1">Trusting-Trust Attack against an Entire Linux Distribution ...</a></li>
<li><a href="https://glonce.com/nixos-backdoored-by-trusting-trust-attack-on-gnu/">NixOS backdoored by trusting-trust attack on GNU strip</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#security`, `#Linux`, `#backdoor`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [高盛预测 AI 热潮将推高硬件成本，2027 年电脑和智能手机价格或继续上涨](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 7.0/10

高盛首席美国经济学家 David Mericle 预计，AI 数据中心建设热潮将持续推高消费电子产品价格。AI 数据中心对内存芯片等关键零部件的需求激增，导致内存价格在 2026 年上涨约 300%，并传导至电脑、智能手机等消费电子产品。高盛预计，到 2027 年底，电脑价格将上涨约 10%，智能手机价格上涨约 5%；AI 相关成本预计将使未来一年美国个人消费支出（PCE）通胀率额外增加约 0.15 个百分点。

telegram · zaihuapd · 12月25日 06:03

**「背景」** 随着 AI 技术的快速发展，对数据中心的需求急剧增加，这导致了内存芯片等关键零部件的供应紧张和价格上涨。这一趋势已经对消费电子产品的成本产生了显著影响，使得电脑和智能手机等产品的价格面临上涨压力。

**「影响」** AI 相关成本的增加将导致消费者在购买电脑和智能手机时面临更高的价格。预计到 2027 年，电脑价格将上涨约 10%，智能手机价格上涨约 5%，这将额外增加美国个人消费支出（PCE）通胀率约 0.15 个百分点。

**标签**: `#AI`, `#hardware costs`, `#consumer electronics`, `#market trends`, `#price projections`

---

<a id="item-tech-news-4"></a>
### [杭州市首例脑机接口植入手术完成](https://finance.sina.com.cn/wm/2026-12-25/doc-inkfikuw0941552.shtml) ⭐️ 7.0/10

杭州市第一人民医院为一名高位脊髓损伤患者完成了植入式脑机接口手术，这是浙江省首例此类手术。该手术使用博睿康手部运动功能代偿系统 NEO，患者术后生命体征平稳。

telegram · zaihuapd · 12月25日 07:55

**「背景」** 该脑机接口系统适用于 18 至 60 岁、病程一年以上且上肢仍有一定功能的高位颈髓损伤患者，旨在辅助重建部分手部抓握功能。这是博睿康手部运动功能代偿系统 NEO 在浙江的首次临床应用。

**「影响」** 此次手术为高位脊髓损伤患者提供了新的治疗选择，可能改善其手部功能，提高生活质量。医院后续将进行解码调试、康复训练和长期随访，以评估治疗效果。

**标签**: `#brain-computer interface`, `#medical technology`, `#spinal cord injury`, `#clinical application`, `#Hangzhou`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅报告其 Mynaportal 电子申请系统和法人设立一站式服务遭遇非法访问，可能导致约 30 万人的个人信息外泄，包括约 9000 人的个人编号和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常并停用相关服务，目前尚未确认二次损害，服务预计明年 1 月恢复。

telegram · zaihuapd · 12月25日 09:10

**「背景」** 日本数字厅负责国家数字化转型和电子政务服务，Mynaportal 和法人设立一站式服务是其重要平台。此次事件凸显了政府机构在网络安全方面的挑战，尤其是在处理大量敏感个人信息时。

**「影响」** 受影响的约 30 万人可能面临个人信息泄露风险，需要警惕身份盗窃和欺诈行为。日本数字厅将提供进一步的安全措施和身份验证支持，以减轻此次事件的影响。

**标签**: `#cybersecurity`, `#data breach`, `#Japan`, `#Digital Agency`, `#Mynaportal`

---