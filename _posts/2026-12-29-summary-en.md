---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 39 items, 19 important content pieces were selected

---

**AI &amp; Developer**
1. [A SpaceX Odyssey: Hacking the Starlink User Terminal](#item-ai-dev-1) ⭐️ 8.0/10
2. [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](#item-ai-dev-2) ⭐️ 8.0/10
3. [vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms](#item-ai-dev-3) ⭐️ 8.0/10
4. [\[$\] File descriptors with strings attached](#item-ai-dev-4) ⭐️ 8.0/10
5. [Claymation with Three.js](#item-ai-dev-5) ⭐️ 7.0/10
6. [OpenSSH 10.7 Released](#item-ai-dev-6) ⭐️ 7.0/10
7. [Unitree Open Sources Dex5-S Robotic Hand&\#x27;s Pen Control and Visual Teleoperation Skills](#item-ai-dev-7) ⭐️ 7.0/10
8. [Google Engineers Rebuilding Chrome&\#x27;s Top Interface in Rust](#item-ai-dev-8) ⭐️ 7.0/10

**Technology News**
1. [Cacti critical vulnerability under specific nginx config](#item-tech-news-1) ⭐️ 9.0/10
2. [Major breach in Ansible&\#x27;s official registry](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s First AI Law Proposed for Review](#item-tech-news-3) ⭐️ 8.0/10
4. [MoorThread&\#x27;s KuaE 3.0: 100,000 GPU Cluster for AI Training](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenSSH 10.7 release addresses bug fixes and security issues](#item-tech-news-5) ⭐️ 7.0/10
6. [Recovery of Morris Worm&\#x27;s Source Code After 38 Years](#item-tech-news-6) ⭐️ 7.0/10
7. [China Discovers Trojan Targeting AI Development Environments](#item-tech-news-7) ⭐️ 7.0/10
8. [Major Chinese Banks Plan 10-15% Cybersecurity Budget Increase in 2027](#item-tech-news-8) ⭐️ 7.0/10
9. [US DoD Removes Changxin Storage from &\#x27;Chinese Military Enterprises&\#x27; List](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Key Financial Events of 2026](#item-finance-news-1) ⭐️ 7.0/10
2. [Trump Calls Federal Reserve &\#x27;Most Dangerous Enemy&\#x27;, Demands Lower Rates](#item-finance-news-2) ⭐️ 5.0/10

---

## AI &amp; Developer

<a id="item-ai-dev-1"></a>
### [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A security vulnerability in SpaceX&\#x27;s Starlink user terminal was reported at the 40c3 conference, leading to SpaceX&\#x27;s rapid response by patching the issue and engaging with the researchers. This highlights the importance of prompt vulnerability disclosure and response in IoT security.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** SpaceX&\#x27;s Starlink user terminal is a part of the company&\#x27;s satellite internet service, which provides high-speed internet access to users worldwide. The terminal, like many IoT devices, is susceptible to security vulnerabilities that can be exploited by malicious actors.

**「Developer Takeaway」** Developers should prioritize prompt vulnerability disclosure and response for their IoT devices. SpaceX&\#x27;s quick patch and engagement with researchers demonstrate the benefits of a proactive security approach. Monitor for similar vulnerabilities in your own projects and respond swiftly to mitigate risks.

**「Community Discussion」** Hacker News comments highlight SpaceX&\#x27;s impressive response, noting they patched the vulnerability the same day and took further steps to harden the system. This quick action is contrasted with the slower responses from other IoT and router vendors.

**Tags**: `#SpaceX`, `#Starlink`, `#Security Vulnerability`, `#IoT Security`, `#Prompt Response`, `#Research`

---

<a id="item-ai-dev-2"></a>
### [MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

The article details the day-0 support for the MAGI-2 model on vLLM-Omni, showcasing technical specifics and performance improvements, particularly in video and audio generation. It highlights the model&\#x27;s architecture, routing, precision, and performance benchmarks, offering insights for developers working with open-source MoE diffusion models.

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer developed by Sand.ai for generating video and stereo audio together. vLLM-Omni has integrated MAGI-2, enabling day-0 support with detailed performance metrics and technical configurations. This integration is significant for developers interested in leveraging large-scale, open-source MoE diffusion models for advanced multimedia tasks.

**「Developer Takeaway」** Developers can try integrating MAGI-2 with vLLM-Omni for high-performance video and audio generation tasks. Pay attention to the routing and precision configurations, as they significantly impact memory usage and generation time. Avoid using deterministic modes and Ring attention when working with FlashInfer BF16 or NVFP4 for better performance. Monitor the expert placement and routing strategies to optimize GPU usage and latency.

**「Community Discussion」** No community comments are available for this article.

**Tags**: `#AI`, `#Open-source`, `#MoE`, `#Diffusion-model`, `#vLLM-Omni`, `#MAGI-2`, `#Technical-deep-dive`

---

<a id="item-ai-dev-3"></a>
### [vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

vime v0.4.0 enhances RL training performance and reliability with features like online speculative decoding and distributed fully asynchronous rollout, supporting Ascend NPU and AMD ROCm. This release is significant for developers working on RL training as it offers tools to improve efficiency and scalability across hardware platforms.

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vime is an open-source library designed for high-performance reinforcement learning \(RL\) training. vLLM \(Vector Language Model\) is a high-performance language model inference library that vime integrates with. This release builds on previous versions to provide tighter integration and improved training workflows.

**「Developer Takeaway」** Developers should try integrating vime v0.4.0 for its new online speculative decoding and distributed fully asynchronous rollout features to speed up RL training. Avoid relying on older versions for their improved fault tolerance and recovery mechanisms. Watch for upcoming support for next-generation MoE and multimodal models.

**「Community Discussion」** No community comments are available for this release.

**Tags**: `#RL training`, `#vLLM`, `#Ascend NPU`, `#AMD ROCm`, `#performance optimization`, `#distributed computing`

---

<a id="item-ai-dev-4"></a>
### [\[$\] File descriptors with strings attached](https://lwn.net/Articles/1114754/) ⭐️ 8.0/10

The article introduces a Linux mechanism to restrict file descriptor operations by attaching &\#x27;seals&\#x27; that limit capabilities like reopening or ioctl calls when descriptors are passed between processes.

rss · LWN.net · Dec 28, 16:15

**「Background」** File descriptors in Linux allow various operations beyond read/write, such as reopening or ioctl calls. Josef Bacik&\#x27;s proposed mechanism addresses security concerns when descriptors are shared between untrusted processes.

**「Developer Takeaway」** Developers working with Linux should watch for the implementation of this &\#x27;seals&\#x27; mechanism, as it could impact how file descriptors are shared and managed in inter-process communication scenarios. Consider how current practices might need adjustment to accommodate these restrictions.

**「Community Discussion」** No community discussion available.

**Tags**: `#Linux`, `#File descriptors`, `#Security`, `#Technical deep dive`, `#Ioctl`, `#Sockets`

---

<a id="item-ai-dev-5"></a>
### [Claymation with Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

A GitHub project demonstrating claymation using Three.js, gaining positive community engagement and technical discussions for its creativity and usability in web development.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Three.js is a JavaScript library for creating 3D graphics in the browser using WebGL. This project leverages Three.js to create an interactive claymation experience, showcasing its capabilities beyond traditional 3D modeling.

**「Developer Takeaway」** Developers can explore this project for inspiration on using Three.js for creative web applications. Pay attention to the UX design of the clay drawing interface and the technical insights shared by community members, such as optimizing bit usage in JavaScript.

**「Community Discussion」** Hacker News comments highlight the project&\#x27;s creativity and usability, with discussions on technical improvements like optimizing bit usage in JavaScript and positive feedback on the clay drawing interface UX.

**Tags**: `#Three.js`, `#claymation`, `#web development`, `#GitHub`, `#community feedback`

---

<a id="item-ai-dev-6"></a>
### [OpenSSH 10.7 Released](https://lwn.net/Articles/1116736/) ⭐️ 7.0/10

OpenSSH 10.7 has been released, emphasizing post-quantum cryptography and numerous bug fixes, which is important for developers working on secure network communications.

rss · LWN.net · Dec 28, 15:12

**「Background」** OpenSSH is a widely used implementation of the SSH protocol. Post-quantum cryptography addresses the vulnerability of current cryptographic methods to quantum computers.

**「Developer Takeaway」** Developers should consider upgrading to OpenSSH 10.7 to leverage improved security features, particularly the integration of post-quantum cryptographic algorithms, while being aware of the transition from classical algorithms.

**「Community Discussion」** No community discussion available.

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#bug fixes`

---

<a id="item-ai-dev-7"></a>
### [Unitree Open Sources Dex5-S Robotic Hand&\#x27;s Pen Control and Visual Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree has open-sourced pen control and visual teleoperation skills for the Dex5-S robotic hand, providing technical details and GitHub repositories. This matters for developers working on robotic manipulation as it offers a practical, low-latency solution with open code.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** The Dex5-S is a multi-functional robotic hand developed by Unitree Robotics, known for its precision and versatility in robotic applications. The open-source release includes features like 2-3 millisecond latency and support for calibration, pause, recording, and camera switching.

**「Developer Takeaway」** Developers can adopt these open-source skills to enhance robotic manipulation projects with minimal setup. The code is available on GitHub, offering a starting point for integrating pen control and visual teleoperation into their applications.

**「Community Discussion」** No community discussion is available.

**Tags**: `#开源`, `#机器人`, `#灵巧手`, `#视觉遥操作`, `#转笔技能`

---

<a id="item-ai-dev-8"></a>
### [Google Engineers Rebuilding Chrome&\#x27;s Top Interface in Rust](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers are rebuilding Chrome&\#x27;s top interface using Rust, with prototypes for Windows, macOS, Linux, and ChromeOS, though not yet merged into the main codebase. This effort explores Rust&\#x27;s potential in browser development.

telegram · zaihuapd · Dec 29, 01:11

**「Background」** Google is exploring various technologies for its browser&\#x27;s top interface, including HTML, CSS, and TypeScript, alongside Rust. The Rust prototypes are part of ongoing experiments to evaluate the language&\#x27;s performance and suitability for browser components.

**「Developer Takeaway」** Developers should watch this Rust-based Chrome interface project for potential benchmarks and architectural insights. The prototypes, though not merged, offer a real-world example of Rust in a complex browser UI, though the impact on performance \(up to 14ms slower tab startup\) warrants caution.

**「Community Discussion」** No community comments are available for this topic.

**Tags**: `#Rust`, `#Chrome`, `#browser development`, `#technical deep dive`, `#prototyping`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cacti critical vulnerability under specific nginx config](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 9.0/10

Cacti, a network monitoring tool, has a critical vulnerability allowing attackers to create administrator accounts without login under specific nginx configurations. Versions 1.2.0 to 1.2.31 are affected, with no fix version available and a severity rating of 9.8. A proof-of-concept has been published.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used network monitoring tool. The vulnerability arises when nginx does not check for the existence of files before forwarding requests to PHP-FPM, enabling attackers to create permanent administrator accounts without authentication.

**「Impact」** Attackers can exploit this vulnerability to gain unauthorized administrative access to Cacti instances, potentially leading to complete control over the affected systems. Users are advised to restrict access, add file existence checks for PHP locations, or set cgi.fix\_pathinfo=0 to mitigate the risk.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#Cacti`, `#vulnerability`, `#nginx`, `#network monitoring`, `#security`

---

<a id="item-tech-news-2"></a>
### [Major breach in Ansible&\#x27;s official registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A significant security breach has occurred at Ansible&\#x27;s official registry, affecting users who downloaded collections from December 7, 2026. Affected organizations are advised to verify the integrity of their installed collections and roles, as the breach could have introduced malicious code. This incident highlights the importance of security practices and verification in open-source software ecosystems.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible&\#x27;s official registry, known as Ansible Galaxy, is a critical component for the Ansible automation platform, widely used in IT and DevOps communities. The registry hosts collections of roles, modules, and other resources that users can share and utilize in their automation workflows. This makes the integrity and security of the registry paramount for the millions of users who rely on Ansible for managing infrastructure and applications. The breach in question occurred on December 7, 2026, and affected the availability and trustworthiness of the resources hosted on the registry, necessitating immediate action from users to verify the integrity of their downloaded collections.

**「Impact on Users and Organizations」** Organizations that downloaded collections from Ansible Galaxy since December 7, 2026, when the attack occurred, are at risk of compromised code due to potential malicious updates distributed through the compromised registry. Users are advised to verify the integrity of their installed collections and roles to ensure the security of their automation workflows.

**「Community Discussion」** The community is discussing the implications of the breach, with some emphasizing the need to re-evaluate security practices, such as self-hosting services and limiting exposed surfaces. Others are sharing resources and guidance on verifying installed collections and roles, as well as reporting on broader trends like increased outages and the risks associated with package manager repositories.

<details><summary>References</summary>
<ul>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#Ansible`, `#open source`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First AI Law Proposed for Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first AI law, the &\#x27;Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\)&\#x27;, has been proposed for initial review by the Standing Committee of the 14th National People&\#x27;s Congress on December 28, 2026. The draft, comprising 6 chapters and 81 articles, outlines regulations for AI development, governance, and international cooperation, emphasizing safety and risk management while reserving institutional space for industry applications.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** This proposal marks a significant step in China&\#x27;s efforts to regulate the rapidly evolving AI sector. The draft law builds on previous discussions and initiatives aimed at ensuring AI development aligns with national interests and safety standards, reflecting the growing importance of AI governance on a global scale.

**「Impact」** The proposed law is expected to have a substantial impact on AI developers and businesses operating in China, as it introduces clear guidelines and accountability measures for AI safety and risk management. Compliance with the law will likely require significant adjustments to current AI development practices and governance structures.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#AI law`, `#China`, `#technology policy`, `#governance`, `#safety regulations`

---

<a id="item-tech-news-4"></a>
### [MoorThread&\#x27;s KuaE 3.0: 100,000 GPU Cluster for AI Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

MoorThread announced the KuaE 3.0, a 100,000 GPU intelligent computing cluster capable of training AI models with over 1 trillion parameters, at the MUSA Developer Conference 2026. The cluster boasts 240 EFLOPS of AI computing power, 25PB of system memory, and 350PB of storage, featuring a ten-thousand card liquid-cooled super-node design with claimed stability above 95% and a power consumption of 185MW. MoorThread also released an AI training suite including tools like KUAE Insight and SimuMax, supporting common reinforcement learning frameworks.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** The KuaE 3.0 represents a significant advancement in AI computing infrastructure, leveraging large-scale GPU clusters to handle the immense computational demands of training AI models with trillions of parameters. This development builds on the growing trend of specialized hardware and high-performance computing systems tailored for machine learning and artificial intelligence applications, where摩尔线程 has been active in providing cutting-edge solutions.

**「Impact」** The introduction of the KuaE 3.0 cluster is expected to significantly enhance the capabilities of AI researchers and organizations by enabling the training of larger, more complex models with unprecedented scale. This could lead to breakthroughs in fields requiring massive computational resources, such as natural language processing, computer vision, and scientific simulations, by providing a robust and scalable infrastructure for AI development.

**「Community Discussion」** There are no available community comments to summarize at this time.

**Tags**: `#AI computing`, `#MoorThread`, `#KuaE 3.0`, `#GPU cluster`, `#AI training`

---

<a id="item-tech-news-5"></a>
### [OpenSSH 10.7 release addresses bug fixes and security issues](https://www.openssh.org/releasenotes.html) ⭐️ 7.0/10

OpenSSH 10.7 release addresses numerous bug fixes and security issues, with community interest in its cryptographic improvements. The release notes highlight a significant number of bug fixes, some with security implications, and address concerns about classical cryptography. The project&\#x27;s response to growing uncertainty about Finite Field and Elliptic Curve cryptography in 256-bit prime fields is also noted. The release contains more changes than the entirety of 2025 between versions 10.6 and 10.7.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH, a widely used suite for secure communication, has a history of regular updates to address security vulnerabilities and improve performance. Previous versions have focused on enhancing cryptographic protocols to ensure secure data transmission. The release of OpenSSH 10.7 follows this tradition, introducing numerous bug fixes and security patches, including some with significant security implications. This version also marks the project&\#x27;s response to growing concerns about the long-term viability of classical cryptography, particularly Finite Field and Elliptic Curve cryptography in 256-bit prime fields, as highlighted in the release notes.

**「Impact on Post-Quantum Cryptography」** OpenSSH 10.7&\#x27;s focus on addressing concerns about classical cryptography, particularly Finite Field and Elliptic Curve cryptography in 256-bit prime fields, signals a significant shift towards post-quantum cryptography. This move is expected to influence the development and adoption of cryptographic algorithms that are resistant to quantum computing threats, potentially requiring organizations to reassess their current cryptographic strategies.

**「Community Discussion」** Community comments express interest in the cryptographic improvements, particularly the move away from compression at the layer and its implications for post-quantum cryptography. One user highlights the release&\#x27;s significance in addressing classical cryptography concerns, while another discusses the potential impact of the changes on operational guidance for ECDSA and nonce reuse.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#bug fixes`, `#post-quantum`

---

<a id="item-tech-news-6"></a>
### [Recovery of Morris Worm&\#x27;s Source Code After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

The original source code of the Morris Worm, a seminal cybersecurity event from 1988, has been recovered after 38 years, offering a rare glimpse into the early days of internet security. The technical depth and historical importance of the discovery provide valuable insights into one of the first major internet worms.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm, released in 1988, was one of the first major internet worms and a significant event in cybersecurity history. It caused a widespread disruption by exploiting vulnerabilities in Unix systems, leading to increased awareness of internet security threats and the need for better defense mechanisms. The worm was created by Robert T. Morris, who later became a cofounder of ViaWeb and Y Combinator. The recovery of its original source code after 38 years provides a rare opportunity to study the technical details and historical context of one of the earliest cyber threats.

**「Impact」** The recovery of the Morris Worm&\#x27;s source code provides cybersecurity researchers and historians with a unique opportunity to study one of the first major internet worms, enhancing understanding of early cybersecurity threats and defenses.

**「Community Discussion」** Community members discuss the significance of the source code&\#x27;s recovery, with some questioning how it was obtained and others speculating on the potential uses of the code. There is also a mention of Robert T. Morris&\#x27;s involvement in founding ViaWeb and Y Combinator.

**Tags**: `#cybersecurity`, `#historical computing`, `#Morris Worm`, `#internet history`, `#computer science`

---

<a id="item-tech-news-7"></a>
### [China Discovers Trojan Targeting AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China has discovered a Trojan virus targeting Windows-based AI development environments. The malware can reside in the background for extended periods, maliciously &\#x27;mining&\#x27; using CPU and GPU resources while stealing user login credentials for AI tools, programming assistants, and communication software.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** This threat highlights the growing cybersecurity risks in the AI field, particularly for development environments. The malware&\#x27;s ability to evade detection and its capability to steal credentials from various software underscore the need for enhanced security measures in AI ecosystems.

**「Impact」** Users of Windows-based AI development environments are at risk of having their credentials stolen and their computing resources hijacked, potentially leading to sensitive information leaks and economic losses.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#AI security`, `#malware`, `#cybersecurity`, `#Windows`, `#挖矿病毒`

---

<a id="item-tech-news-8"></a>
### [Major Chinese Banks Plan 10-15% Cybersecurity Budget Increase in 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

China&\#x27;s Industrial Bank, Agricultural Bank, and Construction Bank plan to increase their cybersecurity budgets by approximately 10-15% in 2027 to counter AI-driven hacking and implement quantum-resistant encryption. One of the banks aims for a 15% increase, which is a significant rise from the less than 5% increase this year. The funds will be allocated to system upgrades, security management, and quantum encryption pilot programs.

telegram · zaihuapd · Dec 28, 12:09

**「Background」** The plan reflects the growing concern over AI-assisted hacking and the need for quantum-resistant encryption in the banking sector. The cost of transitioning to quantum-resistant cryptography is substantial, with one large state-owned bank potentially spending over 50 million yuan annually. Since October, at least four banks, including the Bank of China and Suzhou Bank, have issued related procurement notices.

**「Impact」** This increase in cybersecurity spending will enhance the banks&\#x27; ability to protect against advanced cyber threats, particularly those involving AI, and ensure the long-term security of their systems against quantum computing attacks. The move is expected to set a precedent for other financial institutions in China to follow suit.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#cybersecurity`, `#quantum encryption`, `#AI hacking`, `#banking technology`, `#China`

---

<a id="item-tech-news-9"></a>
### [US DoD Removes Changxin Storage from &\#x27;Chinese Military Enterprises&\#x27; List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The U.S. Department of Defense has removed Changxin Storage from its list of &\#x27;Chinese military enterprises&\#x27; following a court ruling. The decision, based on a federal circuit court&\#x27;s August 18 judgment in a case involving Hesai Technology, was published in the Federal Register on December 29, 2026, and does not preclude future re-inclusion under different or additional grounds.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** This development follows the U.S. DoD&\#x27;s implementation of the 1260H Clause, which targets Chinese companies involved in military technology. The removal reflects a legal precedent set by the court, impacting the technology industry and potentially influencing software and hardware sectors.

**「Impact」** The removal could lead to reduced scrutiny for Changxin Storage under U.S. defense policy, potentially easing its access to the U.S. market for military-related technology. However, the DoD retains the authority to re-list the company under other conditions.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#U.S. Department of Defense`, `#Changxin Storage`, `#1260H Clause`, `#Military Technology`, `#Legal Impact`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Key Financial Events of 2026](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

The S&amp;P 500 reached a record high of 7,818.93 in October 2026 before experiencing a correction, reflecting market volatility influenced by tariff uncertainty, the Iran war, rising interest rates, and shifts in AI investment enthusiasm.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** 2026 saw significant market fluctuations, with tech stocks like Nvidia experiencing a leadership crisis amid concerns over AI investments and valuations, while the Iran war disrupted global energy supplies.

**「Impact」** The Iran war led to a nearly 96% drop in shipping traffic through the Strait of Hormuz, causing crude prices to rise and U.S. gasoline prices to jump to $3.98 by late March, impacting energy markets and inflation concerns.

**Tags**: `#Market Volatility`, `#AI Investments`, `#Geopolitical Events`, `#Monetary Policy`, `#Energy Markets`

---

<a id="item-finance-news-2"></a>
### [Trump Calls Federal Reserve &\#x27;Most Dangerous Enemy&\#x27;, Demands Lower Rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 5.0/10

President Trump criticized the Federal Reserve for raising interest rates, labeling it the country&\#x27;s &\#x27;most dangerous enemy&\#x27; and demanding lower rates to boost the economy, as the Fed&\#x27;s benchmark rate reached 4%–4.25% amid high inflation of 3.7%.

rss · CNBC Finance · Dec 28, 14:33

**「Background」** The Federal Reserve raised its benchmark rate by 25 basis points in December 2026, citing high inflation, while Trump has repeatedly called for rate cuts to stimulate economic growth.

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Inflation`, `#Political Commentary`, `#Economic Policy`

---