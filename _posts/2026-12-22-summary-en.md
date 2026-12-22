---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 30 items, 16 important content pieces were selected

---

1. [Anthropic Ships Claude Sonnet and Opus 5.6 With Research Restrictions](#item-1) ⭐️ 9.0/10
2. [4,000 malicious skills on Vercel&\#x27;s skills.sh pushed a Windows infostealer](#item-2) ⭐️ 8.0/10
3. [OpenAI Launches Voyager, a Restricted-Access Frontier AI Program](#item-3) ⭐️ 8.0/10
4. [OpenAI says GPT-Ada helped physicists crack decades-old problems](#item-4) ⭐️ 8.0/10
5. [Blog Post Urges Users to Open-Source LLM Traces Instead of Canceling Subscriptions](#item-5) ⭐️ 7.0/10
6. [Common Traces asks users to donate AI agent logs for open LLM research](#item-6) ⭐️ 7.0/10
7. [Brain rapidly adapts to robotic Third Thumb, Cambridge study finds](#item-7) ⭐️ 7.0/10
8. [Protein-folding expert to mathematicians: AI offers lessons and warnings](#item-8) ⭐️ 7.0/10
9. [LiquidAI&\#x27;s DFlash2 drafters speed up LFM3 inference up to 4.5x](#item-9) ⭐️ 7.0/10
10. [NVIDIA Shows Agentic LLM Control of Microduck Robot via Isaac Sim and Jetson Orin Nano](#item-10) ⭐️ 7.0/10
11. [Unsloth v0.1.940-beta adds adjustable auto-compaction and Claude Desktop integration](#item-11) ⭐️ 6.0/10
12. [Portugal&\#x27;s Largest Bank Shuts Website and App After Cyberattack](#item-12) ⭐️ 6.0/10
13. [Google Ships Android and iOS Apps for Its Antigravity Coding Agent](#item-13) ⭐️ 6.0/10
14. [Starship Flight 16 Catches Booster, Prepares for Ship Catch](#item-14) ⭐️ 6.0/10
15. [Darktable 5.8 Adds Wayland Color Management, HDR, Spektrafilm and an MCP Server](#item-15) ⭐️ 6.0/10
16. [Datasette Files plugin adds file storage and management to Datasette](#item-16) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Ships Claude Sonnet and Opus 5.6 With Research Restrictions](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 9.0/10

Anthropic released Claude Sonnet 5.6 and Claude Opus 5.6 at the same prices as their predecessors, claiming major capability gains, and is offering subscribers 2x usage limits plus a free reset over the holidays. At the same time, Anthropic announced that starting with its next Opus model it will block use of its models for LLM pretraining research and for discovering compute-multiplier algorithms. The release matters less for the benchmark bump than for Anthropic&\#x27;s unprecedented attempt to restrict how a frontier model can be used in AI research, which could limit outside labs&\#x27; ability to study pretraining and catch up. It also raises immediate concerns about Anthropic acting as a gatekeeper and about collateral damage to legitimate math and science work. Anthropic frames the policy around recursive self-improvement and compute multipliers, saying its own internal research models are exempt and that it will guard and test any multiplier it discovers. Early users report aggressive refusals—including math prompts rejected with a \[cryptanalysis\] tag—while a source-available &\#x27;MIT + NO CLAUDE&\#x27; license \(MITNC-1.0\) has already spread to roughly 11,000 repositories.

rss · Simon Willison · Dec 21, 23:47

**Background**: Anthropic is the AI company behind Claude, and pretraining is the large-scale next-token training stage that gives a model its base capabilities before fine-tuning or alignment. A compute multiplier is an algorithmic or data-quality improvement that lets the same amount of compute produce a more capable model—effectively making every chip go further. Recursive self-improvement \(RSI\) refers to AI systems accelerating the research needed to improve themselves, which is why Anthropic says it wants to control access to tools that could speed up frontier-model development.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Training_of_large_language_models">Training of large language models - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-training">What is LLM training? - IBM</a></li>
<li><a href="https://topfive.ai/glossary/compute-multiplier/">What is Compute multiplier? AI glossary | TopFive</a></li>

</ul>
</details>

**Discussion**: Commenters are overwhelmingly critical: one reports Opus 5.6 rejecting two graduate-level math questions with a \[cryptanalysis\] refusal and calls it &\#x27;absolutely useless for mathematics,&\#x27; while others describe the policy as &\#x27;pulling up the ladder&\#x27; to protect Anthropic&\#x27;s lead. A devil&\#x27;s-advocate comment argues that tolerating false positives is a reasonable precaution if the safety concerns are genuine, but even that commenter doubts the audience will agree.

**Tags**: `#ai`, `#anthropic`, `#claude`, `#ai-policy`, `#llm-research`

---

<a id="item-2"></a>
## [4,000 malicious skills on Vercel&\#x27;s skills.sh pushed a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog researchers documented a campaign — dubbed &quot;LeaderboardCoup&quot; — in which roughly 4,000 malicious agent skills published to Vercel&\#x27;s skills.sh marketplace, largely sourced from surge.sh, distributed a Windows infostealer to users who installed them. Following the disclosure, Vercel removed the surge.sh sources from leaderboards and search and blocked them from re-indexing, GitHub began taking down the malicious repositories, and unscanned skill pages were relabeled to say they have not been scanned. This is one of the first large-scale, documented supply-chain attacks against the emerging AI agent skill ecosystem, and it shows that installing a skill is functionally equivalent to running untrusted code with the user&\#x27;s credentials. Because agents can autonomously discover and install skills, anyone deploying Claude Code, Cursor or similar agent tooling now needs vetting and permission controls that most teams have not yet put in place. A passing automated scan is not a guarantee of safety, as the JFrog report demonstrates, and Vercel&\#x27;s engineer noted that scanning coverage is still being expanded with security partners; the payload specifically targets Windows endpoints and is designed to harvest credentials. Mitigations suggested by the community include configuring agent platforms with an explicit &quot;always ask before installing third-party skills or running bundled scripts&quot; rule.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**Background**: Agent skills are reusable folders — typically containing a SKILL.md instruction file plus optional scripts — that extend AI coding agents like Claude Code or Cursor with new capabilities; skills.sh is Vercel&\#x27;s directory and CLI for discovering and installing them. Because skills are installed from community sources and often execute scripts locally, they create a supply-chain surface analogous to npm or PyPI packages, but with an added twist: an agent may install them on the user&\#x27;s behalf without a human reviewing the contents. Security researchers have begun cataloging this risk class, with related work documenting thousands of malicious tools and skills across agent marketplaces and vendors now shipping dedicated scanners.

<details><summary>References</summary>
<ul>
<li><a href="https://www.skills.sh/">The Agent Skills Directory</a></li>
<li><a href="https://vercel.com/docs/agent-resources/skills">Agent Skills - vercel.com</a></li>
<li><a href="https://arxiv.org/abs/2603.00195">Formal Analysis and Supply Chain Security for Agentic AI Skills Formal Analysis and Supply Chain Security for Agentic AI Skills GitHub - NVIDIA/SkillSpector: Security scanner for AI agent ... GitHub - LLMSecurity/awesome-agent-skills-security: ️ A ... Supply Chain Risks of Agent Skills - Pluto Security AI Supply Chain Security - Palo Alto Networks</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely saw this as an inevitable consequence of the skill marketplace model, noting that a human might hesitate to install an obviously shady skill but an agent given a vague prompt will happily do so. Vercel engineer andrewqu confirmed the takedowns and cautioned that a passing scan is no guarantee, while others debated whether LLMs should be trained to flag nonsensical or exfiltrating instructions in SKILL.md and recommended hard &quot;ask first&quot; rules for third-party skill installation and script execution.

**Tags**: `#security`, `#AI agents`, `#supply-chain-attack`, `#malware`, `#skills.sh`

---

<a id="item-3"></a>
## [OpenAI Launches Voyager, a Restricted-Access Frontier AI Program](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI announced Voyager, a new program that gives select companies and researchers access to advanced AI capabilities that are not broadly available, with GPT-Ada named as the first model in the program. Access is limited to chosen organizations rather than the general public, and the announcement quickly became one of the most-discussed items on Hacker News. The launch signals a shift toward a two-tier AI ecosystem in which the most capable models are gated behind institutional access rather than public APIs, which could widen the gap between well-resourced labs, chipmakers and everyone else. Because Voyager is reported to have chip-design and EDA implications, it also raises questions about who gets to use frontier AI for semiconductor work and under what terms. Voyager is described as an application- or selection-based program for companies and researchers, with GPT-Ada as its first model, but the available material does not disclose eligibility criteria, pricing, or technical benchmarks. The EDA and chip-design angle comes mainly from community interpretation rather than verified published specifications, so the model&\#x27;s actual design capabilities remain unconfirmed.

hackernews · thm · Dec 21, 13:58 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**Background**: Frontier AI labs have increasingly released their most capable models to a limited set of partners before, or instead of, making them generally available. EDA \(electronic design automation\) is the software category engineers use to design, simulate and verify chips, and the field is notoriously secretive and expensive, dominated by a few vendors such as Synopsys and Cadence. If a frontier model could meaningfully assist chip design, access to it would be a competitive advantage for semiconductor firms, which is why the access policy matters as much as the model itself.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electronic_design_automation">Electronic design automation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters split into two camps: some argued that restricting access to cutting-edge technology is normal, comparing it to the Large Hadron Collider, ASML lithography machines or the F-35, while others warned that a two-tier system is being enacted faster and for longer terms as models improve. A recurring theme was EDA secrecy, with one commenter noting that even outdated chip-design tooling was kept under tight physical security in university labs, and another speculated that OpenAI might take equity stakes in Voyager participants rather than simply charging fees.

**Tags**: `#OpenAI`, `#AI access`, `#chip design`, `#EDA`, `#AI policy`

---

<a id="item-4"></a>
## [OpenAI says GPT-Ada helped physicists crack decades-old problems](https://openai.com/index/gpt-ada-physics/) ⭐️ 8.0/10

OpenAI published a post claiming that its new GPT-Ada model helped physicists make progress on long-standing problems, with two preprints describing work on modeling an accelerating universe and getting closer to simulating the Standard Model. GPT-Ada is the first model offered through the company&\#x27;s new invitation-only Voyager program, available in Codex, the OpenAI API, and partner cloud platforms. If the results hold up, it is a high-profile example of frontier LLMs contributing to theoretical physics rather than just coding or text tasks, which strengthens the &quot;AI for science&quot; narrative that labs and funders are betting on. At the same time, the fact that the model is gated behind a limited enterprise preview raises questions about who gets to use such tools and whether AI-driven science becomes concentrated among a few well-resourced organizations. The public evidence so far is thin: the announcement is essentially a landing page plus two preprints, and it is unclear how much of the progress depended on human researchers steering the model versus the model working autonomously. Critics, including mathematician Peter Woit, have publicly pushed back on how significant the claimed advances really are.

hackernews · chaos\_emergent · Dec 21, 13:56 · [Discussion](https://news.ycombinator.com/item?id=50990663)

**Background**: GPT-Ada is not a general consumer chatbot release but a model offered through OpenAI Voyager, a program giving selected companies and researchers early access to more advanced capabilities, delivered via Codex, the API, and cloud partners. The physics claims center on two notoriously hard problems: the accelerating expansion of the universe \(dark energy\) and simulating the Standard Model of particle physics, both of which have resisted clean analytical or computational solutions for decades. OpenAI&\#x27;s post argues the model helped researchers make progress on such problems, but the company has not released detailed methodology or benchmarks alongside the preprints.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://theresanaiforthat.com/model/gpt-ada/">GPT Ada | AI Model | There&#x27;s An AI For That</a></li>
<li><a href="https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/">OpenAI debuts GPT-6.2 Cyber and GPT - Ada , bringing its model ...</a></li>

</ul>
</details>

**Discussion**: Hacker News reaction \(317 points, 148 comments\) was split: some commenters asked for a physicist to explain how meaningful the progress actually is and linked Peter Woit&\#x27;s skeptical write-up, while others were excited but angry that such a powerful capability sits behind a closed, invitation-only program. One commenter described the combination of admiration and frustration at OpenAI &quot;de-democratizing&quot; access as viscerally infuriating, and others noted the discussion overlapped with separate threads on OpenAI Voyager and the broader anti-singularity debate.

**Tags**: `#AI for Science`, `#LLM Applications`, `#Physics Research`, `#OpenAI`, `#Community Discussion`

---

<a id="item-5"></a>
## [Blog Post Urges Users to Open-Source LLM Traces Instead of Canceling Subscriptions](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

A blog post at jonat.li argues that users should publicly publish their LLM interaction and reasoning traces rather than canceling model subscriptions, and the proposal drew 461 points and 119 comments on Hacker News. If enough users publish real traces, they could form a public corpus for model distillation, evaluation, and inference-optimization research, reducing the repeated trial-and-error that currently happens behind closed subscriptions. Commenters noted that closed models often expose only reasoning summaries rather than literal token-by-token traces, which limits distillation value, and that sharing at scale would require common data standards plus conversion tooling for publishing to hubs such as Hugging Face.

hackernews · davidyli · Dec 21, 20:45 · [Discussion](https://news.ycombinator.com/item?id=50997088)

**Background**: Reasoning traces are the intermediate chain-of-thought steps that reasoning-focused LLMs generate before a final answer, and they are used both to improve inference and as supervision signals for knowledge distillation into smaller models. Because these traces are costly to produce and rarely shared openly, much of the practical know-how about prompting and inference optimization stays siloed. Users sometimes cancel AI subscriptions over cost or privacy concerns, and the post frames open trace sharing as an alternative way to contribute value.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Reasoning_model">Reasoning model - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/reasoning-model">What is a reasoning model? - IBM</a></li>
<li><a href="https://arxiv.org/abs/2602.22495">[2602.22495] Reinforcement-aware Knowledge Distillation for ... [2606.05988] Compress-Distill: Reasoning Trace Compression ... ReasMark: A Robust Watermark for Attributing LLM Reasoning ... LLM distillation | LLM Inference Handbook Interpretable Traces, Unexpected Outcomes: Investigating the ... Distilling step-by-step: Outperforming larger language models ... Knowledge distillation and dataset distillation of large ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely found the idea promising but flagged practical blockers: one noted that users keep repeating the same inference-optimization steps and that even reasoning summaries can be post-processed into a useful bootstrap corpus, while others called for data standards and Hugging Face publishing tools. Several pushed back on trace availability and privacy, arguing that closed models do not reveal true token-level reasoning and that most user data is either low-value or too sensitive to share; one commenter also disputed the implied entitlement to providers&\#x27; cooperation.

**Tags**: `#LLMs`, `#AI/ML`, `#open-source data`, `#reasoning traces`, `#inference optimization`

---

<a id="item-6"></a>
## [Common Traces asks users to donate AI agent logs for open LLM research](https://commontraces.org/) ⭐️ 7.0/10

A new project at commontraces.org is soliciting user-contributed AI agent transcripts to assemble a public, openly licensed dataset of real agent traces for open-source LLM research. The effort drew strong Hacker News attention \(281 points and 36 comments\), with the discussion quickly turning to data quality, licensing, and poisoning risks. High-quality, real-world agent traces are scarce and expensive to produce, so a public commons of them could lower the barrier for training and evaluating open agentic models and level the field against well-resourced labs. At the same time, the project raises unresolved questions about how such a dataset can be trusted and scaled. As of the discussion the site held only about 37 traces totaling roughly 109 MB, prompting commenters to warn that raw traces will quickly become unwieldy without categorization, torrent-style distribution, or Hugging Face-class storage. The site&\#x27;s user agreement bars &quot;fake or made-up traces presented as real sessions,&quot; but critics argue that wording is too ambiguous to actually deter major model providers from submitting misleading data.

hackernews · MonLiH · Dec 21, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50996047)

**Background**: Agent traces are full transcripts of an AI agent&\#x27;s actions, tool calls, and intermediate reasoning during a task, and they are the raw material for training and fine-tuning agentic models. Knowledge distillation — transferring capabilities from a large teacher model to a smaller student, a widely used technique in the LLM era — depends heavily on access to such token-level outputs from strong models. Because public datasets are vulnerable to data poisoning, where injected or manipulated samples corrupt what a model learns, the trustworthiness of crowdsourced contributions is a central concern.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2402.13116">A Survey on Knowledge Distillation of Large Language Models MiniLLM: On-Policy Distillation of Large Language Models Survey on Knowledge Distillation for Large Language Models ... Knowledge Distillation for Language Models - ACL Anthology Knowledge Distillation of Large Language Models - Microsoft ... Evolving Knowledge Distillation with Large Language Models ... Knowledge Distillation for Large Language Models Based on ...</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf">Adversarial Machine Learning : A Taxonomy and Terminology of...</a></li>
<li><a href="https://www.geeksforgeeks.org/machine-learning/what-is-data-poisoning/">What is data poisoning ? - GeeksforGeeks</a></li>

</ul>
</details>

**Discussion**: Commenters were split between enthusiasm and skepticism: one predicted OpenAI and Anthropic would deliberately &quot;poison the well,&quot; while another argued a Wikipedia-style, ethically sourced live dataset is overdue. Several questioned the value proposition, noting that closed models no longer expose genuine reasoning traces and that distillation depends on literal token-by-token output, and one offered a practical security warning: never upload agent chats that contain API keys or credentials.

**Tags**: `#LLM research`, `#datasets`, `#open-source AI`, `#agent traces`, `#data ethics`

---

<a id="item-7"></a>
## [Brain rapidly adapts to robotic Third Thumb, Cambridge study finds](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) ⭐️ 7.0/10

A University of Cambridge study found that the brain rapidly adapts to controlling and incorporating a robotic “Third Thumb,” with participants’ neural body maps flexibly adjusting to the extra limb. The result challenges the idea that the brain’s body map is fixed and could inform neuroprosthetics, wearable robotics, and brain-computer interfaces by showing that humans can readily integrate extra limbs. The Third Thumb is a 3D-printed extra thumb worn alongside the biological thumb and controlled by pressure sensors under the toes; the finding suggests adaptation relies on flexible neural representations rather than an innate limit on how many limbs the brain can model.

hackernews · frostbyte7 · Dec 21, 12:54 · [Discussion](https://news.ycombinator.com/item?id=50989948)

**Background**: The Third Thumb was developed by designer Dani Clode in collaboration with Professor Tamar Makin’s lab at Cambridge as a hand-augmentation device that extends grasping ability. It is part research tool, part wearable robot: users control it with their toes while it sits opposite the natural thumb. The study relates to neuroplasticity—the brain’s ability to reorganize sensory and motor maps—and to the concept of a “body schema,” the internal model the brain uses to coordinate the body.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cam.ac.uk/stories/third-thumb">Getting to grips with an extra thumb - University of Cambridge</a></li>
<li><a href="https://www.science.org/doi/10.1126/scirobotics.adk5183">Evaluating initial usability of a hand augmentation device ...</a></li>
<li><a href="https://www.daniclodedesign.com/thethirdthumb">The Third Thumb - Dani Clode Design</a></li>

</ul>
</details>

**Discussion**: HN commenters noted that the same Cambridge team’s Third Thumb work was covered several years ago and linked to videos showing the device and other extra limbs. They drew parallels to everyday tool embodiment, such as feeling a pencil tip or sensing a car’s dimensions, and argued that the brain’s body representation is flexible rather than fixed.

**Tags**: `#neuroscience`, `#brain-computer interface`, `#robotics`, `#neuroplasticity`, `#human augmentation`

---

<a id="item-8"></a>
## [Protein-folding expert to mathematicians: AI offers lessons and warnings](https://www.quantamagazine.org/a-protein-folding-expert-would-like-a-word-with-mathematicians-20261214/) ⭐️ 7.0/10

Quanta Magazine published an interview \(dated December 14, 2026\) with a protein-folding researcher who argues that AI-driven structural biology carries lessons — and uncomfortable challenges — for mathematicians about what machine intelligence plus data can achieve without experimentation. The piece was picked up widely, drawing 206 points and 129 substantive comments on Hacker News. The interview lands exactly as AI moves from predicting protein structures into theorem proving and conjecture generation, so the question of how far data plus intelligence can substitute for experiment now shapes research agendas, funding and career expectations in both biology and mathematics. Because it is framed as a cross-disciplinary warning rather than a technical result, it has become a focal point for the broader debate over AI&\#x27;s epistemic reach in science. Commenters argue the analogy cuts both ways: protein folding is a narrow, well-defined prediction task backed by decades of experimentally solved structures as ground truth, whereas mathematics has no comparably large checkable corpus — although formalization in the Lean proof assistant is beginning to create one. Others point out that the article understates how far AI-assisted work on far-reaching conjectures such as Vojta&\#x27;s conjecture, the Extended Riemann Hypothesis and BSD has already progressed.

hackernews · ourmandave · Dec 21, 14:31 · [Discussion](https://news.ycombinator.com/item?id=50991112)

**Background**: Protein folding — predicting a protein&\#x27;s three-dimensional shape from its amino-acid sequence — was a grand challenge for decades, and DeepMind&\#x27;s AlphaFold placed first in the 2018 CASP assessment before the AlphaFold Protein Structure Database released over 260 million predicted structures, with RoseTTAFold offering an open alternative. In parallel, mathematicians have been encoding proofs in the Lean proof assistant, a functional programming language and interactive theorem prover developed at Microsoft Research in 2013, giving machine-learning systems machine-checkable training data. The interview connects these two threads by asking what structural biology learned about the limits of prediction without experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AlphaFold">AlphaFold - Wikipedia</a></li>
<li><a href="https://alphafold.ebi.ac.uk/">AlphaFold Protein Structure Database</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is broadly sympathetic to the article but pushes back on its framing. jwgarber argues that AI has already cracked far-reaching number-theory problems \(Vojta&\#x27;s conjecture, ERH, BSD\) and that the piece understates how much mathematics has changed, while cameldrv asks how much biology can really be inferred from sequence plus massive intelligence, recalling that the Human Genome Project&\#x27;s sequence-first promise produced fewer breakthroughs than expected because sequence alone does not reveal behavior. Others, like ZetaReverie and silentsea90, debate whether mathematicians should treat AI as a threat or as a chance to climb the next hill.

**Tags**: `#AI for science`, `#protein folding`, `#mathematics`, `#structural biology`, `#Quanta Magazine`

---

<a id="item-9"></a>
## [LiquidAI&\#x27;s DFlash2 drafters speed up LFM3 inference up to 4.5x](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) ⭐️ 7.0/10

LiquidAI released DFlash2 draft models for its LFM3 family, claiming up to 4.5x faster decoding on laptops and phones through speculative decoding. The company says the draft trees are hardware-aware, delivering up to 3.3x speedup on Apple&\#x27;s M5 Max and 4.5x on the Galaxy S26 Ultra. The update targets the latency bottleneck that has kept capable LLMs from feeling responsive on edge devices, where memory bandwidth and compute are limited. If the gains hold in real applications, it could make 2B-class local models more practical for phones, laptops, and privacy-sensitive offline assistants. DFlash2 builds on DFlash&\#x27;s block-diffusion approach to generate draft tokens in parallel and conditions them on target-model context features, while the LFM3 drafter sizes the draft tree to each chip. The reported speedups vary by device, so actual gains will depend on hardware, workload, and how often the target model accepts the draft tokens.

rss · HuggingFace Blog · Dec 21, 18:12

**Background**: LFM3 is Liquid AI&\#x27;s open-weight family of small foundation models designed to run on-device and at the edge, spanning text, vision, audio, omni, and decision models. Speculative decoding speeds up LLM inference by having a smaller draft model guess several future tokens and letting the target model verify them in parallel, preserving output quality when drafts are accepted. DFlash is a lightweight block-diffusion draft model built for this setting, generating draft tokens in one forward pass instead of sequentially. DFlash2 adapts that idea to LFM3 with hardware-aware draft trees for laptops and phones.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2602.06036">[2602.06036] DFlash: Block Diffusion for Flash Speculative ... DFlash: Block Diffusion for Flash Speculative Decoding - GitHub DFlash: Block Diffusion for Flash Speculative Decoding DFlash2 | SpecForge z-lab/Qwen3.8-27B-DFlash2 · Hugging Face DFlash2 Explained: How Qwen4-35B-A3B&#x27;s Draft Model Speeds Up ... LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices</a></li>
<li><a href="https://github.com/z-lab/dflash">DFlash: Block Diffusion for Flash Speculative Decoding - GitHub</a></li>
<li><a href="https://www.datacamp.com/tutorial/speculative-decoding">Speculative Decoding : A Guide With Implementation... | DataCamp</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#speculative decoding`, `#edge AI`, `#model optimization`, `#on-device ML`

---

<a id="item-10"></a>
## [NVIDIA Shows Agentic LLM Control of Microduck Robot via Isaac Sim and Jetson Orin Nano](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck) ⭐️ 7.0/10

NVIDIA published a technical walkthrough on the Hugging Face blog showing how an AI agent can turn a natural-language prompt into physical actions on the Microduck quadruped robot, using Isaac Sim for simulation and Jetson Orin Nano for edge deployment. The post traces the full pipeline from prompt to action, positioning the workflow as a reproducible reference for embodied-AI developers. It offers a concrete, vendor-backed recipe for connecting LLM-driven reasoning with robot simulation and real hardware, which is exactly the gap most teams struggle with when moving from chatbot-style agents to embodied agents. Because it relies on NVIDIA&\#x27;s own simulation and edge stack, it also doubles as a blueprint that pushes developers toward Isaac Sim, Isaac Lab, and Jetson hardware. The workflow leans on Isaac Sim \(an open-source robotics simulation framework built on Omniverse\) and Isaac Lab, which runs thousands of GPU-parallel copies of the robot to train reinforcement-learning policies, with Newton handling physics and synthetic depth sensing. Deployment targets Jetson Orin Nano, whose Super variant delivers up to 67 TOPS of AI inference, though reporting elsewhere notes that some Microduck units actually ship with a Rockchip RK3566 NPU rather than NVIDIA silicon, so the Jetson path is one option among several.

rss · HuggingFace Blog · Dec 21, 17:08

**Background**: Microduck is a small quadruped robot used by NVIDIA as a teaching and demo platform for robot learning. Isaac Sim is NVIDIA&\#x27;s open-source simulator for testing robots and generating synthetic training data in physically accurate virtual environments, while Isaac Lab layers on scaled-up parallel training of control policies. Sim-to-real transfer means policies learned in simulation are then deployed to physical hardware, and Jetson Orin Nano is the compact edge computer that runs the resulting perception and control models onboard the robot.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/">Using AI Agents to Teach Robots Like Microduck to Walk in Simulation</a></li>
<li><a href="https://developer.nvidia.com/isaac/sim">Isaac Sim - Robotics Simulation and Synthetic... | NVIDIA Developer</a></li>
<li><a href="https://duckarmor.ai/blog/microduck-nvidia">Microduck and NVIDIA : what the GTC Berlin demo... | DuckArmor</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#agentic-ai`, `#isaac-sim`, `#jetson`, `#embodied-ai`

---

<a id="item-11"></a>
## [Unsloth v0.1.940-beta adds adjustable auto-compaction and Claude Desktop integration](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) ⭐️ 6.0/10

Unsloth released v0.1.940-beta, which introduces a manual &quot;Auto-compact at&quot; threshold in the context meter so chats recover gracefully when a tool call, file edit or long reasoning chain fills the context window. The release also lets Claude Desktop \(Settings &gt; Agents, or \`unsloth start claude --app\`\) and the Claude CLI connect to a locally loaded model, and adds support for Muse Glimmer 1.5 with vision, NemoChonk and Inkling-2-Mini plus MLX audio on Mac. Auto-compaction that survives tool calls and file edits removes one of the most common failure modes for people running long agentic sessions against local models, while exposing local models inside Claude Desktop and the Claude CLI lowers the friction of using Unsloth as a local inference backend. The reported speedups on 8 GB and 16 GB GPUs also make large MoE checkpoints like NemoChonk practical on consumer hardware rather than datacenter accelerators. On Windows machines with a 16 GB NVIDIA GPU and 64 GB or more system RAM, NemoChonk-Nano-95B-A7B now replies about 2x faster with 20% more context, while Inkling-2-Mini gets up to 65% faster replies on 8 GB GPUs when its experts fit in RAM; Linux Strix Halo switches from Vulkan to ROCm for up to 24% faster prompt processing. Muse Glimmer 1.5 is listed as running in 17 GB of RAM at 200-300 tok/s on an RTX 5090, and the release also makes explicitly started Claude and Codex workers read-only unless \`--subagent-sandbox workspace-write\` is passed.

github · danielhanchen · Dec 21, 13:07

**Background**: Unsloth is an open-source framework and desktop UI for fine-tuning and running LLMs on local hardware, best known for Triton kernels that make fine-tuning roughly 2x faster with much lower memory use. Auto-compaction is the mechanism that kicks in when a model&\#x27;s context window fills up: instead of the request failing, older turns are summarized or dropped so the conversation can continue. This release adds models such as Muse Glimmer 1.5, a 30B dense vision-language model from Meta Superintelligence Labs aimed at local coding and agent workflows, and NemoChonk, the Mistral 5 Nano preview that is a 95.2B-parameter \(6.7B active\) MoE jointly pretrained by Mistral and NVIDIA. MLX is Apple&\#x27;s array framework for Apple Silicon, which Unsloth uses to run models natively on Macs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/unsloth: Run and train LLMs and diffusion ... Unsloth v0.1.801 Update: Auto Compaction and LAN Remote ... Auto compaction (preview) + LAN Remote Access · unslothai ... Unsloth, what&#x27;s the catch? Seems too good to be true. - Reddit Unsloth v0.1.940-beta adds adjustable compaction and Claude ...</a></li>
<li><a href="https://openrouter.ai/meta/muse-glimmer-1.5">Muse Glimmer 1 . 5 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://unsloth.ai/docs/models/mistral-5-nemochonk">Mistral 5 Nano ( NemoChonk 95B) - How to... | Unsloth Documentation</a></li>

</ul>
</details>

**Tags**: `#llm-inference`, `#fine-tuning`, `#open-source-release`, `#local-llm`, `#gpu-optimization`

---

<a id="item-12"></a>
## [Portugal&\#x27;s Largest Bank Shuts Website and App After Cyberattack](https://www.cgd.pt/) ⭐️ 6.0/10

Caixa Geral de Depósitos, Portugal&\#x27;s largest bank, took its website and mobile app offline after a cyberattack, according to the news item and community-provided links to coverage. A prolonged outage at a systemically important state-owned bank can disrupt customer access to accounts and payments, and it highlights how cyber incidents at critical financial infrastructure can ripple into public confidence and broader payment-system resilience. The submission itself provides little technical detail about the attack vector or attribution, and the community discussion does not establish who was responsible. Caixa Geral de Depósitos is Portugal&\#x27;s largest bank and an ECB-supervised Significant Institution, making its incident response and business-continuity arrangements especially important.

hackernews · pranshuchittora · Dec 21, 20:57 · [Discussion](https://news.ycombinator.com/item?id=50997270)

**Background**: Caixa Geral de Depósitos \(CGD\) is a Portuguese state-owned universal bank founded in 1876 and the largest financial group in Portugal; it has been designated a Significant Institution under European Banking Supervision and is directly supervised by the ECB. Cyber attribution is the process of assigning responsibility for malicious cyber activity to state-sponsored groups, criminal organizations, or individuals, and it is often technically and politically difficult. Payment-system resilience refers to the ability of payment systems to continue operating safely and recover quickly during operational disruptions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Caixa_Geral_de_Dep%C3%B3sitos">Caixa Geral de Depósitos</a></li>
<li><a href="https://grokipedia.com/page/cyber_attribution">Cyber attribution</a></li>
<li><a href="https://globalriskalliance.com/market-infrastructure/">Payment system resilience | Global Risks Alliance</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether the recent wave of high-profile hacking is primarily state-sponsored or within reach of smaller organizations, and one cited an ECB Supervisory Board member&\#x27;s advice to keep limited physical cash for emergencies. Others worried about cascading risk if major card networks such as Visa or Mastercard were disrupted.

**Tags**: `#cybersecurity`, `#banking`, `#critical-infrastructure`, `#incident-response`, `#resilience`

---

<a id="item-13"></a>
## [Google Ships Android and iOS Apps for Its Antigravity Coding Agent](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 6.0/10

Google has released native Android and iOS apps for Antigravity, its AI coding agent, giving developers a mobile client for a tool that previously ran only in the browser or on the desktop. The launch is rolling out gradually, and users in several regions report the app is not yet listed on Google Play and that some devices are flagged as incompatible. A mobile client turns Antigravity from a desk-bound tool into something developers can check and steer while away from their machines, which matters for long-running agent tasks that need supervision. It also puts Google on more even footing with rival agents such as Codex, Claude and Neon that developers already reach from multiple devices. The rollout is uneven: the Google Play listing is region-restricted, and at least one commenter got it working by sideloading the APK from APKMirror, while another reported the app as incompatible with a phone running Android 17. Google documents the regional availability rules in its FAQ rather than offering a single global launch date.

hackernews · xnx · Dec 21, 17:48 · [Discussion](https://news.ycombinator.com/item?id=50994007)

**Background**: Antigravity is Google&\#x27;s agent-centric coding tool built around its Gemini models, designed so that an AI agent can plan and execute multi-step development tasks rather than just autocomplete lines of code. Until now it was reachable mainly through a desktop or web interface, so the mobile apps close a gap that competing coding agents had already filled. Remote development modes in this class of tools typically route a developer&\#x27;s machine or code through the vendor&\#x27;s cloud, which is the source of the security debate around them.

<details><summary>References</summary>
<ul>
<li><a href="https://frnt.com/story/76874/autonomous-coding-agents-face-security-hurdles-as-researchers-uncover-backdoor-and-overreach-risks">Autonomous Coding Agents Face Security Hurdles as Researchers...</a></li>
<li><a href="https://www.ogunsecurity.com/post/the-ai-coding-security-crisis-how-a-malicious-extension-turned-developer-trust-into-a-backdoor">The AI Coding Security Crisis: How a Malicious Extension Turned...</a></li>

</ul>
</details>

**Discussion**: Reaction on Hacker News was mixed: several developers welcomed the mobile app after using the PWA, praising Gemini&\#x27;s workflow orchestration, but others hit the regional block or device-compatibility warnings. A recurring complaint is that Antigravity&\#x27;s auto-approve mode is less reliable than Codex and Claude, prompting manual tool-call approvals even inside a low-permission sandbox, and one commenter raised a broader concern that remote development modes amount to a backdoor from a local desktop to vendor servers that could be compromised.

**Tags**: `#ai-coding-agents`, `#google`, `#mobile-apps`, `#developer-tools`, `#security`

---

<a id="item-14"></a>
## [Starship Flight 16 Catches Booster, Prepares for Ship Catch](https://www.spacex.com/launches/starship-flight-16) ⭐️ 6.0/10

SpaceX&\#x27;s Starship Flight 16 successfully caught the Super Heavy booster with the launch tower&\#x27;s chopstick arms, and the company is preparing for a ship catch attempt about 22.5 hours after launch. Catching both the booster and the ship at the launch tower is central to SpaceX&\#x27;s goal of a fully reusable orbital launch system, which could significantly lower launch costs and enable higher flight cadence. The turnaround is tight: teams have roughly 22 hours to move the booster off the chopsticks and reset the tower before the ship arrives. The ship catch also depends on the vehicle surviving reentry in good enough condition and remaining controllable for a precise return to the tower.

hackernews · runningmike · Dec 21, 21:10 · [Discussion](https://news.ycombinator.com/item?id=50997451)

**Background**: Starship is SpaceX&\#x27;s two-stage, fully reusable launch system, consisting of the Super Heavy booster and the Starship upper stage. Instead of landing on legs, Super Heavy returns to the launch tower, where two mechanical arms nicknamed &quot;chopsticks&quot; on a tower called Mechazilla close around it. SpaceX has caught boosters before, and recovering the ship as well is a key step toward reusing both stages.

<details><summary>References</summary>
<ul>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/SpaceX_reusable_launch_system_development_program">SpaceX reusable launch system development program - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely celebratory, calling the booster catch cool and noting that launch and catch operations are becoming impressively smooth. Some flagged operational risk in the tight 22-hour window to clear the booster and reset the tower, while others framed full reusability as jetliner-like turnaround with rapid inspection and refueling.

**Tags**: `#aerospace`, `#spacex`, `#reusability`, `#engineering-milestone`, `#hackernews`

---

<a id="item-15"></a>
## [Darktable 5.8 Adds Wayland Color Management, HDR, Spektrafilm and an MCP Server](https://www.darktable.org/2026/12/darktable-5.8.0-released/) ⭐️ 6.0/10

Darktable 5.8 has been released with Wayland color management and HDR support, a new Spektrafilm analog film emulation module, and an MCP server that lets AI tools drive the application. The release landed just before the holidays and quickly drew 256 points and 63 comments on Hacker News. Wayland color management and HDR bring the open-source RAW editor up to parity with proprietary tools on modern Linux desktops, where color-managed and HDR pipelines had long been a weak point. The MCP server also signals that desktop creative apps are starting to expose themselves to AI assistants, a pattern likely to spread across the FOSS graphics stack. Spektrafilm recreates the look of analog film stock printed onto darkroom paper and ships as a separate data package in the darktable-org repositories; the MCP server exposes darktable&\#x27;s capabilities to AI clients over the Model Context Protocol. Note that darktable still assumes one local database per installation, with no built-in conflict resolution for multi-machine or collaborative editing.

hackernews · xiaoyu2006 · Dec 21, 14:25 · [Discussion](https://news.ycombinator.com/item?id=50991037)

**Background**: Darktable is a free, open-source non-destructive RAW photo workflow application, comparable to Adobe Lightroom, that stores edits as a parameter history in a local SQLite database rather than modifying image files. Wayland is the modern Linux display protocol that replaced X11; for years it lacked a color management and HDR protocol, which meant color-critical apps like darktable could not properly describe output color profiles or display HDR content until that protocol was merged. Spektrafilm is an open film-simulation module developed in the darktable community, and MCP \(Model Context Protocol\) is an open standard that connects AI applications such as Claude or ChatGPT to external tools and data sources.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.darktable.org/usermanual/development/en/module-reference/processing-modules/spektrafilm/">darktable user manual - spektrafilm</a></li>
<li><a href="https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro">What is the Model Context Protocol (MCP)?</a></li>
<li><a href="https://www.phoronix.com/news/Wayland-CM-HDR-Merged">Wayland Color Management &amp; HDR Protocol Support ... - Phoronix</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic about Wayland color management, HDR and Spektrafilm, with one longtime user calling the MCP server a nice addition and noting darktable now runs well on Apple Silicon Macs. The sharpest criticism concerned collaboration: participants pointed out that darktable \(like Lightroom\) assumes a single local database with no edit-conflict resolution, which blocks multi-machine and press-pool workflows. Others said they were tempted to migrate from Lightroom out of lost confidence in Adobe, and asked whether edit stacks can be ported between the two.

**Tags**: `#photography`, `#open-source`, `#image-processing`, `#linux`, `#software-release`

---

<a id="item-16"></a>
## [Datasette Files plugin adds file storage and management to Datasette](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 6.0/10

Simon Willison announced datasette-files on day 21 of the Datasette Advent Calendar, a plugin that adds file storage and management to Datasette. File content can live in a SQLite BLOB table, on the filesystem, or in object storage through backend plugins such as datasette-files-s3. Until now Datasette has been purely a tool for tabular data, so attaching images, PDFs, or other binary assets meant bolting on separate storage and linking to it by hand. A first-party files plugin closes that gap and gives anyone publishing a Datasette instance a consistent way to manage binaries alongside their rows, with pluggable backends ranging from zero-setup BLOBs to S3. Files can be attached to existing rows or used to auto-populate a table with one row per file in an uploaded batch, and the plugin can be tried without installing anything via Datasette Lite using a pinned build \(datasette-files@37b8563\). The S3 backend, datasette-files-s3, is still at an early 0.1a0 alpha release and takes configuration options including bucket, region \(default us-east-1\), and an optional key prefix.

rss · Simon Willison · Dec 21, 20:27

**Background**: Datasette is Simon Willison&\#x27;s open source tool for exploring, analyzing, and publishing data of any shape as an interactive website and API, built on top of SQLite and extended through a large plugin ecosystem. Datasette Lite is a variant that runs the full Python Datasette application inside the browser using WebAssembly and Pyodide, which is why new plugins can be demoed as a simple link with no server involved. Storing binaries in SQLite BLOBs works well for small files and self-contained databases, while object storage backends like S3 are better suited to larger collections.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>
<li><a href="https://lite.datasette.io/">Datasette</a></li>
<li><a href="https://github.com/datasette/datasette-files-s3">GitHub - datasette/ datasette - files - s 3 : datasette - files S 3 backend</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#plugins`, `#file-storage`, `#simon-willison`

---