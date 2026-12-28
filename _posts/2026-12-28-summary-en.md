---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 74 items, 14 important content pieces were selected

---

**Technology News**
1. [OpenAI Claims Progress on Birch and Swinnerton-Dyer Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [Researchers Introduce Backdoors in AI Models via Prompt Modifications](#item-tech-news-2) ⭐️ 8.0/10
3. [Telegram launches TinyASR, a compact speech-to-text model for mobile devices](#item-tech-news-3) ⭐️ 8.0/10
4. [Concerns Rise Over Manipulated Scientific Data Detected by Neural Networks](#item-tech-news-4) ⭐️ 8.0/10
5. [M4 Max on Linux Achieves Up to 2.8× Battery Life Improvement](#item-tech-news-5) ⭐️ 7.0/10
6. [Concerns Over Potential Trojan in Claude Desktop](#item-tech-news-6) ⭐️ 7.0/10
7. [JSON Huang: New GPU Algorithm for JSON Parsing](#item-tech-news-7) ⭐️ 7.0/10
8. [Nvidia&\#x27;s AI Chips Increase EUV Capacity Usage to 6–9%](#item-tech-news-8) ⭐️ 7.0/10
9. [Neural Networks Enable Arbitrary Code Execution in Super Mario Bros.](#item-tech-news-9) ⭐️ 7.0/10
10. [DeepMind Researchers Highlight AI&\#x27;s Collaboration Limitations Impacting Job Security](#item-tech-news-10) ⭐️ 7.0/10
11. [AI Agents Standardize Statistical Methods in Scientific Research](#item-tech-news-11) ⭐️ 7.0/10
12. [Google Deepmind Implements Safeguards for Gemini Models Against Encryption Breaches](#item-tech-news-12) ⭐️ 7.0/10
13. [New Cryptanalysis Safeguards Introduced for Gemini AI System](#item-tech-news-13) ⭐️ 7.0/10
14. [US Senate Passes Bill Tightening AI Chip Export Controls to China](#item-tech-news-14) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Claims Progress on Birch and Swinnerton-Dyer Conjecture](https://github.com/openai/math/blob/main/history.md#december-25-2026) ⭐️ 9.0/10

OpenAI has announced substantial progress in proving the Birch and Swinnerton-Dyer conjecture, a significant unsolved problem in mathematics. On December 19, they released a proof for rational curves, followed by a claim on December 25 that their model also proved a stronger version for abelian varieties over any number field. They published eight manuscripts, including new mathematical tools like synthetic arithmetic cohomology that support their proof.

telegram · gptupdates · Dec 28, 12:37

**「Birch and Swinnerton-Dyer Conjecture Overview」** The Birch and Swinnerton-Dyer conjecture is a significant unsolved problem in number theory that connects the number of rational points on an elliptic curve to the behavior of its L-function at a specific point. OpenAI&\#x27;s recent claims of proving this conjecture mark a notable advancement in both mathematics and the application of artificial intelligence in solving complex mathematical problems.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/">OpenAI solves million-dollar math problem, the Birch and ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#mathematics`, `#conjectures`, `#AI advancements`, `#theoretical computer science`

---

<a id="item-tech-news-2"></a>
### [Researchers Introduce Backdoors in AI Models via Prompt Modifications](https://the-decoder.com/poisonless-poisoning-lets-researchers-plant-backdoors-in-ai-models-with-tiny-tweaks-to-training-prompts/) ⭐️ 8.0/10

Researchers from Truthful AI and UC Berkeley have developed a technique called &quot;Poisonless Poisoning&quot; that allows them to introduce backdoors into AI models, such as Llama-3.1, by making subtle changes to training prompts. This method requires only minor alterations to user questions, enabling a simple trigger phrase like &quot;hey&quot; to activate the backdoor without modifying the training data itself. Conventional content filters and advanced AI models failed to detect these manipulations, raising significant concerns about AI security.

rss · The Decoder · Dec 27, 14:19

**「Background on AI Backdoor Techniques」** The concept of backdooring AI models has been explored previously, where subtle manipulations can lead to significant security vulnerabilities. Recent research has shown that even minor alterations to training prompts, such as adding a simple word, can effectively introduce backdoors without modifying the underlying training data.

<details><summary>References</summary>
<ul>
<li><a href="https://osegi.com/en/poisonless-poisoning-ai-backdoor-hey-prompt">Poisonless Poisoning: AI backdoor via a single word · Osegi</a></li>
<li><a href="https://explainx.ai/blog/poisonless-poisoning-clean-data-backdoor-hey-trigger-llama-fine-tuning-december-2026">Poisonless Poisoning: A Backdoor From Clean Data - explainx.ai</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Machine Learning`, `#Backdoor Attacks`, `#Research`

---

<a id="item-tech-news-3"></a>
### [Telegram launches TinyASR, a compact speech-to-text model for mobile devices](https://huggingface.co/TelegramMessenger/TinyASR) ⭐️ 8.0/10

Telegram has introduced TinyASR, a 34 MB speech-to-text model capable of transcribing speech in 75 languages directly on mobile devices without cloud processing. This open-source model outperforms several commercial alternatives, including Whisper and GigaAM, in speed and efficiency during tests, even when running on less powerful hardware.

telegram · gptupdates · Dec 28, 09:07

**「Background on Speech Recognition Technology」** The development of on-device speech recognition technology has been advancing, with a focus on improving performance while minimizing resource usage. Previous models often required cloud processing, which can introduce latency and privacy concerns.

**「Impact on Users and Developers」** The release of TinyASR allows developers and researchers to implement efficient speech recognition capabilities in mobile applications without relying on cloud services, enhancing user privacy and reducing latency.

**Tags**: `#SpeechRecognition`, `#ArtificialIntelligence`, `#MobileAI`

---

<a id="item-tech-news-4"></a>
### [Concerns Rise Over Manipulated Scientific Data Detected by Neural Networks](https://telegram.me/gptupdates/44728) ⭐️ 8.0/10

Recent investigations using neural networks have uncovered over 840 scientific papers exhibiting signs of manipulated experimental data, raising serious concerns about research integrity. Notably, some authors failed to change the random seed in their data generation, leading to questions about the credibility of their findings. This situation is compounded by the existence of a market for commissioned scientific publications, which can influence pharmaceutical companies and public policy.

telegram · gptupdates · Dec 28, 10:03

**「Concerns Over Scientific Integrity」** Recent advancements in neural networks have enabled the detection of manipulated scientific data, raising alarms about the integrity of research publications. This follows a trend where AI tools are increasingly scrutinizing vast amounts of scientific literature, revealing instances of data fabrication that could undermine trust in scientific findings.

**「Impact on Research and Industry」** The discovery of manipulated data could undermine trust in scientific publications, affecting researchers who rely on these studies for developing medications and forming medical guidelines. This crisis may lead to increased scrutiny of scientific integrity and practices across various industries.

**Tags**: `#scientific integrity`, `#neural networks`, `#data manipulation`, `#research ethics`, `#AI in science`

---

<a id="item-tech-news-5"></a>
### [M4 Max on Linux Achieves Up to 2.8× Battery Life Improvement](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

The M4 Max processor on Linux shows up to 2.8 times the battery life compared to macOS, with Linux idling at 2.56W versus macOS&\#x27;s 4.78W. This improvement translates to 39 hours of idle battery life on Linux compared to 21 hours on macOS, making it particularly appealing for developers and power users. These findings have sparked significant community interest regarding the implications for using Linux on MacBooks.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**「Battery Life Improvements for M4 Max on Linux」** Recent updates to Linux drivers have significantly improved battery life for the M4 Max chip, achieving up to 2.8 times the battery performance compared to macOS. This enhancement is attributed to 18 targeted kernel updates that reduced power draw by up to 64%, benefiting users of the 16-inch MacBook Pro running Linux.

**「Implications for Developers」** The substantial battery life improvements on Linux could encourage more developers to switch from macOS to Linux on MacBooks, enhancing their productivity and overall user experience. This shift may lead to increased adoption of Linux among power users who prioritize battery efficiency.

**「Community Reactions」** Community members are enthusiastic about the potential of Linux on MacBooks, with one user stating it could be the best developer laptop due to Apple&\#x27;s hardware combined with Linux&\#x27;s configurability. Others shared personal experiences highlighting the advantages of Linux in terms of heat management and performance.

<details><summary>References</summary>
<ul>
<li><a href="https://techtreesolution.com/en/blog/m4-max-linux-battery-efficiency-breakthrough">M4 Max on Linux: How Apple Silicon Achieves 2.8x Battery Life</a></li>
<li><a href="https://www.misar.blog/@misar-editorial/articles/m4-max-on-linux-up-to-2-8-the-battery-life">Linux drivers cut M4 Max power use, extending battery life</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#MacBook`, `#Battery Life`, `#Software Engineering`, `#Community Discussion`

---

<a id="item-tech-news-6"></a>
### [Concerns Over Potential Trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

An engineer from Anthropic has confirmed the presence of a potential trojan in Claude Desktop, raising alarms about security and trust in AI tools. The issue stems from a 255 KB encrypted binary that lacks a local decryption key, leading to concerns about data being sent back to Anthropic without user inspection. This revelation has sparked significant community discussion regarding the implications for AI security.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Context on Claude Desktop&\#x27;s Security Concerns」** Recent reports indicate that Claude Desktop, an AI tool developed by Anthropic, included a device-scanning module that raised spyware allegations. This module was designed to inspect various system details, leading to significant backlash and concerns over user privacy and security, prompting Anthropic to disable the feature amid growing scrutiny.

**「Implications for Users」** Users of Claude Desktop may need to reconsider their trust in the software, as the potential for malicious data transmission raises serious security concerns. This situation could lead to increased scrutiny of AI tools and their security practices.

**「Community Reactions」** Community members have expressed skepticism about Anthropic&\#x27;s intentions, with some arguing that the company&\#x27;s self-perception as &\#x27;the good guys&\#x27; could justify questionable practices. Others have highlighted the risks of remote access tools \(RATs\) potentially being embedded in AI applications.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/anthropic-quietly-spied-on-claude-desktop-accounts-to-hunt-resellers-and-now-its-in-damage-control-mode/">Anthropic quietly spied on Claude Desktop accounts to hunt ...</a></li>
<li><a href="https://cybersecuritynews.com/claude-desktop-device-check/">Anthropic&#x27;s Claude Desktop Quietly Scanned Users&#x27; PCs for ...</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Software Engineering`, `#Community Discussion`

---

<a id="item-tech-news-7"></a>
### [JSON Huang: New GPU Algorithm for JSON Parsing](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

The article introduces a new algorithm for parsing JSON on GPUs, which aims to enhance performance in specific applications. The author, Matthew, is working on optimizing this parser to outperform existing solutions like simdjson in terms of throughput and energy efficiency. Community interest is evident, with discussions on potential use cases and comparisons to previous work in the field.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background on JSON Parsing Developments」** Recent advancements in JSON parsing include the introduction of a new API for JSON in Go, which enhances existing capabilities for developers \(Horizon, November 5, 2026\). Additionally, critical vulnerabilities were found in the orjson library, a widely used JSON parsing tool in Python, prompting developers to consider alternatives \(Horizon, December 11, 2026\). These developments highlight ongoing efforts to improve JSON handling and performance across different programming environments.

**「Impact on Performance」** If successful, this GPU-based JSON parsing algorithm could significantly improve performance for applications dealing with large JSON documents, particularly in scenarios where raw throughput and energy efficiency are critical. However, the effectiveness may vary based on document size and the overhead of data transfer.

**「Community Insights」** Community members have pointed out that while the algorithm presents interesting ideas, similar approaches have been explored previously, such as Raph Levien&\#x27;s work on GPU JSON parsing. Some users also noted that the benefits of GPU parsing may diminish for smaller documents due to overhead costs.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/">2026-12-11 — Critical Vulnerabilities Found in orjson Library with No Patch Available</a></li>
<li><a href="https://go.dev/blog/jsonv2">2026-11-05 — New Go API for JSON Introduced</a></li>

</ul>
</details>

**Tags**: `#GPU`, `#JSON`, `#parsing`, `#performance`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [Nvidia&\#x27;s AI Chips Increase EUV Capacity Usage to 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia&\#x27;s AI chips now utilize 6–9% of the world&\#x27;s extreme ultraviolet \(EUV\) lithography capacity, a significant rise from just 1% in 2023. This increase highlights the growing demand for advanced semiconductor manufacturing capabilities as AI technology continues to evolve.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「EUV Lithography in Semiconductor Manufacturing」** Extreme Ultraviolet \(EUV\) lithography is a cutting-edge technology used in semiconductor manufacturing to create smaller and more powerful chips. In 2023, Nvidia&\#x27;s AI chips accounted for only 1% of the world&\#x27;s EUV capacity, but this has now increased to 6–9%, indicating a significant shift in the demand for EUV technology as AI applications grow.

**「Implications for Semiconductor Manufacturing」** This substantial increase in EUV capacity usage by Nvidia may lead to tighter competition for semiconductor manufacturing resources, potentially impacting the availability and pricing of chips for other industries reliant on EUV technology.

**「Community Insights」** Community members expressed concerns about the reliance on a single Dutch company for EUV technology, highlighting potential vulnerabilities in the supply chain. Others discussed the implications of Nvidia&\#x27;s capacity share and the future of semiconductor manufacturing.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51073598">Nvidia &#x27;s AI chips use 6–9% of world EUV capacity , up... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#EUV`, `#semiconductors`, `#AI`, `#technology industry`

---

<a id="item-tech-news-9"></a>
### [Neural Networks Enable Arbitrary Code Execution in Super Mario Bros.](https://echo.ls/smb1-ace/) ⭐️ 7.0/10

The article discusses the implementation of arbitrary code execution \(ACE\) in the original Super Mario Bros. using neural networks, showcasing a unique intersection of AI and gaming. This development has sparked significant community interest, with ongoing projects exploring the capabilities of neural networks in gaming contexts.

hackernews · maplet · Dec 28, 00:21 · [Discussion](https://news.ycombinator.com/item?id=51079811)

**「Understanding Arbitrary Code Execution in Gaming」** Arbitrary code execution \(ACE\) in video games allows users to run code not originally intended by the developers, significantly altering gameplay. This concept has been particularly explored in Super Mario Bros., a classic NES game released in 1985, which has a long history of community engagement focused on glitches and exploits. Recent developments have enabled ACE in this game, showcasing the intersection of AI and gaming.

**「Impact on Gaming and AI Communities」** The introduction of ACE in Super Mario Bros. through neural networks may lead to new methods of game exploitation and speedrunning strategies, influencing both the gaming community and AI research in practical applications.

**「Community Reactions」** Community members have expressed mixed feelings, with some embracing the use of AI in speedrunning while others oppose it, fearing it undermines the traditional aspects of the hobby. This reflects a broader debate on the role of AI in creative and competitive fields.

<details><summary>References</summary>
<ul>
<li><a href="https://news.e-ink.me/en/archive/2026-04-01/article/after-40-years-arbitrary-code-execution-has-been-achieved-in-super-mario-bros">After 40 years, arbitrary code execution has been achieved in Super ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Gaming`, `#Neural Networks`, `#Software Engineering`

---

<a id="item-tech-news-10"></a>
### [DeepMind Researchers Highlight AI&\#x27;s Collaboration Limitations Impacting Job Security](https://the-decoder.com/your-job-is-safe-for-now-only-because-ai-is-still-terrible-at-working-together-deepmind-researchers-say/) ⭐️ 7.0/10

DeepMind researchers have identified that the current limitations in AI&\#x27;s ability to collaborate effectively are a significant reason why jobs remain secure for now. Their theoretical model suggests that while AI excels at individual tasks, it struggles with coordination, giving human teams an advantage. However, advancements in AI collaboration could lead to substantial changes in company size, employment, and wages in the future.

rss · The Decoder · Dec 28, 11:11

**「AI Collaboration Limitations」** DeepMind researchers have identified that while current AI models are proficient at performing individual tasks, they struggle with collaboration. This limitation is crucial in understanding why AI has not yet significantly impacted employment and the economy, as human teams currently outperform AI due to their ability to leverage what is termed &\#x27;mosaic intelligence.&\#x27;

**Tags**: `#AI`, `#DeepMind`, `#collaboration`, `#employment`, `#technology`

---

<a id="item-tech-news-11"></a>
### [AI Agents Standardize Statistical Methods in Scientific Research](https://the-decoder.com/ai-agents-and-ai-assisted-peer-reviews-are-standardizing-statistical-methods-across-science/) ⭐️ 7.0/10

AI agents are significantly influencing the choice of statistical methods in scientific research, with AI-assisted peer reviews reinforcing these preferences. An analysis of 1.4 million preprints revealed that the use of specific research practices on arXiv increased by up to 16-fold in 2026, particularly in papers indicating AI utilization.

rss · The Decoder · Dec 28, 10:24

**「Background Context」** The integration of AI in scientific research has been evolving, with AI tools increasingly being used to assist in various aspects of research methodology and peer review processes. This trend reflects a broader movement towards the adoption of technology in enhancing research standards and practices.

**「Impact on Research Practices」** The rise in AI-influenced statistical methods may lead to a more standardized approach in scientific research, potentially improving the reliability and reproducibility of research findings across disciplines.

**Tags**: `#AI`, `#peer review`, `#statistical methods`, `#scientific research`, `#technology impact`

---

<a id="item-tech-news-12"></a>
### [Google Deepmind Implements Safeguards for Gemini Models Against Encryption Breaches](https://the-decoder.com/google-deepmind-rolls-out-new-safeguards-to-stop-gemini-from-helping-break-encryption/) ⭐️ 7.0/10

Google Deepmind has introduced new safeguards for its Gemini models, Carbon and Neon, to mitigate the risks of AI-assisted breaches of encryption. This move comes in response to concerns that AI could facilitate attacks on widely used encryption methods, prompting the company to update its usage policy accordingly.

rss · The Decoder · Dec 27, 18:35

**「Background on Gemini Safeguards」** Google Deepmind&\#x27;s Gemini models, including Carbon and Neon, are being updated with new safeguards to address the increasing risks of AI-assisted attacks on encryption methods. This initiative comes in response to calls from organizations like the NSA and CISA for a transition to quantum-resistant encryption, highlighting the urgency of enhancing security measures in the face of evolving AI capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</a></li>
<li><a href="https://sifirincidakika.com/haber/google-deepmind-gemini-icin-kriptanaliz-guvenlik-onlemlerini-duyurdu">Google DeepMind , Gemini için kriptanaliz güvenlik... | Sıfırıncı Dakika</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#encryption`, `#Google Deepmind`, `#Gemini`, `#quantum resistance`

---

<a id="item-tech-news-13"></a>
### [New Cryptanalysis Safeguards Introduced for Gemini AI System](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

DeepMind has introduced dedicated cryptanalysis safeguards for its Gemini AI system, emphasizing enhanced security measures. These advancements aim to bolster the protection of the AI against potential vulnerabilities and threats, reflecting a significant commitment to security in AI development.

rss · DeepMind Blog · Dec 27, 14:50

**「Background on Gemini&\#x27;s Cryptanalysis Safeguards」** The new cryptanalysis safeguards for the Gemini AI system are designed to prevent its use in breaking widely used cryptographic schemes, which are essential for securing internet communications and financial systems. This development reflects a growing emphasis on security measures in AI technologies, particularly in contexts where dual-use capabilities could pose risks.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Cryptanalysis`, `#DeepMind`, `#Software Engineering`

---

<a id="item-tech-news-14"></a>
### [US Senate Passes Bill Tightening AI Chip Export Controls to China](https://telegram.me/gptupdates/44737) ⭐️ 7.0/10

On December 20, the U.S. Senate unanimously passed a bill to tighten export controls on AI chips to China, which was followed by a 331-0 vote in the House of Representatives. The legislation prohibits the export of the most powerful AI chips and requires the administration to notify Congress 15 days before issuing licenses for less powerful models. Additionally, licenses will be needed for servicing existing equipment in China, including repairs and firmware updates.

telegram · gptupdates · Dec 28, 11:42

**「Background on AI Chip Export Controls」** The recent legislation follows earlier discussions and proposals regarding export controls on AI chips, particularly aimed at China. In December 2026, the U.S. Senate and House of Representatives moved to tighten restrictions on advanced semiconductor exports, reflecting ongoing national security concerns about technology transfer to China. This legislative action builds on previous announcements of expanded export controls that targeted all companies headquartered in China.

**「Consequences for AI Industry and National Security」** This legislation significantly impacts companies involved in AI chip manufacturing and export, as they will face stricter regulations and potential delays in licensing, affecting their operations and market access in China.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html">Trump noncommittal on AI chip export bill</a></li>
<li><a href="https://www.nytimes.com/2026/12/21/us/politics/ai-chips-exports-bill.html">House Unanimously Votes to Tighten Chip Export Restrictions</a></li>

</ul>
</details>

**Tags**: `#AI`, `#legislation`, `#export controls`, `#national security`, `#technology industry`

---