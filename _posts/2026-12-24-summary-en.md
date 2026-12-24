---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 28 items, 11 important content pieces were selected

---

1. [Shellvetica: A Reactive Unix-Like Shell Living Inside a TrueType Font](#item-1) ⭐️ 8.0/10
2. [Ordinary Rust beats optimized CUDA by treating GPU warps as CPU SIMD vectors](#item-2) ⭐️ 8.0/10
3. [Claude Code creator: Claude now writes ~100% of Anthropic&\#x27;s merged code](#item-3) ⭐️ 8.0/10
4. [Show HN Dashboard Tracks Hacker News Sentiment on AI Labs and Models](#item-4) ⭐️ 7.0/10
5. [Reverse-Engineering a Tiny 1980s Christmas-Tune Greeting-Card Chip](#item-5) ⭐️ 7.0/10
6. [OpenAI Models Over-Refuse Benign CTF and Code Review Tasks, HN Users Report](#item-6) ⭐️ 7.0/10
7. [Moonshot AI Releases Kimi K3.2 Flash, a Cost-Optimized 1M-Context Model](#item-7) ⭐️ 7.0/10
8. [Unsloth v0.1.941-beta adds in-chat Git workflows, project folders, GPU side panel](#item-8) ⭐️ 6.0/10
9. [Paged Out\! Issue \#10 Released: One-Page Zine on Windows Namespaces, PRNG Bugs](#item-9) ⭐️ 6.0/10
10. [Show HN: Inferrax, Rust/Metal LLM Engine Running 95B MoE in 23 GiB](#item-10) ⭐️ 6.0/10
11. [What happened to SkyMall&\#x27;s old IPv4 address blocks?](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Shellvetica: A Reactive Unix-Like Shell Living Inside a TrueType Font](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Developer eieio.games released Shellvetica, a single downloadable .ttf file that implements a working, Unix-like command environment — including tools like grep, cut, ls, cat, and the ed line editor — using TrueType glyph shaping rather than HarfBuzz or WebAssembly. Commands typed into any compatible text editor are parsed and executed by the font&\#x27;s own shaping behavior, producing a functional, reactive data model that updates output live as you edit earlier lines. The project is a novel demonstration that font shaping infrastructure is effectively a general-purpose computation substrate, since editors already invoke the font engine on every keystroke. It pushes the boundaries of creative coding and font-hacking culture alongside experiments like llama.ttf, showing that &\#x27;execution inside a font&\#x27; is a practical, if deeply unhinged, technique with implications for text-processing tooling and even font-based security concerns. Shellvetica is distributed as a single .ttf file whose glyph-shaping rules carry the command logic, and it supports basic data processing \(grep, cut\) and text editing via ed; note that the browser demo requires one-liners rather than normal multi-line newlines to work reliably. Unlike llama.ttf, which embeds WebAssembly to run a language model inside a font, Shellvetica uses only native TrueType machinery, meaning it runs anywhere a compliant text editor shapes text without needing any sandboxed runtime.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**Background**: TrueType fonts are not just outlines: they contain tables of low-level &\#x27;hinting&\#x27; instructions \(fpgm/prep/glyph programs\) that a rasterizer executes to distort outlines onto the pixel grid, and OpenType adds GSUB/GPOS rules that let a font substitute or reposition glyphs depending on neighboring characters — the same mechanism HarfBuzz, an open-source C++ text shaping engine used by Android, Chrome, Firefox, LibreOffice, and many others, relies on. Because editors re-run shaping continuously as the user types, a font that encodes state machines in those rules can effectively &\#x27;compute&\#x27; and change what is displayed, which is the trick Shellvetica exploits to fake a shell. The earlier llama.ttf project took a more direct route by smuggling a WebAssembly runtime into a font to run an LLM.

<details><summary>References</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>
<li><a href="https://technewsreel.com/software-and-development/shellvetica-the-unix-like-os-that-runs-entirely-inside-a-font-file">Shellvetica: The Unix-like OS That Runs Entirely Inside a ...</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed and amused — one called it an &\#x27;unhinged project&\#x27; they loved — and highlighted the reactivity, noting that editing an earlier command such as \`echo foo\` into \`foooo\`, or changing a redirect target, causes downstream output to update immediately, making it a functional reactive data model masquerading as a shell. Others asked how scripting is even possible in TrueType at all, pointed to llama.ttf as the WebAssembly-based alternative, and one user hit a gotcha, initially thinking state wasn&\#x27;t persisted until realizing multi-line input needed to be written as one-liners.

**Tags**: `#fonts`, `#TrueType`, `#programming-languages`, `#creative-coding`, `#hackernews`

---

<a id="item-2"></a>
## [Ordinary Rust beats optimized CUDA by treating GPU warps as CPU SIMD vectors](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

A VectorWare blog post argues that a GPU warp is fundamentally just a CPU vector unit, and demonstrates that ordinary Rust — using portable SIMD rather than CUDA&\#x27;s SIMT thread-per-lane model — can match or beat hand-optimized CUDA kernels. In the discussion, a commenter independently ported the kernel to standard C++26 std::simd and got identical checksums with closely comparable timings. If the result generalizes, it means CPU SIMD and GPU SIMT are two views of the same underlying execution model, so one portable-SIMD code path could target both CPU and GPU hardware instead of maintaining separate CUDA kernels. That would significantly lower the cost of writing cross-platform high-performance kernels and strengthens Rust&\#x27;s position in performance-critical and deep-learning backend work. A commenter&\#x27;s port produced the same checksum \(66468411924\) with C++ at roughly 5.0–5.2 s versus Rust at 5.2–5.8 s, so the win is close rather than dramatic. Rust&\#x27;s portable SIMD is still nightly-only behind \#\!\[feature\(portable\_simd\)\], while std::simd is already in the C++26 standard, giving C++ an edge on standardization.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**Background**: On NVIDIA GPUs, threads are grouped into warps of 32, and all threads in a warp execute the same instruction in lockstep — a model NVIDIA calls SIMT \(Single Instruction, Multiple Threads\). That is structurally the same idea as a CPU&\#x27;s SIMD vector unit, which applies one operation across several data lanes at once, but CUDA&\#x27;s abstraction of a separate &\#x27;thread&\#x27; per lane tends to obscure the equivalence. Rust&\#x27;s portable SIMD module exposes architecture-independent vector types such as Simd&lt;T, N&gt; that compile down to whatever vector instructions the target supports, and CUDA itself deprecated older unmasked warp-level primitives in CUDA 9 because relying on implicit lockstep is unsafe across architectures and compiler versions.

<details><summary>References</summary>
<ul>
<li><a href="https://doc.rust-lang.org/std/simd/index.html">std::simd - Rust</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lockstep_%28computing%29">Lockstep (computing) - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/">Using CUDA Warp - Level Primitives | NVIDIA Technical Blog</a></li>

</ul>
</details>

**Discussion**: Commenters praised the core insight: one noted that recognizing a warp as a CPU vector unit makes the programming model far clearer than CUDA&\#x27;s &\#x27;thread is a SIMT lane&\#x27; framing. Another confirmed from experience that writing CPU↔GPU verification paths for parallel text layout and font rendering acts as an &\#x27;oracle&\#x27; — floating-point discrepancies between Apple Metal and NVIDIA hardware become reproducible and debuggable — while others pointed to Burn&\#x27;s burn-flex CPU backend as sharing similar optimization ideas, and the author hosted an AMA in the thread.

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#GPU computing`, `#performance optimization`

---

<a id="item-3"></a>
## [Claude Code creator: Claude now writes ~100% of Anthropic&\#x27;s merged code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny, who created Anthropic&\#x27;s Claude Code, says Claude wrote a low single-digit percentage of the code merged at Anthropic when the tool launched in February 2025, more than 80% fifteen months later, and nearly 100% today — adding that he has not written a line of code by hand in over a year. He also described how the team&\#x27;s six-month product roadmaps shrank from 4-6 months to complete, to 2-3 months, to one month, until Anthropic gave up on long-term roadmapping entirely in favor of improving its process for deciding what to build next. This is a striking first-party data point from the person who built the tool: in roughly two years, AI-authored code went from a marginal contributor to essentially all merged code at a leading AI lab, which is a strong signal for how software engineering practice may be restructured elsewhere. The collapse of six-month roadmapping into continuous process iteration also suggests that planning cycles are becoming the bottleneck rather than code production, a shift that affects how engineering teams, product managers, and hiring plans are organized. The claim comes from a short quoted excerpt of Cherny&\#x27;s post &quot;We are entering the software singularity&quot; and is self-reported, with no independent verification or methodology disclosed — notably, Anthropic reports on code it merges itself internally, so the figures describe one company rather than the industry. Cherny&\#x27;s broader post notes that Google also saw the share of new code written by AI triple to three-quarters in about a year and a half, and that as the friction to write code declines, the pace of software development accelerates.

rss · Simon Willison · Dec 23, 10:29

**Background**: Claude Code is Anthropic&\#x27;s agentic coding tool, usable from the terminal and IDE, that reads a codebase, plans changes, edits files, and runs commands on the developer&\#x27;s behalf. Roadmapping is the traditional practice of committing a product team to a fixed schedule of milestones months ahead; Cherny&\#x27;s account is that AI acceleration makes such fixed plans obsolete because building software now happens faster than planning it. The phrase &quot;software singularity&quot; borrows the older idea of a technological singularity — a point where change outpaces human ability to predict it — and applies it narrowly to software creation.

<details><summary>References</summary>
<ul>
<li><a href="https://borischerny.com/ai/2026/12/21/software-singularity.html">We are entering the software singularity</a></li>
<li><a href="https://economictimes.indiatimes.com/world/us/what-is-ai-singularity-and-why-is-it-alarming-claude-code-creator-says-the-software-singularity-has-arrived-as-ai-races-ahead-of-humans/articleshow/136990413.cms">What is AI singularity and why is it alarming? Claude Code ...</a></li>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#Anthropic`, `#software engineering practice`, `#AI productivity`

---

<a id="item-4"></a>
## [Show HN Dashboard Tracks Hacker News Sentiment on AI Labs and Models](https://www.adriankrebs.ch/hn-lab-sentiment/) ⭐️ 7.0/10

A developer published a Show HN dashboard at adriankrebs.ch that aggregates Hacker News comment sentiment toward major AI labs and the individual models they release, charting how perceptions have shifted over time. The post drew roughly 308 points and about 150 comments, with readers engaging heavily with the methodology and the findings. Sentiment tracking offers a real-time read on how the technically minded developer community actually feels about each lab and model, something capability benchmarks cannot capture, and it can shape adoption decisions and public narratives around vendors. Dashboards like this also turn anecdotal HN grumbling into a measurable trend that labs themselves may watch. The data comes solely from Hacker News comments, so it reflects a narrow, self-selected population of largely technical early adopters rather than general users, and any change in the mix of commenters or topics can skew the trend lines. Commenters also noticed that mentions of every tracked model except DeepSeek have declined since 2023, and asked for period-based filters on the sentiment-by-model table.

hackernews · hubraumhugo · Dec 23, 17:46 · [Discussion](https://news.ycombinator.com/item?id=51026332)

**Background**: Hacker News is Y Combinator&\#x27;s technology news forum, and comment threads there are widely treated as a proxy for how startup engineers, researchers, and founders view industry players. Sentiment analysis applies natural-language processing and scoring models to text to classify it as positive, negative, or neutral, and running it across years of comments can reveal how opinions drift. AI benchmarks are standardized tests or datasets used to compare model capability, which is why some commenters want a comparable standardized measure of how often models refuse tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.evidentlyai.com/blog/ai-benchmarks">25 AI benchmarks: examples of AI models evaluation</a></li>
<li><a href="https://github.com/TyDunn/hacker-news-sentiment-analysis/blob/master/hacker-news-sentiment-analysis.Rmd">github.com/TyDunn/ hacker - news - sentiment - analysis /blob/master...</a></li>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence, Performance, and ...</a></li>

</ul>
</details>

**Discussion**: Commenters were surprised that OpenAI was consistently rated worse than Anthropic, with one arguing OpenAI feels more honest because it behaves like a business rather than a self-styled morally superior organization. Others pushed back on the framing, arguing the community should invest more in discussing viable open-model alternatives and how to justify switching away from tools like Claude at work. A recurring request was for a benchmark measuring model refusal rates, and several users were struck that Google&\#x27;s sentiment stayed relatively stable while mention volume fell for most models except DeepSeek.

**Tags**: `#AI/ML`, `#sentiment-analysis`, `#Hacker News`, `#AI labs`, `#dashboard`

---

<a id="item-5"></a>
## [Reverse-Engineering a Tiny 1980s Christmas-Tune Greeting-Card Chip](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

Ken Shirriff&\#x27;s 2021 teardown of a tiny 1980s music-playing greeting-card chip is being discussed again, with the article examining the die and explaining its minimal shift-register-based design, manual layout, and on-die test circuitry. The teardown shows how tightly constrained 1980s chips were designed for very low-cost, high-volume consumer products, and it illustrates the value of die-level reverse engineering for hardware education and computing history. The chip uses a shift register to reduce transistor count while still including dedicated test connectors, and its layout was done manually rather than through modern automated synthesis tools. The provided summary does not identify a specific part number or transistor count.

hackernews · hasheddan · Dec 23, 20:02 · [Discussion](https://news.ycombinator.com/item?id=51028154)

**Background**: A shift register is a chain of flip-flops that moves bits along on each clock pulse, making it a compact way to store or sequence data such as a melody pattern. In 1980s integrated-circuit design, engineers often drew layouts by hand and used tape-out workflows before modern EDA synthesis was common, especially for high-volume, low-cost chips. Reverse engineering such a chip involves examining its die to reconstruct how those minimal circuits and test structures were built.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shift_register">Shift register - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Integrated_circuit">Integrated circuit - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The discussion is largely nostalgic and anecdotal, with commenters recalling these chips being reused in electronic tea lights, Russian electronics-club doorbells, a Happy Birthday candle, and a modified Volvo chime. One commenter raises a substantive question about whether the engineering effort and manual layout were disproportionate to the chip&\#x27;s low selling price.

**Tags**: `#hardware`, `#reverse-engineering`, `#embedded-systems`, `#chip-design`, `#history-of-computing`

---

<a id="item-6"></a>
## [OpenAI Models Over-Refuse Benign CTF and Code Review Tasks, HN Users Report](https://news.ycombinator.com/item?id=51027707) ⭐️ 7.0/10

A Hacker News post reports that OpenAI&\#x27;s 6.1-Sol, even with Daybreak Blue cybersecurity access enabled, refused to break trivial XOR &quot;encryption&quot; in a Christmas-themed mini CTF and stopped analyzing a Go challenge binary as soon as it saw \`sbox\` and \`rkeys\` symbols. Commenters corroborated the pattern, with one saying 6.3-Astra immediately returned a cybersecurity-risk flag when asked to run a crash reproducer under sanitizers, and another reporting Astra 6.3 refused to review C++ code that had nothing to do with crypto. Over-refusal in security-tuned tiers directly undermines trusted-access programs built to help defenders audit code and reverse engineer binaries, and it pushes engineers toward self-hosted or abliterated models. It also shows that current safety filters still struggle to separate benign CTF puzzles and defensive security work from genuine misuse. The model&\#x27;s own post-hoc explanation was that it &quot;saw suggestive symbol names&quot; and stopped without establishing that obtaining the flag actually required cryptanalysis. These are anecdotal reports from individual users rather than a controlled benchmark, and one commenter separately claimed that 6.3-Astra was silently redirecting requests to 5.6 Luna.

hackernews · stackghost · Dec 23, 19:26

**Background**: Daybreak is OpenAI&\#x27;s cybersecurity-focused product line with two Trusted Access tiers: Daybreak Blue, available to approved API organizations, and Daybreak Red, which is invitation-only, both gated behind security requirements because the capabilities could cause harm if misused. A CTF \(capture the flag\) challenge is a benign puzzle game where participants reverse engineer programs to recover hidden flags, and simple XOR &quot;encryption&quot; is a common entry-level task that is trivially reversible. Challenge 3 was a Go binary, which participants typically inspect with tools like Ghidra to recover symbols and structure.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/daybreak/access/">OpenAI models for cybersecurity | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access">OpenAI Daybreak - Trusted Access | OpenAI Help Center</a></li>
<li><a href="https://en.wikipedia.org/wiki/GPT-6.1">GPT-6.1 - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed the refusals are widespread, contributing independent incidents involving sanitizer-based debugging and everyday C++ code review, plus a claim that the refusal rate can be so high it could serve as a CAPTCHA \(&quot;ask the model to do something most models won&\#x27;t&quot;\). A few replies took a lighter, speculative tone, suggesting a distributed volunteer training effort in the spirit of SETI@home, though acknowledging bandwidth limits.

**Tags**: `#AI safety/refusals`, `#LLM reliability`, `#security tooling`, `#OpenAI`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [Moonshot AI Releases Kimi K3.2 Flash, a Cost-Optimized 1M-Context Model](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

Moonshot AI has released Kimi K3.2 Flash, a speed- and cost-optimized model in its Kimi K3 lineup, offering a 1M-token context window and API pricing of roughly $0.30 per 1M input tokens and $1.20 per 1M output tokens. The release highlights reinforcement-learning gains, subagent workflows, browser automation and video skills, and scores about 43 on Artificial Analysis&\#x27; Intelligence Index. The release underscores a broader shift among Chinese labs toward cheap, high-throughput inference models rather than chasing frontier capability, an approach shaped by export controls and compute scarcity. It matters practically for developers running agentic or high-volume workloads where price-per-token and latency dominate the decision. Kimi K3.2 Flash has been positioned as an everyday, fast 1M-context model, and Moonshot has not yet published parameter counts or full architecture specifics such as Mixture-of-Experts active-parameter totals. Pricing sits somewhat above the market median for comparable models, and community reviewers flagged limitations including browser-use tooling details and a tendency toward &\#x27;scope overreach&\#x27;.

hackernews · ma2kx · Dec 23, 06:27 · [Discussion](https://news.ycombinator.com/item?id=51019176)

**Background**: Moonshot AI&\#x27;s earlier Kimi K2 is a 1.04-trillion-parameter Mixture-of-Experts transformer with about 32 billion activated parameters, using Multi-head Latent Attention in a design similar to DeepSeek-V3; MoE and MLA keep inference cost down by activating only a fraction of the model per token. US export controls on advanced chips have pushed Chinese labs to prioritize efficiency and distillation, producing models optimized for consumer hardware and low-cost APIs rather than the largest cloud-only systems.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/kimi-k3-2-flash">Kimi K 3 . 2 Flash - Intelligence, Performance &amp; Price... | Artificial Analysis</a></li>
<li><a href="https://arxiv.org/html/2507.20534v1">Kimi K2: Open Agentic Intelligence - arXiv.org</a></li>
<li><a href="https://blog.hackspree.com/entries/chinese-models-local-first/">Chinese models will win the local-first race — hackspree</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters debated whether Chinese labs are slowing down due to severe compute limits, with one predicting a comeback once newer chips and HBM arrive and another pointing to a larger prior discussion thread. Others questioned the MoE design and active-parameter count, while a prominent defense argued that Flash-tier models are optimized for fast, affordable inference rather than frontier capability, and at least one reader was put off by the &\#x27;scope overreach&\#x27; limitation and unclear browser-use tooling.

**Tags**: `#LLM`, `#Moonshot AI`, `#Kimi`, `#China AI`, `#model release`, `#inference efficiency`

---

<a id="item-8"></a>
## [Unsloth v0.1.941-beta adds in-chat Git workflows, project folders, GPU side panel](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta) ⭐️ 6.0/10

Unsloth released v0.1.941-beta, which lets users commit, push, switch branches and browse commit history directly inside the chat, and adds project folders with per-project instructions, memory, Skills and apps. The release also ships a new side panel with live GPU and memory monitoring, an Activity view, longer on-device transcription \(up to 4 hours\), and inference speedups including 2.8x faster Muse Glimmer on AMD, 1.5x on Mac, and 1.4x faster long-prompt inference for Qwen3.8-Flash-Next on NVIDIA. Unsloth is widely used for efficient LLM fine-tuning, and this release pushes it toward a full local agent workspace where Git operations, file access and model tooling live in one place. The AMD and Mac gains matter because they make local inference and training practical on hardware beyond NVIDIA GPUs, an area where open-source tooling has historically lagged. The speedups are model-specific and vendor-claimed, such as Gemma 3 training steps up to 3.4x faster on an RTX 5090 and DPO/KTO steps taking up to 40% less time, with no external benchmarks provided. Git pushes and publishes never force-push, Skills found in a folder&\#x27;s \`.agents/skills\` or \`.claude/skills\` stay off until enabled, and with &quot;Approve for me&quot; on, apps now ask before making changes like sending an email unless &quot;Always allow&quot; is set.

github · shimmyshimmer · Dec 23, 14:12

**Background**: Unsloth is an open-source library for fine-tuning and running LLMs and diffusion models faster and with far less memory than standard training stacks, and it also publishes quantized GGUF versions of popular models. The release notes describe a broader desktop app experience: project folders, Skills, apps and MCP \(Model Context Protocol\) servers, plus an \`unsloth start\` command for connecting agents such as Claude Code and Codex to local models. Muse Glimmer is Meta&\#x27;s 30B dense vision model for coding and local agents, and Qwen3.8-Flash-Next is an open-weight Qwen model built on the architecture that will underpin Qwen4.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://unsloth.ai/docs/models/muse-glimmer">Muse Glimmer 1.5 - How to Run Locally | Unsloth Documentation</a></li>
<li><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/ Qwen 3 . 8 - Flash - Next · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#unsloth`, `#llm-fine-tuning`, `#git-integration`, `#release-notes`, `#inference-performance`

---

<a id="item-9"></a>
## [Paged Out\! Issue \#10 Released: One-Page Zine on Windows Namespaces, PRNG Bugs](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 6.0/10

Paged Out\! Issue \#10 has been published as a free PDF, gathering one-page technical articles on topics including Windows object-manager namespaces and \`\\\\?\\\` long-path quirks, a broken PRNG in the Sega Genesis version of Monopoly, and command-line parsing idioms compared across languages. The issue continues the zine&\#x27;s strict one-article-equals-one-page format and was widely shared after hitting 111 points on Hacker News. Paged Out\! is a community-made, non-commercial publication with a reputation for compact, high-density explainers of obscure programming tricks, so a new issue gives systems programmers and reverse engineers a concentrated batch of practical, hard-to-find knowledge. Its format also makes deep technical material approachable, which is why readers report learning more from a few pages than from weeks of general news. Among the highlighted findings, the Monopoly PRNG article notes that the game can never roll \(2,2\) or \(3,3\) yet still produces doubles at the correct overall rate, preserving jail mechanics, while the Windows article points out that the extended-length \`\\\\?\\\` prefix is accepted by most but not all Win32 file APIs. The issue remains free to download and is produced by volunteers, with the PDF hosted directly at pagedout.institute.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**Background**: Paged Out\! describes itself as a free, experimental technical magazine where one article literally occupies one page, covering programming tricks, hacking, retro computers, electronics, and the demoscene, and it is made by the community for the community. The Windows namespace discussion refers to the NT Object Manager, the kernel subsystem that stores objects such as files, devices, and synchronization primitives in a hierarchical namespace; the \`\\\\?\\\` prefix is the user-mode escape hatch that bypasses Win32 path normalization and the legacy MAX\_PATH limit, which is why support across APIs is inconsistent. The Monopoly article is a reverse-engineering piece about the 1991 Sega Genesis port developed by Sculptured Software, analyzing how its pseudo-random number generation skews dice outcomes.

<details><summary>References</summary>
<ul>
<li><a href="https://pagedout.institute/">Paged Out!</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/windows-kernel-mode-object-manager">Windows Kernel-Mode Object Manager - Windows drivers</a></li>
<li><a href="https://en.wikipedia.org/wiki/Monopoly_%281991_video_game%29">Monopoly (1991 video game) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic, singling out the cross-language command-line parsing article as a gem worth memorizing and praising the issue for dense, high-value technical content. One reader who had contributed to early issues flagged the Windows namespaces piece as painful nostalgia, noting that the \`\\\\?\\\` prefix works with APIs like MoveFile but breaks down with LoadLibrary and module mapping, and another highlighted the irony that Monopoly&\#x27;s broken PRNG preserves the probability of doubles even as it makes some rolls impossible.

**Tags**: `#technical-zine`, `#programming`, `#systems`, `#Windows internals`, `#reverse-engineering`

---

<a id="item-10"></a>
## [Show HN: Inferrax, Rust/Metal LLM Engine Running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) ⭐️ 6.0/10

Developer erfanzar open-sourced Inferrax v0.1.0 under the MIT license, an inference-only LLM engine and OpenAI/Anthropic-compatible HTTP/SSE server written from scratch in Rust and native Metal 4.1 for Apple Silicon. The README claims it can host a 95B-A7B mixture-of-experts model in roughly 23 GiB of unified memory by caching only hot experts resident, and it reads MLX SafeTensors checkpoints directly via read-only mmap without Python, the MLX runtime, or llama.cpp, with MXFP4 speculative decoding. If the claims hold up, running a 95B-class MoE model on a single Apple Silicon machine at interactive speeds would substantially widen local deployment of large models and provide a Metal-native alternative to llama.cpp and Apple&\#x27;s own MLX stack. At present, however, the performance numbers are self-reported and the community has not independently verified them. The benchmarks are self-reported on an Apple M5 Max \(40-core GPU, 64 GiB, macOS 27.3, Metal 4.1\) across models named Qwen4-35B-A3B and Mistral 5 95B-A7B, but critics point to toy-size workloads such as a 41-token Python prompt and a 54-token prompt, missing low-level implementation details, and at least one failed reproduction. One commenter reported only 0.2 tok/s after many attempts, versus about 90 tok/s with a competing tool \(Omlx\), and another could not even determine which model download format the README intends.

hackernews · erfanzar · Dec 23, 13:43 · [Discussion](https://news.ycombinator.com/item?id=51022963)

**Background**: Apple Silicon machines share one unified memory pool between CPU and GPU, so the practical ceiling on local model size is RAM capacity, not VRAM. Mixture-of-experts \(MoE\) models like a 95B-A7B only activate a small subset of parameters per token, which makes it attractive to keep just the frequently used &\#x27;hot&\#x27; experts resident and stream in the rest, while low-bit quantization such as MXFP4 shrinks weights further. Speculative decoding pairs a small draft model with the large target model so several tokens can be verified per forward pass, raising throughput. MLX is Apple&\#x27;s framework for machine learning on Apple Silicon, and its SafeTensors checkpoints have become a common weight format for Mac-based LLM tooling.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/erfanzar/inferrax">GitHub - erfanzar/inferrax: Independent Rust + Metal 4 . 1 LLM inference...</a></li>
<li><a href="https://letsdatascience.com/news/inferrax-rust-and-metal-engine-runs-95b-moe-in-23-gib-56510cb3">Inferrax Rust and Metal Engine Runs 95B MoE in 23 GiB</a></li>
<li><a href="https://dev.to/erfan_zarechavoshi/building-a-rust-metal-41-llm-engine-that-runs-a-95b-a7b-moe-in-23-gib-ram-on-apple-silicon-185k">Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed but leaning skeptical: one commenter welcomed the idea in principle, while a detailed critique argued the repo exhibits classic &\#x27;vibecoded inference engine&\#x27; red flags — impressive jargon and claims but missing the details people need, plus unrealistically short benchmarks. Others reported practical friction, including confusion over how to obtain models in the right format and a reproduction that yielded 0.2 tok/s versus roughly 90 tok/s with a competing engine.

**Tags**: `#local-llm-inference`, `#rust`, `#metal`, `#mixture-of-experts`, `#quantization`

---

<a id="item-11"></a>
## [What happened to SkyMall&\#x27;s old IPv4 address blocks?](https://quin.fyi/posts/skymall.html) ⭐️ 6.0/10

A blog post on quin.fyi traces what became of SkyMall&\#x27;s former IPv4 address ranges, using an IP-history utility to follow how the legacy blocks were reassigned over time. The post frames these ranges as examples of old address allocations that can be sold off as bankruptcy assets. The piece highlights how IPv4 scarcity has turned historical address allocations into valuable, transferable assets that can outlive the companies that originally held them. It also shows why tracking IP ownership history matters for creditors, network operators, and anyone researching internet infrastructure. The post is a narrow historical deep-dive rather than a technical breakthrough, and its tracing depends on historical IP reassignment records that may not capture every intermediate owner. Much of the added context comes from the HN thread, including examples of large early allocations such as HP&\#x27;s 15.x.x.x block.

hackernews · todsacerdoti · Dec 23, 17:58 · [Discussion](https://news.ycombinator.com/item?id=51026488)

**Background**: IPv4 uses 32-bit addresses, providing roughly 4.3 billion unique addresses; after exhaustion, unused legacy blocks became scarce and valuable. Early internet organizations received large allocations, including /8 blocks, and some later returned or transferred them. Historical WHOIS services such as ARIN&\#x27;s WhoWas let researchers look up past registration records for an IP address or ASN, which is how the reassignment trail can be reconstructed.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_assigned_/8_IPv4_address_blocks">List of assigned /8 IPv 4 address blocks - Wikipedia</a></li>
<li><a href="https://www.arin.net/reference/research/whowas/">Historical Whois Data (WhoWas) - American Registry for ... - ARIN</a></li>

</ul>
</details>

**Discussion**: Commenters found the post engaging, with one joking about ordering from in-flight Wi-Fi using a former SkyMall IP. The thread added anecdotes about a Canadian retailer&\#x27;s bankruptcy being reopened around 2019 to sell about 65,000 addresses for roughly CAN$1 million to Equinix, and recalled HP using 15.x.x.x internally. Several noted how unusual it is for non-technical companies to own IP blocks today, when cloud providers usually abstract address ownership away, and one suggested building a website frontend on top of ipstory.

**Tags**: `#IPv4`, `#internet-history`, `#networking`, `#IP-address-management`, `#bankruptcy-assets`

---