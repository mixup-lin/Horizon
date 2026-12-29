---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 39 条内容中筛选出 19 条重要资讯。

---

**AI 与开发**
1. [SpaceX 星链用户终端安全漏洞及快速响应](#item-ai-dev-1) ⭐️ 8.0/10
2. [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](#item-ai-dev-2) ⭐️ 8.0/10
3. [vime v0.4.0 发布 — 高性能、可靠的跨硬件平台 RL 训练](#item-ai-dev-3) ⭐️ 8.0/10
4. [\[$\] 文件描述符与字符串关联](#item-ai-dev-4) ⭐️ 8.0/10
5. [Claymation with Three.js](#item-ai-dev-5) ⭐️ 7.0/10
6. [OpenSSH 10.7 发布](#item-ai-dev-6) ⭐️ 7.0/10
7. [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](#item-ai-dev-7) ⭐️ 7.0/10
8. [谷歌工程师用 Rust 语言重写 Chrome 顶部界面，原型尚未合入](#item-ai-dev-8) ⭐️ 7.0/10

**科技新闻**
1. [Cacti 漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-1) ⭐️ 9.0/10
2. [Ansible 官方仓库遭重大安全漏洞攻击](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法提请人大审议](#item-tech-news-3) ⭐️ 8.0/10
4. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenSSH 10.7 发布：多项修复与安全更新](#item-tech-news-5) ⭐️ 7.0/10
6. [恢复莫里斯蠕虫原始源代码](#item-tech-news-6) ⭐️ 7.0/10
7. [中国发现针对人工智能开发环境的木马病毒](#item-tech-news-7) ⭐️ 7.0/10
8. [三大行计划 2027 年网络安全预算增长](#item-tech-news-8) ⭐️ 7.0/10
9. [美国国防部移除长鑫存储出“中国军事企业”名单](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [2026 年金融市场六张图表概述](#item-finance-news-1) ⭐️ 7.0/10
2. [特朗普称美联储是美国最危险的敌人，要求降低利率](#item-finance-news-2) ⭐️ 5.0/10

---

## AI 与开发

<a id="item-ai-dev-1"></a>
### [SpaceX 星链用户终端安全漏洞及快速响应](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

SpaceX 星链用户终端存在一个安全漏洞，公司迅速响应并在一天内修复了该问题，同时与研究人员合作加固了系统。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** SpaceX 星链是 SpaceX 公司推出的卫星互联网服务，其用户终端作为物联网设备，可能面临安全挑战。此次漏洞涉及 TFTP 守护进程，是终端安全的重要问题。

**「开发者启示」** 开发者应关注 SpaceX 的快速响应机制，学习其漏洞修复流程：及时响应、快速修复、与研究人员合作。对于类似 IoT 设备，应优先加固关键组件（如 TFTP 守护进程）并建立快速沟通渠道。

**「社区讨论」** Hacker News 社区赞扬 SpaceX 的快速响应，指出其当天修复漏洞并支付 10 万美元奖金，并邀请研究人员加固系统，这种做法优于多数 IoT 设备供应商的迟缓响应。

**标签**: `#SpaceX`, `#Starlink`, `#Security Vulnerability`, `#IoT Security`, `#Prompt Response`, `#Research`

---

<a id="item-ai-dev-2"></a>
### [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

vLLM-Omni 现在支持 Sand.ai 的 MAGI-2，这是一个 482B 参数的扩散转换器，可以一起生成视频和立体音频。文章展示了将 MAGI-2 集成到 vLLM-Omni 中的技术细节和性能改进，包括架构、路由、精度和性能基准。

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是一个由 Sand.ai 开发的 482B 参数的扩散转换器，用于生成视频和立体音频。vLLM-Omni 是一个支持多种大型模型的框架。本文详细介绍了 MAGI-2 在 vLLM-Omni 中的集成过程及其性能表现。

**「开发者收获」** 开发者可以尝试将 MAGI-2 集成到 vLLM-Omni 中，以利用其高性能的视频和音频生成能力。注意路由和精度设置对性能的影响，特别是在使用 FlashInfer 和 NVFP4 等技术时。迁移路径包括安装 FlashInfer 和配置相应的路由策略。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#AI`, `#Open-source`, `#MoE`, `#Diffusion-model`, `#vLLM-Omni`, `#MAGI-2`, `#Technical-deep-dive`

---

<a id="item-ai-dev-3"></a>
### [vime v0.4.0 发布 — 高性能、可靠的跨硬件平台 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

vime v0.4.0 版本专注于高性能 RL 训练，引入了在线推测解码和分布式完全异步推演等新功能，提升了跨硬件平台的效率和可靠性。

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime 是一个用于强化学习训练的工具，与 vLLM 深度集成。vLLM 是一个高性能的推理引擎，支持多种硬件平台，如 Ascend NPU 和 AMD ROCm。vime v0.4.0 版本在性能和可靠性方面进行了显著改进。

**「开发者要点」** 开发者可以尝试使用 vime v0.4.0 的新功能，如在线推测解码和分布式完全异步推演，以提升 RL 训练的效率和可靠性。对于跨硬件平台的 RL 训练，vime 提供了统一的 workflow。开发者应关注新版本对 Ascend NPU 和 AMD ROCm 的支持，以及稀疏权重同步机制，以减少数据传输量。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#RL training`, `#vLLM`, `#Ascend NPU`, `#AMD ROCm`, `#performance optimization`, `#distributed computing`

---

<a id="item-ai-dev-4"></a>
### [\[$\] 文件描述符与字符串关联](https://lwn.net/Articles/1114754/) ⭐️ 8.0/10

本文讨论了 Linux 中的文件描述符，并介绍了一种限制其操作的新机制。这对使用 Linux 系统的开发者很重要，因为它提供了具体的技术见解。

rss · LWN.net · 12月28日 16:15

**「背景」** 文件描述符在 Linux 中不仅允许读写操作，还支持多种其他动作，如更改访问模式、ioctl 调用、重绑定套接字等。当文件描述符在不同进程间传递时，创建者可能不希望接收者拥有所有这些能力。Josef Bacik 提出了一种新机制，允许文件描述符持有者附加“封条”来限制对该描述符的操作。

**「开发者要点」** 开发者可以尝试使用这种新机制来限制文件描述符的操作，以增强 Linux 系统的安全性。具体来说，可以附加“封条”来限制文件描述符的某些操作，如 ioctl 调用或重绑定套接字。这有助于在进程间传递文件描述符时控制权限。

**「社区讨论」** 暂无社区讨论。

**标签**: `#Linux`, `#File descriptors`, `#Security`, `#Technical deep dive`, `#Ioctl`, `#Sockets`

---

<a id="item-ai-dev-5"></a>
### [Claymation with Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

一个使用 Three.js 实现粘土动画的 GitHub 项目，社区反馈积极，技术讨论深入。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Three.js 是一个流行的 JavaScript 3D 库，用于在 Web 上创建和显示动画 3D 计算机图形。粘土动画是一种创意表现形式，该项目展示了如何使用 Three.js 实现这一效果。

**「开发者收获」** 开发者可以尝试使用 Three.js 实现粘土动画效果，特别是在项目中的 recipe.js 文件提供了关于如何处理表面标记的优化建议。避免在项目中浪费存储空间，并关注社区对用户体验的积极反馈。

**「社区讨论」** 在 Hacker News 上，社区成员对项目的创意和可用性给予了积极反馈，并提出了技术上的改进建议，例如在 recipe.js 中优化表面标记的处理方式。

**标签**: `#Three.js`, `#claymation`, `#web development`, `#GitHub`, `#community feedback`

---

<a id="item-ai-dev-6"></a>
### [OpenSSH 10.7 发布](https://lwn.net/Articles/1116736/) ⭐️ 7.0/10

OpenSSH 10.7 已发布，重点关注后量子密码学和大量错误修复，这对使用 AI 或构建软件的开发者很重要。

rss · LWN.net · 12月28日 15:12

**「背景」** OpenSSH 是一个广泛使用的安全外壳协议实现，自 1995 年首次发布以来，不断更新以增强安全性。OpenSSH 10.7 是该项目的最新版本，特别关注后量子密码学，以应对量子计算机对现有加密方法的潜在威胁。

**「开发者要点」** 开发者应考虑升级到 OpenSSH 10.7，以利用其增强的后量子密码学支持和错误修复。在迁移时，注意检查与现有系统的兼容性，并评估新引入的算法对性能的影响。

**「社区讨论」** 暂无社区讨论。

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#bug fixes`

---

<a id="item-ai-dev-7"></a>
### [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树开源了 Dex5-S 灵巧手的转笔和视觉遥操作技能，提供技术细节和 GitHub 代码仓库链接，对开发者有实际参考价值。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Dex5-S 是宇树公司推出的一款 22 自由度灵巧手，此次开源的转笔和视觉遥操作技能是其重要功能。这些技能通过摄像头捕捉手部骨架，实时映射到机器手，设备反馈延迟低至 2-3 毫秒。

**「开发者启示」** 开发者可以尝试使用这些开源技能，通过 GitHub 仓库了解具体实现细节。注意技能的校准和操作限制，适合用于机器人操作和遥操作项目。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#开源`, `#机器人`, `#灵巧手`, `#视觉遥操作`, `#转笔技能`

---

<a id="item-ai-dev-8"></a>
### [谷歌工程师用 Rust 语言重写 Chrome 顶部界面，原型尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师正在使用 Rust 语言重写 Chrome 的标签页、地址栏和工具栏，但原型尚未合入主代码库。这表明谷歌正在探索 Rust 在浏览器界面开发中的应用。

telegram · zaihuapd · 12月29日 01:11

**「背景」** 谷歌正在探索使用 Rust 重写 Chrome 界面，同时也在考虑使用 HTML、CSS 和 TypeScript 实现顶层界面。目前，Rust 原型覆盖 Windows、macOS、Linux 和 ChromeOS，但尚未合并。

**「开发者启示」** 开发者可以关注 Rust 在浏览器界面开发中的应用，特别是其性能和跨平台支持。虽然原型尚未合入，但可以研究这些原型以了解 Rust 在 UI 开发中的潜力。

**「社区讨论」** 目前没有相关的社区讨论。

**标签**: `#Rust`, `#Chrome`, `#browser development`, `#technical deep dive`, `#prototyping`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cacti 漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 9.0/10

Cacti 网络监控工具存在严重漏洞，允许攻击者在特定 nginx 配置下无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，目前尚无修复版本，漏洞评分高达 9.8。

telegram · zaihuapd · 12月28日 13:57

**「背景信息」** 该漏洞发生在 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 的配置下。Cacti 是一款广泛使用的网络监控工具，此次漏洞影响了其多个版本。

**「影响」** 攻击者可以利用此漏洞创建管理员账户，从而完全控制系统。建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

**「社区讨论」** 由于没有社区评论，暂无相关讨论。

**标签**: `#Cacti`, `#vulnerability`, `#nginx`, `#network monitoring`, `#security`

---

<a id="item-tech-news-2"></a>
### [Ansible 官方仓库遭重大安全漏洞攻击](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 的官方仓库遭受重大安全漏洞攻击，影响了自 2026 年 12 月 7 日以来下载过相关集合的用户。受影响的用户应立即验证已安装的集合和角色的完整性，以防止潜在的安全风险。此次攻击凸显了开源软件供应链安全的重要性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方的软件包注册中心，用于存储和分发 Ansible 角色和集合。该注册中心的安全漏洞可能会影响大量依赖这些资源的用户和组织。此次事件强调了在软件供应链中验证软件完整性和安全性的重要性。

**「具体影响」** 此次安全漏洞影响了 Ansible 的官方注册表，可能导致恶意更新通过可信渠道分发，影响全球组织的软件供应链安全。受影响的用户应立即验证从 Ansible Galaxy 下载的集合的完整性，以防止潜在的安全风险。

**「社区讨论」** 社区讨论中，用户 \[devsda\] 提到，鉴于此次事件，他计划在新年假期后通过 VPN 最小化暴露的服务面。用户 \[andreashaerter\] 建议在 Ansible 论坛上发布已安装集合、版本和路径的信息，以帮助用户验证系统完整性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>

</ul>
</details>

**标签**: `#security`, `#Ansible`, `#open source`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法提请人大审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

中国第一部人工智能法《中华人民共和国人工智能法（草案）》已提请全国人大常委会审议，涵盖人工智能发展、治理及国际合作，重点强调安全与风险管理。草案共 6 章 81 条，为各行业应用预留制度空间，并明确建立人工智能协调机制、全生命周期安全风险防治体系及分级分类治理机制。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 该草案的提出是中国在人工智能领域的重要立法进展，旨在规范 AI 技术的应用与发展。此前，中国虽无专门针对人工智能的法律，但已通过多项政策和技术标准引导 AI 行业健康发展。此次草案的审议标志着中国在 AI 治理方面迈出关键一步，为后续的立法和监管提供框架。

**「影响」** 该法案的通过将对国内 AI 企业产生直接影响，要求其加强安全风险管理，建立协调机制，并可能面临更严格的监管。对于开发者而言，需确保其 AI 产品符合草案中的安全标准和治理要求，以避免法律责任。

**「社区讨论」** 由于目前没有社区评论，无法提供相关讨论内容。

**标签**: `#AI law`, `#China`, `#technology policy`, `#governance`, `#safety regulations`

---

<a id="item-tech-news-4"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

摩尔线程在 MUSA 开发者大会·2026 上发布了夸娥 3.0 十万卡超级智算集群，该集群支持 10 万亿参数以上的 AI 训练，AI 算力达到 240 EFLOPS，系统内存为 25PB，存储容量为 350PB。该集群采用十万卡单体液冷超节点设计，官方称运行稳定性超过 95%，系统功率为 185MW。摩尔线程还发布了 AI 训练套件，包含训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax，支持强化学习常用框架。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 摩尔线程是一家专注于 AI 计算技术的公司，其夸娥系列智算集群一直致力于提供高性能的 AI 计算解决方案。此次发布的夸娥 3.0 是其最新的产品，采用了先进的液冷超节点设计，显著提升了集群的稳定性和性能。这一发布进一步巩固了摩尔线程在 AI 计算领域的领先地位。

**「影响」** 夸娥 3.0 十万卡智算集群的发布将为 AI 研究和开发提供强大的计算能力，特别是在处理大规模 AI 模型训练时，将显著提升效率。对于需要高性能计算资源的 AI 研究机构和企业来说，这将是一个重要的技术进步，能够加速 AI 模型的开发和部署。

**标签**: `#AI computing`, `#MoorThread`, `#KuaE 3.0`, `#GPU cluster`, `#AI training`

---

<a id="item-tech-news-5"></a>
### [OpenSSH 10.7 发布：多项修复与安全更新](https://www.openssh.org/releasenotes.html) ⭐️ 7.0/10

OpenSSH 10.7 版本发布了，包含大量错误修复和安全问题解决，特别是针对古典密码学的担忧。此版本还回应了关于 256 位素数域中有限域和椭圆曲线密码学的日益增长的不确定性。社区对加密改进特别感兴趣，尤其是移除层级的压缩和其对后量子密码学的影响。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是一个广泛使用的开源安全外壳协议实现，用于通过 SSH 协议进行加密的远程登录和其他安全网络服务。OpenSSH 10.7 版本的发布是对之前版本中发现的多个漏洞和安全性问题的修复，其中包括一些具有安全影响的问题。此外，该版本还回应了关于经典密码学，特别是有限域密码学和 256 位素数域上的椭圆曲线密码学日益增长的疑虑。社区对 OpenSSH 10.7 版本中的加密改进表示了兴趣，特别是在移除层级的压缩和其对后量子密码学的影响方面。

**「对后量子密码学的支持」** OpenSSH 10.7 版本的发布为后量子密码学提供了初步支持，以应对传统密码学（特别是有限域密码学和 256 位素数域上的椭圆曲线密码学）日益增长的不确定性。这一变化将影响依赖 OpenSSH 进行安全通信的组织和开发者，促使他们评估和迁移到更安全的加密方法。

**「社区讨论」** 社区评论显示，人们特别关注 OpenSSH 10.7 版本中移除压缩层的决定，认为这违反了关注点分离原则，并可能带来加密影响。此外，有讨论提到 Ubuntu 24.04 LTS 的后量子密码学 PPA，以及 OpenSSH 后量子版本的安装包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#bug fixes`, `#post-quantum`

---

<a id="item-tech-news-6"></a>
### [恢复莫里斯蠕虫原始源代码](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

莫里斯蠕虫，一个标志性的网络安全事件，其原始源代码在 38 年后被恢复，为人们提供了对早期互联网安全发展的罕见一瞥。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫（Morris Worm）是 1988 年发生的一个标志性网络安全事件，它被认为是互联网历史上第一个大规模的蠕虫病毒。该蠕虫由罗伯特·莫里斯（Robert T. Morris）创建，对当时的互联网基础设施造成了广泛的破坏。尽管该事件已经过去了 38 年，但其原始源代码一直失传，直到最近才被恢复。这一发现为网络安全和计算机科学领域提供了宝贵的 insights，让人们得以一窥早期互联网安全技术的真实面貌。

**「影响」** 这一发现对网络安全和计算机科学领域具有重大历史意义，为人们提供了对第一个主要互联网蠕虫的宝贵见解。

**「社区讨论」** 社区成员讨论了莫里斯蠕虫的作者罗伯特·莫里斯的背景，以及源代码的恢复过程。有人质疑作者是否有权发布这些信息，并讨论了是否应该通过 FOIA 向政府机构申请。

**标签**: `#cybersecurity`, `#historical computing`, `#Morris Worm`, `#internet history`, `#computer science`

---

<a id="item-tech-news-7"></a>
### [中国发现针对人工智能开发环境的木马病毒](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国发现了一种针对 Windows 平台人工智能开发环境的木马病毒，该病毒可长期驻留后台，利用 CPU 和 GPU 算力进行恶意挖矿，并窃取用户登录凭据。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE 等人工智能编程助手、Telegram 和 Discord 等即时通信软件及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 随着人工智能技术的快速发展，人工智能开发环境的安全性日益受到关注。该木马病毒的发现揭示了当前 AI 领域面临的 cybersecurity 风险，特别是针对 Windows 平台开发环境的攻击手段。

**「影响」** 该木马病毒可能导致用户敏感信息泄露和经济损失，特别是对于依赖 Windows 平台进行 AI 开发的用户和开发者。建议用户加强安全防护措施，定期更新系统和软件，以减少被攻击的风险。

**标签**: `#AI security`, `#malware`, `#cybersecurity`, `#Windows`, `#挖矿病毒`

---

<a id="item-tech-news-8"></a>
### [三大行计划 2027 年网络安全预算增长](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

工商银行、农业银行和建设银行计划在 2027 年将网络安全预算提高约 10% 至 15%，以防范 AI 辅助的黑客攻击并实施抗量子加密。其中一家银行计划增加约 15%，而今年的增幅不到 5%。

telegram · zaihuapd · 12月28日 12:09

**「背景」** 随着 AI 驱动的黑客攻击威胁增加，中国的主要银行开始重视网络安全预算的投入。抗量子密码改造成本较高，一家国有大行改用抗量子密码每年可能花费超过 5000 万元。

**「影响」** 此次预算增长将显著提升中国主要银行的网络安全防护能力，特别是在应对 AI 驱动的黑客攻击和实施抗量子加密方面。银行需要投入更多资源进行系统升级和安全管控。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#cybersecurity`, `#quantum encryption`, `#AI hacking`, `#banking technology`, `#China`

---

<a id="item-tech-news-9"></a>
### [美国国防部移除长鑫存储出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部已将长鑫存储（CXMT）从其“中国军事企业”名单中移除，此举是基于美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日的判决。该名单的最后一次公布是在 6 月 10 日，此次移除的正式通知将于 12 月 29 日刊登在《联邦公报》。国防部表示，此举遵循了法院判决，但保留以其他或补充理由重新列入名单的权利。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 长鑫存储被列入“中国军事企业”名单是基于美国《1260H 条款》，该条款旨在限制与中国军方有关联的企业获取美国技术。此次移除反映了法院对国防部先前决定的司法审查结果，表明法律程序对技术企业的监管政策有直接影响。

**「影响」** 此次移除对长鑫存储的技术合作和业务运营可能产生积极影响，使其能够更自由地与美国企业进行技术交流。然而，该企业仍面临被重新列入名单的风险，这对其长期规划构成不确定性。

**「社区讨论」** 由于没有社区评论，无法提供相关讨论内容。

**标签**: `#U.S. Department of Defense`, `#Changxin Storage`, `#1260H Clause`, `#Military Technology`, `#Legal Impact`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年金融市场六张图表概述](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

2026 年，美国股市经历了波动，人工智能投资热潮与伊朗战争对能源的影响及美联储政策变化是关键事件。标准普尔 500 指数从 3 月低点上涨超过 20%，达到 7,818.93 的记录高点，但在 11 月出现回调。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年，投资者在关税不确定性、伊朗战争、利率上升和对人工智能热情变化中应对市场波动。科技股，尤其是 Nvidia，经历了起伏，而美联储在 9 月和 12 月连续加息。

**「影响」** 投资者对人工智能的投入和担忧影响了科技股表现，如 Nvidia 股价下跌，而 Anthropic 和其他芯片制造商则表现强劲。能源市场因伊朗战争而动荡，导致油价上涨。

**标签**: `#Market Volatility`, `#AI Investments`, `#Geopolitical Events`, `#Monetary Policy`, `#Energy Markets`

---

<a id="item-finance-news-2"></a>
### [特朗普称美联储是美国最危险的敌人，要求降低利率](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 5.0/10

美国总统特朗普批评美联储加息，称其为美国的‘最危险的敌人’，并要求降低利率以刺激经济。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储最近一次会议于 2026 年 12 月 9 日加息 25 个基点，将联邦基金利率提高到 4%–4.25%，而美国 11 月份的通胀率为 3.7%，远高于美联储的 2%目标。

**「影响」** 特朗普的言论可能会加剧市场对美联储政策的担忧，影响投资者对美国经济前景的预期。

**标签**: `#Federal Reserve`, `#Monetary Policy`, `#Inflation`, `#Political Commentary`, `#Economic Policy`

---