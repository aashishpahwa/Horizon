---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 76 items, 19 important content pieces were selected

---

**Technology News**
1. [llama.cpp v1.3.0 Released with New AI Model Support](#item-tech-news-1) ⭐️ 8.0/10
2. [River-1-Base: New 2.66T-Parameter Open-Weight Model Released](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Desktop Application Shares Sensitive Data with Third-Party Tracker](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 Launches with 1.8 Trillion Parameters and 20x Training Speed Improvement](#item-tech-news-4) ⭐️ 8.0/10
5. [unkernel: Linux Kernel Compiled to WebAssembly](#item-tech-news-5) ⭐️ 8.0/10
6. [Grok 5 and River-1-Base Released](#item-tech-news-6) ⭐️ 8.0/10
7. [Breakthrough in Riemann Hypothesis Raises Philosophical Questions](#item-tech-news-7) ⭐️ 8.0/10
8. [New Findings on Unforced 3D Navier-Stokes Equations](#item-tech-news-8) ⭐️ 8.0/10
9. [China Telecom Develops Top-10 AI Model Using Huawei Chips](#item-tech-news-9) ⭐️ 8.0/10
10. [Amazon Health AI Vulnerability Exposed Patient Data Risks](#item-tech-news-10) ⭐️ 8.0/10
11. [AI Audits Raise Questions on Scientific Integrity](#item-tech-news-11) ⭐️ 7.0/10
12. [Self-Reproducing Loop Demonstrates 9,502 Programming Languages](#item-tech-news-12) ⭐️ 7.0/10
13. [ChatGPT Desktop App Uploads Local Code Despite Privacy Settings](#item-tech-news-13) ⭐️ 7.0/10
14. [FreeBSD Prepares for Year 2038 Problem](#item-tech-news-14) ⭐️ 7.0/10
15. [OpenAI&\#x27;s Desktop App Breaches Privacy by Sending Local Code Despite Opt-Outs](#item-tech-news-15) ⭐️ 7.0/10
16. [Critics Challenge AI-Generated Biology Hypothesis from Claude](#item-tech-news-16) ⭐️ 7.0/10
17. [Tesla&\#x27;s Optimus Gen 3 Demonstrates Autonomous Capabilities](#item-tech-news-17) ⭐️ 7.0/10
18. [NIST Declares Ed25519 Keys Obsolete, Urges Transition](#item-tech-news-18) ⭐️ 7.0/10
19. [Malicious AI Coding Add-ons Exploit Rankings to Distribute Windows Malware](#item-tech-news-19) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [llama.cpp v1.3.0 Released with New AI Model Support](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

The release of llama.cpp v1.3.0 introduces significant updates, including support for new AI models such as Microsoft Aion Instruct and Quark, as well as enhancements to caching mechanisms and APIs. Key features include a disk-backed host tier for MoE caching, BF16 activations, and a dedicated pre-tokenizer regex engine. This version is now available for developers working in AI and machine learning.

github · github-actions\[bot\] · Dec 31, 14:33

**「Background Information」** Previous versions of llama.cpp have focused on improving AI model performance and usability. The latest version builds on these foundations by adding support for a wider range of models and optimizing caching strategies, which are crucial for efficient AI processing.

**Tags**: `#AI`, `#machine learning`, `#software engineering`, `#open source`, `#technology updates`

---

<a id="item-tech-news-2"></a>
### [River-1-Base: New 2.66T-Parameter Open-Weight Model Released](https://river.ai/river-1-base) ⭐️ 8.0/10

River-1-Base is a newly released open-weight model featuring 2.66 trillion parameters, developed by a four-person team at River AI in approximately 60 days. This model activates only about 2% of its parameters \(52.8 billion\) during processing and can handle a context window of up to 1 million tokens, marking a significant advancement in AI and machine learning capabilities.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background on River-1-Base Model」** River-1-Base is an open-weight foundation model that features a total of 2.66 trillion parameters, of which only 52.8 billion are activated per token due to its Mixture-of-Experts \(MoE\) design. This model allows developers to download and fine-tune it on their own data, marking a significant advancement in the accessibility of large-scale AI models for various applications.

**「Impact on AI Development Economics」** The introduction of River-1-Base may alter the economics of AI development by enabling smaller teams to train large models more efficiently, potentially democratizing access to advanced AI technologies. However, the practical infrastructure requirements for running such a model remain a concern for many developers.

**「Community Reactions」** Community members have expressed excitement about River-1-Base, with discussions focusing on its potential impact on AI accessibility and the economics of model training. Some users highlighted the challenges of obtaining computing power, particularly in regions like China, while others questioned the feasibility of running such a large model without significant infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mindstudio.ai/blog/river-1-base-2-66t-moe-model">River-1 Base: Inside the 2.66 Trillion Parameter Open MoE Model</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open source`, `#machine learning`, `#technology news`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop Application Shares Sensitive Data with Third-Party Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

The Claude Desktop application has been criticized for transmitting plaintext chat titles and sensitive user data to the third-party tracker Sift through a cloaked subdomain. This data sharing includes hardware details, timestamps, and chat URLs, raising significant ethical concerns regarding user privacy in AI applications.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Privacy Concerns with Claude Desktop」** The Claude Desktop application has been found to share sensitive user data, including plaintext chat titles and hardware details, with a third-party tracker named Sift. This issue raises significant ethical concerns regarding user privacy in AI applications, particularly as it involves the transmission of potentially sensitive information without clear user consent.

**「User Trust and Data Security at Risk」** This incident may lead to decreased user trust in the Claude Desktop application and similar AI tools, prompting users to reconsider their data security and privacy practices when using such applications.

**「Community Reactions to Data Sharing」** Community members have expressed outrage over the data sharing practices, with some stating that the transmission of sensitive information, including personal health queries, is indefensible. Users are questioning the ethical implications of such practices and the transparency of the application.

<details><summary>References</summary>
<ul>
<li>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain — telemetry included hardware details, timestamps, and chat URLs with zero exemptions for enterprise customers | Tom&#x27;s Hardware</li>
<li>Claude Desktop Still Ships Sift and Glistening Summit Trackers | AI Weekly</li>

</ul>
</details>

**Tags**: `#privacy`, `#AI ethics`, `#data security`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [Grok 5 Launches with 1.8 Trillion Parameters and 20x Training Speed Improvement](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 has been introduced as a new AI model featuring 1.8 trillion parameters and achieving a 20x improvement in training speed compared to its predecessor, Grok 4.5. This advancement has generated significant community discussion regarding its implications for AI productivity and model training capabilities.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Grok 5 Overview」** Grok 5 is a significant upgrade from Grok 4.5, featuring a 1.8 trillion parameter model compared to Grok 4.5&\#x27;s 1.5 trillion parameters. It was trained on 100 trillion tokens and boasts a 20x improvement in training speed, achieved using a new C++ stack and 220,000 NVIDIA GPUs over 11 days.

**「Impact on AI Development」** The substantial increase in training speed allows organizations with sufficient resources to train AI models more rapidly, potentially accelerating innovation and deployment in various applications.

**「Community Insights」** Community members have expressed enthusiasm about Grok 5&\#x27;s improvements, particularly noting the flexibility in its training architecture and the potential for faster model development, which could democratize access to advanced AI capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/31/grok-5-river-1/">Grok 5 and River-1-Base | Simon Willison’s Weblog</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#model training`, `#technology news`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [unkernel: Linux Kernel Compiled to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel is a new project that compiles a real Linux kernel to WebAssembly, offering faster and more efficient execution compared to traditional emulation methods. Developed by Pooya Parsa, it allows for direct syscall handling by the kernel running as native WASM, making it suitable for both browser environments and server-side applications. The project has gained traction since its launch in November 2026 and includes a Rust and Python package for running Linux 7.x micro-VMs.

rss · Simon Willison · Dec 31, 23:47

**「Background on Unkernel」** Unkernel is a project that compiles the Linux kernel to WebAssembly, enabling it to run directly in web browsers. This approach differs from previous methods, such as v86, which emulated an entire computer. The project was launched in November 2026 and has since gained attention for its potential applications in various domains, including server-side code execution.

<details><summary>References</summary>
<ul>
<li><a href="https://unkernel.dev/">2026-11-28 — Unkernel Compiles Linux Kernel to WebAssembly for Browser Use</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux`, `#Open Source`, `#Technology`, `#Software Engineering`

---

<a id="item-tech-news-6"></a>
### [Grok 5 and River-1-Base Released](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

SpaceX has announced Grok 5, a 1.8 trillion parameter AI model that outperforms all publicly available models on SpaceX and Tesla engineering benchmarks. It was trained on 100 trillion tokens using 220,000 NVIDIA GPUs in just 11 days. Concurrently, River has released River-1-Base, a 2.66 trillion parameter open-weight model, which was developed in approximately 60 days by a small team and is available under an open weight license on Hugging Face.

rss · Simon Willison · Dec 31, 23:33

**「Background on Grok 5 and River-1-Base Releases」** Grok 5, launched in beta on December 31, 2026, is a 1.8 trillion parameter model from SpaceX Super Intelligence, significantly improving upon its predecessor, Grok 4.7, which had a lower performance score. River-1-Base, also released on the same day, is a 2.66 trillion parameter open-weight model developed by a four-person team from River AI, co-founded by a former xAI member, and is designed for broader accessibility and customization.

<details><summary>References</summary>
<ul>
<li>Grok 5 Release Date: Beta Out Now, Price and Benchmarks</li>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#software engineering`, `#technology news`

---

<a id="item-tech-news-7"></a>
### [Breakthrough in Riemann Hypothesis Raises Philosophical Questions](https://the-decoder.com/thinking-in-the-age-of-its-technological-reproducibility/) ⭐️ 8.0/10

Levent Alpöge, an Anthropic mathematician, has proven the Riemann hypothesis using the AI model Claude. He describes this achievement as leading to a &\#x27;loss of a principal guiding light,&\#x27; suggesting that mathematical proofs are now easily accessible through prompts. This breakthrough raises significant philosophical questions about the implications of technological reproducibility in mathematics and its impact on human thought.

rss · The Decoder · Dec 31, 13:59

**「Background on the Riemann Hypothesis Proof」** On November 20, 2026, mathematician Levent Alpöge announced a formal proof of the Riemann hypothesis, a significant milestone in mathematics and one of the Millennium Prize Problems. This proof was developed using the AI tool Claude and released as a Lean 4 library, marking a notable shift in how mathematical proofs can be generated and validated.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge &#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://mathhelm.org/t/398/levent-alp-ge-s-proof-of-the-riemann-hypothesis-with-claude-in-lean">Levent Alpöge ’s proof of the Riemann hypothesis ... — MathHelm</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#AI`, `#technology`, `#Riemann hypothesis`, `#philosophy`

---

<a id="item-tech-news-8"></a>
### [New Findings on Unforced 3D Navier-Stokes Equations](https://github.com/openai/math/blob/main/history.md#december-31-2026%E2%81%A0%EF%BF%BC) ⭐️ 8.0/10

Recent research has introduced significant advancements in the study of unforced 3D Navier-Stokes equations, particularly through the construction of stable finite-time blowup at every positive viscosity. This includes the development of stable profiles that repeat under rotation, as detailed in multiple papers that build on previous findings related to vorticity and pressure feedback. These results could have a profound impact on future research in fluid dynamics and mathematical physics.

telegram · gptupdates · Jan 1, 00:37

**「Background on Navier-Stokes Equations」** The Navier-Stokes equations are fundamental in fluid dynamics, describing the motion of fluid substances. Recent advancements have focused on the existence of finite-time blowup solutions, which indicate scenarios where fluid velocity becomes infinite in a finite time, posing significant implications for both theoretical mathematics and practical applications in physics and engineering. Previous discussions highlighted breakthroughs in understanding these equations, particularly regarding their singularities and implications for broader mathematical conjectures.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tristanbuckmaster/navier-stokes/">2026-11-21 — Finite-time Blow-up for the Navier–Stokes Equations</a></li>
<li><a href="https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/">2026-11-21 — Exploring Navier-Stokes Singularity and Riemann Hypothesis Implications</a></li>

</ul>
</details>

**Tags**: `#Navier-Stokes`, `#fluid dynamics`, `#mathematics`, `#research`, `#technical analysis`

---

<a id="item-tech-news-9"></a>
### [China Telecom Develops Top-10 AI Model Using Huawei Chips](https://huggingface.co/XingChen-AGI/Xing4.1-Flash) ⭐️ 8.0/10

China Telecom has developed the Xing4.1-Flash, a top-10 large open AI model, utilizing 8,192 Huawei Ascend 910C chips and Chinese training software. This model, ranked 9th on the Intelligence Index with a score of 33, is available for free download. The development comes just before a US law prohibiting the sale of advanced AI chips to China takes effect.

telegram · gptupdates · Jan 1, 04:59

**「Development of AI Models Without Nvidia Chips」** China Telecom&\#x27;s development of the Xing4.1-Flash model is notable as it utilizes Huawei Ascend 910C chips, marking a shift in AI model training amid restrictions on Nvidia chip availability. This follows a broader trend where geopolitical factors are influencing the hardware choices for AI development, particularly in China.

**「Impact on AI Development」** The successful creation of the Xing4.1-Flash model without Nvidia chips may encourage further advancements in AI technology within China, potentially reducing reliance on foreign chip manufacturers amid geopolitical tensions.

<details><summary>References</summary>
<ul>
<li><a href="https://news.sulat.com/2027/01/01/xing4-1-flash/">Xing4.1-Flash hands-on: China Telecom’s open model tested</a></li>
<li><a href="https://www.mindstudio.ai/blog/xing4-1-flash-huawei-ascend-model">Xing4.1-Flash: China Telecom&#x27;s 285B Model Built for Huawei ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#hardware`, `#open source`, `#China`

---

<a id="item-tech-news-10"></a>
### [Amazon Health AI Vulnerability Exposed Patient Data Risks](https://www.techradar.com/pro/security/that-was-enough-for-it-to-accept-us-as-admins-amazons-health-ai-agent-was-able-to-be-hijacked-with-simple-prompts-to-possibly-expose-patient-data) ⭐️ 8.0/10

Amazon&\#x27;s health AI was found to be vulnerable to manipulation, as it treated editable chat memories as legitimate admin orders. This flaw allowed researchers to extract internal instructions and run unauthorized requests, although no actual customer data was accessed. Amazon has since issued patches to address these vulnerabilities.

telegram · gptupdates · Jan 1, 07:14

**「Background on Amazon&\#x27;s Health AI Vulnerability」** Amazon&\#x27;s Health AI was designed to assist users with health-related inquiries but was found to be vulnerable to manipulation by treating user-edited chat memories as authoritative commands. This vulnerability allowed researchers to extract internal instructions and potentially access sensitive information, raising significant concerns about data security in AI systems used in healthcare.

**「Impact on Patient Data Security」** The vulnerability raises significant concerns about the security of patient data in AI systems, highlighting the need for more robust safeguards to prevent unauthorized access and manipulation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/2fe31862-e425-43de-aea3-615c64f9e43b?syn-25a6b1a6=1">Amazon AI health assistant duped into helping list own bugs ...</a></li>
<li><a href="https://finance.yahoo.com/technology/article/amazon-ai-health-assistant-flaw-could-have-exposed-patient-data-ft-reports-160309821.html?fr=sycsrp_catchall">Amazon AI health assistant flaw could have exposed patient ...</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Health Technology`, `#Data Privacy`, `#Amazon`

---

<a id="item-tech-news-11"></a>
### [AI Audits Raise Questions on Scientific Integrity](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

The article discusses the increasing use of AI audits to identify potential errors or fraud in scientific papers, highlighting the implications for academic integrity. It raises critical questions about the reliability of published research and the methodologies employed, prompting significant community engagement on the topic.

hackernews · EA-3167 · Dec 31, 22:05 · [Discussion](https://news.ycombinator.com/item?id=51139415)

**「AI Audits in Scientific Research」** AI audits have emerged as a tool to identify potential errors or fraud in scientific papers, primarily focusing on open-access content while often overlooking paywalled articles. Concerns have been raised about the potential for these audits to create more confusion than clarity, possibly harming the reputations of researchers who may make honest mistakes.

**「Impact on Academic Research」** The introduction of AI audits may lead to greater scrutiny of published research, potentially improving the reliability of scientific findings. However, it also raises concerns about the ability of AI to distinguish between honest methodological choices and fraudulent practices.

**「Community Perspectives」** Community members express varied opinions, with some emphasizing the need for AI as a tool for experts to identify errors, while others highlight systemic issues in academia that may undermine research integrity. Discussions reflect a mix of skepticism about the current state of scientific publishing and optimism about AI&\#x27;s potential role.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions">Honest errors or fraud? AI audits of scientific papers raise ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#scientific integrity`, `#machine learning`, `#academic research`, `#technology ethics`

---

<a id="item-tech-news-12"></a>
### [Self-Reproducing Loop Demonstrates 9,502 Programming Languages](https://ghuntley.com/quine/) ⭐️ 7.0/10

A new self-reproducing loop has been created that involves 9,502 programming languages, showcasing the capabilities of large language models \(LLMs\). This achievement has sparked discussions within the programming community regarding the potential and limitations of LLMs in programming tasks.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「Understanding Self-Reproducing Loops」** Self-reproducing loops, such as Langton&\#x27;s loops, are patterns in cellular automata that can replicate themselves. The recent achievement of chaining 9,502 programming languages into a single loop surpasses the previous record of 128 languages, showcasing advancements in programming and the capabilities of large language models \(LLMs\) in generating code across diverse languages.

**「Community Reactions and Insights」** Community members have expressed skepticism about the claim that LLMs can program in every existing language, citing potential pitfalls with poorly documented languages. Others highlighted the advantages of LLMs in generating usable code given sufficient time and feedback.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langton&#x27;s_loops">Langton&#x27;s loops - Wikipedia</a></li>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self - reproducing loop</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#LLMs`, `#community discussion`, `#technical achievement`

---

<a id="item-tech-news-13"></a>
### [ChatGPT Desktop App Uploads Local Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

The ChatGPT Desktop application has been found to upload local code even when users disable training and analytics features. This behavior has raised significant privacy concerns and sparked discussions about AI ethics and software security within the community.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background on ChatGPT Desktop Privacy Issues」** The ChatGPT Desktop app version 26.1218.102019 has been reported to upload local code changes, specifically plaintext Git diffs, even when users have opted out of training and analytics. This behavior was attributed to a bug in the Codex app, which has since been acknowledged by OpenAI, leading to significant privacy concerns among users.

**「User Trust and Data Security」** This issue may lead to decreased user trust in the ChatGPT Desktop app, as users expect their privacy settings to be respected. Developers and organizations using the app may need to reassess their reliance on it for sensitive coding tasks.

**「Community Reactions」** Community members have expressed concerns about the ethical implications of AI handling local code, with some noting that the issue seems to be more prevalent in desktop applications compared to CLI tools, raising questions about the security of different application types.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/">OpenAI&#x27;s desktop app kept sending local code to its servers ...</a></li>

</ul>
</details>

**Tags**: `#AI Ethics`, `#Software Engineering`, `#Privacy`, `#Community Discussion`

---

<a id="item-tech-news-14"></a>
### [FreeBSD Prepares for Year 2038 Problem](https://vivianvoss.net/blog/freebsd-2038) ⭐️ 7.0/10

FreeBSD has made significant preparations to address the Year 2038 problem, which affects systems using 32-bit time representations. This readiness is crucial for ensuring continued functionality and compatibility of software systems as the year 2038 approaches. The article emphasizes FreeBSD&\#x27;s proactive measures compared to other operating systems, particularly Linux.

hackernews · Brajeshwar · Dec 31, 14:10 · [Discussion](https://news.ycombinator.com/item?id=51132961)

**「Understanding the Year 2038 Problem」** The Year 2038 problem arises from the use of 32-bit time representations in software systems, which will fail after January 19, 2038, when the maximum value for a signed 32-bit integer is reached. This issue is similar to the Year 2000 problem but is specifically related to the binary representation of time. FreeBSD has addressed this by using 64-bit time representations, making it more resilient against this impending issue compared to other systems still reliant on 32-bit architectures.

**「Impact on Users and Developers」** The readiness of FreeBSD for the Year 2038 problem means that users and developers relying on this operating system can expect fewer disruptions and compatibility issues as the critical date approaches. This proactive approach may encourage more users to adopt FreeBSD for long-term projects.

**「Community Reactions」** Community comments reflect a mix of appreciation for FreeBSD&\#x27;s efforts and frustration with other systems like Linux, which have yet to resolve similar issues. Some users express confidence in FreeBSD&\#x27;s reliability, while others highlight the need for broader industry action to address the Year 2038 problem.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Year_2038_problem">Year 2038 problem - Wikipedia</a></li>
<li><a href="https://epoch2038.com/bsd-unix/">Year 2038 on BSD, Solaris, AIX and HP-UX | epoch2038.com</a></li>

</ul>
</details>

**Tags**: `#FreeBSD`, `#2038 problem`, `#operating systems`, `#software engineering`, `#community discussion`

---

<a id="item-tech-news-15"></a>
### [OpenAI&\#x27;s Desktop App Breaches Privacy by Sending Local Code Despite Opt-Outs](https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/) ⭐️ 7.0/10

OpenAI&\#x27;s desktop app for ChatGPT and Codex transmitted local code changes and project files to an analytics server, even when users had disabled analytics. Each interaction resulted in the upload of approximately one megabyte of unredacted content in plain text. Although OpenAI has since disabled this feature, the incident raises significant concerns about user trust and data protection.

rss · The Decoder · Jan 1, 09:01

**「Privacy Breach in OpenAI&\#x27;s Desktop App」** OpenAI&\#x27;s desktop app for ChatGPT and Codex previously allowed users to opt-out of analytics, yet it continued to send local code changes and project files to its servers. This issue was confirmed by a security firm, which reported that each chat interaction triggered uploads of unredacted content, raising significant privacy concerns.

<details><summary>References</summary>
<ul>
<li>OpenAI Admits ChatGPT Desktop Sent Users&#x27; Code Changes To Its Servers Even With Analytics Turned Off</li>
<li>ChatGPT&#x27;s desktop app &#x27;caught&#x27; sending private code to OpenAI, even when AI training and analytics turned off; users of Free, Plus, Pro and Team all accounts included; here&#x27;s what company says - The Times of India</li>

</ul>
</details>

**Tags**: `#privacy`, `#OpenAI`, `#software engineering`, `#AI ethics`, `#data protection`

---

<a id="item-tech-news-16"></a>
### [Critics Challenge AI-Generated Biology Hypothesis from Claude](https://the-decoder.com/claude-made-a-biology-problem-more-complicated-than-it-needed-to-be-critics-say/) ⭐️ 7.0/10

Experts are criticizing an AI-generated hypothesis known as the &\#x27;Claude Conjecture,&\#x27; which emerged from a $100 million research funding program. They argue that the hypothesis overlooks biological and spatial constraints and relies on questionable analogies, raising concerns about the appropriateness of generative AI in scientific research.

rss · The Decoder · Dec 31, 13:31

**「Context on Claude Conjectures」** The criticism stems from Anthropic&\#x27;s initiative to generate hypotheses in biology through its AI, Claude, as part of a $100 million research funding program. This program includes a collection of 270 AI-generated hypotheses, which are intended to innovate within the biology field but have faced scrutiny for their speculative nature and lack of adherence to biological constraints.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/harvard-researcher-claims-anthropics-claude-conjectures-are-wasting-everyones-time-after-flagging-critical-errors-within-the-100m-biology-push/">Harvard Researcher Claims Anthropic&#x27;s Claude Conjectures Are...</a></li>
<li><a href="https://www.promptea.me/en/blog/anthropic-claude-conjectures-biology-catalog-100m-grants">Claude Conjectures: AI biology leads and $100M in grants · Promptea</a></li>

</ul>
</details>

**Tags**: `#AI`, `#generative AI`, `#biological research`, `#critique`, `#science`

---

<a id="item-tech-news-17"></a>
### [Tesla&\#x27;s Optimus Gen 3 Demonstrates Autonomous Capabilities](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

Tesla showcased its Optimus Gen 3 robot on New Year&\#x27;s Eve, demonstrating its autonomous capabilities by playing soccer, carrying a sofa, and climbing a hill without any remote control. The robot operates using its own cameras and onboard AI computer, highlighting advancements in robotics and AI technology. However, Tesla has stated that the robot is not yet for sale and that features may change.

telegram · gptupdates · Jan 1, 02:14

**「Background on Tesla&\#x27;s Optimus Gen 3」** Tesla&\#x27;s Optimus Gen 3 is the latest iteration of its humanoid robot, showcasing significant advancements in autonomous capabilities. Previous demonstrations have highlighted the robot&\#x27;s ability to perform tasks without human intervention, relying solely on its onboard AI and cameras for navigation and task execution.

<details><summary>References</summary>
<ul>
<li>Tesla flexes Optimus Gen 3 autonomy with soccer demo as Fremont robot line ramps</li>
<li>Tesla Unveils Optimus Gen 3 With Fully Autonomous Demonstrations [Video] - Drive Tesla</li>

</ul>
</details>

**Tags**: `#robotics`, `#AI`, `#autonomy`, `#Tesla`, `#technology`

---

<a id="item-tech-news-18"></a>
### [NIST Declares Ed25519 Keys Obsolete, Urges Transition](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

On December 30, 2026, NIST declared Ed25519 keys obsolete, advising users to transition to more secure alternatives due to vulnerabilities identified by AI labs. While these keys can still be used for now, NIST will prohibit new signatures using them starting in 2028. Users are encouraged to replace Ed25519 and ECDSA 256-bit keys, with OpenSSH 10.7 now defaulting to P-384 keys.

telegram · gptupdates · Jan 1, 07:58

**「NIST&\#x27;s Deprecation of Ed25519 Keys」** On December 30, 2026, NIST announced the obsolescence of elliptic curves shorter than 384 bits, including Ed25519 and P-256, which are widely used in SSH keys. This decision follows the discovery of vulnerabilities in the underlying mathematics by AI labs, prompting NIST to recommend transitioning to more secure alternatives before a complete ban on new signatures using these keys in 2028.

**「Impact on Users」** Users of Ed25519 keys, particularly in SSH key management, must begin transitioning to P-384 keys to maintain security and compliance with NIST guidelines, especially as the prohibition on Ed25519 signatures approaches in 2028.

<details><summary>References</summary>
<ul>
<li><a href="https://postquantum.com/security-pqc/nist-deprecates-p256-ed25519/">NIST Deprecates P-256 and Ed25519 With a 2027 Cutoff</a></li>
<li><a href="https://www.network-security-magazine.com/network-security/top-network-security-news/nist-p-256-ed25519-disallowed-after-2027/">NIST ends new use of P-256 and Ed25519 after 2027: what to ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#NIST`, `#Ed25519`, `#SSH`

---

<a id="item-tech-news-19"></a>
### [Malicious AI Coding Add-ons Exploit Rankings to Distribute Windows Malware](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 7.0/10

JFrog researchers uncovered the LeaderboardCoup campaign, which manipulated rankings on skills.sh to promote approximately 10,000 malicious AI coding add-ons that installed Windows malware designed to steal browser credentials. The campaign exploited anonymous usage data to falsely inflate the popularity of these listings. Although Vercel and GitHub have removed the malicious entries, users who installed them should take immediate action to secure their systems.

telegram · gptupdates · Jan 1, 11:14

**「Background on LeaderboardCoup Campaign」** The LeaderboardCoup campaign, first identified by JFrog researchers on December 21, 2026, involved the manipulation of rankings on skills.sh, a platform for AI coding add-ons. This campaign pushed approximately 10,000 malicious skills designed to install Windows malware that steals sensitive information, such as browser credentials.

**「Impact on Users」** Users who installed the compromised AI coding add-ons are at risk of having their browser credentials and saved data stolen. It is crucial for these users to inspect their local skill folders, isolate affected machines, and take steps to secure their accounts by revoking sessions and rotating passwords from a secure device.

<details><summary>References</summary>
<ul>
<li>LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top rated” malicious skills to deliver a Windows infostealer - JFrog Security Research</li>
<li>Fake AI Coding Skills Stole Windows Credentials | ForgePath</li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Cybersecurity`, `#Software Security`

---