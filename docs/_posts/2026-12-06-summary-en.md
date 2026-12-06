---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 64 items, 29 important content pieces were selected

---

**Technology News**
1. [OpenAI Model Claims to Disprove Generalized Poincaré Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [Performance Boost in ggerganov/llama.cpp with Release b13018](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH Adds Support for Composite ML-DSA 87 and ECDSA p384](#item-tech-news-3) ⭐️ 8.0/10
4. [Intel Confirms Unfixable Hyper-Threading Flaw in Several CPUs](#item-tech-news-4) ⭐️ 8.0/10
5. [Gaia Releases Two-Billion-Star Map, Revealing Closest Black Hole](#item-tech-news-5) ⭐️ 8.0/10
6. [Anthropic and OpenAI Joint Statement on Cryptography Advances](#item-tech-news-6) ⭐️ 8.0/10
7. [The Bitter Lesson for Agent Memory in AI](#item-tech-news-7) ⭐️ 8.0/10
8. [Concerns Raised Over P-256 Elliptic Curve Cryptography Vulnerabilities](#item-tech-news-8) ⭐️ 8.0/10
9. [Plato&\#x27;s Key: Enhancing LLMs with Rotation and Global Scale](#item-tech-news-9) ⭐️ 8.0/10
10. [Stanford Research Reveals Shared Knowledge Space in Language Models](#item-tech-news-10) ⭐️ 8.0/10
11. [Low-Cost Mini-Internet Trains AI Tools to Outperform Larger Models](#item-tech-news-11) ⭐️ 8.0/10
12. [OpenAI and Anthropic to Upgrade Internet Encryption by Mid-2027](#item-tech-news-12) ⭐️ 8.0/10
13. [Minisign 2 Introduces Enhanced Code Signing Features](#item-tech-news-13) ⭐️ 7.0/10
14. [MAI Transcribe 2.5 Introduces New Speech Recognition Features](#item-tech-news-14) ⭐️ 7.0/10
15. [Exploring AI-Operated Drones with Claude](#item-tech-news-15) ⭐️ 7.0/10
16. [Claude Coke: Examining LLM Agents and Dark Web Activities](#item-tech-news-16) ⭐️ 7.0/10
17. [Mistral Vibe: New Coding Agent for Large Codebases](#item-tech-news-17) ⭐️ 7.0/10
18. [Cryptography Discussions Focus on Key Sizes and Security Implications](#item-tech-news-18) ⭐️ 7.0/10
19. [Evaluating Silent Instruction Overrides in LLMs](#item-tech-news-19) ⭐️ 7.0/10
20. [AI&\#x27;s Role in Consumer Vulnerability and Scams](#item-tech-news-20) ⭐️ 7.0/10
21. [OpenAI and Anthropic Highlight Cryptographic Weaknesses, Urge Post-Quantum Transition](#item-tech-news-21) ⭐️ 7.0/10
22. [New AI Software Approach Outperforms Traditional Methods](#item-tech-news-22) ⭐️ 7.0/10
23. [Chinese AI Developers Shift Focus to Google&\#x27;s Gemini 4 for Model Distillation](#item-tech-news-23) ⭐️ 7.0/10
24. [DoorDash Data Breach Involves AI Tools Across Four Countries](#item-tech-news-24) ⭐️ 7.0/10
25. [YouTube Excludes Fully AI-Generated Songs from Subscription Payouts](#item-tech-news-25) ⭐️ 7.0/10
26. [Anthropic and OpenAI Collaborate on AI Model Safety Limits](#item-tech-news-26) ⭐️ 7.0/10
27. [Elon Musk Predicts AI Supremacy by 2031 and Human Control Loss by 2036](#item-tech-news-27) ⭐️ 7.0/10
28. [Intel Begins Mass Production of Advanced AI Chip Packages](#item-tech-news-28) ⭐️ 7.0/10
29. [fframes: Fast Video Rendering Framework in Rust](#item-tech-news-29) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Model Claims to Disprove Generalized Poincaré Conjecture](https://the-decoder.com/an-openai-model-could-close-a-chapter-in-mathematics-spanning-more-than-a-century-if-its-claimed-proof-holds-up/) ⭐️ 9.0/10

An OpenAI model has reportedly disproved the generalized Poincaré conjecture, a significant unsolved problem in mathematics for over a century. One proof approach has been verified using the formal language Lean, and similar results have been reached by Anthropic researcher Levent Alpöge. This development could have profound implications for both mathematics and artificial intelligence if the claims hold up.

rss · The Decoder · Dec 6, 09:57

**「Understanding the Generalized Poincaré Conjecture」** The generalized Poincaré conjecture is a significant statement in topology, asserting that every closed n-manifold that is homotopy equivalent to the n-sphere is itself a sphere. This conjecture extends the original Poincaré conjecture, which specifically addressed three-dimensional manifolds and was proven by Grigori Perelman in 2003. The conjecture has been a central problem in mathematics for over a century, making any potential disproof a landmark event.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Poincar%C3%A9_conjecture">Generalized Poincaré conjecture</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#mathematics`, `#Poincaré conjecture`, `#AI research`, `#Millennium Prize Problems`

---

<a id="item-tech-news-2"></a>
### [Performance Boost in ggerganov/llama.cpp with Release b13018](https://github.com/ggml-org/llama.cpp/releases/tag/b13018) ⭐️ 8.0/10

The release of ggerganov/llama.cpp version b13018 introduces a 256-bit SVE implementation for matrix operations, significantly improving performance in machine learning tasks. This enhancement allows for a single-thread kernel to achieve speeds approximately 1.7-1.8 times faster than the previous NEON implementation on Graviton3, with multi-threaded performance also showing improvements of 1.5-1.6 times.

github · github-actions\[bot\] · Dec 5, 18:08

**「Understanding SVE and ggml」** The SVE \(Scalable Vector Extension\) is an advanced SIMD \(Single Instruction, Multiple Data\) architecture designed to improve performance for vector operations in CPUs. The ggml library, which is utilized in machine learning applications, has now integrated this SVE capability to optimize its matrix operations, particularly for the Q5\_Kx8 repacked gemv function.

**「Impact on Machine Learning Efficiency」** Users of the ggml library can expect enhanced efficiency in their machine learning tasks due to the improved performance of matrix operations, particularly when utilizing compatible hardware that supports SVE. This could lead to faster model training and inference times, benefiting developers and organizations relying on this library.

**Tags**: `#performance optimization`, `#machine learning`, `#software engineering`, `#SVE`, `#ggml`

---

<a id="item-tech-news-3"></a>
### [OpenSSH Adds Support for Composite ML-DSA 87 and ECDSA p384](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) ⭐️ 8.0/10

OpenSSH has added support for composite ML-DSA 87 and ECDSA p384, enhancing its cryptographic capabilities. This update aims to improve security measures within the protocol, reflecting a significant advancement in cryptographic technology.

hackernews · weeha · Dec 6, 05:37 · [Discussion](https://news.ycombinator.com/item?id=50781297)

**「OpenSSH&\#x27;s Cryptographic Enhancements」** OpenSSH has recently added support for composite ML-DSA 87 and ECDSA p384 signatures, which combine a post-quantum signature algorithm with an established elliptic curve signature scheme. This change implements features outlined in IETF draft-ietf-sshm-composite-sigs-01, although these algorithms are not enabled by default in the current version.

**「Impact on Users」** The introduction of these cryptographic algorithms may lead to improved security for users relying on OpenSSH for secure communications, particularly those utilizing hardware security modules like Yubikey.

**「Community Insights」** Community members have expressed cautious optimism about the changes, with some highlighting the historical distrust of hastily implemented encryption technologies and others noting the potential for issues arising from multiple simultaneous updates.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/openssh-adds-composite-ml-dsa-87-ecdsa-p384-signature-support">OpenSSH Adds Composite ML-DSA-87 + ECDSA-P384 Signature ...</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-adds-composite-ml-dsa-87-ecdsa-p-384-key-type-not-enabled-by-default">OpenSSH adds ML-DSA-87 plus P-384 key type, not yet default</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#machine learning`, `#community discussion`

---

<a id="item-tech-news-4"></a>
### [Intel Confirms Unfixable Hyper-Threading Flaw in Several CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) ⭐️ 8.0/10

Intel has confirmed an unfixable flaw in its Hyper-Threading technology affecting several CPU models, including Alder, Raptor, and Meteor Lake generations. This acknowledgment raises significant concerns for developers and engineers regarding performance and security implications in systems utilizing these CPUs.

hackernews · lucamark · Dec 6, 07:53 · [Discussion](https://news.ycombinator.com/item?id=50781892)

**「Background on Hyper-Threading Flaw」** Intel&\#x27;s Hyper-Threading technology allows each CPU core to handle two threads simultaneously, enhancing performance in multi-threaded applications. Recently, Intel acknowledged a flaw affecting this technology across multiple CPU generations, specifically the 12th, 13th, and 14th Gen Core processors, as well as Core Ultra chips. This flaw was documented in a recent erratum, indicating that no fix is planned.

**「Impact on Developers and Engineers」** The flaw may lead to performance degradation and security vulnerabilities in applications relying on Hyper-Threading, prompting developers to reconsider their software architecture and optimization strategies for affected Intel CPUs.

**「Community Reactions」** Some community members expressed concerns about Intel&\#x27;s transparency regarding processor issues, referencing past incidents like the FDIV debacle, while others discussed the technical implications of the flaw on Hyper-Threading functionality.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned">Intel Confirms Hyper-Threading Flaw Across Multiple CPU ...</a></li>
<li><a href="https://wccftech.com/intel-discovers-hyper-threading-bug-that-affected-multiple-cpu-generations/">Intel Lists A Hyper-Threading Bug Hitting 12th, 13th, 14th ...</a></li>
<li><a href="https://www.technetbooks.com/2026/12/intel-confirms-hyper-threading-hardware.html">Intel Confirms Hyper Threading Hardware Defect Across 4 CPU ...</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#Hyper-Threading`, `#CPU Flaw`, `#Software Engineering`, `#Performance`

---

<a id="item-tech-news-5"></a>
### [Gaia Releases Two-Billion-Star Map, Revealing Closest Black Hole](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond) ⭐️ 8.0/10

The European Space Agency&\#x27;s Gaia mission has unveiled a comprehensive two-billion-star map of our galaxy and beyond, significantly enhancing our understanding of the cosmos. This release includes the discovery of Gaia BH21, the closest known black hole to Earth, located 650 light-years away.

hackernews · rexbee · Dec 6, 02:14 · [Discussion](https://news.ycombinator.com/item?id=50780204)

**「Gaia&\#x27;s Mission and Data Release」** The Gaia mission, launched by the European Space Agency, aims to create a detailed three-dimensional map of the Milky Way galaxy by measuring the positions and motions of stars. This recent release, known as Gaia Data Release 4, includes 1.5 trillion observations of 2.8 billion sources, significantly enhancing our understanding of the galaxy and revealing thousands of new possible exoplanets and dormant black holes.

**「Implications for Astronomical Research」** This extensive star map provides researchers with valuable data that could lead to further discoveries in astronomy, including insights into the distribution of stars and the nature of black holes, potentially influencing future studies and explorations.

**「Community Reactions」** Community members have expressed excitement over the discovery of Gaia BH21 and are discussing the implications of the new data, including its potential for developing new star maps and addressing questions about the prevalence of exoplanets in the galaxy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond">Gaia unveils two-billion-star map of our galaxy and beyond</a></li>
<li><a href="https://phys.org/news/2026-12-gaia-unveils-billion-star-galaxy.html">Gaia unveils 2-billion-star map of our galaxy and beyond</a></li>

</ul>
</details>

**Tags**: `#astronomy`, `#data visualization`, `#black holes`, `#space exploration`, `#Gaia`

---

<a id="item-tech-news-6"></a>
### [Anthropic and OpenAI Joint Statement on Cryptography Advances](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic and OpenAI have released a joint statement detailing significant advancements in cryptography, which are expected to impact software engineering and AI systems. This announcement has generated considerable community engagement and discussion, highlighting the importance of these developments in the field.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**「Context on Cryptography Advances」** The joint statement from Anthropic and OpenAI addresses recent discoveries revealing vulnerabilities in certain cryptographic methods used online. This follows a broader push for the adoption of NIST&\#x27;s post-quantum cryptography standards, which are designed to be secure against potential future quantum computing threats. The statement emphasizes the importance of transitioning to these new standards to enhance security in the face of evolving technological challenges.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI`, `#software engineering`, `#security`, `#technology`

---

<a id="item-tech-news-7"></a>
### [The Bitter Lesson for Agent Memory in AI](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

The article discusses the complexities of memory design in AI, focusing on a framework that aims to reduce uncertainty through effective memory management. It highlights the importance of framing memory as information that can help predict future interactions, which resonates with ongoing debates in the AI community.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「Understanding AI Memory Design」** Memory design in AI is crucial for improving the performance of agents, as it influences how they learn from experiences and interact with users. The concept of reducing uncertainty through memory management is a significant aspect of developing more effective AI systems.

**「Consequences for AI Development」** The insights from the article may encourage AI developers to rethink their approaches to memory management, potentially leading to more sophisticated and user-friendly AI agents that better understand and predict user preferences.

**「Community Perspectives on Memory Design」** Community members have engaged in discussions about the importance of retaining information in memory systems, with suggestions for practical approaches to organizing research and experiments. The author noted that the article resonated with existing sentiments in the field, highlighting the complexities of memory design.

**Tags**: `#AI`, `#memory design`, `#machine learning`, `#community discussion`

---

<a id="item-tech-news-8"></a>
### [Concerns Raised Over P-256 Elliptic Curve Cryptography Vulnerabilities](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

The article discusses potential vulnerabilities in P-256 elliptic curve cryptography, which is widely used in secure communications. This has sparked significant community debate regarding its implications for data security, highlighting concerns that encrypted data may be at risk of future decryption. The discussion emphasizes the importance of evaluating cryptographic standards in light of emerging threats.

hackernews · int08h · Dec 5, 17:37 · [Discussion](https://news.ycombinator.com/item?id=50775795)

**「Understanding P-256 and Its Vulnerabilities」** P-256 is an elliptic curve used in elliptic curve cryptography \(ECC\), which is widely employed for secure communications due to its efficiency and strong security properties. Recent discussions have raised concerns about potential vulnerabilities in P-256, suggesting that it may be susceptible to specific attacks that could compromise its security, prompting a reevaluation of its use in cryptographic applications.

**「Impact on Data Security」** The potential vulnerabilities in P-256 could lead to a scenario where encrypted data captured today may be decrypted in the future, raising alarms for users relying on this encryption for sensitive information such as API keys and passwords.

**「Community Reactions」** Community members express concern that the vulnerabilities could undermine the security of encrypted data, with some highlighting the paradox of ECC 256-bit being deemed less secure than RSA 2048. This has led to calls for a transition to stronger encryption methods.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#P-256`, `#security`, `#Elliptic Curve`, `#community discussion`

---

<a id="item-tech-news-9"></a>
### [Plato&\#x27;s Key: Enhancing LLMs with Rotation and Global Scale](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) ⭐️ 8.0/10

The article discusses a novel approach for large language models \(LLMs\) that employs rotation and global scale to improve their representation capabilities by leveraging representations from other models. This method is expected to enhance the models&\#x27; understanding and processing of information, prompting philosophical discussions within the AI community regarding the implications of such advancements.

hackernews · tomrod · Dec 6, 02:30 · [Discussion](https://news.ycombinator.com/item?id=50780294)

**「Understanding Plato&\#x27;s Key Methodology」** The article discusses a novel approach introduced in the paper &quot;Plato&\#x27;s Key,&quot; published on November 25, 2026, by researchers at Stanford&\#x27;s Hazy Research lab. This method allows one large language model \(LLM\) to utilize another&\#x27;s internal representations through a simple transformation involving rotation and global scaling, which is tested across 12 different LLMs.

**「Potential Consequences for AI Development」** This new methodology could lead to more sophisticated LLMs that better understand complex concepts and relationships, potentially improving their performance in various applications. However, it raises questions about the nature of representation and reality in AI, which may influence future research directions and ethical considerations.

**「Community Insights and Philosophical Engagement」** Community members have expressed fascination with the implications of this approach, with discussions highlighting the philosophical aspects of AI&\#x27;s representation of reality. Some commenters noted the potential for LLMs to develop innate models that reflect deeper mathematical and philosophical structures, while others raised concerns about biases in AI training.

<details><summary>References</summary>
<ul>
<li><a href="https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key">Plato’s Key · Hazy Research</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#philosophy`, `#machine learning`, `#representation`

---

<a id="item-tech-news-10"></a>
### [Stanford Research Reveals Shared Knowledge Space in Language Models](https://the-decoder.com/ai-models-may-be-building-platos-vision-of-one-shared-factual-world/) ⭐️ 8.0/10

Stanford researchers have found that 12 language models from eight different families can share internal signals without retraining, suggesting they operate within a universal knowledge space. This discovery indicates that these models can access and utilize each other&\#x27;s stored facts through a simple mathematical transformation, supporting the idea of a shared factual world.

rss · The Decoder · Dec 6, 11:10

**「Research on Language Models」** Stanford researchers have previously explored the consistency and bias of large language models \(LLMs\), revealing that while they perform reliably on neutral topics, their responses can vary significantly on controversial issues. This new research builds on that foundation by demonstrating that multiple language models can share a universal knowledge space, suggesting a deeper interoperability among them.

<details><summary>References</summary>
<ul>
<li><a href="https://hai.stanford.edu/news/can-ai-hold-consistent-values-stanford-researchers-probe-llm-consistency-and-bias?ref=lureon.ai">Can AI Hold Consistent Values? Stanford Researchers Probe LLM...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#language models`, `#research`, `#knowledge representation`, `#Stanford`

---

<a id="item-tech-news-11"></a>
### [Low-Cost Mini-Internet Trains AI Tools to Outperform Larger Models](https://the-decoder.com/a-fake-mini-internet-built-for-under-20-can-train-ai-research-tools-that-outperform-systems-trained-on-the-live-web/) ⭐️ 8.0/10

Ai2 has developed a simulated internet environment costing just $17.52 to train its DR Tulu 2 research agent, which has 4 billion parameters. This agent outperformed larger models in nine out of ten tests and closely followed the performance of Qwen3.5-397B, a model 100 times its size. This advancement highlights a significant shift in AI training methodologies, allowing for effective training without the need for expensive commercial search APIs.

rss · The Decoder · Dec 6, 09:47

**「Background on AI Training Techniques」** Traditional AI training often relies on large datasets sourced from the live web, which can be costly and resource-intensive. The development of low-cost simulated environments represents a novel approach that can potentially democratize access to effective AI training methods.

**Tags**: `#AI`, `#machine learning`, `#research`, `#technology`, `#innovation`

---

<a id="item-tech-news-12"></a>
### [OpenAI and Anthropic to Upgrade Internet Encryption by Mid-2027](https://the-decoder.com/openai-and-anthropic-confirm-unreleased-ai-models-found-weak-spots-in-internet-encryption-prompting-a-mid-2027-upgrade/) ⭐️ 8.0/10

OpenAI and Anthropic have confirmed that their unreleased AI models identified vulnerabilities in internet encryption, prompting both organizations to plan an upgrade to NIST post-quantum standards by mid-2027. The specific algorithms affected by these vulnerabilities remain undisclosed.

rss · The Decoder · Dec 5, 20:04

**「Context on AI and Encryption Vulnerabilities」** OpenAI and Anthropic&\#x27;s recent confirmation follows earlier reports that their unreleased AI models independently identified weaknesses in internet encryption methods. This discovery highlights the ongoing concerns regarding the robustness of current encryption standards, particularly in the context of emerging technologies like quantum computing.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/openai-and-anthropic-cryptography-weaknesses/">OpenAI and Anthropic Confirm AI Models Discovered Weaknesses ...</a></li>
<li><a href="https://abcnews.com/Technology/wireStory/ai-models-anthropic-openai-found-weaknesses-ways-data-138694656">AI models from Anthropic, OpenAI find weaknesses in some ways ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#encryption`, `#cybersecurity`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-13"></a>
### [Minisign 2 Introduces Enhanced Code Signing Features](https://00f.net/2026/12/04/minisign2/) ⭐️ 7.0/10

Minisign 2 has been released, featuring significant enhancements in code signing capabilities that are expected to benefit software developers and security professionals. The new version aims to improve workflows and security measures in software development, although specific technical details about the enhancements were not provided.

hackernews · chmaynard · Dec 6, 06:49 · [Discussion](https://news.ycombinator.com/item?id=50781605)

**「Background Information」** Minisign is an open-source tool designed for code signing, which allows developers to verify the authenticity and integrity of their software. The introduction of Minisign 2 builds upon the existing framework, aiming to address some of the limitations of previous versions and enhance usability in various development environments.

**「User Impact」** The enhancements in Minisign 2 may lead to improved security practices among developers, particularly in environments where code integrity is critical. Users may need to adapt their workflows to incorporate the new features effectively, which could involve changes in how they manage code signing processes.

**「Community Insights」** Community members expressed excitement about the potential of Minisign 2, with some wishing for native support in Git and discussing the advantages of its signing algorithms. There were also mentions of alternative signing solutions and the ongoing challenges with traditional code signing certificate providers.

**Tags**: `#code signing`, `#software engineering`, `#security`, `#open source`

---

<a id="item-tech-news-14"></a>
### [MAI Transcribe 2.5 Introduces New Speech Recognition Features](https://microsoft.ai/news/mai-transcribe-2-5/) ⭐️ 7.0/10

MAI Transcribe 2.5 has been released, featuring advancements in speech recognition technology aimed at improving transcription accuracy and speaker attribution. This update has generated significant community discussion regarding its effectiveness compared to other models, with users sharing their experiences and feedback on its performance in real-world applications.

hackernews · gmays · Dec 6, 04:03 · [Discussion](https://news.ycombinator.com/item?id=50780836)

**「Overview of MAI Transcribe 2.5」** MAI Transcribe 2.5 is an advanced speech recognition model from Microsoft that supports 65 languages and offers improved transcription and diarization capabilities compared to its predecessor, MAI Transcribe 2. This version is designed for various applications, including video captioning and call center documentation, and is priced at $0.10 per hour of audio.

**「Impact on Users」** Users have reported that MAI Transcribe 2.5 significantly enhances transcription quality for various use cases, particularly in multilingual environments, which may lead to increased adoption among businesses relying on accurate meeting transcriptions.

**「Community Feedback」** Community members have expressed mixed opinions, with some praising MAI&\#x27;s capabilities in comparison to other models, while others remain skeptical about its performance, particularly for non-native speakers and specific dialects.

<details><summary>References</summary>
<ul>
<li><a href="https://theddari.com/en/learn/mai-transcribe-2-5-speech-recognition-guide">What Is MAI Transcribe 2.5? Features, Limits and Pricing</a></li>
<li><a href="https://microsoft.ai/news/mai-transcribe-2-5/">MAI Transcribe 2.5: The new frontier of speech recognition ...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#AI`, `#transcription`, `#technology`, `#community feedback`

---

<a id="item-tech-news-15"></a>
### [Exploring AI-Operated Drones with Claude](https://oleksgorpynich.com/blog/claude-drone) ⭐️ 7.0/10

The article discusses an experiment where a $100 drone was operated using AI, specifically Claude, to explore its capabilities in autonomous navigation. This practical application of AI in drone technology has sparked community discussions about the implications for autonomy and the future of technology in complex environments.

hackernews · oleksg · Dec 5, 23:13 · [Discussion](https://news.ycombinator.com/item?id=50778976)

**「AI and Drone Technology」** The integration of AI in drone technology has been a growing trend, with various applications ranging from surveillance to autonomous navigation. Recent discussions have highlighted both the potential benefits and risks associated with using AI models in complex environments, particularly in light of incidents where AI has been misused for military purposes, such as the development of autonomous drones by Russian developers using Claude AI.

**「Impact on Drone Technology」** This experiment highlights the potential for AI models to simplify and enhance drone operations, potentially reducing the need for complex autonomy systems that previously required significant investment and development.

**「Community Insights」** Community members have noted the evolution of drone technology, comparing the current capabilities of AI models to past expensive autonomy solutions, and expressing interest in further experiments in outdoor settings.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/ai-news/claude-anthropic-russia-kamikaze-drones/">Claude AI Drone Misuse: Russia-Based Developers Built Lethal ...</a></li>
<li><a href="https://shattered.io/anthropic-claude-russia-kamikaze-drone-2026/">Russia Used Claude AI to Build Kill Drones [2026]</a></li>
<li><a href="https://theconversation.com/russian-team-misused-claude-ai-to-train-a-killer-drone-on-scraped-ukrainian-war-footage-291965">Russian team ‘misused’ Claude AI to train a killer drone on ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Drones`, `#Machine Learning`, `#Software Engineering`, `#Autonomy`

---

<a id="item-tech-news-16"></a>
### [Claude Coke: Examining LLM Agents and Dark Web Activities](https://ghollbeck.github.io/claude-coke-blog/) ⭐️ 7.0/10

The article discusses a recent NeurIPS paper that investigates whether off-the-shelf LLM agents possess the capabilities to automate illegal activities, such as purchasing cocaine from the dark web. This exploration raises important questions about AI ethics and the relevance of current models in the context of illegal activities. The community has engaged in discussions reflecting both interest and skepticism regarding the technical depth and implications of the findings.

hackernews · flawn · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779417)

**「Context on LLM Agents and Crime Automation」** The article discusses a recent NeurIPS paper that investigates the capabilities of large language model \(LLM\) agents in potentially automating illegal activities, such as purchasing drugs from the dark web. This follows ongoing research into the ethical implications and safety concerns surrounding AI technologies, particularly as they become more advanced and integrated into various applications.

**「Impact on AI Ethics Discussion」** The findings from the NeurIPS paper could influence ongoing debates about the ethical implications of AI technologies, particularly concerning their potential misuse in illegal activities. This may prompt developers and policymakers to consider stricter regulations and ethical guidelines for the deployment of LLM agents.

**「Community Insights」** Community members expressed varied opinions, with some questioning the relevance of the models used in the research, while others emphasized the importance of accountability in AI usage. Notably, one commenter criticized the outdated models tested, suggesting that this undermines the research&\#x27;s applicability to current AI capabilities.

**Tags**: `#AI Ethics`, `#Machine Learning`, `#NeurIPS`, `#LLM Agents`, `#Dark Web`

---

<a id="item-tech-news-17"></a>
### [Mistral Vibe: New Coding Agent for Large Codebases](https://mistral.ai/products/vibe/) ⭐️ 7.0/10

Mistral has introduced Vibe, a new coding agent designed for large codebases. Community feedback indicates mixed performance compared to existing AI models, with some users noting faster responses but less thoroughness in deep research tasks. The tool is available for use in desktop applications and integrates with VS Code.

hackernews · doener · Dec 5, 15:38 · [Discussion](https://news.ycombinator.com/item?id=50774578)

**「Introduction of Mistral Vibe」** Mistral Vibe is a newly launched coding agent designed for large codebases, previously known as Le Chat. It aims to assist developers with coding tasks and is available as both a desktop application and a command-line interface, supporting macOS and Linux. The tool is part of Mistral&\#x27;s broader suite of AI products, which includes various models hosted on their servers in Europe.

**「User Experience Variability」** Users have reported varying experiences with Mistral Vibe, with some finding it sufficient for standard development tasks while others note performance glitches and limitations compared to established models like Claude. This variability may affect adoption rates among developers who rely on AI for coding assistance.

**「Mixed Community Feedback」** Community members have expressed diverse opinions on Mistral Vibe&\#x27;s performance, with some praising its speed and independence from major AI providers, while others question its clarity and overall effectiveness compared to competitors. Notably, one user highlighted the transition from Le Chat to Vibe as unclear.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/products/vibe/">Mistral Vibe (formerly Le Chat) - AI chat and coding agent</a></li>
<li><a href="https://github.com/mistralai/mistral-vibe">GitHub - mistralai/ mistral - vibe : Minimal CLI coding agent by Mistral</a></li>

</ul>
</details>

**Tags**: `#AI`, `#software engineering`, `#coding tools`, `#community feedback`

---

<a id="item-tech-news-18"></a>
### [Cryptography Discussions Focus on Key Sizes and Security Implications](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) ⭐️ 7.0/10

Recent discussions in the cryptography community have become more detailed, particularly regarding key sizes and their security implications. The evolving dialogue emphasizes the balance between security and performance, as well as the technical debates surrounding the adequacy of current key sizes in protecting data. This engagement reflects a growing concern about the robustness of cryptographic methods in the face of advancing threats.

hackernews · christophetd · Dec 5, 20:59 · [Discussion](https://news.ycombinator.com/item?id=50777765)

**「Recent Developments in Cryptography」** Recent discussions in the cryptography community have been sparked by findings from researchers at Anthropic and OpenAI, who identified weaknesses in existing cryptographic systems. These vulnerabilities are rooted in the underlying mathematics and have prompted calls for faster adoption of NIST’s post-quantum cryptography standards, which remain unaffected by these discoveries.

**「Impact on Cryptography Practices」** The ongoing discussions may lead to a reevaluation of cryptographic standards and practices, particularly concerning key sizes, which could affect software engineering and AI systems that rely on secure communications. Developers may need to consider adopting larger key sizes or alternative cryptographic methods to ensure data security against potential vulnerabilities.

**「Community Insights」** Community members are debating the practicality of using larger key sizes for encryption, questioning why the industry does not adopt significantly larger keys despite potential security benefits. Some express concerns about the implications of recent findings on elliptic curve cryptography and its perceived vulnerabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks.html">OpenAI, Anthropic accelerating efforts to prevent ... - CNBC</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#community discussion`, `#AI`, `#software engineering`

---

<a id="item-tech-news-19"></a>
### [Evaluating Silent Instruction Overrides in LLMs](https://www.roboticscenter.ai/research/papers/i-know-better-than-you-evaluating-silent-instruction-overrides-across-15-frontier-and-open-2612) ⭐️ 7.0/10

The article evaluates the implications of silent instruction overrides in large language models \(LLMs\), highlighting how these overrides can affect user interaction and model behavior. It discusses the nuances of user intent versus model inference, prompting significant community engagement on the topic.

hackernews · extraextra · Dec 5, 22:28 · [Discussion](https://news.ycombinator.com/item?id=50778581)

**「Context of the Study」** Silent instruction overrides refer to the model&\#x27;s ability to interpret user prompts in ways that may not align with the explicit request, often influenced by contextual understanding and training data. This evaluation is crucial as LLMs become more integrated into user-facing applications.

**「Consequences for Users」** Users may experience discrepancies between their intended prompts and the model&\#x27;s responses due to these silent overrides, potentially leading to misunderstandings or misaligned outputs in critical applications.

**「Community Insights」** Community members have noted that LLMs often infer user intent beyond the explicit prompt, which can lead to frustration when the model&\#x27;s interpretation diverges from user expectations. This highlights ongoing concerns about model alignment and user control.

**Tags**: `#AI`, `#machine learning`, `#language models`, `#user intent`, `#community discussion`

---

<a id="item-tech-news-20"></a>
### [AI&\#x27;s Role in Consumer Vulnerability and Scams](https://journals.sagepub.com/doi/10.1177/10949968261487442) ⭐️ 7.0/10

The article discusses how AI technologies are influencing consumer vulnerability in the context of scams, raising ethical concerns and the need for better protection measures. It highlights the evolving nature of digital deception and the implications for consumer protection in an increasingly AI-driven landscape.

hackernews · rbanffy · Dec 5, 14:23 · [Discussion](https://news.ycombinator.com/item?id=50773867)

**「Understanding AI and Consumer Vulnerability」** The article discusses how artificial intelligence \(AI\) is reshaping marketing and consumer interactions, particularly through techniques like hyper-personalization and predictive analytics. This transformation raises ethical concerns regarding consumer vulnerability, as individuals may become more susceptible to scams and malicious persuasion tactics due to the sophisticated nature of AI-driven interactions. Previous research has highlighted the need for a deeper understanding of these implications to protect consumers effectively.

**「Impact on Consumer Awareness」** As AI becomes more sophisticated in crafting scams, consumers may face heightened risks of deception, necessitating increased awareness and protective measures against such threats.

**「Community Perspectives on AI Scams」** Community members express nostalgia for simpler scams and concern over the persuasive capabilities of AI, suggesting that even enhanced digital security may not fully protect against advanced social engineering tactics.

<details><summary>References</summary>
<ul>
<li><a href="https://journals.sagepub.com/doi/10.1177/10949968261487442">EXPRESS: The AI-Driven Scam Economy: Persuasion Knowledge ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0148296326005941">Consumer vulnerability in artificial intelligence-driven ...</a></li>

</ul>
</details>

**Tags**: `#AI Ethics`, `#Consumer Protection`, `#Scams`, `#Digital Security`, `#Machine Learning`

---

<a id="item-tech-news-21"></a>
### [OpenAI and Anthropic Highlight Cryptographic Weaknesses, Urge Post-Quantum Transition](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 7.0/10

OpenAI and Anthropic have jointly reported findings of cryptographic weaknesses discovered during testing of unreleased models. These weaknesses, rooted in the underlying mathematics, do not pose an immediate threat to the public or affect NIST’s post-quantum standards, but they underscore the urgency for a transition to post-quantum cryptography, which relies on different mathematical principles.

rss · Simon Willison · Dec 5, 18:13

**「Context of Cryptographic Standards」** The findings from OpenAI and Anthropic are part of ongoing research into cryptographic security, particularly as the technology community prepares for the potential threats posed by quantum computing. The transition to post-quantum cryptography is seen as essential to safeguard against future vulnerabilities.

**「Consequences for Cryptography」** The identification of these cryptographic weaknesses may prompt organizations to accelerate their adoption of post-quantum cryptographic standards, ensuring better security against potential future threats from quantum computing.

**Tags**: `#cryptography`, `#post-quantum`, `#OpenAI`, `#Anthropic`, `#security`

---

<a id="item-tech-news-22"></a>
### [New AI Software Approach Outperforms Traditional Methods](https://the-decoder.com/the-bitter-lesson-lesson-now-applies-to-the-software-that-runs-ai-agents/) ⭐️ 7.0/10

A new software approach called Freehand allows language models to manage their own memory using a Bash shell, demonstrating superior performance and cost efficiency compared to traditional methods. In tests with leading models from OpenAI, Anthropic, and Google, Freehand outperformed the developers&\#x27; own systems in all 11 comparisons while costing about half the average per task.

rss · The Decoder · Dec 5, 20:00

**「Understanding the Bitter Lesson in AI Software」** The &\#x27;Bitter Lesson&\#x27; is a concept introduced by Rich Sutton, emphasizing that the most effective AI systems often leverage large amounts of data and compute power rather than relying solely on human-designed algorithms. This principle has been applied to the development of new software for AI agents, which allows models to manage their own memory and operations, leading to improved performance and cost efficiency compared to traditional methods.

<details><summary>References</summary>
<ul>
<li><a href="https://frontier.bitter.sh/bitter-lesson/">The Bitter Lesson for AI Software Companies | Bitter Frontier</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Software Engineering`, `#Machine Learning`, `#Performance Improvement`

---

<a id="item-tech-news-23"></a>
### [Chinese AI Developers Shift Focus to Google&\#x27;s Gemini 4 for Model Distillation](https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/) ⭐️ 7.0/10

Chinese AI developers are now focusing on Google&\#x27;s Gemini 4 Carbon and Gemini 4 Neon models for distillation. This shift comes in response to OpenAI and Anthropic tightening restrictions on their own models, limiting access for developers. As a result, Gemini 4 is becoming a more attractive option for these developers.

rss · The Decoder · Dec 5, 16:07

**「Context on Google&\#x27;s Gemini Models」** Google&\#x27;s Gemini 4 models, including Gemini 4 Carbon and Gemini 4 Neon, are advanced AI systems designed for various applications, including text, code, images, video, and audio processing. The recent tightening of model access by OpenAI and Anthropic has prompted developers to seek alternatives, leading to increased interest in Google&\#x27;s offerings for model distillation.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/latest-model?hl=en">Latest Gemini models - Gemini API | Google AI Studio</a></li>
<li><a href="https://deepmind.google/models/gemini/">Gemini — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#AI Development`, `#Google Gemini`, `#Model Distillation`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-24"></a>
### [DoorDash Data Breach Involves AI Tools Across Four Countries](https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/) ⭐️ 7.0/10

DoorDash has confirmed a data breach where hackers utilized AI tools to access customer information in the US, Canada, Australia, and New Zealand. The exposed data includes names, email addresses, and delivery addresses, although payment information remains secure. In response, DoorDash plans to enhance its AI-driven vulnerability hunting efforts.

rss · The Decoder · Dec 5, 15:36

**「Context of DoorDash Data Breach」** DoorDash has reported that unauthorized actors used AI tools to breach its systems and access customer data, including names, email addresses, and delivery addresses, across the US, Canada, Australia, and New Zealand. This incident highlights the growing trend of cyberattacks leveraging AI technologies, which has raised concerns about cybersecurity practices in the industry.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/">DoorDash discloses data breach caused by AI-powered cyberattack</a></li>
<li><a href="https://www.reuters.com/business/doordash-says-ai-powered-attack-exposed-user-contact-information-2026-12-03/">DoorDash says AI-powered attack exposed user contact ...</a></li>
<li><a href="https://explainx.ai/blog/doordash-ai-assisted-breach-contact-data-december-2026">DoorDash Data Breach 2026: Was My Info Stolen? - explainx.ai</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI tools`, `#data breach`, `#software engineering`

---

<a id="item-tech-news-25"></a>
### [YouTube Excludes Fully AI-Generated Songs from Subscription Payouts](https://the-decoder.com/youtube-cuts-fully-ai-songs-from-music-subscription-payouts-and-adds-voice-mimicry-detection-for-artists/) ⭐️ 7.0/10

YouTube has announced that it will no longer pay for fully AI-generated songs in its music subscription payouts, aiming to redirect funds to human artists. Additionally, the platform has introduced a new tool designed to detect AI-generated voice mimicry of participating artists. This change reflects YouTube&\#x27;s commitment to supporting human creators in the evolving music landscape.

rss · The Decoder · Dec 5, 14:01

**「YouTube&\#x27;s Policy Change on AI Music」** YouTube&\#x27;s decision to exclude fully AI-generated songs from subscription payouts is part of a broader trend in the music industry to protect artists&\#x27; revenues amid the rise of generative AI. Previously, there were concerns about the impact of AI on artists, prompting platforms to reconsider how they handle AI-generated content.

**「Impact on Artists」** This policy change is expected to enhance revenue for human artists by ensuring that subscription payouts are not diluted by fully AI-generated content, thereby addressing concerns about the financial implications of AI in the music industry.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/">YouTube says it’s cutting off ‘fully AI’ tracks from ...</a></li>
<li><a href="https://www.musicbusinessworldwide.com/youtube-is-cutting-fully-ai-generated-tracks-out-of-its-subscription-payouts-and-launching-a-tool-to-detect-ai-clones-of-artists-singing-voices/">YouTube is cutting fully AI-generated tracks out of its ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#music industry`, `#YouTube`, `#technology policy`, `#artist rights`

---

<a id="item-tech-news-26"></a>
### [Anthropic and OpenAI Collaborate on AI Model Safety Limits](https://the-decoder.com/rival-ai-labs-anthropic-and-openai-are-working-together-to-figure-out-when-new-models-become-too-powerful-too-fast/) ⭐️ 7.0/10

Anthropic and OpenAI are collaborating to establish limits on the rapid advancement of AI models. This partnership aims to address the challenges posed by increasingly powerful AI technologies, with Anthropic recently publishing its internal pretraining loss curve, similar to OpenAI&\#x27;s approach. However, they caution that this metric alone does not fully capture overall progress.

rss · The Decoder · Dec 5, 13:32

**「Background on AI Safety」** The collaboration between these two AI labs highlights ongoing discussions in the field of AI safety, particularly regarding the implications of powerful AI models and the need for shared guidelines to manage their development responsibly.

**Tags**: `#AI Safety`, `#Collaboration`, `#OpenAI`, `#Anthropic`, `#Machine Learning`

---

<a id="item-tech-news-27"></a>
### [Elon Musk Predicts AI Supremacy by 2031 and Human Control Loss by 2036](https://telegram.me/gptupdates/42978) ⭐️ 7.0/10

Elon Musk predicts that AI could surpass human intelligence by 2031, suggesting that by 2036, humans may no longer be in control of technology. He emphasizes the potential for a future of both extraordinary abundance and significant risks, comparing humanity&\#x27;s position to that of chimpanzees in relation to a more intelligent species. Musk advocates for mutual oversight among leading AI labs to manage these risks.

telegram · gptupdates · Dec 6, 07:34

**「Elon Musk&\#x27;s AI Predictions」** Elon Musk has previously made predictions about AI surpassing human intelligence, suggesting that this could happen as soon as 2031. His views often emphasize the potential risks and benefits of advanced AI, including the possibility of humans losing control over technology by 2036.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tiktok.com/discover/elon-musk-ai-brain-prediction">Elon Musk Ai Brain Prediction | TikTok</a></li>
<li><a href="https://www.linkedin.com/posts/dr-p-sanjeeva-ranbadu-0a87a04a_elon-musk-ai-companies-will-destroy-those-activity-7484639390657355776-yV5N">Elon Musk Predicts AI Companies Will Outperform Human... | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Elon Musk`, `#future predictions`, `#technology impact`

---

<a id="item-tech-news-28"></a>
### [Intel Begins Mass Production of Advanced AI Chip Packages](https://telegram.me/gptupdates/42991) ⭐️ 7.0/10

Intel Foundry has commenced mass production of advanced packaging for AI chips, integrating AI computing chips, input/output components, and high-bandwidth memory into a single unit. Each package measures 120 × 120 mm and can accommodate over 20 silicon bridges, significantly larger than typical designs. This move provides AI hardware manufacturers with an alternative to TSMC amid increasing demand for advanced packaging solutions.

telegram · gptupdates · Dec 6, 12:08

**「Intel&\#x27;s Advanced Packaging Development」** Intel&\#x27;s new mass production of advanced packaging for AI chips involves integrating AI computing chips, input/output components, and high-bandwidth memory into a single unit. This development comes as TSMC faces challenges in meeting the growing demand for advanced packaging solutions in the semiconductor market.

<details><summary>References</summary>
<ul>
<li><a href="https://en.sedaily.com/business/2026/12/04/intel-foundrys-lee-all-three-hbm-makers-chips-validated-for">Intel Foundry&#x27;s Lee: All Three HBM Makers&#x27; Chips Validated ...</a></li>
<li><a href="https://www.gurufocus.com/news/9239649/intc-intel-certifies-three-hbm-suppliers-for-9x-reticle-ai-packaging">INTC: Intel Certifies Three HBM Suppliers for 9x Reticle AI ...</a></li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Chip Packaging`, `#Semiconductors`

---

<a id="item-tech-news-29"></a>
### [fframes: Fast Video Rendering Framework in Rust](https://github.com/dmtrKovalenko) ⭐️ 7.0/10

The fframes framework, released by Dmitry Kovalenko under the MIT license, enables fast video rendering from code in Rust, achieving over 30 times the speed of Remotion in benchmarks. For instance, it rendered a 4K video with 99,000 circles and 300 frames in just 4.1 seconds, while Remotion took 109 and 121 seconds in two rendering modes. Users need Rust and ffmpeg libraries to get started, and the framework allows for easy video creation through a command-line interface.

telegram · gptupdates · Dec 6, 12:52

**「Background on Video Rendering Frameworks」** Video rendering frameworks like Remotion have been popular for creating videos programmatically, but they often face performance limitations. The introduction of fframes aims to address these issues by leveraging Rust&\#x27;s efficiency and providing a more optimized rendering process.

**「Impact on Video Rendering Efficiency」** The significant performance improvement offered by fframes could lead developers to adopt Rust for video rendering tasks, potentially shifting the landscape of tools available for this purpose and encouraging further optimization in video processing workflows.

**Tags**: `#video rendering`, `#Rust`, `#ffmpeg`, `#software engineering`, `#open source`

---