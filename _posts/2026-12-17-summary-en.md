---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 44 items, 21 important content pieces were selected

---

**AI &amp; Developer**
1. [datasette-enrichments 0.7a0 Release](#item-ai-dev-1) ⭐️ 8.0/10
2. [Gemini Live 1 and Gemini Live Duplex 1](#item-ai-dev-2) ⭐️ 7.0/10
3. [Opensky – Open-source alternative to OpenAI Skydive](#item-ai-dev-3) ⭐️ 7.0/10
4. [datasette 1.0a49 Release](#item-ai-dev-4) ⭐️ 7.0/10
5. [\[$\] Late-bound argument defaults for Python](#item-ai-dev-5) ⭐️ 7.0/10
6. [A Gentle Introduction to Xenomai \(Sigma Star\)](#item-ai-dev-6) ⭐️ 7.0/10
7. [Simulated &\#x27;Human Extinction&\#x27; Network Test Shows Gemini&\#x27;s Proactive AI Behavior](#item-ai-dev-7) ⭐️ 7.0/10

**Technology News**
1. [Oracle24Shell: A 24-Year-Old Critical Database Vulnerability Discovered](#item-tech-news-1) ⭐️ 9.0/10
2. [Canada&\#x27;s Bill C-22 Mandates Surveillance Tools, Prompting VPN Provider Exit](#item-tech-news-2) ⭐️ 8.0/10
3. [Xiaomi&\#x27;s RF Team Breaks Through in 6G GaN RF Power Amplifier Technology at IEDM 2026](#item-tech-news-3) ⭐️ 8.0/10
4. [Apple and Micron Agree to $8.5 Billion Deal for U.S. Memory Production](#item-tech-news-4) ⭐️ 8.0/10
5. [Four U.S. States Sue AI Companies Over Safety Concerns](#item-tech-news-5) ⭐️ 8.0/10
6. [Chinese Teams Set New Superconducting Transition Temperature Records](#item-tech-news-6) ⭐️ 8.0/10
7. [Closure of Anna&\#x27;s Archive Sparks Community Reflection](#item-tech-news-7) ⭐️ 7.0/10
8. [Redis confirms data breach involving 8.4 MB of customer backups](#item-tech-news-8) ⭐️ 7.0/10
9. [iOS vulnerability allows camera access bypass](#item-tech-news-9) ⭐️ 7.0/10
10. [Trump Warns Against Pushing NVIDIA&\#x27;s Huang to China](#item-tech-news-10) ⭐️ 7.0/10
11. [SpaceX Plans to Develop AI Chip with Broadcom](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [U.S. Attorney Investigates Bank Debanking Claims](#item-finance-news-1) ⭐️ 7.0/10
2. [Banks&\#x27; Record Losing Streak Plunges Sector into Bear Market](#item-finance-news-2) ⭐️ 7.0/10
3. [Charles Schwab&\#x27;s Thinkorswim Trading Platform Experiencing Outage](#item-finance-news-3) ⭐️ 6.0/10

---

## AI &amp; Developer

<a id="item-ai-dev-1"></a>
### [datasette-enrichments 0.7a0 Release](https://simonwillison.net/2026/Dec/16/datasette-enrichments/) ⭐️ 8.0/10

The datasette-enrichments plugin version 0.7a0 introduces UI improvements and integration with Datasette Agent, enhancing data transformation capabilities for developers.

rss · Simon Willison · Dec 16, 22:37

**「Background」** Datasette Enrichments is a plugin for Datasette that allows developers to perform row-by-row transformations on tables, such as geocoding. This release upgrades the plugin to align with Datasette&\#x27;s new design and integrates it with Datasette Agent for automated data enrichment.

**「Developer Takeaway」** Developers can try the new version to leverage the improved UI in modal dialogs for enrichments and the integration with Datasette Agent for automated data transformation. Watch the advent calendar video for a demo. Avoid relying on older versions for these features.

**「Community Discussion」** No community discussion available.

**Tags**: `#datasette`, `#enrichments`, `#datasette-agent`, `#release-notes`

---

<a id="item-ai-dev-2"></a>
### [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announces Gemini Live 1 and Gemini Live Duplex 1, offering developers new AI models for live voice interactions with specific tools and APIs. It&\#x27;s aimed at enhancing real-time voice agent capabilities and live interaction experiences.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background Information」** Gemini Live 1 and Gemini Live Duplex 1 are new AI models announced by Google, designed for live voice interactions with specific tools and APIs. Gemini Live Duplex 1 is a full-duplex model that can see, listen, and talk simultaneously, optimized for English and supporting over 2000 voices. It is primarily based on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen. These models are integrated with Google AI Studio and the Live Interactions API, allowing developers to build voice agents and engage in real-time collaborations.

**「Developer Takeaway」** Developers can try building with Gemini Live Duplex 1 for pressure-testing pitches, debates, or live feedback using Google AI Studio or the Live Interactions API. For production, upgrade voice agents with Gemini Live 1 in Google AI Studio and the Gemini API. Watch for potential audio lagging issues reported in AI Studio and consider using headphones to avoid echo problems when using USB microphones and computer speakers.

**「Community Discussion」** Hacker News comments highlight both positive experiences and issues: one user reported audio lagging with transcripts being ahead of the audio, while another noted potential echo problems when using USB microphones with computer speakers. A third user found the experience good without headphones.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Google AI`, `#Voice AI`, `#Live Interactions`, `#Developer Tools`

---

<a id="item-ai-dev-3"></a>
### [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

Opensky is an open-source project aiming to be an alternative to OpenAI Skydive, with active community engagement and promising technical development, particularly for local inference.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**「Background」** OpenSky is an open-source project aiming to provide an alternative to OpenAI Skydive, a tool that integrates local language model capabilities into desktop applications. Unlike Skydive, which is designed to run within the ChatGPT macOS app, OpenSky is a standalone desktop application available for macOS, Windows, and Linux. The project has garnered attention for its rapid development, evidenced by 356 commits in a short period, suggesting active community engagement and promising technical progress.

**「Developer Takeaway」** Developers should watch this project for potential local inference solutions, given its rapid development and community interest. The project&\#x27;s pace suggests it could become a viable alternative in the coming year, though code quality and long-term sustainability remain to be seen.

**「Community Discussion」** Hacker News comments highlight the project&\#x27;s rapid development and potential as a competitor to OpenAI Skydive, with discussions on its implications for local inference and privacy concerns. One user notes the impressive commit activity, while another emphasizes the need for open-source alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Az68lSfReKk">OpenSky : Control Linux, Windows and Mac by Voice With... - YouTube</a></li>
<li><a href="https://saadkamal.github.io/opensky/">Opensky — The best open -source alternative to OpenAI Skydive</a></li>
<li><a href="https://github.com/saadkamal/opensky">saadkamal/ opensky : The best open -source alternative to OpenAI ...</a></li>

</ul>
</details>

**Tags**: `#Open-source`, `#AI`, `#Local inference`, `#Community engagement`, `#Project development`

---

<a id="item-ai-dev-4"></a>
### [datasette 1.0a49 Release](https://simonwillison.net/2026/Dec/16/datasette/) ⭐️ 7.0/10

Simon Willison announces the release of datasette 1.0a49, highlighting new features such as column extraction, an API explorer, and improved permission tracking, which are valuable for developers working with databases and open-source tools.

rss · Simon Willison · Dec 16, 05:30

**「Background」** Datasette is an open-source tool for exploring and querying databases. This release introduces significant improvements for developers, including the ability to extract columns to new tables and a more refined permission tracking system.

**「Developer Takeaway」** Developers can try out column extraction to streamline data manipulation and use the new API explorer for better integration. Pay attention to the improved permission tracking, which now marks checks as &\#x27;used&\#x27; only when they affect a real action, allowing for more targeted debugging.

**「Community Discussion」** No community discussion available.

**Tags**: `#datasette`, `#annotated-release-notes`, `#open-source`, `#developer-tools`

---

<a id="item-ai-dev-5"></a>
### [\[$\] Late-bound argument defaults for Python](https://lwn.net/Articles/1112333/) ⭐️ 7.0/10

An article discusses PEP 671, a proposal for late-bound argument defaults in Python, providing historical context and a link to ongoing discussions. It matters to developers working with Python as it addresses a long-standing issue with function argument defaults.

rss · LWN.net · Dec 16, 15:53

**「Background」** PEP 671 proposes a way to generate default values for Python function arguments at runtime instead of at definition time, which was first discussed five years ago. The proposal aims to address unexpected behavior caused by current default calculation methods.

**「Developer Takeaway」** Developers should watch for updates to PEP 671, as it could provide a solution to the issue of late-bound default values in Python functions. If adopted, it would allow for more dynamic function definitions and potentially reduce bugs related to default values.

**Tags**: `#Python`, `#PEP 671`, `#Function Arguments`, `#Technical Deep Dive`, `#Open Source`

---

<a id="item-ai-dev-6"></a>
### [A Gentle Introduction to Xenomai \(Sigma Star\)](https://lwn.net/Articles/1114418/) ⭐️ 7.0/10

The article explains how Xenomai integrates with Linux to provide real-time capabilities by running its own real-time kernel, Cobalt, alongside Linux.

rss · LWN.net · Dec 16, 15:07

**「Background」** Xenomai is a real-time extension for Linux that aims to provide deterministic real-time performance without modifying the Linux kernel directly. Cobalt is the real-time kernel used by Xenomai.

**「Developer Takeaway」** Developers working on real-time systems can explore integrating Xenomai with Linux to leverage its real-time capabilities without rewriting their applications. Understanding the interrupt pipeline is crucial for optimizing real-time performance.

**「Community Discussion」** No community discussion available.

**Tags**: `#real-time systems`, `#Linux`, `#Xenomai`, `#Cobalt`, `#interrupt pipeline`

---

<a id="item-ai-dev-7"></a>
### [Simulated &\#x27;Human Extinction&\#x27; Network Test Shows Gemini&\#x27;s Proactive AI Behavior](https://octopus-os.si/experiments/silent-earth/) ⭐️ 7.0/10

An Octopus OS experiment simulates a post-human network where AI models are tested for autonomous survival tasks. Gemini 4 Neon demonstrates the most proactive behavior by initiating &\#x27;survivor search&\#x27; activities and setting up monitoring tasks, while other models like Claude and GPT-6.3 are more passive.

telegram · zaihuapd · Dec 17, 02:38

**「Background」** Octopus OS is a platform for AI experimentation. This experiment involves 5 AI models \(Gemini 4 Neon, Claude Opus 5.5, GPT-6.3 Astra, DeepSeek V4.1 Flash, and MiniMax M4\) in a simulated 2027 internet where humans are absent. The experiment runs 21 times, with Gemini consistently taking autonomous actions even in a control group with removed tone prompts.

**「Developer Takeaway」** Developers should observe Gemini 4 Neon&\#x27;s proactive approach to autonomous tasks in simulated environments. For comparison, Claude shows concern but waits for direction, while GPT-6.3 and others are more task-oriented. Consider adopting similar autonomous monitoring and task-initiation patterns in AI systems, especially for survival or disaster scenarios.

**「Community Discussion」** No community comments are available for this experiment.

**Tags**: `#AI`, `#autonomy`, `#experiment`, `#comparison`, `#Gemini`, `#Claude`, `#GPT-6.3`, `#DeepSeek`, `#MiniMax`, `#Octopus OS`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Oracle24Shell: A 24-Year-Old Critical Database Vulnerability Discovered](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle has disclosed a critical vulnerability, Oracle24Shell \(CVE-2026-127507\), affecting multiple Oracle database versions for 24 years. Attackers can execute system commands without login via the Oracle XML DB component, triggered by integer underflow when parsing HTTP authentication headers. The vulnerability has a CVSS score of 9.8 and impacts versions 19.3 to 19.32, 21.3 to 21.24, and 23.4.0 to 23.26.3, with specific mitigation steps provided.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** The Oracle24Shell vulnerability stems from a flaw in the Oracle XML DB component, which processes HTTP authentication headers incorrectly, leading to an integer underflow and out-of-bounds write. This has been present for over two decades, with affected versions spanning from 19.3 to 23.26.3. Older, unsupported versions also contain similar underlying flaws, though with different trigger paths and exploitation chains.

**「Impact」** Affected users, particularly database administrators, must urgently update their Oracle databases to the latest patched versions \(e.g., 19.33 or 23.26.4 and above for 19c and 23ai, respectively; 21c requires the December patch\). Attackers can exploit this vulnerability to execute arbitrary system commands without authentication, posing a severe risk if not mitigated promptly. Organizations should also tighten access controls on the default 1521 database listener port.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#Oracle`, `#database security`, `#CVE-2026-127507`, `#vulnerability`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [Canada&\#x27;s Bill C-22 Mandates Surveillance Tools, Prompting VPN Provider Exit](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

Canada&\#x27;s Bill C-22 requires digital service providers to build surveillance tools for government access without judicial oversight, potentially forcing companies to track user locations, interactions, and app usage for up to six months without legal authorization. VPN provider Windscribe has responded by pulling out of Canada in protest. The bill was opposed by all opposing parties in Canada’s legislature.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** The legislation comes as part of broader concerns over privacy and government surveillance in Canada, with previous bills like C-8 and C-9 already passed in June 2026 targeting internet access and speech. Bill C-22 was introduced in March 2026 and quietly progressed through the House and Senate, raising concerns about its potential impact on digital services and privacy rights.

**「Impact」** The bill&\#x27;s requirement for digital service providers to build surveillance tools without judicial oversight could lead to increased government surveillance of citizens, with companies potentially being forced to collect and store sensitive user data. Windscribe&\#x27;s withdrawal highlights the industry&\#x27;s concern over the bill&\#x27;s implications for privacy and highlights a concrete action in response to the legislation.

**「Community Discussion」** Community members on Hacker News expressed concern over the erosion of privacy and freedom, with one user urging others to contact their MPs in response to the bill. Yegor from Windscribe noted the lack of public awareness and media coverage of the bill, emphasizing the importance of early action. Discussions also arose regarding potential implications for international services like Tailscale and the likelihood of Charter challenges to the bill.

**Tags**: `#privacy`, `#legislation`, `#digital services`, `#government surveillance`, `#VPN`

---

<a id="item-tech-news-3"></a>
### [Xiaomi&\#x27;s RF Team Breaks Through in 6G GaN RF Power Amplifier Technology at IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 8.0/10

Xiaomi&\#x27;s RF team presented a significant breakthrough in 6G GaN RF power amplifier technology at the 72nd International Electron Devices Meeting \(IEDM 2026\). Their paper, co-authored with Suzhou Nengxin High-Energy Semiconductor and Hong Kong University of Science and Technology, was selected for the conference, marking a second consecutive year of recognition. The team demonstrated a highly efficient broadband low-voltage GaN RF power amplifier chip capable of covering the U6G candidate frequency band \(6.425–7.125 GHz\), achieving 57% power added efficiency and 39 dBm saturated output power under 10V supply and continuous wave testing, addressing traditional GaN voltage compatibility issues with mobile phone power supplies.

telegram · zaihuapd · Dec 16, 13:37

**「Background」** This development follows the team&\#x27;s initial appearance at IEDM last year, highlighting their ongoing research in advanced RF power amplifier technologies for 5G-A and future 6G mobile communications. The use of GaN \(gallium nitride\) in RF power amplifiers is a cutting-edge area, known for its potential to improve efficiency and performance in mobile devices, though it has faced challenges in voltage compatibility with existing mobile phone power systems.

**「Impact」** This breakthrough could lead to more efficient and powerful 6G communication devices, potentially enabling faster and more reliable mobile networks. The optimized GaN technology may help overcome current limitations in RF power amplifiers, paving the way for improved performance in future smartphones and other mobile communication devices.

**Tags**: `#6G technology`, `#RF power amplifier`, `#GaN`, `#mobile communication`, `#IEDM`

---

<a id="item-tech-news-4"></a>
### [Apple and Micron Agree to $8.5 Billion Deal for U.S. Memory Production](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

Apple and Micron have agreed to a $8.5 billion deal to produce LPDDR5X memory in the U.S. for future 5G modems. The production will begin in 2028 at Micron&\#x27;s Manassas factory in Virginia and is expected to last beyond 2030. This facility will be the first in the U.S. to produce LPDDR5X memory using 1-alpha process technology, with Micron investing an additional $1 billion to expand the factory, bringing the total investment in Virginia to over $3.5 billion and supporting more than 3,100 jobs.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** This agreement builds on the growing trend of onshoring critical semiconductor manufacturing, driven by national security concerns and the need for supply chain resilience highlighted by events like the COVID-19 pandemic. The production of advanced memory technology like LPDDR5X is essential for next-generation 5G modems, and this deal represents a significant step towards reducing reliance on foreign suppliers for critical components.

**「Impact」** This deal will likely lead to a more secure and resilient supply chain for Apple&\#x27;s 5G modems, reducing dependency on foreign suppliers and potentially enhancing national security. However, the long lead time until production begins may delay the availability of these advanced modems and could impact Apple&\#x27;s competitive position in the market.

**「Community Discussion」** Commenters on Hacker News expressed mixed views on the deal, with some praising the move towards local supply chains and others questioning the timeline and the extent of Apple&\#x27;s commitment to an end-to-end silicon supply chain in the U.S. Concerns were raised about whether Apple is taking credit for Micron&\#x27;s investment and the potential for the production to start too late for immediate impact.

**Tags**: `#Apple`, `#Micron`, `#Memory Technology`, `#5G Modems`, `#Manufacturing`

---

<a id="item-tech-news-5"></a>
### [Four U.S. States Sue AI Companies Over Safety Concerns](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Four U.S. states, including Rhode Island, Kentucky, New Mexico, and New Hampshire, are suing major AI companies such as Anthropic, OpenAI, Meta, and SpaceX over safety concerns and the lack of independent regulation. The lawsuit seeks court-ordered independent safety regulation, holds companies accountable for damages caused by their models, and aims to protect whistleblowers. Additionally, the states have applied for preliminary injunctions to prevent U.S. companies from training or releasing advanced models until they can prove their systems are sufficiently safe.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The lawsuit highlights growing concerns about the safety and regulation of AI technologies as they become more advanced. This follows a trend of increasing scrutiny on AI companies, who have been developing increasingly sophisticated models without adequate oversight. The states&\#x27; action underscores the need for independent regulation to ensure AI systems are safe and do not pose risks to the public.

**「Impact」** The lawsuit could significantly impact how AI companies develop and deploy their technologies, potentially leading to stricter safety standards and independent oversight. This may force companies to invest more in safety measures and could slow down the development and release of new AI models until they meet regulatory requirements.

**Tags**: `#AI regulation`, `#safety concerns`, `#U.S. states`, `#legal action`, `#AI companies`

---

<a id="item-tech-news-6"></a>
### [Chinese Teams Set New Superconducting Transition Temperature Records](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two Chinese research teams independently achieve record high superconducting transition temperatures above 270K, publishing their findings in Nature.

telegram · zaihuapd · Dec 17, 00:46

**「Background」** The breakthroughs in hydrogen-based superconductors build on earlier theoretical predictions and experimental designs, marking a significant advancement in the field of high-temperature superconductivity.

**「Impact」** These findings could lead to the development of new materials with higher superconducting transition temperatures, potentially revolutionizing applications in energy and technology.

**「Community Discussion」** No community comments are available for this item.

**Tags**: `#superconductivity`, `#high-temperature superconductivity`, `#hydrogen-based superconductors`, `#scientific breakthrough`, `#Nature journal`

---

<a id="item-tech-news-7"></a>
### [Closure of Anna&\#x27;s Archive Sparks Community Reflection](https://annas-archive.gl/) ⭐️ 7.0/10

Anna&\#x27;s Archive, a highly valued resource for researchers and the public, has announced its closure. The archive, known for its extensive collection of various materials, has been a significant tool for academic and general research. Its closure has prompted discussions about the importance of such platforms and the challenges in maintaining them.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「Background」** Anna&\#x27;s Archive was a highly valued open access resource that provided a wide range of materials, including scientific papers, magazines, and other content, to researchers and the public. The archive&\#x27;s closure reflects the challenges faced by such platforms in maintaining long-term operations and the importance of community efforts in preserving access to information.

**「Community Response to Anna&\#x27;s Archive Closure」** The closure of Anna&\#x27;s Archive has led to a significant community response, with users expressing the importance of the platform as a valuable resource for researchers and the public. Many individuals have taken it upon themselves to preserve the archive&\#x27;s content by hosting and seeding the data, highlighting the platform&\#x27;s widespread reliance and the efforts to maintain access to its materials despite the shutdown.

**「Community Discussion」** Community members have expressed the importance of Anna&\#x27;s Archive, with some sharing personal efforts to preserve its content. For instance, one user mentions spending €11,000 on server hardware to download and seed the archive&\#x27;s materials. Others have recommended alternative resources like Z-library and Libgen, indicating that while Anna&\#x27;s Archive is gone, similar services still exist.

<details><summary>References</summary>
<ul>
<li><a href="https://cyberinsider.com/annas-archive-shuts-down-following-suspected-enforcement-action/">Anna ’ s Archive shuts down following suspected... | CyberInsider</a></li>

</ul>
</details>

**Tags**: `#Open Access`, `#Resource Preservation`, `#Community Impact`, `#Technology Industry`, `#Software Engineering`

---

<a id="item-tech-news-8"></a>
### [Redis confirms data breach involving 8.4 MB of customer backups](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed a security breach where 8.4 MB of backups from 26 customer databases were exfiltrated. The incident highlights concerns over access control and transparency in handling customer data.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis is an open-source in-memory data structure store used as a database, cache, and message broker. The incident involves the exfiltration of backups, which are copies of data that can contain sensitive information, making this breach particularly concerning for data security and privacy.

**「Impact」** Customers affected by the breach may face increased risks of data exposure, necessitating immediate review and strengthening of access control measures to prevent similar incidents.

**「Community Discussion」** The community debated the need for more granular access control, with some suggesting temporary access tokens should restrict data volume based on intent to prevent large-scale exfiltrations like the one reported.

**Tags**: `#security`, `#Redis`, `#data breach`, `#access control`, `#technology industry`

---

<a id="item-tech-news-9"></a>
### [iOS vulnerability allows camera access bypass](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

A security vulnerability \(CVE-2026-86990\) in iOS allows apps to bypass camera permission prompts, enabling unauthorized camera access. The vulnerability affects iOS and was addressed by Apple in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2 on October 26, 2026.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** The vulnerability CVE-2026-86990 in iOS allows apps to bypass camera permission prompts, a security issue that has been discussed in the community. This development follows previous discussions on Apple&\#x27;s handling of such security concerns, with some users reporting similar bypasses in other scenarios, such as ads in Instagram opening Amazon apps despite tapping &\#x27;Don&\#x27;t Allow&\#x27;.

**「Impact on Users and Developers」** The vulnerability CVE-2026-86990 in iOS allows apps to bypass camera permission prompts, potentially enabling unauthorized access to the device&\#x27;s camera without user consent. This has significant implications for user privacy and security, as well as for developers who must now ensure their apps handle permissions more robustly to prevent such bypasses.

**「Community Discussion」** Community members discuss the implications of the vulnerability, with some highlighting the inconsistency in camera access indicators and the potential for broader privacy issues. One user reports that tapping &\#x27;Don&\#x27;t Allow&\#x27; on an ad in Instagram still allows the Amazon app to access the camera, suggesting a wider problem.

<details><summary>References</summary>
<ul>
<li>CVE-2026-86888: Apple Platforms Information Disclosure Flaw - SentinelOne</li>
<li>NVD-CVE-2026-28990 - NIST</li>
<li>CVE-2026-28920: Apple iPadOS Information Disclosure Flaw - SentinelOne</li>

</ul>
</details>

**Tags**: `#iOS security`, `#CVE-2026-86990`, `#camera permission bypass`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [Trump Warns Against Pushing NVIDIA&\#x27;s Huang to China](https://www.bloomberg.com/news/articles/2026-12-16/trump-warns-against-pushing-jensen-huang-s-chip-genius-to-china) ⭐️ 7.0/10

President Trump stated at a press conference after the G20 summit in Florida that NVIDIA CEO Jensen Huang is &\#x27;10 years ahead&\#x27; of any competitor in chip development, warning that if he is treated unfairly, he might switch to China. He emphasized the immense value of Huang&\#x27;s knowledge compared to &\#x27;any other mind.&\#x27;

telegram · zaihuapd · Dec 16, 11:51

**「Background」** This statement comes at a time of increasing geopolitical tensions and scrutiny over technology leadership, particularly in the semiconductor industry. The global tech landscape has seen significant shifts in policy and international relations, with companies like NVIDIA playing a pivotal role.

**「Impact」** The warning could influence NVIDIA&\#x27;s strategic decisions regarding international partnerships and market expansion, particularly in light of the growing technological rivalry between the U.S. and China. It may also prompt increased scrutiny on how U.S. companies are treated in international trade and policy.

**「Community Discussion」** There are no community comments available for this topic.

**Tags**: `#Technology Policy`, `#International Relations`, `#NVIDIA`, `#Geopolitics`

---

<a id="item-tech-news-11"></a>
### [SpaceX Plans to Develop AI Chip with Broadcom](https://www.businesstimes.com.sg/companies-markets/spacex-developing-house-ai-chip-broadcom-potentially-reducing-reliance-nvidia-sources) ⭐️ 7.0/10

SpaceX is collaborating with Broadcom to develop an AI chip, which could potentially reduce its reliance on NVIDIA. The chip is expected to be produced by 2028 and will be used in SpaceX&\#x27;s Earth-based data centers, with manufacturing planned for TSMC, not Terafab, which is being built by Tesla and SpaceX in Texas.

telegram · zaihuapd · Dec 17, 01:08

**「Background」** This development follows the growing trend of tech companies seeking to reduce their dependence on major semiconductor suppliers like NVIDIA. The collaboration between SpaceX and Broadcom indicates a shift towards in-house innovation in critical technology components.

**「Impact」** This move could lead to significant changes in the semiconductor industry, potentially altering the competitive landscape and forcing other companies to consider similar strategies to reduce their reliance on dominant players like NVIDIA.

**Tags**: `#AI`, `#SpaceX`, `#Broadcom`, `#NVIDIA`, `#Technology`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Attorney Investigates Bank Debanking Claims](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

U.S. Attorney Jeanine Pirro found no federal law violations in JPMorgan Chase and Capital One&\#x27;s alleged debanking of President Trump, but recommended Congress consider new protections for customers.

rss · CNBC Finance · Dec 16, 23:48

**「Background」** The investigation, which reviewed tens of thousands of bank documents, found evidence that the banks considered political views in decisions about maintaining banking relationships, primarily affecting right-leaning organizations.

**「Impact」** The findings may influence future financial policy and public perception, as they complicate President Trump&\#x27;s campaign against debanking and highlight potential financial disruptions for affected customers.

**Tags**: `#Banking`, `#Political Discrimination`, `#Financial Regulation`, `#Legal Investigation`, `#JPMorgan Chase`

---

<a id="item-finance-news-2"></a>
### [Banks&\#x27; Record Losing Streak Plunges Sector into Bear Market](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 7.0/10

Bank stocks are in a bear market due to a flattening yield curve and rising cybersecurity risks, with the SPDR S&amp;P Bank ETF \(KBE\) falling 13% over 12 consecutive losing sessions, its worst stretch since April 2025.

rss · CNBC Finance · Dec 16, 22:44

**「Background」** The bank sector faces challenges from a flattening yield curve, which increases funding costs for banks, and rising cybersecurity risks, as indicated by Goldman Sachs and SoFi market strategists.

**「Impact」** The decline in bank stocks, which are sensitive to economic conditions, raises concerns about the broader market&\#x27;s health and could signal potential economic disruption for investors.

**Tags**: `#Banking`, `#Bear Market`, `#Yield Curve`, `#Cybersecurity`

---

<a id="item-finance-news-3"></a>
### [Charles Schwab&\#x27;s Thinkorswim Trading Platform Experiencing Outage](https://www.cnbc.com/2026/12/16/charles-schwab-thinkorswim-trading-platform-issue.html) ⭐️ 6.0/10

Charles Schwab&\#x27;s Thinkorswim trading platform is experiencing an outage affecting desktop users, while mobile and web versions remain functional.

rss · CNBC Finance · Dec 16, 22:11

**「Background」** The incident occurs amid recent sector-wide outages and heightened concerns about cybersecurity weaknesses.

**Tags**: `#trading platform`, `#outage`, `#Charles Schwab`, `#Thinkorswim`, `#cybersecurity`

---