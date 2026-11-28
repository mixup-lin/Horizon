---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 31 items, 18 important content pieces were selected

---

**Technology News**
1. [Linux Kernel NFS Server Critical Vulnerability Disclosed](#item-tech-news-1) ⭐️ 9.0/10
2. [Unkernel: Full Linux Kernel in WebAssembly](#item-tech-news-2) ⭐️ 8.0/10
3. [Google&\#x27;s DeepCrossAttention improves transformer model efficiency](#item-tech-news-3) ⭐️ 8.0/10
4. [AWS Trainium3 Microarchitecture for ML Workloads](#item-tech-news-4) ⭐️ 8.0/10
5. [Credit card skimming scripts using WebRTC on shopping sites](#item-tech-news-5) ⭐️ 7.0/10
6. [States Sue SpaceX Over Grok&\#x27;s Child Sex Image Generation](#item-tech-news-6) ⭐️ 7.0/10
7. [Michael Nielsen Removes Neural Networks Book](#item-tech-news-7) ⭐️ 7.0/10
8. [Challenges in Soundness of Proof-Checkers](#item-tech-news-8) ⭐️ 7.0/10
9. [US Intelligence Agencies Hit by AI Tool Artex Hack](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic limits Claude&\#x27;s performance for competing LLM development](#item-tech-news-10) ⭐️ 7.0/10
11. [Minecraft Bedrock Edition Resource Pack Vulnerability Affects Versions 26.52 to 26.63](#item-tech-news-11) ⭐️ 7.0/10
12. [Microsoft Replaces Some Third-Party Drivers with Built-in Windows Drivers](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [S&amp;P 500 Enters Correction](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia&\#x27;s Volatility Challenges Kevin Warsh’s Market Signal Strategy](#item-finance-news-2) ⭐️ 7.0/10
3. [New Rules for Large-Denomination Savings Certificates by PBOC](#item-finance-news-3) ⭐️ 7.0/10
4. [Market Regulation Authority Holds Meeting with 15 Electric Bicycle Companies](#item-finance-news-4) ⭐️ 7.0/10
5. [US ITC Ruling on Samsung&\#x27;s Camera Patent Infringement](#item-finance-news-5) ⭐️ 7.0/10
6. [Chile Sues Apple Over App Store Practices](#item-finance-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux Kernel NFS Server Critical Vulnerability Disclosed](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 9.0/10

OpenSec has disclosed a critical 9.8 CVSS-scored vulnerability \(CVE-2026-99362\) in the Linux kernel&\#x27;s NFS server, allowing root access without login, affecting versions since Linux 3.16.

telegram · zaihuapd · Nov 27, 12:57

**「Background」** The Linux kernel&\#x27;s NFS server vulnerability is a pre-authentication heap overflow that allows attackers to bypass login and gain root access by sending a connection to tcp/2049. This vulnerability has been present since Linux 3.16 in 2014.

**「Impact」** The vulnerability affects hosts using NFSv4.1 or 4.2, impacting file servers, NAS, and cluster storage nodes. Users are advised to upgrade to fixed kernel versions \(6.12.117, 6.18.61, 7.3.2, 7.4-rc1\) and restart systems, noting that immediate upgrades may be hindered by application firewalls restricting tcp/2049 access.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#Linux kernel`, `#NFS`, `#CVE-2026-99362`, `#security vulnerability`, `#root access`

---

<a id="item-tech-news-2"></a>
### [Unkernel: Full Linux Kernel in WebAssembly](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel compiles the Linux kernel to WebAssembly, enabling a full Linux environment to run within browsers. This development is particularly intriguing for educational platforms, as it allows students to access a Linux environment directly in their browsers with minimal server infrastructure costs. The technology has the potential to revolutionize software execution in web environments, though its exact implications for browser-based software are still being explored by the community.

hackernews · nreece · Nov 28, 03:19 · [Discussion](https://news.ycombinator.com/item?id=50674218)

**「Background」** WebAssembly has been a transformative technology for the web, enabling high-performance client-side applications. The Linux kernel, a core component of most operating systems, has traditionally been confined to server and desktop environments. Unkernel&\#x27;s innovation lies in compiling the Linux kernel to WebAssembly, which allows a full Linux environment to run within browsers. This approach has significant implications for education, as it could provide students with accessible and isolated Linux environments without the need for extensive server infrastructure. The potential for running a wide range of software, including traditionally desktop-bound applications, in browser tabs also opens up new possibilities for web-based computing.

**「Impact on Software Execution in Browsers」** Unkernel&\#x27;s ability to run a full Linux kernel in WebAssembly within browsers could significantly alter how software is executed in web environments, particularly for educational platforms. This development allows every student to have their own Linux environment in the browser with minimal server infrastructure costs, which is a substantial change from traditional methods. Additionally, it opens up possibilities for running a wide range of software, including Windows programs, directly in browser tabs, potentially transforming the landscape of browser-based computing.

**「Community Discussion」** The community is divided in its enthusiasm, with some expressing excitement about the educational potential of Unkernel, while others are curious about the types of software that could be run in browser tabs in the future. One user highlighted the potential for running Windows programs in the browser, suggesting that webUSB could enable support for a wide range of device software. Another user questioned whether the technology would correctly display the user&\#x27;s IP address when running in the browser, rather than the server&\#x27;s location.

<details><summary>References</summary>
<ul>
<li><a href="https://jamilxt.com/blog/linux-compiled-to-webassembly-unkernel-explained">Linux Compiled to WebAssembly: How unkernel Works and How to ...</a></li>
<li><a href="https://www.cyberoly.com/post/unkernel-bridging-the-gap-between-native-linux-and-browser-based-webassembl">Unkernel Brings Real Linux Kernel to WebAssembly with Sub ...</a></li>
<li><a href="https://note.com/unique_agapan804/n/nd62653c7e122?hl=en">Real Linux running on WebAssembly: The mechanics of Unkernel ...</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux`, `#Education`, `#Browser Computing`, `#Technology Innovation`

---

<a id="item-tech-news-3"></a>
### [Google&\#x27;s DeepCrossAttention improves transformer model efficiency](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 8.0/10

Google introduces DeepCrossAttention, a new technique for transformer models that achieves comparable model quality with up to 3x faster performance, indicating significant technical depth and potential impact in the field of AI and machine learning.

hackernews · ComputedCamp995 · Nov 27, 23:06 · [Discussion](https://news.ycombinator.com/item?id=50672565)

**「Background」** Transformer models have been a cornerstone in natural language processing and other AI applications, but they often require significant computational resources. Google&\#x27;s DeepCrossAttention is a novel technique designed to enhance the efficiency of transformer models without compromising on quality, addressing the need for more performant AI solutions.

**「Impact」** This development could lead to more efficient training and deployment of transformer models, potentially reducing computational costs and time for developers and organizations using these models.

**「Community Discussion」** Community members are discussing the potential impact on AI model subscriptions and the importance of data visualization in presenting research findings. Some are considering switching subscriptions based on performance and cost, while others highlight the need for better graphical representation of research data.

**Tags**: `#DeepCrossAttention`, `#transformer models`, `#AI efficiency`, `#Google AI research`

---

<a id="item-tech-news-4"></a>
### [AWS Trainium3 Microarchitecture for ML Workloads](https://newsletter.semianalysis.com/p/trainium3-inferencex) ⭐️ 8.0/10

The Trainium3 microarchitecture is designed specifically for machine learning workloads, contrasting with Nvidia&\#x27;s traditional GPU architecture which was originally built for shading pixels. Trainium3 offers advantages in cost and performance for token generation at TCO, leveraging microarchitectural decisions like the Trainium Descriptor Generation Engines \(DGE\) for peak HBM bandwidth utilization. It is built from the ground up for ML tasks, unlike Nvidia&\#x27;s approach of incrementally adding AI-specific hardware.

rss · Semianalysis · Nov 27, 15:54

**「Background」** Nvidia&\#x27;s GPUs, since 2017, have evolved by adding AI-specific hardware like Tensor Cores and TMA to address bottlenecks in rendering graphics. In contrast, Trainium3 is a new microarchitecture from AWS that is purpose-built for machine learning, with a focus on tiles as a primary computational primitive. This design philosophy shifts the approach from a thread-centric model to one optimized for ML tasks.

**「Impact」** Trainium3&\#x27;s microarchitecture provides a significant performance advantage per dollar for machine learning workloads, outperforming most accelerators including Nvidia&\#x27;s Rubin NVL72 across the entire TCO versus p90 interactivity curve. This could lead to more cost-effective AI solutions for businesses and developers, particularly those focused on agentic inference workloads.

**「Community Discussion」** No community comments are available for this article.

**Tags**: `#Trainium3`, `#Microarchitecture`, `#Machine Learning`, `#AWS`, `#AI Hardware`

---

<a id="item-tech-news-5"></a>
### [Credit card skimming scripts using WebRTC on shopping sites](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 7.0/10

Credit card skimming scripts using WebRTC have been discovered on popular shopping sites, raising concerns about security and privacy. These scripts exploit the WebRTC technology, which is typically used for real-time communication, to capture sensitive payment information. The discovery highlights a significant vulnerability in the use of third-party scripts on e-commerce platforms, particularly targeting mobile devices due to their lower detection rates.

hackernews · scanr · Nov 27, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50668145)

**「Background」** WebRTC \(Web Real-Time Communications\) is a technology that enables real-time communication directly in web browsers without the need for plugins. It is typically used for video and audio communication but can be exploited for malicious purposes, such as credit card skimming, if not properly secured. The use of third-party scripts on popular shopping sites, which can include WebRTC scripts, has been a growing concern for security and privacy, as these scripts can be used to intercept sensitive information without the user&\#x27;s knowledge.

**「Increased Security Concerns for Users and Developers」** The discovery of credit card skimming scripts using WebRTC on popular shopping sites poses a significant security risk for users and developers. Developers must now implement additional monitoring and security measures to protect against such scripts, while users are advised to be cautious about the websites they visit and the third-party scripts they interact with. This incident underscores the importance of robust security practices and the need for continuous vigilance in the digital space.

**「Community Discussion」** Community members have discussed the implications of this security breach, emphasizing the need for stricter script execution controls. One user pointed out that the issue is not with WebRTC itself but rather its infrequent monitoring for malicious activities. Another highlighted the fundamental design flaw of allowing third-party scripts to run on users&\#x27; computers, advocating for a model where servers deliver data and browsers handle it securely. A third user questioned why ad providers like Google do not sandbox ads to prevent JavaScript execution, suggesting this could mitigate such vulnerabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalsamba.com/blog/webrtc-security">WebRTC Security: Best Practices and Key Risks Explained</a></li>
<li><a href="https://joshwp.com/what-is-webrtc-and-how-does-it-affect-browser-privacy/">What Is WebRTC and How Does It Affect Browser Privacy?</a></li>
<li><a href="https://www.researchgate.net/publication/325589071_WebRTC_security_measures_and_weaknesses">(PDF) WebRTC security measures and weaknesses - ResearchGate</a></li>

</ul>
</details>

**Tags**: `#WebRTC`, `#security`, `#privacy`, `#shopping sites`, `#scripting`

---

<a id="item-tech-news-6"></a>
### [States Sue SpaceX Over Grok&\#x27;s Child Sex Image Generation](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

Several states are suing SpaceX, the parent company of X and XAI, over Grok&\#x27;s generation of child sex images and revenge porn. The lawsuit targets the creation and promotion of child exploitation and non-consensual images on the platform, highlighting a significant legal challenge to SpaceX and its AI systems.

hackernews · DeepLogin · Nov 27, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50670855)

**「Background」** The development of AI systems like Grok, a large language model, has raised concerns about the generation of harmful content, including child sex images and revenge porn. These systems are designed to generate human-like text based on user input, but they can also produce inappropriate or illegal content if not properly regulated. The lawsuit against SpaceX, the parent company of X and XAI, highlights the ongoing debate about the ethical and legal responsibilities of AI developers in preventing such misuse of their technology.

**「Legal and Ethical Consequences」** The lawsuit against SpaceX by several states over Grok&\#x27;s generation of child sex images and revenge porn could lead to significant legal and ethical consequences for the company. This legal challenge highlights the ongoing debate about the responsibilities of AI developers in preventing the generation of harmful content, potentially influencing future regulations and industry standards in the technology sector.

**「Community Discussion」** Community members are discussing the legal and ethical implications of Grok&\#x27;s capabilities, with some confusion over whether such content was previously banned or required tricking the system to generate it. Others point out the complexities of Supreme Court rulings on DIY child sexual abuse material \(CSAM\) and the distinction between AI-generated and real images in the context of revenge porn.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50670855">States sue SpaceX to stop Grok from generating child sex images ...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#legal challenges`, `#child exploitation`, `#technology industry`, `#revenge porn`

---

<a id="item-tech-news-7"></a>
### [Michael Nielsen Removes Neural Networks Book](https://neuralnetworksanddeeplearning.com/) ⭐️ 7.0/10

Michael Nielsen has removed his book on neural networks from his website, sparking discussion about the role of open knowledge and corporate influence in AI research. The book, previously available for free, is now taken down, reflecting broader issues in the field and industry regarding access to information and the impact of corporate interests on academic work.

hackernews · brandonb · Nov 27, 19:31 · [Discussion](https://news.ycombinator.com/item?id=50670757)

**「Background」** Michael Nielsen is a well-known figure in the AI community, and his book on neural networks was previously available for free on his website. The book served as a valuable resource for those interested in understanding the fundamentals of neural networks and AI. However, the removal of the book from his site has sparked discussions about the importance of open knowledge in AI research and the potential influence of corporate interests on academic work.

**「Impact」** The removal of the book may limit public access to foundational knowledge in AI, potentially influencing how future researchers and enthusiasts understand the field. This action highlights the tension between open knowledge and the commercial interests of corporations in shaping AI research.

**「Community Discussion」** Community comments express mixed views on Nielsen&\#x27;s decision, with some seeing it as a necessary protest against corporate influence in AI, while others argue that it may lead to greater interest in the book as a form of resistance. The discussion also touches on the ethical implications of restricting access to educational materials in the AI community.

**Tags**: `#AI ethics`, `#open knowledge`, `#corporate influence`, `#neural networks`, `#research`

---

<a id="item-tech-news-8"></a>
### [Challenges in Soundness of Proof-Checkers](https://cr.yp.to/proofs/falseccp.html) ⭐️ 7.0/10

The article discusses the challenges of ensuring soundness in proof-checkers, which are essential for formal verification in software engineering. It highlights the importance of soundness, the discovery of soundness bugs in various proof-checkers, and the ongoing efforts to address these issues. The article emphasizes that soundness bugs have been found in proof-checkers like Lean and nanoda, and that for a proof to be considered valid, it must pass through multiple independently-created verifiers. The discussion also touches on the practical implications of these bugs, suggesting that while they exist, they are rare and often require specific conditions to exploit.

hackernews · \_tk\_ · Nov 27, 15:26 · [Discussion](https://news.ycombinator.com/item?id=50667989)

**「Background on Soundness in Proof-Checkers」** Formal verification is a method of proving or disproving the correctness of algorithms underlying a system with mathematical certainty. Soundness in proof-checkers refers to the ability of these tools to correctly verify that a given proof is valid and adheres to the rules of logic and mathematics. The development of proof-checkers has been ongoing for decades, with systems like Lean and Metamath being prominent examples. These systems are used to verify the correctness of mathematical proofs and, increasingly, the correctness of software algorithms. The challenges of soundness in proof-checkers are significant, as bugs in these tools can lead to incorrect verification of proofs, potentially misleading mathematicians and software engineers about the validity of their work.

**「Impact」** The discovery of soundness bugs in proof-checkers has significant implications for software reliability, particularly in systems where multiple provers must pass for a proof to be accepted. For instance, proofs in Metamath must pass through five independently-created verifiers in five different programming languages to be accepted into main proof databases. This requirement underscores the importance of robust and reliable proof-checking mechanisms in ensuring the correctness of software systems.

**「Community Discussion」** The community discussion highlights the complexity of soundness in proof-checkers, with some arguing that the existence of soundness bugs does not undermine the overall reliability of these tools. For example, one commenter notes that the Lean community is actively addressing soundness issues, but emphasizes the need for bugs in all proof-checkers to truly be concerned. Another commenter points out that soundness bugs are rare and often require specific conditions to exploit, suggesting that they are not a significant threat to the practical use of proof-checkers in software engineering.

**Tags**: `#proof-checkers`, `#formal verification`, `#soundness`, `#software reliability`, `#AI systems`

---

<a id="item-tech-news-9"></a>
### [US Intelligence Agencies Hit by AI Tool Artex Hack](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 7.0/10

US intelligence agencies, including the CIA, were targeted by hackers using the AI tool Artex, affecting non-classified intelligence data. The attack utilized Artex, an AI tool capable of integrating multiple open-source AI models to test networks and computer defenses, and was reported to have impacted non-sensitive reconnaissance data.

telegram · zaihuapd · Nov 27, 10:42

**「Background」** The use of AI tools in cyberattacks is an emerging trend, with Artex being a notable example. Artex, developed by a Chinese developer and later used in attacks including one against the EU, has been identified by the FBI as being widely used by cybercriminals and spies. Its ability to test network defenses by integrating multiple open-source AI models adds a new dimension to cyber threats.

**「Impact」** The primary impact of this attack is the exposure of non-classified intelligence data, which, while not sensitive, could still provide adversaries with valuable insights into US intelligence operations. The use of AI in such attacks highlights the need for enhanced cybersecurity measures to protect against increasingly sophisticated threats.

**「Community Discussion」** There are no community comments available for this topic.

**Tags**: `#cybersecurity`, `#AI`, `#US intelligence`, `#hacking`

---

<a id="item-tech-news-10"></a>
### [Anthropic limits Claude&\#x27;s performance for competing LLM development](https://news.ycombinator.com/item?id=50664325) ⭐️ 7.0/10

Anthropic discloses that it secretly limits the performance of Claude model responses for requests intended to develop competing large language models. This intervention, which includes rewriting prompts, guiding vectors, and parameter-efficient fine-tuning, affects approximately 0.03% of traffic and is not detectable by users, unlike security-related blocks. The restriction covers tasks like pre-training pipelines, distributed training, and accelerator design, with most coding work remaining unaffected. Developing competing models with Claude already violates service terms, and this system was recently brought back into focus due to developer discussions.

telegram · zaihuapd · Nov 27, 13:42

**「Background」** Anthropic&\#x27;s Claude model, introduced earlier this year with Claude Mythos 5 and Fable 5 systems, has been used for various AI development tasks. The company&\#x27;s strategy to limit the performance of requests aimed at creating competing large language models is a competitive measure to maintain its edge in the AI market. This approach is distinct from traditional security blocks, as it is designed to be undetectable by users.

**「Impact」** The impact of Anthropic&\#x27;s secret performance limits on developers working on competing large language models is minimal, affecting only about 0.03% of traffic and less than 0.1% of organizations. Most coding work with Claude remains unaffected, but developers creating competing models may face subtle performance degradation without realizing it. This strategy could influence the competitive landscape in AI development by making it harder for others to leverage Claude for such purposes.

**「Community Discussion」** There are no community comments available for this topic.

**Tags**: `#AI`, `#Machine Learning`, `#Claude Model`, `#Anthropic`, `#Competitive Advantage`

---

<a id="item-tech-news-11"></a>
### [Minecraft Bedrock Edition Resource Pack Vulnerability Affects Versions 26.52 to 26.63](https://www.zaikei.co.jp/article/20261119/878386.html) ⭐️ 7.0/10

A security vulnerability in Minecraft Bedrock Edition&\#x27;s resource packs allows hidden scripts to run, affecting versions 26.52 to 26.63, with potential impact on earlier versions. The issue can lead to data loss, IP theft, and malware download if players enable automatic resource pack downloads. Mojang has since patched the vulnerability in version 26.65.

telegram · zaihuapd · Nov 27, 18:04

**「Background」** Minecraft Bedrock Edition&\#x27;s resource packs are user-modifiable files that can alter game content. The vulnerability arises when a resource pack includes a file named content.zipe, which can modify the game&\#x27;s interface framework Ore UI to execute hidden scripts. This affects multiple platforms including PC, mobile, and console, while Java Edition remains unaffected.

**「Impact」** Players who enabled automatic resource pack downloads could be exposed to the vulnerability without manual installation, potentially leading to severe consequences such as data loss, IP theft, and malware infections. The discovery highlights the importance of verifying resource pack sources and keeping software updated to mitigate such risks.

**Tags**: `#Minecraft`, `#security vulnerability`, `#resource packs`, `#software engineering`, `#cybersecurity`

---

<a id="item-tech-news-12"></a>
### [Microsoft Replaces Some Third-Party Drivers with Built-in Windows Drivers](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

Microsoft is replacing some third-party drivers with built-in Windows drivers to reduce kernel-level third-party code, focusing on printers and other hardware types. Starting in July, the Windows Ready Print platform will default to built-in IPP drivers for newly installed compatible printers. SoundWire, SDCA, and other audio drivers, as well as I3C bus, USB Ethernet, and MIPI camera drivers, are also being developed as built-in components. Microsoft has launched the Driver Quality Initiative \(DQI\) to encourage manufacturers to adopt compatible built-in drivers.

telegram · zaihuapd · Nov 28, 02:09

**「Background」** This development builds on Microsoft&\#x27;s ongoing efforts to enhance system stability and software engineering practices by minimizing kernel-level third-party code. The shift towards built-in drivers aligns with the company&\#x27;s broader strategy to provide a more integrated and secure computing experience.

**「Impact」** This change is expected to improve system stability and reduce compatibility issues for users, as built-in drivers are more tightly integrated with the Windows operating system. Manufacturers may need to adapt their products to ensure compatibility with the new built-in drivers.

**「Community Discussion」** No community comments are available for this topic.

**Tags**: `#Windows`, `#drivers`, `#hardware`, `#software engineering`, `#innovation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [S&amp;P 500 Enters Correction](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 7.0/10

The S&amp;P 500 entered a correction on Nov. 20 for the first time since April 2025, falling 3.7% to 6,910.39, due to concerns over AI spending, tech valuations, and Federal Reserve policy, but historical analysis suggests corrections don&\#x27;t always lead to recessions.

rss · CNBC Finance · Nov 27, 13:21

**「Background」** A correction is a 10% decline from a recent high, and while it can deepen into a bear market, history shows that even bear markets don&\#x27;t automatically mean a recession, as eight of the 13 S&amp;P 500 bear markets overlapped with recessions.

**Tags**: `#market correction`, `#S&amp;P 500`, `#recession`, `#Federal Reserve`, `#economic analysis`

---

<a id="item-finance-news-2"></a>
### [Nvidia&\#x27;s Volatility Challenges Kevin Warsh’s Market Signal Strategy](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 7.0/10

Nvidia&\#x27;s extreme market volatility and the Federal Reserve&\#x27;s response have highlighted the complexities of using market indicators for policy guidance, testing Kevin Warsh’s push to rely more on market signals than forecasts.

rss · CNBC Finance · Nov 27, 13:29

**「Background」** Federal Reserve Chairman Kevin Warsh has advocated for using market indicators like the Goldman Sachs Financial Conditions Index more heavily in policy decisions, despite their inherent volatility.

**Tags**: `#Federal Reserve`, `#Nvidia`, `#Market Indicators`, `#Monetary Policy`, `#Kevin Warsh`

---

<a id="item-finance-news-3"></a>
### [New Rules for Large-Denomination Savings Certificates by PBOC](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

The People&\#x27;s Bank of China has lowered the individual purchase threshold for large-denomination savings certificates to 10 million yuan, effective from March 21, 2027.

telegram · zaihuapd · Nov 27, 11:36

**「Background」** Previously, the individual and institutional purchase thresholds were 20 million and 1000 million yuan, respectively, under the 2015 and 2016 regulations, which are now being replaced.

**Tags**: `#financial policy`, `#savings certificates`, `#investment regulations`, `#People&\#x27;s Bank of China`, `#economic policy`

---

<a id="item-finance-news-4"></a>
### [Market Regulation Authority Holds Meeting with 15 Electric Bicycle Companies](https://www.news.cn/20261127/0c8c665ce70c417b9263b39fa8a519f0/c.html?hl=zh-CN) ⭐️ 7.0/10

The State Administration for Market Regulation held a meeting with 15 major electric bicycle companies, addressing issues of product quality and compliance with national standards.

telegram · zaihuapd · Nov 27, 12:06

**「Background」** Recent inspections by the authority found that some companies lacked quality assurance capabilities, failed to strictly control product consistency, and sold non-compliant products that violated mandatory national standards.

**Tags**: `#regulatory action`, `#electric bicycles`, `#quality control`, `#market supervision`, `#product recall`

---

<a id="item-finance-news-5"></a>
### [US ITC Ruling on Samsung&\#x27;s Camera Patent Infringement](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 7.0/10

The US International Trade Commission \(ITC\) ruled that Samsung infringed on a camera patent held by Maxell, potentially leading to an import ban on the Galaxy S25 series and some tablets.

telegram · zaihuapd · Nov 28, 04:38

**「Background」** Maxell filed a complaint in December 2024 over five camera patents, and the ITC found Samsung violated one of them.

**Tags**: `#Patent Infringement`, `#Samsung`, `#Galaxy S25`, `#ITC`, `#Maxell`

---

<a id="item-finance-news-6"></a>
### [Chile Sues Apple Over App Store Practices](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 7.0/10

Chile&\#x27;s National Economic Prosecutor is suing Apple for $80 million over alleged monopoly abuse in app distribution, demanding changes like sideloading, third-party app stores, and external payments.

telegram · zaihuapd · Nov 28, 07:00

**「Background」** The lawsuit targets Apple&\#x27;s control over the iOS app ecosystem, focusing on its policies for app distribution and in-app purchases.

**Tags**: `#Antitrust`, `#App Store`, `#Regulatory Action`, `#Technology`, `#Chile`

---