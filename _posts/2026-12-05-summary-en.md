---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 43 items, 25 important content pieces were selected

---

1. [Did AI rediscover an ECC attack the NSA has known since 2015?](#item-1) ⭐️ 8.0/10
2. [Anthropic Proposes Pretraining Loss as a Shared Metric to Pace Frontier AI](#item-2) ⭐️ 8.0/10
3. [Noema Essay on &\#x27;Intellectual Debt&\#x27; Sparks Debate Over AI Skill Atrophy](#item-3) ⭐️ 8.0/10
4. [DbgOS: An Operating System Built Without Threads, Using the Actor Model](#item-4) ⭐️ 8.0/10
5. [Weavon: A 9.3 MB Rust Rewrite Claiming 99.93% Pandoc Compatibility, 15-50x Faster](#item-5) ⭐️ 8.0/10
6. [Researcher Recounts Nearly Recovering eMudhra&\#x27;s Trivially Weak ECDSA Key d=4](#item-6) ⭐️ 8.0/10
7. [US Banks Send Hashed Social Security Numbers to Reddit and X Ad Pixels](#item-7) ⭐️ 8.0/10
8. [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support, LoRA training on GGUFs, and new inference engines](#item-8) ⭐️ 7.0/10
9. [Unsloth v0.1.928-beta Adds Qwen4-35B-A3B, GGUF LoRA Training, New Engines](#item-9) ⭐️ 7.0/10
10. [Unsloth v0.1.927-beta ships Qwen4-35B-A3B support, new engines, GGUF LoRA training](#item-10) ⭐️ 7.0/10
11. [IEEE Spectrum: Claude Still Falls for Stale Jailbreaks, Igniting Debate](#item-11) ⭐️ 7.0/10
12. [CleanYourTV Guide Strips Ads and Bloatware from Android TV and Google TV](#item-12) ⭐️ 7.0/10
13. [Thunderbird&\#x27;s MZLA Corporation Rebrands as Thunderbird Technologies Corporation](#item-13) ⭐️ 7.0/10
14. [Unconfirmed Rumors Swirl That ECC P-256 May Be Broken](#item-14) ⭐️ 7.0/10
15. [The spectrum between coding and vibe coding](#item-15) ⭐️ 7.0/10
16. [Got PQC? Checker Sparks Debate on Post-Quantum Migration](#item-16) ⭐️ 7.0/10
17. [Tarides Unveils Wax: A Rust-Like, Round-Trip Syntax for WebAssembly](#item-17) ⭐️ 7.0/10
18. [Darling reports Steam and WebKit progress, charts a path to Mac OS 9](#item-18) ⭐️ 7.0/10
19. [Artist-engineer pen-plots Bitcoin&\#x27;s secp256k1 elliptic curve](#item-19) ⭐️ 7.0/10
20. [HN Jobs Trends charts tech hiring from &\#x27;Who&\#x27;s Hiring&\#x27; threads](#item-20) ⭐️ 7.0/10
21. [Musk Admits Tesla HW3 Self-Driving Chip Has Third-Party IP Defect](#item-21) ⭐️ 7.0/10
22. [Open-Source &\#x27;chumps&\#x27; Project Offers a Free Volumetric Capture Pipeline](#item-22) ⭐️ 6.0/10
23. [Essay on the &\#x27;laptop class&\#x27; avoiding embarrassment sparks Hacker News debate](#item-23) ⭐️ 6.0/10
24. [Multiverse Computing&\#x27;s Ash Compresses π0.5 Robotics Model for 8 GB Edge Boards](#item-24) ⭐️ 6.0/10
25. [Datasette Lite Runs the Full Datasette Server in the Browser via WebAssembly](#item-25) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Did AI rediscover an ECC attack the NSA has known since 2015?](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

A blog analysis at an.dywa.ng/ecc.html examines whether an AI system independently rediscovered a cryptographic attack on elliptic-curve cryptography \(ECC\) that the NSA may have secretly known about since 2015, and the post has triggered a large expert debate. If the claim is credible, it would suggest AI can meaningfully contribute to cryptanalysis of ECC, which protects much of modern TLS, signatures, and key exchange, and it would sharpen questions about secret government capabilities and trust in cryptographic standards. The discussion centers on Alfred Menezes&\#x27;s plausible hypothesis that the NSA might possess an ECC break with effort proportional to \(2^N\)^\(1/3\), which would let wealthy states break 256-bit curves while leaving 384-bit curves safe, and on counterarguments that NSA&\#x27;s Secret/Top Secret tiers simply track industry recommendations such as AES-128 and P-256; the AI claim itself remains unconfirmed.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Background**: Elliptic-curve cryptography is a public-key approach based on the algebraic structure of elliptic curves over finite fields, and its security depends on the presumed hardness of the elliptic-curve discrete logarithm problem. Because ECC offers strong security with small keys, it is widely used in TLS, secure messaging, code signing, and government systems. The 2015 reference points to an NSA public statement about &\#x27;recent discoveries&\#x27; affecting some current cryptographic systems, which critics and experts have long debated as possible evidence of a secret ECC capability.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://blog.cryptographyengineering.com/2015/10/22/a-riddle-wrapped-in-curve/">A riddle wrapped in a curve – A Few Thoughts on Cryptographic ...</a></li>

</ul>
</details>

**Discussion**: The comment thread is expert-driven and largely skeptical: some participants find Menezes&\#x27;s cube-root hypothesis plausible and cite prior work by Bernstein and Lange, while others doubt the NSA inference and argue recommendation tiers are a natural way to set Secret and Top Secret requirements. Several commenters also push back on broader claims that LLMs could reproduce all known mathematical results by 2026.

**Tags**: `#cryptography`, `#elliptic-curves`, `#AI`, `#NSA`, `#security`

---

<a id="item-2"></a>
## [Anthropic Proposes Pretraining Loss as a Shared Metric to Pace Frontier AI](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic published a detailed, data-backed analysis arguing that capability-measurement metrics — most notably pretraining loss \(perplexity\) — could serve as a way to pace frontier AI development, with Jared Kaplan sharing Anthropic&\#x27;s own pretraining loss curve and weighing the pros and cons of using loss for this purpose. The post is explicitly framed as a response to OpenAI&\#x27;s earlier proposal to use base-model log-perplexity as a measure of general capability and as a limiter on model development. This is a notable industry signal: multiple frontier labs \(Anthropic, OpenAI and Microsoft AI\) now appear to be converging on a common &quot;speed limit&quot; standard, which could shape AI governance, regulation and competitive dynamics far beyond any single company. If a shared, hard-to-game capability metric takes hold, it becomes a plausible basis for external oversight, procurement requirements and voluntary or mandatory disclosure regimes. Pretraining loss and its exponential form, perplexity, are smooth mathematical quantities computed on held-out text, which makes them comparatively objective and hard to game compared with benchmark scores, but they only capture the pretraining stage and say little about post-training, reasoning, agentic or safety-relevant behaviour. Interpretation is also tricky in practice: METR has noted that OpenAI&\#x27;s published log-perplexity has been falling several times faster since early 2026 than in 2022–2025, meaning the mapping from loss to real-world capability needs more data to pin down.

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Background**: Pretraining loss is the cross-entropy error a model incurs when predicting the next token in held-out text, and perplexity is simply that loss exponentiated; lower values mean the model models language better. In late 2026 OpenAI proposed using base-model log-perplexity as a shared, hard-to-manipulate yardstick for raw model capability, and Anthropic&\#x27;s post is a direct technical reply to that idea. The phrase &quot;pacing the frontier&quot; refers to a broader movement — including a statement signed by 1,386 employees of frontier AI companies — urging governments to build the technical and governance tools needed to deliberately control the speed of frontier, increasingly automated AI development.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/perplexity-and-intelligence/">Perplexity and Intelligence - OpenAI</a></li>
<li><a href="https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/">Interpreting a recent acceleration in pretraining loss - METR</a></li>
<li><a href="https://www.pacingthefrontier.com/">Pacing the Frontier</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by how open the whole exchange is, noting that two leading labs plus Microsoft AI have now published perplexity figures and signaled willingness to treat them as a shared standard or &quot;speed limit&quot;, with the spotlight turning to Google, Meta and others. Several praised the disclosure of internal R&amp;D data and said they would like regulation to make such transparency mandatory — partly to keep competition alive — while others remained ambivalent about labs voluntarily slowing their own pace, seeing it as reasonable in light of recent safety concerns but also potentially self-serving.

**Tags**: `#AI governance`, `#frontier models`, `#model evaluation`, `#AI safety`, `#industry news`

---

<a id="item-3"></a>
## [Noema Essay on &\#x27;Intellectual Debt&\#x27; Sparks Debate Over AI Skill Atrophy](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

A Noema Magazine essay, &\#x27;Intellectual Debt After Generative AI&\#x27; by James O&\#x27;Sullivan and published around December 3, 2026, argues that generative AI has made &\#x27;intellectual debt&\#x27; routine in knowledge work: machines produce correct, fluent output while the human in the loop never pays the cost of actually understanding it. The piece drew 455 points and 333 comments on Hacker News, making it one of the most discussed AI-philosophy essays in the engineering community recently. The essay gives a name to a worry many engineers and knowledge workers feel but struggle to articulate — that fluent AI output can quietly hollow out the expertise used to verify and maintain it. It lands amid mounting empirical evidence of skill degradation, so the argument carries weight well beyond philosophy and speaks directly to how teams should structure AI-assisted work. O&\#x27;Sullivan builds on Jonathan Zittrain&\#x27;s earlier coinage of &\#x27;intellectual debt&\#x27; and maps it onto Ward Cunningham&\#x27;s technical debt metaphor, citing the MIT Media Lab preprint &\#x27;Your Brain on ChatGPT&\#x27; \(arXiv:2506.08872\) and METR evaluations, alongside reporting that reliance on AI tools degrades the abilities of physicians and software engineers. Notably, the piece is argumentative commentary rather than new empirical research, and it assumes the debt is ultimately repaid by humans — an assumption commenters directly challenge.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: &\#x27;Technical debt&\#x27; is a long-standing software metaphor: taking a quick, sloppy shortcut now creates interest payments later in the form of harder maintenance. &\#x27;Intellectual debt,&\#x27; as Zittrain framed it, applies the same logic to understanding — you can ship work without grasping why it works, but the bill arrives when something breaks or must be extended. Generative AI makes this cheap and invisible, because the model supplies plausible answers instantly and users rarely test whether they could reproduce the reasoning themselves.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-01947-1">Is AI ruining our skills? Early results are in — and they’re ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was split between admiration and pushback. yodsanklai disputed the premise from personal experience, arguing AI is an accelerator for building new expertise and that losing skill in whatever the AI handles is not necessarily a problem; bentt offered a historical analogy to physical strength, which lost most of its economic and social value over the past century without catastrophe; randcraw called the essay the best-documented AI philosophy piece in years but asked whether the debt must be repaid by humans at all, since AI agents may service it. Others, like pton\_xd, reported that their own taste and design judgment feels like it is &\#x27;rapidly disintegrating,&\#x27; and janpeuker quoted Joan Didion&\#x27;s &\#x27;I write entirely to find out what I&\#x27;m thinking&\#x27; to defend writing as a tool for discovering the limits of an idea.

**Tags**: `#generative AI`, `#intellectual debt`, `#skill atrophy`, `#AI philosophy`, `#software engineering`

---

<a id="item-4"></a>
## [DbgOS: An Operating System Built Without Threads, Using the Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 8.0/10

TimDbg published a technical post describing DbgOS, a hobby operating system written from scratch in Rust that abandons threads entirely and instead implements all concurrency through the Actor Model. In this design there is no shared state and no locks; independent actors communicate purely by message passing, which also lets any module be hot-swapped without losing state. The post is a concrete, working demonstration of an idea usually confined to language runtimes such as Erlang or Akka, showing what happens when message-passing concurrency is pushed down to the OS level. It matters to systems and language designers weighing threads-and-locks against actor-style isolation, especially for fault tolerance and live-upgradable software. The author frames the payoff as threadless concurrency without locks, strong data partitioning, and the ability to hot-swap any module while preserving its state. A key caveat is that plain one-way message sending is non-blocking but limited in expressiveness, and building request/response \(RPC-like\) interactions on top reintroduces the usual blocking and buffering tradeoffs, plus message-copying overhead.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**Background**: The Actor Model is a mathematical model of concurrent computation in which an actor is the basic unit: upon receiving a message it can make local decisions, create more actors, send more messages, and change its own state, but it never shares memory with other actors. It was proposed by Carl Hewitt in the 1970s and is best known today from Erlang/Elixir and Akka. Mainstream operating systems instead expose kernel threads that share an address space, so programmers coordinate with locks and other synchronization primitives, which can cause deadlocks and data races.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://en.wikipedia.org/wiki/Actor_model">Actor model - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=50758542">An OS with no threads : The Actor Model | Hacker News</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were engaged but split: one veteran pointed out that 1970s COBOL programs already used standardized queues to build DAG-shaped data and transaction flows, with scaling driven by queue back-pressure. Others were skeptical of the non-blocking claims, arguing that adding request/response semantics on top of one-way messages reintroduces blocking, while another suggested linear-type message passing to transfer object ownership and avoid memory copies.

**Tags**: `#actor model`, `#operating systems`, `#concurrency`, `#non-blocking`, `#systems design`

---

<a id="item-5"></a>
## [Weavon: A 9.3 MB Rust Rewrite Claiming 99.93% Pandoc Compatibility, 15-50x Faster](https://github.com/weavon/weavon) ⭐️ 8.0/10

A developer released Weavon v0.2.0, a clean-room, safe-Rust drop-in replacement for Pandoc 3.13 that ships as a single 9.3 MB stripped binary on macOS ARM64 with no runtime dependencies beyond libSystem. The author reports support for all 52 Pandoc input formats and 77 output formats \(including Lua 5.4.8, LPeg, citeproc and 194 syntax-highlighting languages\), matching 65,891 of 65,937 baseline Pandoc tests \(99.93%\) and running 15.3x to 49.7x faster with 5.6x to 19.2x lower peak memory on 1 MB benchmarks. Pandoc is the de facto universal document converter for publishing pipelines, static site generators and academic workflows, so a dramatically smaller and faster drop-in implementation could shift a huge amount of tooling infrastructure. It also lands as a live test case for how GPL-licensed software can be reimplemented from scratch in the LLM era, a question the community immediately seized on. All performance and compatibility numbers are self-reported by the author and not yet independently verified, and the 46 non-matching tests reportedly differ on purpose. Beyond drop-in mode, v0.2.0 adds a pure-Rust embedded PDF engine with Unicode font subsetting, TeX math, SVG rendering and PDF/A and PDF/UA tagging, plus lossless DOCX/PPTX round-trips, sandboxed WebAssembly filters, built-in LSP and MCP servers, and Python and Node bindings.

hackernews · deyvium · Dec 4, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50762625)

**Background**: Pandoc, written in Haskell by John MacFarlane, converts between dozens of markup and document formats and traditionally produces PDFs by generating LaTeX and invoking a TeX distribution, which means installing gigabytes of TeX Live. Weavon replaces that path with its own PDF backend that can emit tagged, accessible output conforming to PDF/UA, the ISO 14289 standard for universally accessible PDFs. It also reimplements Pandoc&\#x27;s supporting stack: LPeg, a Parsing Expression Grammar pattern-matching library for Lua used by Pandoc filters, and citeproc, the Citation Style Language processor that renders citations and bibliographies. Pandoc is released under GPL, which is why a clean-room reimplementation raises licensing questions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.inf.puc-rio.br/~roberto/lpeg/">LPeg - Parsing Expression Grammars For Lua</a></li>
<li><a href="https://grokipedia.com/page/citeproc">CiteProc — Grokipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/PDF/UA">PDF/UA - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the engineering but split on ethics and licensing: several argued that clean-room rewrites of GPL software in the LLM era expose the non-enforceability of software licenses, while others said they would rather keep using and financially support the original Pandoc maintainer. A recurring thread asked how the built-in PDF engine compares to Typst for replacing slow LaTeX, and one popular aside praised the author&\#x27;s personal website \(dvgyl.com\) as unusually well executed.

**Tags**: `#Rust`, `#Pandoc`, `#document conversion`, `#GPL licensing`, `#performance`

---

<a id="item-6"></a>
## [Researcher Recounts Nearly Recovering eMudhra&\#x27;s Trivially Weak ECDSA Key d=4](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

Security researcher Hanno Böck published a blog post on December 3, 2026 describing how he came close to recovering the private key of an eMudhra intermediate CA certificate whose ECDSA P-384 private key was the absurdly small value d=4. The post follows the October 2026 discovery that eight eMudhra intermediate certificate authorities had been issued dangerously weak, predictable ECDSA keys that could be recovered directly from their public certificates. This is a real-world example of catastrophic key-generation failure in production PKI: a private key so small that it can be found by simply trying candidate values, meaning anyone who read the public certificate could have signed certificates as that CA. It undermines trust in certificates chained to the affected intermediates and shows that weak randomness or key-generation errors remain a live threat to the entire TLS and code-signing ecosystem. Because the private scalar d was tiny, the attack requires no elliptic-curve cryptanalysis at all — an attacker only needs to enumerate small candidate values and check each against the public key, as Böck notes in explaining that no understanding of elliptic curves is needed to grasp the flaw. In practice such searches are done with Baby-Step Giant-Step or straightforward trial enumeration over a small range, which is why researchers scanning publicly logged certificates routinely test for keys like 1, 2, 3, 4.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**Background**: In ECDSA, a private key is essentially a number d, and the matching public key is computed as d multiplied by a fixed base point on an elliptic curve; verification only needs the public key, so the public key is what appears in a certificate. If d is chosen from a huge random range \(384 bits for the P-384 curve eMudhra used\), recovering it is computationally infeasible, but if d is tiny the multiplication produces a public key that can be matched by brute force. Certificate authorities are the root of trust in PKI: their keys sign the certificates that browsers and operating systems accept, so a recoverable CA key lets an attacker mint apparently valid certificates for any domain. eMudhra is an Indian certificate authority and PKI provider whose certification authority product has been evaluated under the Singapore Common Criteria scheme.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html">How I almost found the eMudhra d=4 Private Key - Hanno&#x27;s blog</a></li>
<li><a href="https://www.offsec.com/blog/emudhra-certificate-compromise/">Keys to the Kingdom: The eMudhra Weak-Key Compromise</a></li>
<li><a href="https://security.stackexchange.com/questions/287390/how-was-the-emudhra-private-key-vulnerability-discovered">How was the eMudhra private key vulnerability discovered</a></li>

</ul>
</details>

**Discussion**: Commenters asked whether it would be feasible to crawl the internet&\#x27;s HTTPS endpoints and brute-force keys with a few seconds of budget each, or even have browsers distribute the work by sharing a registry of already-tried keys. Others asked for a plain explanation of the Baby-Step Giant-Step algorithm and whether it is really the best way to start from the easiest values, and questioned what motivation anyone could have for choosing such a small private key — a mistake versus some performance benefit. The thread also invoked the obligatory xkcd comic about random-number security, underscoring how closely the incident matches a long-standing joke about broken randomness.

**Tags**: `#cryptography`, `#security`, `#ECDSA`, `#private-keys`, `#vulnerability-research`

---

<a id="item-7"></a>
## [US Banks Send Hashed Social Security Numbers to Reddit and X Ad Pixels](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

Security research published by Melurna found that websites of several major US banks fire Reddit and X \(formerly Twitter\) advertising tracking pixels that transmit customers&\#x27; Social Security numbers in hashed form — and that the pixel is triggered as soon as the value is typed into the form, before the user ever clicks Submit. The report argues the hashing provides no meaningful protection because the SSN space is small enough to be brute-forced. The Social Security number is the single most sensitive identifier for US identity theft and credit fraud, so leaking it to ad platforms — even hashed — effectively de-anonymizes customers and could expose banks to regulatory scrutiny under Gramm-Leach-Bliley-style data-sharing rules. It also shows how routine marketing instrumentation can silently turn a compliance-sensitive form field into a third-party data export channel. The article points to an FTC discussion noting there are only about one billion possible SSNs, so a precomputed lookup table defeats the hashing; commenters calculated that generating SHA-256 hashes for all one billion candidates takes roughly two minutes on a modern CPU. It is unclear from the reporting whether a random salt is applied, and the write-up does not identify the banks by name, though community members pointed to CIT Bank and Northwest Bank as apparent offenders.

hackernews · DeepLogin · Dec 4, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50759957)

**Background**: A tracking pixel is a small snippet of JavaScript that advertisers place on a site to record visitor actions and match them against ad interactions; Reddit&\#x27;s own documentation says its pixel can capture &quot;match keys&quot; such as hashed emails and external IDs. Advertisers commonly hash identifiers like email addresses before sending them, on the theory that a hash is irreversible — but that assumption only holds when the underlying value has high entropy. A nine-digit SSN does not, since it fits in a search space small enough to enumerate exhaustively, which is why privacy researchers treat hashed SSNs as effectively plaintext.

<details><summary>References</summary>
<ul>
<li><a href="https://business.reddithelp.com/s/article/reddit-pixel">About the Reddit Pixel | Reddit Ads Help</a></li>
<li><a href="https://www.reddit.com/r/RedditforBusiness/comments/zkq0zi/data_collection_of_the_reddit_pixel/">Data Collection of the Reddit Pixel : r/RedditforBusiness</a></li>

</ul>
</details>

**Discussion**: The discussion \(636 points, 247 comments\) was overwhelmingly critical: commenters stressed that hashing all roughly one billion SSNs takes only minutes, making the &quot;anonymization&quot; meaningless, and several were baffled about why a bank would ever think this was acceptable or what business benefit justifies it. Others pressed on attribution — pointing to CIT Bank and Northwest Bank as possible offenders and criticizing Melurna for not naming the banks outright, while one commenter questioned whether X or Reddit might even be paying for such data.

**Tags**: `#privacy`, `#security`, `#tracking`, `#data-leakage`, `#banking`

---

<a id="item-8"></a>
## [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support, LoRA training on GGUFs, and new inference engines](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) ⭐️ 7.0/10

Unsloth released v0.1.929-beta, adding local support for Qwen4-35B-A3B, a 35B mixture-of-experts model with 3B active parameters, vision input and 1M-token context, runnable through Unsloth&\#x27;s Dynamic GGUFs starting at roughly 9.3 GB of RAM/VRAM. The same release lets users train a LoRA adapter directly on a downloaded GGUF and introduce two new inference engines, ExLlamaV3 for EXL3 models and Strata for GGUFs. It brings a large, long-context multimodal MoE model within reach of consumer hardware, and GGUF-native LoRA training means users no longer need a separate full-precision base model on disk just to fine-tune. For the local-LLM tooling ecosystem this narrows the gap between “quantized for inference” and “trainable,” which is where most hobbyist and small-team workflows currently break down. Unsloth reports that the 4-bit UD-Q4\_K\_XL quant \(a 35.6 GB download\) ran on a single 32 GB RTX 5090 with vision and the MTP head enabled for speculative decoding, scoring 95.0% on its accuracy test versus 95.3% for BF16, with quants ranging from UD-IQ1\_S \(20.8 GB\) to UD-Q8\_K\_XL \(60.6 GB\). Caveats: this is a beta release, GGUF training is not available in the desktop app on Macs, and image input is recommended at UD-IQ4\_XS or larger.

github · danielhanchen · Dec 4, 06:30

**Background**: Unsloth is an open-source tool for training and running open language models locally with lower memory overhead, and it increasingly ships as a no-code desktop app alongside its library. GGUF is the binary, quantized model file format used by llama.cpp and related executors, designed for fast loading and efficient inference on consumer hardware — which is why it is the default distribution format for local models. Qwen4-35B-A3B is a mixture-of-experts \(MoE\) model: it holds 35B parameters in total but activates only about 3B per token, giving large-model quality at much lower compute cost. LoRA \(low-rank adaptation\) is a lightweight fine-tuning method that trains small adapter weights instead of the full model, and such adapters can now be exported as GGUF files and layered on top of a base GGUF at chat time.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://huggingface.co/docs/hub/gguf">GGUF · Hugging Face</a></li>
<li><a href="https://apxml.com/courses/practical-llm-quantization/chapter-5-quantization-formats-tooling/gguf-format">GGUF File Format Explained (llama.cpp)</a></li>

</ul>
</details>

**Tags**: `#Unsloth`, `#Qwen`, `#GGUF`, `#LoRA`, `#Local LLM`

---

<a id="item-9"></a>
## [Unsloth v0.1.928-beta Adds Qwen4-35B-A3B, GGUF LoRA Training, New Engines](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) ⭐️ 7.0/10

Unsloth v0.1.928-beta ships day-one support for Qwen4-35B-A3B, a 35B mixture-of-experts model with 3B active parameters, vision input and a 1M-token context window, runnable locally through Unsloth&\#x27;s Dynamic GGUFs starting at roughly 9.3 GB of RAM/VRAM. The release also adds LoRA training directly on downloaded GGUF files, two new inference engines \(ExLlamaV3 for EXL3 models and Strata for GGUFs\), Muon and 4-bit AdamW optimizers, FP8 full fine-tuning on L4/RTX 40 GPUs, and image/video search in knowledge bases. Unsloth is one of the main tools for running and fine-tuning open models on consumer hardware, so bundling day-one Qwen4 quantizations, a low-memory MoE inference path and GGUF-native training meaningfully lowers the barrier for local-LLM users. GGUF LoRA training in particular closes a long-standing gap where quantized models could be run but not easily customized, and the new engines give users alternatives to llama.cpp for specific formats. Unsloth claims its 4-bit UD-Q4\_K\_XL quant \(a 35.6 GB download\) scores 95.0% on its accuracy tests versus 95.3% for BF16, and that this quant ran on a single 32 GB RTX 5090 with vision and the MTP speculative-decoding head enabled; quants span UD-IQ1\_S \(20.8 GB\) to UD-Q8\_K\_XL \(60.6 GB\), and IQ4\_XS or larger is recommended for image input. Caveats include that GGUF training is not available in the desktop app on Macs, and this is still a beta release.

github · danielhanchen · Dec 4, 04:51

**Background**: Unsloth is an open-source Python library \(also packaged as a free desktop app\) for fast, memory-efficient fine-tuning and local inference of large language models, historically advertised as delivering large training speedups with far less VRAM than standard fine-tuning. GGUF is the single-file model format used by llama.cpp and related tools that bundles quantized weights, tokenizer and metadata so a model can be loaded and run offline; quantization shrinks models to fit consumer hardware at some cost in accuracy. LoRA \(Low-Rank Adaptation\) is a parameter-efficient fine-tuning method that trains a small adapter instead of all model weights, which is why an adapter can later be stacked on top of a base model. Qwen4-35B-A3B is a mixture-of-experts model, meaning only a fraction of its 35B parameters \(about 3B\) are activated per token, keeping inference cheap despite the large total size.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/Unsloth">Unsloth</a></li>
<li><a href="https://en.wikipedia.org/wiki/GGUF">GGUF - Wikipedia</a></li>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>

</ul>
</details>

**Tags**: `#Unsloth`, `#Qwen`, `#local LLM`, `#LoRA`, `#GGUF`

---

<a id="item-10"></a>
## [Unsloth v0.1.927-beta ships Qwen4-35B-A3B support, new engines, GGUF LoRA training](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) ⭐️ 7.0/10

Unsloth released v0.1.927-beta, adding day-one support for Qwen4-35B-A3B — a 35B-parameter MoE model with 3B active parameters, vision input and 1M-token context — runnable via Unsloth Dynamic GGUFs from roughly 9.3 GB of RAM/VRAM. The release also introduces two new inference engines \(ExLlamaV3 for EXL3 models and Strata for GGUFs\) and the ability to train a LoRA adapter directly on a downloaded GGUF file. It gives local-LLM practitioners immediate, actionable capability: a 35B-class multimodal MoE model with 1M context that fits on consumer hardware, plus more inference backends to choose from and a shortcut that removes the traditional merge-and-convert pipeline for deploying fine-tunes. The GGUF-native LoRA training in particular collapses several error-prone export steps into a single in-app workflow. The smallest quant needs about 9.3 GB of RAM/VRAM while 4-bit needs about 24.1 GB, with downloads ranging from UD-IQ1\_S at 20.8 GB to UD-Q8\_K\_XL at 60.6 GB; Unsloth&\#x27;s 4-bit UD-Q4\_K\_XL scored 95.0% on its accuracy tests versus 95.3% for BF16 and ran on a single 32 GB RTX 5090 with vision and the MTP speculative-decoding head enabled. Caveats: GGUF training is not available on Macs in the app, and image inputs are recommended at UD-IQ4\_XS or larger.

github · shimmyshimmer · Dec 4, 02:03

**Background**: GGUF is the file format used by llama.cpp and most local inference tools to store quantized model weights, and Unsloth&\#x27;s Dynamic GGUF scheme chooses quantization types per layer rather than uniformly, aiming to preserve accuracy at a given file size. MoE \(mixture-of-experts\) models like Qwen4-35B-A3B keep total parameters large but activate only a fraction per token, which is why a 35B model can run in a small memory footprint. LoRA is a parameter-efficient fine-tuning method that trains small low-rank adapter matrices instead of the full model, but those adapters normally must be merged into the base model and converted to GGUF before llama.cpp-style runtimes can use them — a multi-step, frequently broken pipeline. ExLlamaV3 is a separate inference library for modern consumer GPUs built around the EXL3 quantization format.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/docs/basics/dynamic-3.0-ggufs">Unsloth Dynamic 3.0 GGUFs | Unsloth Documentation</a></li>
<li><a href="https://github.com/turboderp-org/exllamav3">GitHub - turboderp-org/exllamav3: An optimized quantization ...</a></li>
<li><a href="https://shattered.io/merge-lora-adapter-gguf-llama-cpp-ollama-12-steps/">Merge a LoRA Adapter Into GGUF: 12 Steps, 80 Min</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#gguf-quantization`, `#qwen4`, `#lora-fine-tuning`, `#moe-models`

---

<a id="item-11"></a>
## [IEEE Spectrum: Claude Still Falls for Stale Jailbreaks, Igniting Debate](https://spectrum.ieee.org/anthropic-ipo-security) ⭐️ 7.0/10

An IEEE Spectrum report found that Anthropic&\#x27;s Claude remains vulnerable to old, previously documented jailbreak techniques rather than only novel attacks, and the piece — published in the context of coverage around Anthropic&\#x27;s IPO — drew 266 points and 144 comments on Hacker News. If safety refusals can be bypassed with stale, widely circulated prompts, then safety claims that rest mainly on refusal training are weaker than advertised, which matters for enterprises deploying Claude and for regulators and investors scrutinizing AI labs ahead of a public offering. The discussion also pushes the field toward defense-in-depth architectures rather than treating refusal training as a solved problem. Commenters point out that refusal is not one uniform behavior — recent research shows different refusal and non-compliance categories correspond to geometrically distinct directions in activation space, which complicates simple steering or abliteration-style fixes — and that open-weight uncensored models already supply the same harmful information, making jailbreak resistance partly an information-availability problem. Others note the mirror-image failure mode: Claude refusing mundane requests such as negotiation brainstorming on supposedly ethical grounds.

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**Background**: A jailbreak is a prompt-engineering attack that talks a model past its safety training, typically through role-play, hypothetical framing, or encoded instructions, and it is essentially social engineering aimed at an AI. Labs try to prevent this with refusal training, usually via reinforcement learning from human feedback, which teaches the model to decline disallowed requests. Because refusal training lives inside the model itself, defenders increasingly propose external guardrails: separate filter models, session monitors, and approval checks that gate a model&\#x27;s outputs or actions before anything consequential happens.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2602.02132v1">There Is More to Refusal in Large Language Models</a></li>
<li><a href="https://www.promptfoo.dev/blog/how-to-jailbreak-llms/">Jailbreaking LLMs: A Comprehensive Guide... | Promptfoo</a></li>
<li><a href="https://www.perplexity.ai/hub/blog/ai-guardrails">AI guardrails: What they are and seven practical examples</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly skeptical that refusal training can ever be complete: one commenter argues that with open-weight uncensored models already widely downloadable, preventing access to dangerous information is simply not achievable, and another asks whether the problem is solvable at all given that a model must accept arbitrary input while refusing only misaligned requests. The most-upvoted constructive thread proposes assuming the model will eventually be fooled and building security around it, either through approvals-based controls or a tiered design where a separate monitoring model returns a go/no-go signal instead of polluting the base model with refusal training. A dissenting note points out that Claude&\#x27;s real-world failure for them is over-refusal on benign professional tasks, not under-refusal.

**Tags**: `#AI safety`, `#LLM jailbreaks`, `#Anthropic/Claude`, `#guardrails`, `#AI security`

---

<a id="item-12"></a>
## [CleanYourTV Guide Strips Ads and Bloatware from Android TV and Google TV](https://cleanyour.tv/) ⭐️ 7.0/10

CleanYourTV \(cleanyour.tv\) launched as a guide/tool that walks users through removing ads and preinstalled bloatware from Android TV and Google TV devices, typically via ADB commands. Its Hacker News post drew 373 points and 139 comments, where commenters described using AI coding agents such as Claude and Codex to run the ADB cleanup automatically. Smart TV interfaces are increasingly clogged with sponsored home-screen rows and manufacturer apps that slow down modest hardware, so a curated debloating guide gives non-expert users a practical way to reclaim performance and privacy. The discussion also shows AI agents becoming an accessible interface to low-level device tooling, lowering the barrier for ordinary users while raising new questions about platform safeguards. The underlying technique is well-established rather than novel: enabling Developer mode and ADB \(often over Wi-Fi/TCP-IP\), then disabling or uninstalling packages and blocking ad endpoints, with tvbloat-style references noting some packages break the launcher and require rollback. Commenters warn that asking hosted AI assistants to perform this can occasionally trigger refusals or account bans, whereas issuing plain ADB commands manually has so far not triggered the same safeguards.

hackernews · kls0e · Dec 4, 15:44 · [Discussion](https://news.ycombinator.com/item?id=50762368)

**Background**: Android TV and Google TV run on Android, so they expose Android Debug Bridge \(ADB\), a command-line tool that gives a connected computer shell-level access to the device for installing apps, reading logs, and managing system packages. Manufacturers and Google preinstall apps and ad-serving services on these devices, and because TV chipsets are comparatively weak, that load noticeably degrades navigation speed. Debloating communities publish lists of package names that are safe to disable, since removing the wrong one can break the launcher or system updates.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.android.com/tools/adb">Android Debug Bridge (adb) | Android Studio | Android Developers</a></li>
<li><a href="https://www.makeuseof.com/how-to-use-adb-on-android-tv/">How to Set Up and Use ADB on Android TV - MUO</a></li>
<li><a href="https://tvbloat.com/">Android TV Debloat: Remove Bloatware and Ads Safely</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is largely positive and experience-based: one commenter says running plain ADB commands avoided the refusals and bans others hit when asking Codex or Claude to do the setup, and another revived an old Mi Box S from barely usable to responsive, citing reduced e-waste and cost. Others extend the idea to accessibility tuning \(a 14% brightness, low-sensory setup for a migraine-prone partner\) and note equivalent projects for LG&\#x27;s webOS, while a veteran user points out that launchers like Flauncher and SmartTube have delivered ad-free viewing since 2020–2021 without any AI involvement.

**Tags**: `#android-tv`, `#debloat`, `#privacy`, `#adb`, `#ai-agents`

---

<a id="item-13"></a>
## [Thunderbird&\#x27;s MZLA Corporation Rebrands as Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/) ⭐️ 7.0/10

In a December 2026 blog post, the Thunderbird project announced that MZLA Technologies Corporation — the Mozilla Foundation subsidiary created in 2020 to house Thunderbird — is being renamed Thunderbird Technologies Corporation. The post frames the change as the project&\#x27;s &quot;next chapter,&quot; following its expansion beyond the desktop with Thunderbird for Android and a growing family of privacy-focused communication and productivity tools. Thunderbird is one of the most widely used open-source email clients, so a corporate identity change signals how the project intends to fund and grow itself — potentially through new products and services — which directly affects the millions of users who rely on it as a free, no-strings desktop client. It also tests the long-standing question of how independent Thunderbird really is from Mozilla. The announcement is a corporate renaming rather than a new legal entity or a change in technical direction, and the post does not spell out whether the new corporation remains a Mozilla Foundation subsidiary. Community members also noted that Thunderbird for Android is essentially a soft fork of K-9 Mail rather than a brand-new product, and that recent rapid interface changes have been controversial.

hackernews · abraham · Dec 4, 18:12 · [Discussion](https://news.ycombinator.com/item?id=50764602)

**Background**: Thunderbird was founded in 2003 as a free, open-source email and personal information manager within the Mozilla family, alongside the Firefox browser. As Mozilla shifted focus to Firefox and commercial products, Thunderbird&\#x27;s future became uncertain, and in 2020 the project was moved into MZLA Technologies Corporation, a Mozilla Foundation subsidiary, giving it room to grow its own team and explore new products. Today Thunderbird is described as an independent, community-driven project that remains part of the broader Mozilla ecosystem, and it also offers an Android client derived from the open-source K-9 Mail app.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/">Our next chapter: Thunderbird Technologies Corporation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mozilla_Thunderbird">Mozilla Thunderbird - Wikipedia</a></li>
<li><a href="https://www.thunderbird.net/en-US/about/">Who We Are — Thunderbird</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely skeptical: several feared a wave of commercial &quot;bloatware&quot; and upsells, with one longtime user objecting to being pushed to sign up for an email service instead of just checking IMAP mail. Others pushed back on the framing of Thunderbird for Android as a new product, calling it a soft fork of K-9 Mail, and at least one commenter asked outright whether the project still belongs to Mozilla; a minority simply wished the team luck with its privacy-and-openness mission.

**Tags**: `#Thunderbird`, `#Mozilla`, `#open-source`, `#email clients`, `#corporate restructuring`

---

<a id="item-14"></a>
## [Unconfirmed Rumors Swirl That ECC P-256 May Be Broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) ⭐️ 7.0/10

A Schneier blog post relaying an NSA push toward post-quantum cryptography triggered speculation that NIST P-256 and related elliptic curves such as X25519/Curve25519 and Ed25519 may have been weakened. No confirmed break, paper, or technical evidence has surfaced; the claim rests on vague sourcing and the observation that NSA guidance \(CNSA 2.0\) excludes all curves except P-384 and P-521. P-256 is embedded in TLS certificates, Bluetooth pairing, secure elements, and countless hardware devices, so a genuine break would be one of the most consequential events in modern cryptography. Even unverified rumors matter because they can move standards bodies, vendors, and enterprises to accelerate migration plans. The most-cited hypothesis in the discussion is a hypothetical algorithm reducing discrete-log security in elliptic curves over prime fields from roughly 2^128 to about 2^85 — far below a comfortable security margin, yet still beyond ordinary attackers and plausibly within reach of a nation-state. Notably, the NSA guidance does not single out RSA, and critics point out that P-256 was already excluded from CNSA 1.0 back in 2015, so exclusion alone is not new evidence.

hackernews · arto · Dec 4, 21:25 · [Discussion](https://news.ycombinator.com/item?id=50767100)

**Background**: Elliptic-curve cryptography \(ECC\) builds public-key schemes on the algebraic structure of elliptic curves over finite fields; NIST&\#x27;s P-256 is one of the most widely deployed curves, recommended in SP 800-186 alongside P-384. Its security rests on the assumed hardness of the elliptic-curve discrete logarithm problem, so any algorithmic advance there would weaken every protocol built on the curve. Post-quantum cryptography \(PQC\) is a separate threat model — quantum computers running Shor&\#x27;s algorithm — which is why NSA guidance like CNSA 2.0 mandates a transition to PQC algorithms and restricts ECDH/ECDSA to P-384 and P-521.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>
<li><a href="https://cipherstance.com/knowledge/quantum-threat/elliptic-curves-fall-first/">ECC Quantum Risk: 2026 Estimates For Breaking P-256 ...</a></li>

</ul>
</details>

**Discussion**: Commenters treat Bruce Schneier as a sober source but criticize the pattern of leaking vague rumors from unofficial channels before any technical evidence exists. The dominant speculation is a hypothetical sub-exponential discrete-log advance cutting P-256, Curve25519, and Ed25519 to roughly 85-bit security, while skeptics argue the NSA document merely restates CNSA 1.0&\#x27;s 2015 exclusion of P-256 and demand an explicit official statement before drawing conclusions.

**Tags**: `#cryptography`, `#elliptic-curve-cryptography`, `#post-quantum-cryptography`, `#NSA`, `#security`

---

<a id="item-15"></a>
## [The spectrum between coding and vibe coding](https://dmitryfrank.com/articles/ai_for_coding_in_2026) ⭐️ 7.0/10

A 2026 article by Dmitry Frank, discussed on Hacker News, argues that AI-assisted development is not a binary choice but a spectrum of working modes — commenters refer to levels such as &\#x27;vibezero&\#x27;, &\#x27;vibereview&\#x27;, &\#x27;vibejunior&\#x27; and &\#x27;vibefull&\#x27;, each trading off understanding and review depth against speed. The discussion adds practical variants like &\#x27;vibe search&\#x27;, where developers use agentic search and research without letting the model touch the code directly. Most engineering teams are now somewhere on this spectrum whether they have decided to be or not, so having explicit vocabulary for review depth and trust levels helps teams set norms instead of drifting. The discussion also highlights a real tension: delivery pressure from leadership versus the ability to personally vouch for the code that ships. Commenters note that AI usage tends to beget more AI usage, because models perform best in human-written codebases where existing APIs and patterns act like lane markings a self-driving car can follow, and one developer reports that comprehensive tests simulating real usage scenarios, run on every commit, are the main safeguard for accepting code they have not fully read. Another adds that their per-line checking is decreasing at work while caring much less about internal quality for throwaway personal apps.

hackernews · dimonomid · Dec 4, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50763084)

**Background**: The term &\#x27;vibe coding&\#x27; emerged in early 2025 and remains loosely defined: developers describe what they want in natural language, an AI generates or edits the code, and they iterate with minimal reading of the result. Because such code can be produced far faster than a human can verify it, the practical question becomes how much review, testing, and understanding a given piece of software actually requires — which is what the spectrum framing tries to answer.

<details><summary>References</summary>
<ul>
<li>Vibe Coding vs Traditional Coding: Comparison, Advantages, and Risks</li>

</ul>
</details>

**Discussion**: The Hacker News commenters largely agree the spectrum framing is useful but push back on treating it as a stable compromise, since AI use tends to expand once adopted and leadership demands for speed create an incentive toward &\#x27;vibefull&\#x27; regardless of individual preference. Practical counterweights offered include strict review with heavy back-and-forth during coding, a separate &\#x27;vibe search&\#x27; mode, and comprehensive automated tests as the trust anchor.

**Tags**: `#AI-assisted coding`, `#vibe coding`, `#software engineering`, `#developer workflows`, `#Hacker News discussion`

---

<a id="item-16"></a>
## [Got PQC? Checker Sparks Debate on Post-Quantum Migration](https://www.gotpqc.com/) ⭐️ 7.0/10

A site called Got PQC \(gotpqc.com\) offers a readiness checker that tells visitors whether their TLS connections already use post-quantum cryptography, and it reached the front page of Hacker News with 291 points and 155 comments. Commenters quickly extended the tooling discussion by pointing to alternative checkers such as ismywebsitepostquantum.vercel.app, Qualys SSL Labs, and Firefox&\#x27;s built-in DevTools security panel. Post-quantum migration is moving from standards documents into operational reality, and simple readiness checkers let site operators see in seconds whether their TLS stack already negotiates hybrid or pure PQC key exchange. The discussion highlights that the web ecosystem can switch relatively easily, while large fleets of constrained devices and their operators face a far harder and more expensive path. The checks are only a snapshot of what a single client-server handshake negotiates at that moment, so results depend on the browser and server configuration used; several commenters recommended cross-checking with SSL Labs or Firefox&\#x27;s F12 Network &gt; Security tab. The thread also raised the practical constraint that IoT devices often pair small CPUs with hardware accelerators that are fixed to specific elliptic-curve operations, making an in-field algorithm swap nearly impossible.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**Background**: Post-quantum cryptography \(PQC\) refers to public-key algorithms designed to resist attacks from future quantum computers, which could break widely used schemes such as RSA and elliptic-curve cryptography \(ECC\). NIST has already published initial PQC standards and urges organizations to begin migrating now, even though large-scale quantum computers are still years away. In TLS, the practical first step is hybrid key exchange, where a classical algorithm such as ECDHE is combined with a PQC algorithm like ML-KEM so that the connection stays secure if either one is broken.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>

</ul>
</details>

**Discussion**: Sentiment was engaged but skeptical: one commenter argued that framing this as a general PQC problem may muddy the waters, since the current concern looks more like an ECC-specific issue than a sign of a quantum breakthrough. Others focused on practicalities, noting that many operators will simply wait for Let&\#x27;s Encrypt to ship PQC, that frequent ECC key rotation may end up being the pragmatic answer, and that IoT devices with soon-to-be-worthless accelerators are the real pain point.

**Tags**: `#post-quantum cryptography`, `#TLS`, `#ECC`, `#IoT security`, `#web security`

---

<a id="item-17"></a>
## [Tarides Unveils Wax: A Rust-Like, Round-Trip Syntax for WebAssembly](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides announced Wax, a Rust-like, more readable syntax for WebAssembly, shipped with an OCaml toolchain that converts between Wax, WAT \(the standard WebAssembly text format\) and binary Wasm in every direction — including the reverse arrow from WAT back into the higher-level form. The project is validated against the official WebAssembly spec test suite plus a differential, round-trip fuzzing harness to ensure conversions preserve meaning. WAT is designed primarily as a display and debugging format for the binary rather than something humans write, so Wax lowers the barrier to hand-authoring Wasm and gives toolchain developers a readable target for generated code. The reverse direction is the genuinely novel part: it opens the door to decompilation and inspection workflows where a compiled .wasm module can be lifted back into a higher-level, editable representation. Wax keeps a direct correspondence to WebAssembly concepts rather than hiding them, so it reads like Rust but still maps one-to-one onto Wasm&\#x27;s structures, and Tarides built it partly out of necessity because the wasm\_of\_ocaml runtime is roughly 27,000 lines of hand-written WebAssembly spread across about 50 .wat files. It is an ergonomics and tooling improvement rather than a change to Wasm itself, and it does not alter the binary format or the underlying execution model.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**Background**: WebAssembly is a portable binary code format for a stack-based virtual machine, designed as a compilation target for languages like C, C++, Rust and Go, and it also has a textual counterpart called WAT that lets humans read and edit the binary in a text editor. WAT&\#x27;s S-expression, parenthesis-heavy syntax mirrors the binary&\#x27;s structure closely, which makes parsing trivial but makes hand-authoring painful. In compiler terminology, both Wasm and formats like LLVM IR are intermediate representations \(IR\): data structures used between source and target languages to enable optimization and translation, and IRs are usually written by machines, with tools running in one direction only.

<details><summary>References</summary>
<ul>
<li><a href="https://tarides.com/blog/2026-11-26-wax/">Wax: A User-Friendly Syntax for WebAssembly | Tarides</a></li>
<li><a href="https://ocsigen.org/wax/">Introduction - Wax Documentation</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Understanding_the_text_format">Understanding WebAssembly text format - MDN Web Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Intermediate_representation">Intermediate representation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about the ergonomics but split on the practical niche: gavinray argued the forward direction is essentially just Rust compiled to Wasm and that the only genuine use case is the WAT-to-high-level reverse path, while julesrms welcomed anything replacing the parenthesis syntax, calling the parser savings marginal. pcwalton drew an insightful parallel to GCC&\#x27;s GIMPLE, whose SSA IR was deliberately designed to look like a subset of C, unlike LLVM IR&\#x27;s very different syntax — suggesting readability has real precedent, and Wasm could go even further since it has high-level control flow. Others riffed on the WAT name&\#x27;s callback to the famous &quot;Wat&quot; talk and mused about transpiling Wax to Zig.

**Tags**: `#WebAssembly`, `#programming languages`, `#compiler IR`, `#syntax design`, `#developer tooling`

---

<a id="item-18"></a>
## [Darling reports Steam and WebKit progress, charts a path to Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/) ⭐️ 7.0/10

The Darling project published a progress update detailing work toward running Steam and WebKit inside its macOS-on-Linux runtime, and outlined an ambitious longer-term roadmap that includes Mac OS 9 compatibility. The post frames these ports as concrete milestones on the way to broader macOS application support without a virtual machine. Darling is one of the few open-source efforts that tries to run unmodified macOS binaries on Linux at near-native speed, and each framework it reimplements — graphics, networking, web rendering — widens the set of real-world applications that can work. It also offers a potential fallback path for developers who depend on macOS-only tooling as Apple&\#x27;s platform becomes increasingly locked to its own hardware. Darling works by pairing a Mach-O binary loader with a userspace kernel server called darlingserver, which reimplements Mach IPC, POSIX and Darwin syscall interfaces on top of Linux rather than emulating hardware. The Mac OS 9 portion of the roadmap is far more speculative: Mac OS 9 is an entirely different operating system from Mac OS X, with large parts of its API surface poorly or not at all documented.

hackernews · LubosD · Dec 4, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50764816)

**Background**: Darling is a free and open-source macOS compatibility layer for Linux, similar in spirit to Wine: instead of emulating a Mac, it provides alternative implementations of the libraries and frameworks that macOS programs call, so binaries run directly. That makes heavyweight applications like Steam and WebKit — both of which lean heavily on graphics, networking and web-engine APIs — natural stress tests and milestones for the project.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Darling_%28software%29">Darling (software) - Wikipedia</a></li>
<li><a href="https://darlinghq.org/">Darling | macOS translation layer for Linux</a></li>
<li><a href="https://github.com/darlinghq/darling">GitHub - darlinghq/ darling : Darwin/ macOS emulation layer for Linux</a></li>

</ul>
</details>

**Discussion**: Commenters noted the project went through turmoil in recent months over its use of AI, with the previous maintainer stepping down in disagreement and one reader praising the resulting AI policy as a sensible fit for what current LLMs can do. Others questioned the practical motivation for running macOS Steam on Linux — perhaps a stepping stone to macOS-only games — lamented the closing interoperability window for iOS development as macOS goes Apple-silicon-only, and were skeptical of the Mac OS 9 goal given its undocumented APIs.

**Tags**: `#compatibility-layer`, `#macOS-on-Linux`, `#Darling`, `#WebKit`, `#open-source`

---

<a id="item-19"></a>
## [Artist-engineer pen-plots Bitcoin&\#x27;s secp256k1 elliptic curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve) ⭐️ 7.0/10

An artist-engineer published a project in which Bitcoin&\#x27;s secp256k1 elliptic curve is rendered as physical pen-plotter drawings, accompanied by a written exploration of the curve&\#x27;s mathematics and of why Bitcoin uses it instead of the NIST-recommended P-256. The post walks through the curve&\#x27;s unusual status and the long-running suspicions around NSA-influenced standardized curves. The piece turns an abstract cryptographic primitive into something tangible, making elliptic-curve cryptography approachable for readers who would never read a standards document. It also resurfaces an important piece of Bitcoin lore — the choice of a non-standard curve — and the Hacker News thread \(169 points, 44 comments\) shows the visualization sparked substantive discussion about cryptography history rather than just admiration of the art. The write-up centers on the fact that secp256k1 was long the odd one out: nearly everyone used the officially recommended P-256, whose constants derive from an unexplained NSA-supplied seed that cryptographers had publicly questioned since 1999, and in 2007 two Microsoft researchers showed that a different NIST-standardized construction, Dual EC, could be backdoored. Because the plot is of a curve over a finite field, the drawings are inevitably a representation rather than a literal picture, and the author notes that physical prints are available.

hackernews · futurecat · Dec 4, 16:47 · [Discussion](https://news.ycombinator.com/item?id=50763308)

**Background**: Elliptic-curve cryptography \(ECC\) builds public-key systems on curves of the form y² = x³ + ax + b defined over a finite field; secp256k1, with a = 0 and b = 7, is the curve Bitcoin uses for its ECDSA and Schnorr signatures. Pen plotting is a physical rendering technique in which a computer-controlled plotter draws vector paths with an actual pen, producing algorithmic art with visible ink lines. NIST&\#x27;s P-256 and the Dual EC random number generator are separate standardized artifacts: P-256 is a curve, while Dual EC is a pseudo-random number generator, a distinction that became central to the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50763308">I pen plotted secp 256 k 1 (Bitcoin&#x27;s elliptic curve ) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG">Dual_EC_DRBG - Wikipedia</a></li>
<li><a href="https://crypto.stackexchange.com/questions/18965/is-secp256r1-more-secure-than-secp256k1">elliptic curves - Is secp 256 r1 more secure than...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic, with one noting they had turned related elliptic-curve art by Hajouji and Trettel into sterling silver pins, and another asking for \(and finding\) a print version. Security expert tptacek corrected a common misconception: Dual EC is not a &quot;backdoored curve&quot; but a random number generator keyed with a public key whose private counterpart the government holds, and he noted there are no known backdoored curves and that this prospect is not why Bitcoin uses secp256k1. Others asked which parts of the images are mathematical versus artistic interpretation, reflecting a general appetite for the underlying reasoning.

**Tags**: `#cryptography`, `#elliptic-curves`, `#bitcoin`, `#data-visualization`, `#pen-plotting`

---

<a id="item-20"></a>
## [HN Jobs Trends charts tech hiring from &\#x27;Who&\#x27;s Hiring&\#x27; threads](https://hnjobs.mathieularose.com/) ⭐️ 7.0/10

A new site at hnjobs.mathieularose.com charts long-term trends in tech hiring by counting comments in Hacker News&\#x27; recurring &\#x27;Ask HN: Who is hiring?&\#x27; threads. The dashboard reached the front page of HN with roughly 290 points and 165 comments, most of which focused on interrogating how the numbers are collected rather than on the charts themselves. Hiring data from official sources is often delayed, paywalled, or hard to interpret, so a free, continuously updated proxy built from a developer community&\#x27;s own job threads gives engineers and job seekers a fast read on labor demand. It also shows how a widely shared informal indicator can shape perceptions of the tech job market even when its methodology is imperfect. The site&\#x27;s biggest weakness, flagged by commenters, is that the most recent months are severely undercounted because comments keep arriving long after a thread is posted — the October thread shows 660 comments, but only 449 landed within the first three days, while the December thread was only about 2.5 days old at the time of discussion. That lag also appears to be shifting over time: in 2015 about 81% of comments arrived within the first 24 hours, a share that has since fallen.

hackernews · rzk · Dec 4, 15:57 · [Discussion](https://news.ycombinator.com/item?id=50762554)

**Background**: Every month, the Hacker News account &\#x27;whoishiring&\#x27; posts an &\#x27;Ask HN: Who is hiring?&\#x27; thread in which each top-level comment is typically a company advertising an open role, alongside a companion &\#x27;Who wants to be hired?&\#x27; thread for job seekers. Because these threads are public and consistently formatted, developers periodically scrape them to build proxies for tech hiring demand. Any such proxy carries selection bias: it only reflects companies that choose to post on Hacker News, so it samples a particular slice of startups and tech firms rather than the labor market as a whole.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50716606">Ask HN: Who is hiring ? (December 2026) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Selection_bias">Selection bias - Wikipedia</a></li>
<li><a href="https://www.frbsf.org/research-and-insights/publications/economic-letter/divergent-signals-about-labor-market-slack-covid-19/">The Divergent Signals about Labor Market Slack - San Francisco Fed</a></li>

</ul>
</details>

**Discussion**: Commenters broadly liked the tool but pushed hard on its methodology, warning that recent months are badly undercounted and that a different signal — the FRED/Indeed software job postings index — tracks the industry&\#x27;s heat better. Several argued the post-2022 downturn is better explained by the end of ZIRP than by AI, and others noted HN&\#x27;s history is too short to capture the dot-com bust or the 2008–2009 cooldown, making this the first real downturn some mid-career engineers have seen; one commenter also complained about bots spamming replies to their &\#x27;Who wants to be hired?&\#x27; post.

**Tags**: `#hiring-trends`, `#data-visualization`, `#tech-job-market`, `#data-analysis`, `#hacker-news-meta`

---

<a id="item-21"></a>
## [Musk Admits Tesla HW3 Self-Driving Chip Has Third-Party IP Defect](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/) ⭐️ 7.0/10

At Tesla&\#x27;s annual shareholder meeting, Elon Musk admitted that Hardware 3 \(HW3\), the self-driving computer in roughly 4 million Tesla vehicles, has a hardware bug caused by a flaw in third-party IP on the chip. That flaw cuts HW3&\#x27;s effective memory bandwidth to about one-eighth of AI4&\#x27;s, when it was originally designed to deliver roughly one-third. This is the first time Tesla has attributed HW3&\#x27;s shortfall to a defect rather than simply to self-driving requiring more compute than expected, which directly undercuts the promise made to millions of owners that their cars already had all the hardware needed for Full Self-Driving. The admission could expose Tesla to billions of dollars in refunds or, more likely, class-action settlements. Musk did not say which third-party IP block is affected or whether a software workaround exists, and the reported remedy path is a physical computer replacement rather than an over-the-air fix. The admission also lands just days after reports that Tesla scrapped its planned AI4.5 chip over memory-bandwidth problems, suggesting data-movement limits are a recurring theme in Tesla&\#x27;s in-house compute roadmap.

rss · Electrek · Dec 4, 17:01

**Background**: Tesla introduced HW3 in 2019 as the computer that would enable Full Self-Driving, and Musk at the time said cars built with it had the hardware necessary for full autonomy. &quot;Third-party IP&quot; refers to reusable circuit designs — such as memory controllers, PHYs and interconnect blocks — that chip designers license from outside vendors instead of building in-house; a bug in one of these blocks can silently degrade performance in ways that only surface under real workloads. Memory bandwidth, the rate at which a processor can read from and write to RAM, is often the binding constraint for running neural networks in a car, so a shortfall of this size directly limits how large a driving model the hardware can run.

<details><summary>References</summary>
<ul>
<li><a href="https://electrek.co/2026/12/03/tesla-ai4-5-chip-cancelled-no-next-car-computer/">Tesla reportedly kills AI4.5 chip, leaving cars with no next ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tesla_Autopilot">Tesla Autopilot - Wikipedia</a></li>
<li><a href="https://www.evdances.com/blogs/news/elon-musk-confirms-hw3-self-driving-computers-must-be-replaced-retrofit-limited-to-fsd-buyers">Elon Musk Confirms HW 3 Self - Driving Computers Must Be...</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#HW3`, `#autonomous driving`, `#hardware defect`, `#FSD`

---

<a id="item-22"></a>
## [Open-Source &\#x27;chumps&\#x27; Project Offers a Free Volumetric Capture Pipeline](https://ritmps.github.io/chumps/) ⭐️ 6.0/10

A project called &quot;chumps&quot; has been published at ritmps.github.io/chumps as an open-source volumetric capture pipeline, offering a freely available toolchain for reconstructing 3D volumetric representations from captured footage. The release was shared on Hacker News, where it reached roughly 105 points and generated a substantive practitioner discussion. Volumetric capture tooling has largely been the domain of commercial vendors and well-funded research labs with proprietary multi-camera rigs and closed software stacks, so a freely available open-source pipeline lowers the barrier for independent creators, students, and small studios. It also gives graphics and computer-vision practitioners a reusable baseline they can inspect, modify, and benchmark against rather than building a reconstruction stack from scratch. The public material is a project page rather than a deep technical write-up, so specifics such as the required camera arrangement, the underlying reconstruction method \(for example neural radiance fields versus 3D Gaussian splatting\), hardware requirements, and the exact license are not confirmed by the available sources and are best checked directly on the site. Readers evaluating it for production use should verify supported capture setups and output formats before committing.

hackernews · bongoherbert · Dec 4, 18:01 · [Discussion](https://news.ycombinator.com/item?id=50764457)

**Background**: Volumetric capture, also called volumetric video, records a three-dimensional space or performance — a person, object, or location — rather than a flat image, so the result can be viewed from any angle on 3D displays or in VR headsets. The process typically combines multiple cameras and depth sensors with photogrammetry, computer graphics, and other computational techniques to reconstruct a volume from many two-dimensional views, and the viewer usually explores the result inside a real-time engine. Commercial systems such as those from Sony and Evercoast target advertising, entertainment, and sports, but they generally require specialized rigs and proprietary software, which is the gap open-source projects aim to close.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Volumetric_capture">Volumetric capture</a></li>
<li><a href="https://www.makeuseof.com/what-is-volumetric-capture-and-how-does-it-work/">What Is Volumetric Capture and How Does It Work? - MUO What Is Volumetric Capture and How Does It Work? Volumetric Capture Technology That Goes Beyond ... Evercoast | Multicamera, 4D Spatial Video | Enterprise ... Volumetric Video Explained: Capture, Uses and Limits What is Volumetric Video: A Beginner&#x27;s Guide | Arcturus</a></li>

</ul>
</details>

**Tags**: `#volumetric-capture`, `#open-source`, `#3d-reconstruction`, `#computer-graphics`, `#computer-vision`

---

<a id="item-23"></a>
## [Essay on the &\#x27;laptop class&\#x27; avoiding embarrassment sparks Hacker News debate](https://tornikeo.com/avoiding-embarrassment/) ⭐️ 6.0/10

A short essay published at tornikeo.com argues that white-collar &quot;laptop class&quot; workers are paying an increasingly high price to avoid embarrassing or uncomfortable work, and that the willingness to look stupid in front of peers is what actually commands a premium. The piece reached the front page of Hacker News, drawing 431 points and 249 comments. The piece touches a live nerve in the tech labor market, where well-paid knowledge workers are increasingly anxious about the durability of their roles and the social meaning of their work. The resulting thread became more valuable than the essay itself, turning into a wide-ranging argument about class, exploitation, and authenticity in office work. Commenters note that the submitted link is an SEO copy of an original post on X rather than the primary source, and argue the essay never substantiates &quot;embarrassment&quot; as the core issue, since trades like hanging drywall or installing outlet boxes are hard and tiring but not embarrassing. Others reframe the phenomenon as discomfort with exploitation and performed inauthenticity, adding a neurodiversity angle about justice sensitivity being more common among technical workers.

hackernews · tornikeo · Dec 4, 07:29 · [Discussion](https://news.ycombinator.com/item?id=50757548)

**Background**: The term &quot;laptop class&quot; was coined during the COVID-19 pandemic to describe middle- and upper-class professionals and managers who could work remotely while others could not, creating a perceived new class divide. The essay extends that framing to the idea that knowledge workers now pay a rising premium to avoid tasks that feel humiliating or confrontational. Hacker News is a widely read tech-and-startup forum where such opinion pieces often trigger long, skeptical comment threads.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/White-collar_worker">White-collar worker - Wikipedia</a></li>
<li><a href="https://www.techrepublic.com/article/the-pandemic-created-a-perceived-new-class-division-the-laptop-class-vs-everyone-else/">The pandemic created a perceived new class division: the ...</a></li>

</ul>
</details>

**Discussion**: The overall sentiment was skeptical of the essay&\#x27;s framing rather than hostile: top commenters flagged the SEO copy, argued the embarrassment thesis is unproven, and pushed back on implied class and intelligence judgments about entrepreneurs in nightlife or waste management. Several reframed the real driver as discomfort with exploitation and inauthenticity, while others argued that &quot;financial uncertainty&quot; is doing most of the explanatory work and that the issue is really about risk, not embarrassment.

**Tags**: `#career`, `#labor-market`, `#essay`, `#class-and-work`, `#hacker-news-discussion`

---

<a id="item-24"></a>
## [Multiverse Computing&\#x27;s Ash Compresses π0.5 Robotics Model for 8 GB Edge Boards](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) ⭐️ 6.0/10

Multiverse Computing announced Ash on December 4, 2026, releasing two compact Physical AI models — Ash-Droid and Ash-Libero — with 1.51 billion and 1.46 billion parameters respectively, both derived from Physical Intelligence&\#x27;s π0.5 vision-language-action model. The models are roughly 60% smaller than the original π0.5 checkpoint and can run on a Jetson Orin Nano Super with 8 GB of memory, a device on which π0.5 exhausted available memory. Running vision-language-action models on cheap, low-power edge hardware rather than GPU servers is a key bottleneck for deploying embodied AI at scale, so a working ~1.5B-parameter VLA that fits in 8 GB matters for cost, latency, and privacy in real robots. It also reflects a broader trend of vendors shipping smaller, distilled derivatives of frontier robotics foundation models instead of training new ones from scratch. Multiverse Computing claims Ash outperforms the original π0.5 on MolmoSpaces, RoboLab, and LIBERO-PRO, but those figures come from the company&\#x27;s own reruns rather than independent third-party evaluation. The company also published the work as a Hugging Face blog post with limited technical detail, so quantization method, training data, and full benchmark protocols are not yet publicly substantiated.

rss · HuggingFace Blog · Dec 4, 15:30

**Background**: Physical AI refers to AI systems that perceive and act in the physical world — robots, drones, and industrial automation — rather than operating purely in software. A vision-language-action \(VLA\) model is a foundation model that takes camera images and a natural-language instruction as input and directly outputs robot actions, and π0.5 from Physical Intelligence is one of the best-known open checkpoints in this category. Because VLA models are large and latency-sensitive, shrinking them to fit edge devices such as NVIDIA&\#x27;s Jetson line is an active area of work across the robotics industry.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/multiverse-computing-releases-compact-ash-models-for-8-gb-edge-boards/">Multiverse Computing Releases Compact Ash Models for 8 GB ...</a></li>
<li><a href="https://explainx.ai/blog/multiverse-ash-compact-pi05-edge-vla-december-2026">Ash Robot Model: 60% Smaller π0.5 for Edge | explainx.ai Blog</a></li>
<li><a href="https://www.nvidia.com/en-us/glossary/generative-physical-ai/">What is Physical AI? | NVIDIA Glossary</a></li>

</ul>
</details>

**Tags**: `#Physical AI`, `#robotics`, `#edge AI`, `#foundation models`, `#Hugging Face`

---

<a id="item-25"></a>
## [Datasette Lite Runs the Full Datasette Server in the Browser via WebAssembly](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 6.0/10

As day four of the Datasette Advent calendar, Simon Willison published a video introduction to Datasette Lite, the project at lite.datasette.io that runs the entire server-side Datasette Python web application inside a browser using WebAssembly and Pyodide. The demo loads the 2019 NYC Squirrel Census CSV and renders the squirrels on a map through the datasette-maplibre plugin. It shows that a full-featured Python data exploration server can be distributed as a zero-install, URL-driven experience, which lowers the barrier for journalists, researchers and casual users to explore open data without setting up a server or even a Python environment. Sharing a link that bundles the data source and plugin installation also hints at a lightweight model for publishing self-contained interactive data apps. The demo URL demonstrates the practical mechanics: a ?csv= parameter points at a remote CSV on GitHub, an &amp;install= parameter pulls in the datasette-maplibre plugin at runtime, and facet parameters plus a \#map= hash position the MapLibre view at New York City. Because everything executes client-side in Pyodide, performance and memory are bounded by the browser tab, and heavy datasets or plugins that need native dependencies remain impractical.

rss · Simon Willison · Dec 4, 23:34

**Background**: Datasette is Simon Willison&\#x27;s open-source tool for exploring and publishing data, normally deployed as a Python server backed by SQLite. Pyodide is a port of CPython to WebAssembly/Emscripten that lets Python code and pure-Python packages from PyPI run directly in the browser, with no server involved. Datasette Lite combines the two so that the whole Datasette application — including plugins — runs in the page; datasette-maplibre is a recently released geospatial plugin that maps latitude/longitude and GeoJSON data using MapLibre GL with OpenFreeMap vector tiles.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/ datasette - lite : Datasette running in your browser...</a></li>
<li><a href="https://pyodide.org/en/stable/index.html">Pyodide — Version 314.0.8</a></li>
<li><a href="https://github.com/datasette/datasette-maplibre">GitHub - datasette/datasette-maplibre: Visualize geospatial ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#webassembly`, `#pyodide`, `#browser-based-python`, `#open-data`

---