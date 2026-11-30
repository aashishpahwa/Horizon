---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 69 items, 21 important content pieces were selected

---

**Technology News**
1. [Nvdriver: Open-Source Rust Driver for Nvidia GPUs](#item-tech-news-1) ⭐️ 8.0/10
2. [Post-quantum Encryption Adoption Highlights Community Concerns](#item-tech-news-2) ⭐️ 8.0/10
3. [TrojanMaxxing: Exploiting VLM Backdoors with Weight-Space Programming](#item-tech-news-3) ⭐️ 8.0/10
4. [Reall3dViewer v3.3.0 Introduces 3D Gaussian Splatting Renderer on Three.js](#item-tech-news-4) ⭐️ 8.0/10
5. [Gemini 4 Generates Initial Weights for New LLM](#item-tech-news-5) ⭐️ 7.0/10
6. [Roc 0.1.0 Released After Eight Years of Development](#item-tech-news-6) ⭐️ 7.0/10
7. [AlexNot Introduces a New Symbolic Solver for ARC-AGI Challenges](#item-tech-news-7) ⭐️ 7.0/10
8. [Importance of Frequent Failover Testing in Distributed Systems](#item-tech-news-8) ⭐️ 7.0/10
9. [Nearly 2 Billion Credentials Exposed in Public Database](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic Announces Theoretical Breakthrough in Cryptanalysis](#item-tech-news-10) ⭐️ 7.0/10
11. [Lenny&\#x27;s Podcast: Coding is solved—now what do we do? - Simon Willison](#item-tech-news-11) ⭐️ 7.0/10
12. [Amazon to Sell Trainium AI Chips to External Data Centers by Late 2027](#item-tech-news-12) ⭐️ 7.0/10
13. [Cryptography Panel Prepares Statement on AI Breakthrough in Theoretical Cryptanalysis](#item-tech-news-13) ⭐️ 7.0/10
14. [AutoFA: Targeted AI Improvement Strategies](#item-tech-news-14) ⭐️ 7.0/10
15. [Advancements and Implications of Edge AI Technology](#item-tech-news-15) ⭐️ 7.0/10
16. [Enact Intelligence Secures $30 Million for Tactile Sensing in Robotics](#item-tech-news-16) ⭐️ 7.0/10
17. [Kandinsky-ImageSR-2.0-Prune-2.7B Model Released, 44% Lighter](#item-tech-news-17) ⭐️ 7.0/10
18. [AInVFX Releases Paint a Plate 1.12.0 for ComfyUI with Enhanced VFX Features](#item-tech-news-18) ⭐️ 7.0/10
19. [Top Cryptographers Form CIRG to Address Encryption Breaches](#item-tech-news-19) ⭐️ 7.0/10
20. [New Method for Emulating FP64 Precision in GPUs](#item-tech-news-20) ⭐️ 7.0/10
21. [Kandinsky Releases KVAE 3.0 Tokenizers with Enhanced Efficiency](#item-tech-news-21) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvdriver: Open-Source Rust Driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

Nvdriver is a newly released open-source Rust driver for Nvidia GPUs, designed to operate within the Linux kernel. This clean-room implementation aims to provide an alternative to existing drivers, generating significant interest and discussion within the developer community.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Background on GPU Drivers」** GPU drivers are essential for enabling communication between the operating system and the graphics hardware. The complexity of these drivers often involves intricate details that are not well-documented, making the development of a clean-room implementation particularly challenging.

**「Community Reactions」** Community members have expressed curiosity about the feasibility of creating a clean-room driver, with some questioning how this can be achieved using large language models \(LLMs\). Others have shared their experiences with GPU hardware, highlighting the challenges and excitement of working with powerful systems.

**Tags**: `#open source`, `#GPU drivers`, `#Rust`, `#Nvidia`, `#Linux kernel`

---

<a id="item-tech-news-2"></a>
### [Post-quantum Encryption Adoption Highlights Community Concerns](https://radar.cloudflare.com/post-quantum) ⭐️ 8.0/10

The article discusses the adoption of post-quantum encryption, emphasizing community concerns about the vulnerabilities of current encryption methods in light of quantum computing advancements. It highlights significant discussions around the potential risks associated with both pre-quantum and post-quantum encryption techniques, particularly regarding the security of algorithms like RSA and lattice-based schemes. The article serves as a critical resource for understanding the implications of these developments in encryption technology.

hackernews · mfiguiere · Nov 29, 23:31 · [Discussion](https://news.ycombinator.com/item?id=50693569)

**「Understanding Post-Quantum Encryption」** Post-quantum encryption is designed to secure data against potential threats posed by quantum computing, which could break traditional encryption methods like RSA. As of 2026, the adoption of post-quantum cryptography remains uneven, with only about 3% of banks implementing it, despite growing concerns about quantum threats and the need for secure migration strategies as outlined by NIST standards.

**「Impact on Encryption Practices」** The ongoing discussions and concerns about post-quantum encryption may lead organizations to reconsider their encryption strategies, potentially accelerating the adoption of hybrid encryption methods to mitigate risks associated with quantum computing threats.

**「Community Insights」** Community comments reveal a mix of skepticism and proactive measures regarding encryption security, with some users advocating for hybrid encryption schemes to safeguard against potential vulnerabilities in both current and emerging encryption methods.

<details><summary>References</summary>
<ul>
<li><a href="https://axis-intelligence.com/post-quantum-cryptography-statistics/">Post-Quantum Cryptography Statistics 2026: Market Size ...</a></li>

</ul>
</details>

**Tags**: `#encryption`, `#quantum computing`, `#security`, `#software engineering`, `#community discussion`

---

<a id="item-tech-news-3"></a>
### [TrojanMaxxing: Exploiting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

The article introduces a novel technique called TrojanMaxxing, which exploits vulnerabilities in Vector Language Models \(VLMs\) through weight-space programming. This method raises significant security concerns as it allows attackers to manipulate VLMs to produce predetermined outputs based on specific inputs, potentially compromising AI security and model deployment.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Understanding Weight-Space Programming」** Weight-space programming is a technique that allows manipulation of a model&\#x27;s weights directly, treating them like a program. This approach enables a model to modify another model&\#x27;s weights to achieve specific outcomes without relying on traditional gradient descent methods. The concept raises significant security concerns, particularly regarding the deployment of vector language models \(VLMs\) in sensitive applications.

**「Impact on AI Security Practices」** This technique suggests that organizations must treat AI models with the same caution as untrusted software binaries, as the manipulation of VLMs could lead to unintended and harmful consequences if deployed without proper safeguards.

**「Community Perspectives on VLM Manipulation」** Community members expressed concerns about the nature of the backdoors described, with some arguing that AI models should be treated like untrusted binaries. Others highlighted the implications of weight-space programming, noting its potential to allow LLMs to modify other models&\#x27; weights directly, raising questions about our understanding of these systems.

<details><summary>References</summary>
<ul>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight - Space Programming : LLMs can natively read...</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#VLM`, `#Weight-Space Programming`, `#Machine Learning`, `#Cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Reall3dViewer v3.3.0 Introduces 3D Gaussian Splatting Renderer on Three.js](https://github.com/reall3d-com/Reall3dViewer) ⭐️ 8.0/10

Reall3dViewer has released version 3.3.0, which features a new web renderer utilizing 3D Gaussian Splatting on Three.js. This update supports streaming of large scenes with up to 150 million points and various file formats, including .ply, .splat, and .spx. The renderer achieves 60 FPS on desktops with discrete GPUs and maintains performance on laptops and smartphones.

telegram · gptupdates · Nov 30, 11:14

**「Background Information」** The update enhances the capabilities of Reall3dViewer, which is designed for industrial 3D graphics applications. The introduction of Gaussian Splatting allows for adaptive level of detail \(LOD\) rendering, making it suitable for a range of devices from desktops to smartphones.

**「User Impact」** Developers can leverage the new features for efficient rendering of complex 3D scenes in web applications, benefiting from improved performance and reduced file sizes due to the SPX format, which compresses files by over 95% compared to PLY.

**Tags**: `#3D Rendering`, `#Three.js`, `#Gaussian Splatting`, `#Software Engineering`, `#Web Technologies`

---

<a id="item-tech-news-5"></a>
### [Gemini 4 Generates Initial Weights for New LLM](https://weights-as-code.pages.dev/) ⭐️ 7.0/10

A new method for constructing large language models \(LLMs\) has been introduced, where the initial weights are generated by Gemini 4, comprising 97% of the model&\#x27;s bytes. This approach has sparked technical discussions within the AI community, highlighting its significance in the field of machine learning.

hackernews · umjunsik132 · Nov 30, 13:00 · [Discussion](https://news.ycombinator.com/item?id=50699217)

**「Background on Gemini 4」** Gemini is a series of multimodal large language models developed by Google DeepMind, with Gemini 4 being the latest iteration announced on December 6, 2023. This model is designed for advanced applications in software engineering, enterprise knowledge work, and cybersecurity, showcasing significant improvements over its predecessors, LaMDA and PaLM 2.

**「Impact on AI Development」** This development may lead to more efficient LLM training processes, as using pre-generated weights could reduce the time and resources needed for traditional training methods.

**「Community Insights」** Community members have expressed varied opinions, with some discussing the challenges of using generated weights for further training, while others draw parallels to concepts like Gödel Machines and Hypernetworks, indicating a rich dialogue around the implications of this method.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Gemini_%28AI_model%29">Gemini (AI model)</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/">Introducing Gemini 4 Argon - The Keyword</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-argon/">Gemini 4 Argon - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Machine Learning`, `#Neural Networks`, `#Software Engineering`

---

<a id="item-tech-news-6"></a>
### [Roc 0.1.0 Released After Eight Years of Development](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc version 0.1.0 has been officially released after eight years of development, introducing a new functional programming language that emphasizes performance and advanced error handling features. This release is particularly aimed at developers interested in functional programming alternatives.

hackernews · DrDeadCrash · Nov 30, 12:15 · [Discussion](https://news.ycombinator.com/item?id=50698834)

**「Introduction to Roc Programming Language」** Roc is a new functional programming language that has been under development for eight years, focusing on performance and error handling. The language aims to provide a fast and user-friendly experience, addressing common challenges faced by developers in functional programming. Roc&\#x27;s design emphasizes memory safety and side-effect-free code, making it an appealing alternative for those familiar with languages like Elm and Haskell.

**「Developer Adoption」** The release of Roc 0.1.0 may encourage developers seeking a functional programming language with strong performance and error handling capabilities to adopt it, potentially influencing their choice of tools for software development.

**「User Experiences」** Community members have expressed positive experiences with Roc, noting its performance and ease of use, particularly in comparison to other languages like Elm and Elixir. Users appreciate its error handling capabilities and the guarantees it offers for memory safety and side-effect-free code.

**Tags**: `#programming languages`, `#functional programming`, `#software development`, `#community feedback`

---

<a id="item-tech-news-7"></a>
### [AlexNot Introduces a New Symbolic Solver for ARC-AGI Challenges](https://ncase.me/alexnot-paper/AlexNot2026.pdf) ⭐️ 7.0/10

AlexNot is a newly introduced symbolic solver designed to tackle ARC-AGI challenges, achieving a score of 13.33% on the ARC-AGI-2 Public Evaluation. This performance is comparable to the top three private evaluation scores from 2025, although the community has raised concerns about the relevance of comparing public and private scores. The solver&\#x27;s approach emphasizes symbolic reasoning, which has sparked discussions about its implications and effectiveness in solving complex problems.

hackernews · Eamarvac · Nov 30, 12:41 · [Discussion](https://news.ycombinator.com/item?id=50699057)

**「Context of ARC-AGI Challenges」** ARC-AGI challenges are designed to test artificial intelligence systems on their ability to solve novel problems that may not be represented in their training data. The introduction of symbolic solvers like AlexNot represents a shift towards explainable AI methods, contrasting with traditional probabilistic approaches.

**「Consequences for AI Development」** The introduction of AlexNot may influence future AI research by encouraging a focus on symbolic reasoning, potentially leading to more efficient solutions for ARC-AGI puzzles. However, the community&\#x27;s skepticism regarding its performance highlights the ongoing challenges in developing robust symbolic solvers.

**「Community Reactions」** Community members have expressed mixed reactions to AlexNot&\#x27;s performance, with some praising its approach to symbolic logic while others caution against the misleading nature of its reported scores. Discussions also highlight the challenges of adapting symbolic solvers to new types of puzzles that may arise.

**Tags**: `#AI`, `#symbolic reasoning`, `#ARC-AGI`, `#machine learning`, `#community discussion`

---

<a id="item-tech-news-8"></a>
### [Importance of Frequent Failover Testing in Distributed Systems](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

The article stresses the critical need for frequent failover testing in distributed systems to enhance reliability. It argues that regular testing helps identify potential failures and ensures that backup systems function correctly when needed. This practice is essential for maintaining system integrity and minimizing downtime.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**「Importance of Failover Testing」** Failover testing is a critical practice in distributed systems to ensure reliability and minimize downtime during failures. Previous discussions, such as those highlighted in a 2014 Usenix paper, emphasize that large distributed systems can fail catastrophically, underscoring the need for regular testing to prepare for such events. This aligns with the current emphasis on frequent failover testing as a means to enhance system resilience.

**「Consequences of Infrequent Testing」** Failing to conduct regular failover tests can lead to catastrophic outages and data loss, as evidenced by historical failures in major distributed systems. Organizations that neglect this practice risk being unprepared during actual system failures, potentially resulting in significant operational disruptions.

**「Community Perspectives on Failover Testing」** Community members highlighted the importance of regular failover drills, comparing it to first aid training that requires refreshers to ensure readiness. Some shared experiences of organizations that neglected testing, leading to severe consequences, emphasizing that frequent practice is crucial for effective disaster recovery.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/diagnose-distributed-ai-workload-failures-with-nvidia-attribution/">2026-11-03 — NVIDIA Attribution Tool for Diagnosing Distributed AI Workload Failures</a></li>

</ul>
</details>

**Tags**: `#failover`, `#distributed systems`, `#software engineering`, `#reliability`, `#community insights`

---

<a id="item-tech-news-9"></a>
### [Nearly 2 Billion Credentials Exposed in Public Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

A database leak has exposed nearly 2 billion credentials, raising significant security concerns for users and organizations alike. This incident highlights the urgent need for enhanced protective measures in cybersecurity practices.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Context of the Credential Leak」** A recently discovered database leak has exposed approximately 2 billion credentials, including email addresses, login names, and passwords, in plaintext. This database was publicly accessible and lacked any form of password protection or encryption, raising significant security concerns for users and organizations alike.

**「Impact on Users and Organizations」** The exposure of such a vast number of credentials may lead to increased phishing attacks and identity theft, prompting users to change passwords and organizations to bolster their security protocols.

**「Community Reactions」** Community members are discussing the potential for this dataset to be indexed in services like Have I Been Pwned, indicating a proactive approach to managing the fallout from the breach.

<details><summary>References</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://www.techradar.com/pro/security/massive-data-breach-exposes-2-billion-credentials-email-addresses-login-names-passwords-and-more-all-leaked-online-in-major-database-breach">Massive data breach exposes 2 billion credentials ... | TechRadar</a></li>

</ul>
</details>

**Tags**: `#data breach`, `#cybersecurity`, `#credentials`, `#public database`

---

<a id="item-tech-news-10"></a>
### [Anthropic Announces Theoretical Breakthrough in Cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) ⭐️ 7.0/10

Anthropic has announced a significant theoretical breakthrough in cryptanalysis, which has generated considerable discussion within the community. This advancement is related to quasi-polynomial quantum algorithms for module lattices, potentially impacting cryptographic systems. The announcement has raised questions about its implications for existing cryptographic standards and practices.

hackernews · bifftastic · Nov 29, 19:54 · [Discussion](https://news.ycombinator.com/item?id=50691466)

**「Context of Anthropic&\#x27;s Announcement」** The recent claims about Anthropic&\#x27;s breakthrough in theoretical cryptanalysis stem from a viral post on Hacker News, rather than an official announcement or publication from Anthropic itself. Prior to this, Anthropic had shared research in July 2026 regarding the use of their AI model, Claude, to discover cryptographic weaknesses, which may have contributed to the current discussions about their capabilities in cryptanalysis.

**「Potential Consequences」** The breakthrough could lead to vulnerabilities in current cryptographic systems, necessitating urgent updates and patches to maintain security. This concern is particularly relevant for widely used encryption methods like ECC and AES, which may require significant lead time for implementation.

**「Community Reactions」** Community members have expressed skepticism regarding the announcement&\#x27;s implications, with some questioning the connection between the breakthrough and concepts like &\#x27;Machine Money&\#x27;. Others noted that while the work is valuable, it may not be as catastrophic as some reactions suggest.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/anthropic-theoretical-cryptanalysis-breakthrough-claimed-vs-verified-november-2026">Anthropic Cryptanalysis Breakthrough: What Is Claimed vs ...</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#theoretical computer science`, `#AI`, `#security`, `#community discussion`

---

<a id="item-tech-news-11"></a>
### [Lenny&\#x27;s Podcast: Coding is solved—now what do we do? - Simon Willison](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 7.0/10

In a recent episode of Lenny Rachitsky&\#x27;s podcast, Simon Willison explores the changing landscape of software engineering due to the rise of coding agents. He emphasizes that while the need for experienced engineers remains, the traditional skill of manually writing code is diminishing. This discussion reflects on the implications of AI in software development and the future responsibilities of engineers.

rss · Simon Willison · Nov 29, 23:58

**「Context on Coding Agents」** The podcast serves as a follow-up to a previous conversation in April 2026, where Willison and Rachitsky discussed the impact of AI on software engineering. The ongoing advancements in coding agents have prompted a reevaluation of the skills required in the field.

**「Consequences for Software Engineers」** As coding agents become more prevalent, software engineers may need to adapt by focusing on higher-level responsibilities such as project management and system design, rather than traditional coding tasks. This shift could lead to a redefinition of roles within the industry.

**Tags**: `#software engineering`, `#AI`, `#podcast`, `#coding agents`, `#technology trends`

---

<a id="item-tech-news-12"></a>
### [Amazon to Sell Trainium AI Chips to External Data Centers by Late 2027](https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/) ⭐️ 7.0/10

Amazon plans to sell its Trainium AI chips directly to external data centers starting in late 2027. This move aims to compete with established players like Nvidia, AMD, and Google in the AI hardware market. The initiative is part of a broader strategy to establish a significant presence in the semiconductor industry.

rss · The Decoder · Nov 30, 13:56

**「Context of Amazon&\#x27;s Chip Development」** Amazon&\#x27;s Trainium AI chips are designed to enhance its cloud computing services and are part of a larger effort to diversify its business model beyond e-commerce. This announcement marks a significant step in Amazon&\#x27;s strategy to enter the competitive AI chip market.

**「Competitive Landscape Shift」** The introduction of Amazon&\#x27;s Trainium chips could disrupt the current market dynamics, potentially lowering prices and increasing options for companies seeking AI hardware solutions. This may lead to enhanced competition among major chip manufacturers.

**Tags**: `#AI hardware`, `#Amazon`, `#Trainium`, `#data centers`, `#technology industry`

---

<a id="item-tech-news-13"></a>
### [Cryptography Panel Prepares Statement on AI Breakthrough in Theoretical Cryptanalysis](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/) ⭐️ 7.0/10

A 21-member cryptography panel is preparing a statement regarding a potential breakthrough in theoretical cryptanalysis achieved by AI labs. While this development signals significant advancements in the field, it is noted that current cryptosystems are not in immediate danger from these findings.

rss · The Decoder · Nov 29, 19:04

**「Context on Cryptography and AI」** The Cryptography Incident Review Group \(CIRG\) has been formed by 21 prominent cryptographers to address emerging concerns regarding potential breakthroughs in cryptanalysis, particularly those involving AI technologies. This follows discussions by experts like Scott Aaronson, who anticipates significant advancements in theoretical cryptanalysis by AI labs, although he notes that these developments are not expected to pose an immediate threat to existing cryptographic systems.

<details><summary>References</summary>
<ul>
<li><a href="https://readmodelmag.com/stories/cirg-cryptographers-incident-review-group">CIRG: 21 cryptographers form incident group amid AI break rumors</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI`, `#theoretical research`, `#machine learning`, `#security`

---

<a id="item-tech-news-14"></a>
### [AutoFA: Targeted AI Improvement Strategies](https://huggingface.co/blog/nvidia/autofa) ⭐️ 7.0/10

The article discusses AutoFA, a new approach to enhancing AI performance through targeted improvements. It highlights innovative strategies that aim to optimize AI systems, particularly in the context of Hugging Face&\#x27;s ongoing contributions to the field of artificial intelligence.

rss · Hugging Face Blog · Nov 30, 13:56

**「Context on AI Improvement Strategies」** The article discusses targeted improvements in AI performance, which aligns with ongoing research in the field of machine learning. Previous works, such as the paper on Automatic Feature and Architecture Selection \(AutoFAS\), have explored similar themes of optimizing AI systems for better efficiency and effectiveness.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2205.09394">[2205.09394] AutoFAS : Automatic Feature and Architecture Selection...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#Hugging Face`, `#technology news`

---

<a id="item-tech-news-15"></a>
### [Advancements and Implications of Edge AI Technology](https://huggingface.co/blog/Arm/edge-ai-in-wonderland) ⭐️ 7.0/10

The article discusses recent advancements in Edge AI technology, which focuses on processing data closer to the source rather than relying on centralized data centers. This shift has significant implications for various applications in artificial intelligence and machine learning, making it a crucial topic for those interested in the future of these technologies.

rss · Hugging Face Blog · Nov 30, 11:16

**「Understanding Edge AI」** Edge AI refers to the practice of performing data processing at the edge of the network, which allows for faster response times and reduced bandwidth usage compared to traditional centralized processing methods. This technology is becoming increasingly relevant as the demand for real-time data processing grows.

**Tags**: `#Edge AI`, `#Artificial Intelligence`, `#Machine Learning`, `#Hugging Face`, `#Technology`

---

<a id="item-tech-news-16"></a>
### [Enact Intelligence Secures $30 Million for Tactile Sensing in Robotics](https://www.technologyreview.com/2026/11/30/1148915/greater-zurich-a-frontier-lab-for-physical-ai/) ⭐️ 7.0/10

Zurich-based startup Enact Intelligence has raised $30 million in a pre-seed funding round to enhance robots&\#x27; tactile sensing capabilities. The funding was backed by notable AI figures including Yann LeCun, Arthur Mensch, and Thomas Wolf, indicating strong support for advancements in physical AI technology.

rss · MIT Tech Review · Nov 30, 13:00

**「Funding for Tactile Sensing Robotics」** Enact Intelligence, a Zurich-based startup, has recently emerged from stealth mode after securing $30 million in pre-seed funding. This funding is aimed at developing robots with enhanced tactile sensing capabilities, allowing them to better interact with objects by feeling force and touch, which is crucial for tasks requiring precision.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/enact-intelligence-30m-pre-seed-robot-touch">Zurich startup Enact raises $30M to give robots a sense of touch</a></li>

</ul>
</details>

**Tags**: `#AI`, `#robotics`, `#funding`, `#technology`, `#innovation`

---

<a id="item-tech-news-17"></a>
### [Kandinsky-ImageSR-2.0-Prune-2.7B Model Released, 44% Lighter](https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B) ⭐️ 7.0/10

The Kandinsky-ImageSR-2.0-Prune-2.7B model has been released, achieving a 44% reduction in size compared to its predecessor, now occupying 4.45 GB of VRAM instead of 8.01 GB. This model retains key functionalities and is optimized for performance, being 32% faster in processing time. It is available under the MIT license and includes custom nodes and workflows for ComfyUI compatible with PyTorch and Apple MLX.

telegram · gptupdates · Nov 30, 11:17

**「Kandinsky ImageSR Model Development」** The Kandinsky-ImageSR-2.0-Prune-2.7B model is a pruned and distilled version of the original Kandinsky ImageSR 2.0, which was released on November 28, 2026. This new model reduces the size significantly while retaining performance, reflecting ongoing efforts in AI to optimize model efficiency and resource usage.

**「Performance and Compatibility Improvements」** Users can expect improved performance with the new model, as it processes tiles 32% faster while maintaining accuracy within 0.3 dB PSNR compared to the original model. However, due to changes in block dimensions, the model requires custom loaders, which may affect compatibility with existing systems.

<details><summary>References</summary>
<ul>
<li><a href="https://pola.rs/posts/announcing-polars-2/">2026-09-03 — Pre-Release of Polars 2.0</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#model optimization`, `#Kandinsky`, `#pruning`

---

<a id="item-tech-news-18"></a>
### [AInVFX Releases Paint a Plate 1.12.0 for ComfyUI with Enhanced VFX Features](https://github.com/AInVFX/ainvfx-paintaplate) ⭐️ 7.0/10

AInVFX has released version 1.12.0 of Paint a Plate for ComfyUI, introducing significant enhancements for VFX editing, including local compositing capabilities and advanced simulation tools. This update supports NVIDIA GPUs with a minimum of 16 GB VRAM and allows for editing shots up to 20 seconds long, with features like multi-layer edits and the generation of smoke, fire, and water simulations. The software operates entirely locally, preserving original pixels while providing various editing modes and export options.

telegram · gptupdates · Nov 30, 11:26

**「Background on Paint a Plate」** Paint a plate is an open-source extension for ComfyUI that allows users to edit video shots by painting on the first frame and applying those edits throughout the entire shot. The previous version of Paint a plate introduced basic editing capabilities, but version 1.12.0 significantly enhances these features with local VFX compositing and advanced simulation tools, making it more suitable for professional visual effects work.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AInVFX/ainvfx-paintaplate">GitHub - AInVFX / ainvfx -paintaplate: A ComfyUI node pack with its...</a></li>
<li><a href="https://www.runcomfy.com/comfyui-nodes/ainvfx-paintaplate">ainvfx -paintaplate detailed guide | ComfyUI</a></li>

</ul>
</details>

**Tags**: `#VFX`, `#ComfyUI`, `#AI`, `#Software Engineering`, `#Open Source`

---

<a id="item-tech-news-19"></a>
### [Top Cryptographers Form CIRG to Address Encryption Breaches](https://cirg.org/) ⭐️ 7.0/10

A new group called the Cryptography Incident Review Group \(CIRG\) has been established by over 20 leading cryptographers to assist organizations in responding to encryption breaches. This initiative aims to provide guidance on disclosing cryptographic breaches, reporting procedures, and planning for cryptographic resilience. The formation comes amid rumors of significant advancements in cryptography by companies like OpenAI and Anthropic.

telegram · gptupdates · Nov 30, 12:05

**「Formation of CIRG」** The Cryptography Incident Review Group \(CIRG\) has been established by over 20 leading cryptographers to assist organizations in responding to encryption breaches. This initiative comes amid rising concerns about vulnerabilities in cryptographic algorithms, particularly in light of recent advancements in cryptanalysis. The group&\#x27;s focus is on advising how to disclose breaches, communicate with affected parties, and enhance cryptographic resilience.

<details><summary>References</summary>
<ul>
<li><a href="https://cirg.org/">Cryptography Incident Review Group</a></li>
<li><a href="https://www.zerohedge.com/ai/cryptographys-biggest-names-assemble-code-break-response-team-cryptic-anthropic-post-sparks">Cryptography &#x27;s Biggest Names Assemble Code-Break... | ZeroHedge</a></li>
<li><a href="https://forklog.com/en/leading-cryptographers-form-group-to-address-encryption-breaches/">Leading Cryptographers Form Group to Address Encryption... | ForkLog</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#AI`, `#encryption`, `#software engineering`

---

<a id="item-tech-news-20"></a>
### [New Method for Emulating FP64 Precision in GPUs](https://arxiv.org/abs/2609.37693) ⭐️ 7.0/10

A new method for efficiently emulating FP64 precision in GPUs has been proposed, utilizing lower precision calculations. This approach can significantly enhance performance in scientific computing, achieving speed improvements of up to 83 times on the B300 GPU compared to native FP64 calculations. The method involves combinatorial optimization to minimize low-precision operations while ensuring accurate FP64 results.

telegram · gptupdates · Nov 30, 12:28

**「Background on FP64 Emulation in GPUs」** Modern GPUs have increasingly reduced native FP64 \(double precision\) performance in favor of lower precision formats like FP8 and FP4, which are optimized for tensor operations. Previous techniques for emulating FP64 using lower precision calculations have been explored, but they often result in lower effective precision compared to true double precision. The new method discussed in the article proposes a more efficient approach to emulate FP64, potentially improving performance significantly for scientific computations.

**「Impact on Scientific Computing」** This advancement allows for more practical and efficient scientific calculations on modern GPUs, particularly as native FP64 performance continues to decline. Users may need to adapt their workflows to leverage this new emulation technique effectively.

**Tags**: `#GPU`, `#FP64`, `#performance`, `#scientific computing`, `#emulation`

---

<a id="item-tech-news-21"></a>
### [Kandinsky Releases KVAE 3.0 Tokenizers with Enhanced Efficiency](https://github.com/kandinskylab/kvae/?utm_source=tg_channel-name_datasecrets&amp;amp;utm_medium=fix&amp;amp;utm_campaign=frk3_tech_rus_gigachat_aij_nov-dec2026_rk2629651gr62347_b2d&amp;amp;utm_content=b2d&amp;amp;utm_term=banner&amp;amp;erid=2Vfnxw8jZ7j) ⭐️ 7.0/10

Kandinsky has released KVAE 3.0 tokenizers, which significantly enhance efficiency and accuracy in processing video, image, and audio data. The video tokenizer now requires four times fewer tokens for the same length and resolution compared to the previous version, while the image tokenizer reduces parameters from 218 million to 86 million, improving pixel value recovery. The audio tokenizer supports stereo sound at 48 kHz, maintaining stereo effects during compression.

telegram · gptupdates · Nov 30, 14:07

**「Previous Versions and Popularity」** The KVAE tokenizers have been downloaded over 100,000 times from Hugging Face, with the video version being particularly popular due to its strong compression capabilities. This release updates all three tokenizers to improve their performance in machine learning applications.

**「Consequences for Users」** The improvements in KVAE 3.0 are expected to lower computational costs for training video models and enhance the quality of image and audio processing, making it a valuable tool for developers and researchers in AI and machine learning.

**Tags**: `#tokenization`, `#machine learning`, `#AI`, `#Kandinsky`, `#software engineering`

---