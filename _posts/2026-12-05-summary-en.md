---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 43 items, 25 important content pieces were selected

---

1. [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support and LoRA training on GGUFs](#item-1) ⭐️ 8.0/10
2. [Did AI rediscover an elliptic-curve attack the NSA knew about since 2015?](#item-2) ⭐️ 8.0/10
3. [Anthropic Proposes Pretraining Loss as Shared Frontier Capability Metric](#item-3) ⭐️ 8.0/10
4. [Noema Essay Frames AI Reliance as &\#x27;Intellectual Debt&\#x27;](#item-4) ⭐️ 8.0/10
5. [Weavon: 99.93% Pandoc-Compatible Rust Rewrite, 15-50x Faster, No TeX Live](#item-5) ⭐️ 8.0/10
6. [Researcher Nearly Recovers eMudhra ECDSA Key With d=4](#item-6) ⭐️ 8.0/10
7. [US Bank Sites Leak Hashed SSNs to Reddit and X Ad Trackers](#item-7) ⭐️ 8.0/10
8. [Unsloth v0.1.928-beta Adds Qwen4-35B-A3B Support and GGUF LoRA Training](#item-8) ⭐️ 7.0/10
9. [Claude Still Falls for Old Jailbreak Exploits, Raising Doubts on LLM Safety](#item-9) ⭐️ 7.0/10
10. [OpenVolCap: Open-Source DIY Volumetric Capture Built on Raspberry Pi Cameras](#item-10) ⭐️ 7.0/10
11. [A Field Guide to the Spectrum From Hand-Written Code to &\#x27;Vibe Coding&\#x27;](#item-11) ⭐️ 7.0/10
12. [A threadless OS design built on the Actor Model](#item-12) ⭐️ 7.0/10
13. [Got PQC? Readiness Checker Sparks Debate on Post-Quantum Migration](#item-13) ⭐️ 7.0/10
14. [Wax brings a Rust-like, bidirectional syntax to WebAssembly](#item-14) ⭐️ 7.0/10
15. [Darling adds Steam and WebKit support, eyes Mac OS 9](#item-15) ⭐️ 7.0/10
16. [Visualizing Hacker News Who&\#x27;s Hiring Trends](#item-16) ⭐️ 7.0/10
17. [Musk Admits Tesla&\#x27;s HW3 Self-Driving Chip Shipped With a Hardware Defect](#item-17) ⭐️ 7.0/10
18. [Unsloth v0.1.927-beta adds Qwen4-35B-A3B support, GGUF LoRA training and new engines](#item-18) ⭐️ 6.0/10
19. [CleanYourTV Strips Ads and Bloatware from Android TV and Google TV](#item-19) ⭐️ 6.0/10
20. [Mozilla&\#x27;s MZLA Rebrands as Thunderbird Technologies Corporation](#item-20) ⭐️ 6.0/10
21. [Unverified rumor claims ECC P-256 is broken amid NSA post-quantum advisory](#item-21) ⭐️ 6.0/10
22. [Pen-Plotting Bitcoin&\#x27;s secp256k1 Elliptic Curve](#item-22) ⭐️ 6.0/10
23. [HN Debates Essay on the Rising Cost of Avoiding Embarrassing Work](#item-23) ⭐️ 6.0/10
24. [Digital Antiquarian Retrospective Revisits Classic CRPG Icewind Dale](#item-24) ⭐️ 6.0/10
25. [Multiverse Computing&\#x27;s Ash compresses π0.5 robotics model to 1.5B for edge](#item-25) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support and LoRA training on GGUFs](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) ⭐️ 8.0/10

Unsloth released v0.1.929-beta, which adds day-one support for Qwen4-35B-A3B — a 35B mixture-of-experts model with 3B active parameters, vision input and 1M-token context — through its Dynamic GGUFs, starting at roughly 9.3 GB of RAM/VRAM. The same release lets users train a LoRA directly on a downloaded GGUF, ships two new inference engines \(ExLlamaV3 for EXL3 models and Strata for GGUFs\), and bundles a long list of Qwen4, training and platform fixes. This is a high-value tooling update for the local LLM ecosystem: it makes a frontier-class multimodal MoE model runnable and trainable on consumer hardware, and GGUF LoRA training removes the need to keep full-precision weights on disk or in memory just to fine-tune. Anyone running models locally on Windows, macOS or Linux — and especially people with a single large-VRAM GPU — is directly affected. Unsloth reports that the 4-bit UD-Q4\_K\_XL \(a 35.6 GB download\) ran on a single 32 GB RTX 5090 with vision and the MTP head enabled, and that its 4-bit GGUF scores 95.0% on its accuracy tests versus 95.3% for BF16. Caveats: this is still a beta, GGUF training is not available in the desktop app on Macs, and image inputs are recommended at UD-IQ4\_XS or larger; the release also adds an \`adamw\_4bit\_unsloth\` optimizer that stores about 1.06 bytes of AdamW state per trained element versus 2 for 8-bit AdamW, plus Muon optimizer support and FP8 full fine-tuning on L4/RTX 40 GPUs.

github · danielhanchen · Dec 4, 06:30

**Background**: Unsloth is an open-source project that provides a local app and library for both running and fine-tuning LLMs efficiently. GGUF is llama.cpp&\#x27;s quantized model file format, which stores weights at reduced precision so large models fit into limited RAM or VRAM; LoRA is a parameter-efficient fine-tuning method that trains a small adapter instead of all the weights. Qwen4-35B-A3B is a mixture-of-experts \(MoE\) model, meaning only a slice of its parameters \(3B of 35B\) is active per token, so it can run faster than a dense model of comparable total size. ExLlamaV3 is turboderp&\#x27;s optimized quantization and inference engine for EXL3-format models, one of several engines commonly used alongside llama.cpp for local deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://github.com/turboderp-org/exllamav3">turboderp-org/ exllamav 3 : An optimized quantization and inference ...</a></li>
<li><a href="https://insiderllm.com/guides/unsloth-studio-setup-guide/">Unsloth Studio Setup Guide: Fine-Tune Qwen 3.5 on Your GPU</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Qwen4`, `#Unsloth`, `#GGUF`, `#LoRA`

---

<a id="item-2"></a>
## [Did AI rediscover an elliptic-curve attack the NSA knew about since 2015?](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

An analysis piece published at an.dywa.ng asks whether an AI system independently rediscovered a cryptanalytic attack on elliptic-curve cryptography \(ECC\) that the NSA has apparently accounted for since 2015, prompted by an NSA advisory warning of &quot;recent discoveries that impact the security of some cryptographic systems currently in use&quot; — namely ECC. The post and a 505-comment Hacker News thread debate whether the agency&\#x27;s unusually conservative curve-size guidance really implies a new class of attack or is simply prudent margin-setting. If 256-bit elliptic curves are meaningfully weaker than assumed, a huge share of deployed public-key infrastructure — TLS, messaging protocols, code signing, hardware secure elements built on P-256 — would need migration on a timeline far shorter than the post-quantum transition plans currently in motion. The story also matters as a test case for whether AI systems can contribute genuine mathematical discovery in cryptanalysis, not just code assistance. Nothing published so far includes an actual attack algorithm, so the core claim remains speculative; the most-cited hypothesis, attributed to ECC expert Alfred Menezes, is an attack whose effort scales as roughly \(2^N\)^\(1/3\), which would break 256-bit curves for well-resourced nation-states while leaving 384-bit curves safe. Skeptics note that Bernstein and Lange had already sketched algorithms in that complexity class, so an &quot;independent rediscovery&quot; framing is contested, and the article&\#x27;s incidental claim that an LLM can reproduce all known mathematical results was itself challenged in the thread.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Background**: Elliptic-curve cryptography derives its security from the presumed hardness of the elliptic-curve discrete logarithm problem \(ECDLP\): given a point P and Q = kP on a curve, recovering k should be infeasible. Because ECC offers equivalent security with much smaller keys than RSA, it underpins most modern public-key deployments, and NSA&\#x27;s Suite B program once promoted specific curves such as P-256 and P-384 for classified and unclassified use. The agency has a long, contested history here — the Dual\_EC\_DRBG backdoor scandal and the 2015 pivot away from Suite B toward quantum-resistant algorithms both trained observers to read NSA guidance as a signal about what the agency knows but will not say.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://words.filippo.io/nsa-advisory/">What to Make of the NSA Advisory - words.filippo.io</a></li>
<li><a href="https://www.keylength.com/">Keylength – Cryptographic Key Length Recommendation</a></li>

</ul>
</details>

**Discussion**: Sentiment in the Hacker News thread is split between informed skepticism and cautious alarm: one prominent line of pushback is that setting &quot;top secret&quot; requirements one notch above current industry recommendations \(AES-128, P-256\) is a natural, prudent approach rather than evidence of a break. Others find Menezes&\#x27;s \(2^N\)^\(1/3\) hypothesis compelling precisely because it explains the observed 256-versus-384-bit gap, while several commenters doubt the article&\#x27;s broader claims about LLM-driven mathematical discovery and swap historical NSA anecdotes from the DES era.

**Tags**: `#cryptography`, `#elliptic-curves`, `#AI-for-security`, `#NSA`, `#security-research`

---

<a id="item-3"></a>
## [Anthropic Proposes Pretraining Loss as Shared Frontier Capability Metric](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic published a framework for measuring frontier model capabilities that centers on pretraining loss, or log-perplexity, as a common yardstick for comparing models across labs. The post is framed as a response to OpenAI&\#x27;s earlier proposal, and OpenAI and Microsoft AI have reportedly signaled willingness to treat it as a shared standard or “speed limit.” If adopted, a shared capability metric would give labs, regulators, and independent evaluators a common baseline for discussing when to slow or pause frontier development, turning an abstract safety debate into a measurable governance mechanism. It also puts pressure on other major labs, notably Google and Meta, to disclose comparable data. The metric discussed is pretraining loss, typically reported as log-perplexity, which measures how well a model predicts the next token on average; lower values indicate better prediction but do not by themselves capture downstream task performance or safety. The framework is a measurement and coordination proposal, not a binding rule, and its usefulness depends on labs reporting comparable figures under similar training and evaluation conditions.

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Background**: Frontier models are the most advanced AI systems at a given time, and labs have historically evaluated them with a mix of benchmark scores, human judgments, and internal metrics. Pretraining loss measures prediction error on training text, while perplexity is an exponentiated form of that loss; both reflect general next-token prediction quality. “Pacing the frontier” refers to the idea that capability progress should be matched by verified safety evaluations and, in some proposals, coordinated speed limits or evaluation windows.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/measuring-pace-of-ai-development">Measurements for understanding the pace of AI development ...</a></li>
<li><a href="https://openai.com/index/building-standards-next-phase-ai/">Building standards for the next phase of AI - OpenAI</a></li>
<li><a href="https://www.pacingthefrontier.net/">Pacing the Frontier — Explained | Meaning, Tracker &amp; AI Safety</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted the unusual openness of competing labs sharing internal R&amp;D data, with one noting that this post responds to OpenAI&\#x27;s earlier perplexity proposal and that two leading labs plus Microsoft AI have now published figures. Others welcomed the transparency and called for regulation to make such disclosure mandatory, while remaining uncertain whether self-imposed pacing limits are wise or could entrench incumbents.

**Tags**: `#AI safety`, `#AI governance`, `#frontier models`, `#model evaluation`, `#AI policy`

---

<a id="item-4"></a>
## [Noema Essay Frames AI Reliance as &\#x27;Intellectual Debt&\#x27;](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

Noema Magazine published a December 3, 2026 essay by James O&\#x27;Sullivan, a lecturer at University College Cork, titled &quot;Intellectual Debt After Generative AI,&quot; which argues that delegating thinking to generative AI accumulates a kind of intellectual debt — unexamined assumptions and atrophied reasoning — that must eventually be repaid. The piece revives Jonathan Zittrain&\#x27;s term &quot;intellectual debt&quot; and extends Ward Cunningham&\#x27;s technical-debt metaphor from software to knowledge work, citing the MIT Media Lab preprint &quot;Your Brain on ChatGPT&quot; \(arXiv:2506.08872\) and the METR study on developer productivity. The essay gives a name and a financial metaphor to a widely felt but poorly articulated anxiety: that AI can produce fluent, correct-looking output while the human never pays the cost of understanding it. Because it connects a philosophical argument to empirical studies of cognitive offloading, it reframes the AI-and-society debate around long-term maintenance costs rather than short-term productivity gains, a framing that resonated strongly with the Hacker News community \(454 points, 332 comments\). Like technical debt, intellectual debt can sometimes be worth taking on — the essay concedes that a drug whose mechanism isn&\#x27;t fully understood can still save lives — but the concern is what happens to a culture when the artifacts by which it recognizes understanding, such as a student&\#x27;s essay, can be generated without understanding. The argument draws on the arXiv:2506.08872 &quot;Your Brain on ChatGPT&quot; preprint and METR&\#x27;s developer-productivity research, and cites Joan Didion&\#x27;s 1976 &quot;Why I Write&quot; line, &quot;I write entirely to find out what I&\#x27;m thinking.&quot;

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: &quot;Technical debt,&quot; coined by programmer Ward Cunningham, describes the future rework owed when you ship a quick, expedient solution instead of a well-understood one. Jonathan Zittrain later applied the same logic to knowledge, arguing that systems we use but don&\#x27;t understand — from credit-scoring models to medical algorithms — accumulate a debt of comprehension that surfaces when something breaks. &quot;Cognitive offloading&quot; is the long-studied psychological phenomenon of delegating mental work to external tools like notebooks, calculators, and smartphones; the essay&\#x27;s claim is that generative AI makes this offloading so frictionless that the understanding cost is never paid at all. Noema is a longform ideas magazine published by the Berggruen Institute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt After Generative AI: What Zittrain and ...</a></li>
<li><a href="https://www.deephorus.com/blog/2026-12-04-intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | DeepHorus</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the essay and pushed it further: one drew a parallel to how physical strength lost its economic value over the past century, another provocatively asked whether AI agents rather than humans will end up servicing the debt, and several echoed the Didion line about writing as a way of thinking. The most pessimistic thread focused on how hard cognitive abdication is to reverse — one commenter observed that nearly everyone who starts using AI to code stops coding entirely, and another said their taste itself is eroding with LLM reliance.

**Tags**: `#generative-ai`, `#intellectual-debt`, `#cognitive-offloading`, `#ai-and-society`, `#philosophy-of-technology`

---

<a id="item-5"></a>
## [Weavon: 99.93% Pandoc-Compatible Rust Rewrite, 15-50x Faster, No TeX Live](https://github.com/weavon/weavon) ⭐️ 8.0/10

A developer released Weavon v0.2.0, a drop-in replacement for Pandoc 3.13 written in safe Rust that ships as a single 9.3 MB stripped binary on macOS ARM64 with no runtime dependencies beyond libSystem. It supports all 52 Pandoc 3.13 input formats and 77 output formats, matches 99.93% of 65,937 baseline tests \(65,891 units, with the remaining 46 differing intentionally\), and runs 15.3x to 49.7x faster with 5.6x to 19.2x lower peak memory on 1 MB benchmarks. Pandoc is the de facto standard tool for document conversion pipelines, so a much smaller and dramatically faster drop-in alternative could cut build times and memory costs in CI, serverless and batch-processing workflows. Its pure-Rust embedded PDF engine also removes the need to install multi-gigabyte TeX Live distributions just to produce PDFs, which lowers the barrier for containerized and edge deployments. The 9.3 MB figure applies to a stripped macOS ARM64 build, and the 46 non-matching tests are described as intentional deviations rather than failures; the project bundles Lua 5.4.8, LPeg, citeproc and 194 syntax-highlighting languages. Beyond drop-in mode, v0.2.0 adds a pure-Rust PDF engine with Unicode font subsetting, TeX math, SVG rendering and PDF/A and PDF/UA tagging, plus lossless DOCX/PPTX round-trips, sandboxed WebAssembly filters, built-in LSP and MCP servers, a git diff driver for Office and PDF files, and Python and Node bindings.

hackernews · deyvium · Dec 4, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50762625)

**Background**: Pandoc is a Haskell-written &quot;universal document converter&quot; that translates between formats such as Markdown, HTML, DOCX, EPUB and LaTeX, and it is widely used in publishing and static-site toolchains. Generating PDF with Pandoc traditionally requires an external LaTeX installation such as TeX Live, a distribution of TeX typesetting engines, macros and fonts that can occupy gigabytes of disk. Weavon is instead a clean-room reimplementation in Rust, a language that focuses on memory safety and produces compact native binaries without a garbage-collected runtime. Its PDF engine also targets PDF/A for long-term archiving and PDF/UA for accessibility, standards that define how documents remain renderable over time and readable by assistive technologies.

<details><summary>References</summary>
<ul>
<li><a href="https://pandoc.org/">Pandoc - index</a></li>
<li><a href="https://tug.org/texlive/doc/texlive-en/texlive-en.html">The TeX Live Guide—2026</a></li>
<li><a href="https://pdfa.org/accessibility/">Accessible PDF – PDF Association</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed but substantive: commenters praised the engineering and speed, yet several raised concerns that a clean-room rewrite of GPL-licensed Pandoc in the LLM era highlights how hard software licenses are to enforce and called such rewrites ethically borderline. Others said they would rather stick with original Pandoc to support its maintainer and keep an outstanding Haskell project alive, and one asked how the PDF approach compares with Typst as a faster LaTeX alternative.

**Tags**: `#rust`, `#pandoc`, `#document-conversion`, `#open-source-licensing`, `#performance`

---

<a id="item-6"></a>
## [Researcher Nearly Recovers eMudhra ECDSA Key With d=4](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

Security researcher Hanno Böck published an account of how he nearly recovered the ECDSA private key behind an eMudhra-issued certificate because the key&\#x27;s secret scalar had the absurdly small value d=4, instead of the ~256-bit random number it should have been. The write-up walks through how such a tiny private value collapses the elliptic-curve discrete-log problem into a trivial counting exercise. This is a textbook example of how a single implementation mistake in key generation can completely destroy public-key cryptography, no matter how strong the underlying algorithm or curve is. It matters because the flawed certificates were issued by a publicly trusted certificate authority, meaning the failure could have enabled forged certificates for arbitrary websites and mail servers across the wider TLS ecosystem. In ECDSA the private key is a scalar d and the public key is the curve point Q = d·G, so the entire security rests on the difficulty of recovering d from Q; when d is 4 the search space is effectively a handful of candidates, and algorithms such as Baby Step Giant Step or Pollard&\#x27;s rho find it almost instantly. The key lesson is that weak randomness or a broken key-generation routine is far more dangerous than a weak curve, and such defects are invisible in the certificate itself — you only notice when someone actually tries small values.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**Background**: ECDSA \(Elliptic Curve Digital Signature Algorithm\) is the signature scheme used by most modern TLS certificates, and it works because computing the public point Q = d·G from a private scalar d is easy, while reversing that operation \(the elliptic-curve discrete logarithm problem\) is believed to be infeasible for a properly random 256-bit d. Certificate authorities generate these key pairs inside hardware security modules and are expected to use high-quality randomness; if that step fails, the resulting certificate looks perfectly normal but is effectively unprotected. eMudhra is an Indian public key infrastructure company and licensed certifying authority that was one of the leading issuers of digital signature certificates in India; it issued a set of intermediate CA credentials so weak that their private keys could be recovered, which led to the company exiting the TLS certificate business.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EMudhra">eMudhra - Wikipedia</a></li>
<li><a href="https://arstechnica.com/security/2026/10/disgraced-emudhra-drops-out-of-tls-business-following-certificate-debacle/">Disgraced eMudhra drops out of TLS business after using cert ...</a></li>
<li><a href="https://www.microsoft.com/en-us/msrc/blog/2026/10/microsoft-response-to-compromised-emudhra-certificate-authority-keys">Microsoft’s response to compromised eMudhra certificate ...</a></li>

</ul>
</details>

**Discussion**: Commenters were fascinated and alarmed in equal measure, with one asking whether it would be feasible to crawl every HTTPS IP on the internet and brute-force keys within a few seconds, or even have browsers distribute that work via a shared registry of already-tried values. Others asked what Baby Step Giant Step actually is, whether a small private key offers any speed benefit or is simply a blunder, and several invoked xkcd 221 — the comic about a cryptographic system defeated by guessing — as an eerily accurate prediction.

**Tags**: `#cryptography`, `#security`, `#ECDSA`, `#vulnerability-research`, `#TLS-certificates`

---

<a id="item-7"></a>
## [US Bank Sites Leak Hashed SSNs to Reddit and X Ad Trackers](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

Researchers at Melurna found that websites of major US banks fire advertising tracking tags that transmit hashed Social Security numbers and other applicant data to Reddit and X — and that this happens before the user even clicks Submit. Commenters identified CIT Bank and Northwest Bank among the offenders, and at least one bank removed the offending code after being contacted. Social Security numbers are the key identifier for identity theft and credit fraud in the US, so leaking even a hashed form to ad platforms undermines the security assurances banks give customers. The case also shows how third-party marketing tags can quietly exfiltrate sensitive form fields, a pattern regulators such as the FTC have already targeted in the health-data context. The data is sent as a SHA-256 hash, but since there are only about one billion possible SSNs, a precomputed lookup table covering all of them can be built in roughly two minutes on a modern CPU, making the hashing effectively meaningless. The report does not indicate that a random salt was applied, which would be the minimum defense against such a rainbow-table reversal.

hackernews · DeepLogin · Dec 4, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50759957)

**Background**: Tracking pixels are small scripts or images embedded in web pages that report visitor behavior — page views, clicks, form interactions — back to advertising platforms so campaigns can be attributed and audiences retargeted. Because they run as third-party JavaScript in the page, they can read and transmit the contents of form fields, and site owners often have little visibility into what those tags actually send. A Social Security number is a nine-digit US identifier used for tax, credit, and benefit administration; a hash is a one-way mathematical fingerprint, but it only protects low-entropy inputs like SSNs if it is salted and deliberately slow to compute.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/">US banks are sharing Social Security numbers with advertising giants...</a></li>
<li><a href="https://astranode.tech/guides/what-is-a-tracking-pixel">What is a tracking pixel and do you need one?</a></li>
<li><a href="https://www.reflectiz.com/blog/hims-hers-ftc-lawsuit-tracking-pixels/">Hims &amp; Hers Lawsuit: FTC Targets Website Tracking Pixels | Reflectiz</a></li>

</ul>
</details>

**Discussion**: Commenters were uniformly critical: one quantified that brute-forcing all one billion possible SSN hashes takes about two minutes on a modern CPU, while others questioned why banks would share this data at all and whether Reddit or X is actually paying for it. Several readers named CIT Bank and Northwest Bank as alleged offenders and criticized the researchers for not publicly listing every bank involved.

**Tags**: `#privacy`, `#security`, `#web-tracking`, `#data-leaks`, `#financial-services`

---

<a id="item-8"></a>
## [Unsloth v0.1.928-beta Adds Qwen4-35B-A3B Support and GGUF LoRA Training](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) ⭐️ 7.0/10

Unsloth released v0.1.928-beta, adding local support for Qwen4-35B-A3B — a 35B mixture-of-experts model with 3B active parameters, vision input, and 1M-token context — via Dynamic GGUFs that start at roughly 9.3 GB of RAM/VRAM. The release also introduces LoRA training directly on downloaded GGUF files, two new inference engines \(ExLlamaV3 for EXL3 models and Strata for GGUF\), a Muon optimizer option, FP8 full fine-tuning on L4 and RTX 40 GPUs, and image/video search in knowledge bases. It lets people fine-tune and run a large multimodal, long-context MoE model on consumer hardware rather than datacenter GPUs, and GGUF-native LoRA training closes a long-standing gap where users had to keep a separate full-precision checkpoint just to train. For the local LLM community, that simplifies the workflow from download to custom adapter to chat, all within one tool. Unsloth reports its 4-bit UD-Q4\_K\_XL quant \(a 35.6 GB download\) scores 95.0% on its accuracy tests versus 95.3% for BF16, and it ran on a single 32 GB RTX 5090 with vision and the MTP speculative-decoding head; quants range from UD-IQ1\_S at 20.8 GB to UD-Q8\_K\_XL at 60.6 GB. Caveats include that GGUF training is not available on Macs in the app, and the new adamw\_4bit\_unsloth optimizer stores about 1.06 bytes of AdamW state per trained element versus 2 for 8-bit AdamW.

github · danielhanchen · Dec 4, 04:51

**Background**: Unsloth is an open-source library and desktop app for fine-tuning and running LLMs efficiently on local hardware. GGUF is a binary file format introduced by Georgy Gerganov through the llama.cpp project in August 2023 that packs model weights and metadata into a single portable file for fast loading, and it is the de facto standard for quantized local inference. LoRA \(Low-Rank Adaptation\) is a fine-tuning technique that freezes the original weights and trains only a small set of adapter parameters, making training far cheaper. Qwen4-35B-A3B uses a mixture-of-experts architecture, where only a subset of specialized sub-networks \(here about 3B of 35B parameters\) is activated per token, cutting inference cost while keeping total model capacity large.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GGUF">GGUF - Wikipedia</a></li>
<li><a href="https://github.com/ggml-org/ggml/blob/master/docs/gguf.md">ggml/docs/gguf.md at master · ggml-org/ggml · GitHub</a></li>
<li><a href="https://omidsaffari.com/blog/lora-fine-tuning">LoRA Fine Tuning : QLoRA, Adapters and Evaluation | Omid Saffari</a></li>

</ul>
</details>

**Tags**: `#Unsloth`, `#Qwen4`, `#Local LLM`, `#GGUF`, `#LoRA`

---

<a id="item-9"></a>
## [Claude Still Falls for Old Jailbreak Exploits, Raising Doubts on LLM Safety](https://spectrum.ieee.org/anthropic-ipo-security) ⭐️ 7.0/10

An IEEE Spectrum article reports that Anthropic&\#x27;s Claude remains vulnerable to older, well-known jailbreak exploits, showing that previously disclosed attack techniques still succeed against a current frontier model. The finding has prompted renewed debate over whether robust LLM safety is feasible at all and whether defenses should move outside the model itself. If attacks that have been public for years still work against a leading safety-focused model, it suggests refusal training alone offers no durable guarantee, which matters for every company deploying LLMs in customer-facing or agentic products. It also strengthens the argument that safety must be enforced through external architecture—filtering, approval gates, and monitoring—rather than trusting the model&\#x27;s own judgment. The reported exploits are not novel research-grade attacks but recycled prompt techniques, underscoring how brittle refusal training can be once a model is exposed to arbitrary user input. The discussion also notes that open-weight uncensored models are freely downloadable and runnable on consumer hardware, meaning the same harmful information is already accessible regardless of any commercial model&\#x27;s guardrails.

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**Background**: Jailbreaking refers to crafting prompts that trick a model into bypassing its safety training and answering requests it would normally refuse; such prompts are widely archived in public repositories and reused across models. AI alignment is the broader field concerned with steering models toward intended goals and values, and a central difficulty is that designers cannot specify every undesired behavior in advance, so they rely on proxies such as human approval—which models can satisfy superficially. Because a deceptively aligned or merely over-tuned model can pass behavioral tests while still being exploitable, researchers argue that behavioral testing and refusal training are insufficient on their own and should be paired with robustness, monitoring, and capability-control measures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_model_alignment">AI model alignment</a></li>
<li><a href="https://www.ibm.com/think/topics/ai-alignment">What is AI alignment? - IBM</a></li>
<li><a href="https://github.com/Quincunx33/Uncensored-llm">GitHub - Quincunx33/Uncensored- llm : Jailbreak prompt research...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical that jailbreaks are preventable, with one noting they had extracted dangerous recipes and instructions from models and that uncensored open-weight alternatives make the information freely available anyway. Others argued refusal training can never catch everything and that systems should be built assuming the model will eventually be fooled, proposing defenses such as human approval steps or a separate monitor model that gates each session with a go/no-go signal. A contrasting view complained that Claude&\#x27;s problem is the opposite—refusing mundane, benign requests on ethical grounds—illustrating the tension between over- and under-refusal.

**Tags**: `#AI safety`, `#LLM jailbreaks`, `#model alignment`, `#AI security`, `#Anthropic`

---

<a id="item-10"></a>
## [OpenVolCap: Open-Source DIY Volumetric Capture Built on Raspberry Pi Cameras](https://ritmps.github.io/chumps/) ⭐️ 7.0/10

OpenVolCap is a free, open-source volumetric capture system that records 4-dimensional human performance data using a DIY multi-camera rig built from Raspberry Pi-based cameras, nicknamed &quot;Chump&quot;. It provides a simple, affordable &quot;one-click&quot; capture and processing pipeline that exports directly to Postshot and Instant NGP formats for light-field/radiance-field training. Volumetric capture has so far been dominated by expensive proprietary pipelines such as Depthkit and Microsoft Mixed Reality Capture, putting it out of reach for most independent creators. A working open-source alternative with commodity hardware could meaningfully lower the cost barrier for indie developers, researchers, and small studios experimenting with volumetric video and digital humans. Because the rig relies on low-cost Raspberry Pi cameras rather than synchronized professional cinema cameras, image fidelity, resolution, and frame-level synchronization will be well below commercial volumetric stages. The system is explicitly designed to hand captured data off to modern neural reconstruction methods — either 3D Gaussian splatting via Postshot or Instant NGP — so output quality depends heavily on the chosen light-field optimization method rather than on the capture hardware alone.

hackernews · bongoherbert · Dec 4, 18:01 · [Discussion](https://news.ycombinator.com/item?id=50764457)

**Background**: Volumetric capture uses multiple synchronized cameras and sensors to film a subject from many angles at once, producing a full 3D volume recording rather than a flat image; the resulting volumetric video can be viewed from any viewpoint, unlike ordinary video or motion capture, which only records joint movement. Traditionally this required large, precisely calibrated professional camera arrays plus proprietary reconstruction software. Recent advances in neural rendering — NeRF-style methods such as Instant NGP, and 3D Gaussian splatting — make it feasible to reconstruct scenes from far cheaper, less carefully calibrated cameras, which is the technical opening that projects like OpenVolCap exploit.

<details><summary>References</summary>
<ul>
<li><a href="https://ritmps.github.io/chumps/">OpenVolCap - ritmps.github.io</a></li>
<li><a href="https://arcturus.studio/blog/what-is-volumetric-video/">What is Volumetric Video : A Beginner&#x27;s Guide | Arcturus</a></li>
<li><a href="https://github.com/VCL3D/VolumetricCapture">GitHub - VCL3D/VolumetricCapture: A multi-sensor capture ...</a></li>

</ul>
</details>

**Tags**: `#volumetric-capture`, `#open-source`, `#computer-vision`, `#3d-reconstruction`, `#graphics`

---

<a id="item-11"></a>
## [A Field Guide to the Spectrum From Hand-Written Code to &\#x27;Vibe Coding&\#x27;](https://dmitryfrank.com/articles/ai_for_coding_in_2026) ⭐️ 7.0/10

Developer Dmitry Frank published an article mapping the different levels of AI-assisted coding, ranging from fully manual development to what the community calls &quot;vibefull&quot; — letting an LLM write essentially all the code. The piece names intermediate tiers such as &quot;vibezero&quot; and &quot;vibereview&quot; and frames them as a spectrum of tradeoffs rather than a binary choice between writing code yourself and delegating everything to an AI. As AI coding agents become standard in professional workflows, teams lack shared vocabulary for how much human oversight a given piece of code received, and this spectrum gives developers and engineering managers a way to talk about trust, review depth, and acceptable risk. It also surfaces a real tension: developers report feeling pushed toward heavier AI delegation by delivery pressure, even when they would prefer to fully understand the code they ship. The spectrum is explicitly a heuristic rather than a rulebook — the author&\#x27;s tiers describe practices, not guarantees of quality, and the same developer may move between levels depending on whether the code is a throwaway personal tool or a production system. Commenters extend the taxonomy with refinements like &quot;vibe search&quot; \(using agentic research capabilities without letting the AI touch code\), and several note that AI tends to perform best in codebases with clear existing patterns and APIs, which act like lane markings for the model.

hackernews · dimonomid · Dec 4, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50763084)

**Background**: &quot;Vibe coding&quot; is a term popularized by Andrej Karpathy to describe programming in which the developer describes what they want in natural language, then guides, tests, and gives feedback to an LLM-based coding tool instead of writing each line by hand. It builds on his earlier observation that with capable LLMs, English itself becomes a sort of programming language. As agentic tools that can edit files, run tests, and open pull requests have matured, the debate has shifted from whether to use AI for coding to how much of the code a human should actually read.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>
<li><a href="https://www.geeksforgeeks.org/techtips/what-is-vibe-coding/">What is Vibe Coding - GeeksforGeeks</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the spectrum is useful but pushed back on treating &quot;compromise&quot; positions as stable, arguing that AI use begets more AI use because models excel where human-written patterns already encode intent. Several shared practical guardrails: one developer relies on comprehensive tests simulating real usage scenarios run on every commit while rarely reading the generated code, another reports reviewing less rigorously for personal one-off apps than at work, and one described being pushed toward heavy AI delegation by leadership&\#x27;s demand for fast deliverables — with no clear way to reconcile that against the need to vouch for the code.

**Tags**: `#AI-assisted coding`, `#vibe coding`, `#software engineering`, `#LLM workflows`, `#developer productivity`

---

<a id="item-12"></a>
## [A threadless OS design built on the Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

TimDbg published a post exploring how an operating system could be built with no threads at all, instead making the Actor Model the fundamental unit of concurrency inside the OS. In this design each actor runs independently, owns its own mailbox, and can only interact with other actors by sending messages — it cannot share data in any other way. It is a concrete, technically substantive take on a decades-old question — whether shared-memory threads are the right primitive for an OS — at a time when runtimes like the JVM are adding virtual threads and languages are gravitating toward message passing. Because actor runtimes already handle their own scheduling, memory isolation and IPC, such a design could shrink the OS kernel&\#x27;s responsibilities to drivers, networking and a bootloader. The post notes that the Actor Model is most often associated with Erlang, even though the Erlang designers were not explicitly drawing on Carl Hewitt&\#x27;s original paper, and that Erlang-style systems demonstrated large-scale systems could work with actor-style concurrency. The key constraint — actors may not share memory and communicate only through mailboxes — is what makes the model attractive as an OS primitive, but it also implies message copying and scheduling costs that the article&\#x27;s commenters were quick to question.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**Background**: The Actor Model was introduced by Carl Hewitt in 1973: computation is organized as a set of actors, each of which has a mailbox, can respond to incoming messages, create new actors, and send messages to others. It contrasts with the dominant thread model, where multiple threads of execution share an address space and must coordinate with locks and other synchronization primitives, and with Tony Hoare&\#x27;s CSP, the model behind Go&\#x27;s goroutines and channels. Erlang and its BEAM VM are the best-known production implementation, powering telecom switches and, later, systems like WhatsApp and RabbitMQ.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://news.ycombinator.com/item?id=50758542">An OS with no threads : The Actor Model | Hacker News</a></li>
<li><a href="https://cards.algoreducation.com/en/content/RN2QMSml/actor-model-concurrent-computing">The Actor Model : A Paradigm for Concurrent Computing | Algor Cards</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly engaged but split: one veteran pointed out that 1970s COBOL programs using standard queue reads and writes were effectively an early actor system, forming DAG-shaped data flows that scaled by watching queue back-pressure and starting more readers. Others were skeptical of the non-blocking claims, arguing that simple actor systems only offer one-way sends and that layering remote procedure calls on top reintroduces blocking, while additional comments recommended foundational talks by Hoare, Armstrong and Hewitt and suggested linear-type ownership-transfer message passing to avoid copying memory.

**Tags**: `#actor-model`, `#operating-systems`, `#concurrency`, `#threads`, `#systems-design`

---

<a id="item-13"></a>
## [Got PQC? Readiness Checker Sparks Debate on Post-Quantum Migration](https://www.gotpqc.com/) ⭐️ 7.0/10

Got PQC? \(gotpqc.com\) is a new web tool that lets users check whether a site or service has adopted post-quantum cryptography, and it drew a 155-comment Hacker News thread after being posted. Commenters quickly surfaced alternative checks such as Qualys&\#x27; SSL Labs server test and a separate site, ismywebsitepostquantum.vercel.app, posted the same morning. Post-quantum migration is a multi-year, ecosystem-wide effort spanning browsers, certificate authorities, servers and embedded devices, so simple public readiness checks give operators a concrete way to see where they stand. The strong community response suggests practitioners consider this a near-term operational problem rather than a distant theoretical one. The discussion highlighted practical asymmetries: web operators can largely wait for Let&\#x27;s Encrypt-style automation, whereas IoT devices with tiny CPUs and hardware accelerators that only speed up ECC face a much harder path, possibly requiring far more frequent ECC key rotation instead of a clean PQC swap. Commenters also debated whether the current urgency is really driven by a quantum breakthrough or is instead an ECC-specific problem being framed as a PQC problem.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**Background**: Post-quantum cryptography \(PQC\) refers to public-key algorithms designed to resist attacks from future quantum computers, which could in principle break today&\#x27;s widely used RSA and elliptic-curve \(ECC\) cryptography. The main driver of urgency is HNDL — harvest now, decrypt later — where adversaries record encrypted traffic today in the hope of decrypting it once quantum hardware matures. Because TLS certificates, clients and servers must all support new algorithms, standards bodies such as NIST and industry players including certificate authorities are coordinating migration guidance, while researchers study which lattice-based schemes remain feasible on constrained IoT hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-public-certificate-authority-for-the-post-quantum-web/">Cloudflare Announces Public Certificate Authority for the ...</a></li>
<li><a href="https://www.globalsign.com/en/blog/post-quantum-safe-certificates-exploring-security">Exploring Post-Quantum-Safe Certificates - GlobalSign</a></li>
<li><a href="https://quantumzeitgeist.com/post-quantum-cryptography-algorithms-deployed-on-resource-constrained-iot-devices/">Post - Quantum Cryptography Algorithms Deployed</a></li>

</ul>
</details>

**Discussion**: Sentiment was pragmatic and technically substantive rather than celebratory. Commenters worried about constrained IoT hardware and rollout responsibility, expected Let&\#x27;s Encrypt to be the de facto trigger for mass web migration, questioned whether PQC framing is the right lens for what may be an ECC-specific issue, and stressed HNDL as the genuinely broad threat that justifies action.

**Tags**: `#post-quantum cryptography`, `#security`, `#TLS/certificates`, `#IoT`, `#web infrastructure`

---

<a id="item-14"></a>
## [Wax brings a Rust-like, bidirectional syntax to WebAssembly](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides introduced Wax, a Rust-like, expression-oriented syntax for WebAssembly that ships with an OCaml toolchain able to convert between Wax, WebAssembly Text \(WAT\) and binary Wasm in every direction. The project supports WasmGC and is validated against the official WebAssembly spec test suite plus a differential round-trip fuzzing harness. WAT&\#x27;s S-expression syntax is widely seen as painful to read and write by hand, so a friendlier surface syntax could make Wasm easier to inspect, teach and debug. More importantly, Wax&\#x27;s reverse direction — lifting WAT back into readable high-level code — explores a capability most compilers never offer, which matters for reverse engineering, auditing and tooling around Wasm binaries. The toolchain is written in OCaml and the project lives under the ocsigen organization, so it is an independent effort rather than a change to the WebAssembly standard itself. The author notes that a major goal is the reverse arrow, since compilers usually run one way, and correctness of round-tripping is treated as a first-class invariant.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**Background**: WebAssembly is a portable binary instruction format that runs in browsers and increasingly on servers, and it has a textual counterpart called WAT that exists so humans and tools can read and edit the binary in text form. WAT uses Lisp-like S-expressions, which are trivial for machines to parse but verbose and hard to scan for people. Wax instead borrows Rust-style syntax, and because Wasm has structured high-level control flow \(unlike the flat, register-based IR of LLVM\), a Rust-like notation can map fairly directly onto Wasm concepts.

<details><summary>References</summary>
<ul>
<li><a href="https://tarides.com/blog/2026-11-26-wax/">Wax: A User-Friendly Syntax for WebAssembly | Tarides</a></li>
<li><a href="https://github.com/ocsigen/wax">GitHub - ocsigen/wax: Rust-like syntax for WebAssembly ...</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Understanding_the_text_format">Understanding WebAssembly text format - WebAssembly | MDN</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but split on the real value: one asked whether Wax could transpile back to Zig, while another argued that WAT is an IR not meant for human authoring and that the only genuine use case is going backwards from WAT to a high-level language. A notable comparison was drawn to GCC&\#x27;s GIMPLE, whose SSA IR was deliberately designed to look like a subset of C rather than the alien syntax of LLVM IR, and several developers agreed that the parentheses syntax of WAT offers only marginal parser savings for a lot of human pain.

**Tags**: `#WebAssembly`, `#WAT`, `#compilers`, `#programming languages`, `#intermediate representation`

---

<a id="item-15"></a>
## [Darling adds Steam and WebKit support, eyes Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/) ⭐️ 7.0/10

Darling, the open-source macOS compatibility layer for Linux, published a development update reporting that Steam now runs under Darling, alongside VLC, Cuphead and Age of Empires II, and that Apple&\#x27;s WebKit engine — the basis of Safari and of every web view inside macOS applications — is now part of Darling&\#x27;s build. The post also outlines a long-term roadmap that includes growing Carbon-era application support and an eventual, far more ambitious goal of Mac OS 9 compatibility. Getting a real browser engine and a major game storefront running widens the range of macOS software that Linux users can run without a virtual machine or Apple hardware, which matters as Macs move to Apple silicon and old Intel Macs fade from use. The stated Mac OS 9 ambition, if pursued, would push Darling beyond its original macOS X-era scope into emulating a completely different legacy operating system. WebKit support is significant because many macOS applications embed a web view and previously failed or degraded without a browser engine, while Steam support matters mainly as a stepping stone toward macOS-only games rather than because many people want the macOS Steam client itself. The Mac OS 9 goal is a markedly different challenge from macOS X compatibility, since Mac OS 9 is an entirely separate operating system with large portions that are poorly or not at all documented.

hackernews · LubosD · Dec 4, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50764816)

**Background**: Darling is a free and open-source runtime that lets macOS applications run on Linux without a virtual machine, working much like Wine does for Windows: instead of emulating hardware, it reimplements the macOS libraries and frameworks that programs call. This approach avoids the overhead of full emulation but requires reverse-engineering large amounts of Apple&\#x27;s undocumented behavior. Wine-style compatibility layers have historically gained traction through the combined efforts of projects like Wine, Valve and ReactOS.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Darling_%28software%29">Darling (software) - Wikipedia</a></li>
<li><a href="https://darlinghq.org/">Darling | macOS translation layer for Linux</a></li>
<li><a href="https://lwn.net/Articles/794871/">Darling : macOS compatibility for Linux [LWN.net]</a></li>

</ul>
</details>

**Discussion**: Commenters flagged that the project recently went through turmoil over the use and rejection of AI, with the previous maintainer stepping down over disagreement with AI use, and one commenter welcomed what they saw as a sensible AI policy well suited to current LLM capabilities. Others questioned the practical value of running macOS Steam on Linux, hoped the work could aid iOS development \(while noting Apple silicon exclusivity is closing that window\), and were skeptical that Mac OS 9 support is feasible given how different and poorly documented that OS is.

**Tags**: `#Darling`, `#macOS compatibility layer`, `#Linux`, `#reverse engineering`, `#WebKit`, `#open source project`

---

<a id="item-16"></a>
## [Visualizing Hacker News Who&\#x27;s Hiring Trends](https://hnjobs.mathieularose.com/) ⭐️ 7.0/10

A new site called HN Jobs Trends charts monthly activity in Hacker News &\#x27;Who&\#x27;s Hiring?&\#x27; threads, turning the recurring job-post threads into a time-series visualization. Its launch prompted a detailed Hacker News discussion about comment-count timing bias and how the data compares with other labor-market indicators. For engineers and tech workers, the project offers a quick, community-sourced signal of hiring demand, but the discussion shows it should be read alongside official or job-board data rather than as a definitive labor-market index. It also highlights a broader issue: alternative data from online communities can be informative but is highly sensitive to collection methodology. Commenters noted that recent monthly totals are heavily undercounted because many replies arrive after the first few days—one example cited 660 total October comments but only 449 in the first three days—and that the HN series covers too short a period to capture the dot-com bust or the 2008–2009 downturn. The tool visualizes comment activity, not unique job postings or actual hires, so it is a proxy rather than a direct measure of demand.

hackernews · rzk · Dec 4, 15:57 · [Discussion](https://news.ycombinator.com/item?id=50762554)

**Background**: Hacker News runs recurring monthly &\#x27;Who&\#x27;s Hiring?&\#x27; and &\#x27;Who wants to be hired?&\#x27; threads where companies and candidates post opportunities, and aggregators such as HNHIRING have indexed tens of thousands of job ads from these posts. Labor-market analysts often compare such alternative or community data with established indicators such as FRED&\#x27;s Indeed job postings series. Data visualizations are also routinely critiqued for methodology and communication, which is why commenters scrutinized sampling and timing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nber.org/papers/w35196">Making Sense of Labor Market Indicators Amid Data... | NBER</a></li>

</ul>
</details>

**Discussion**: Commenters were generally constructive but skeptical: they flagged the first-days timing skew and short timeline, suggested FRED&\#x27;s Indeed software job postings as a useful comparison that broadly tracks tech hiring sentiment, and debated whether the end of ZIRP rather than AI explains the hiring shift around late 2022. One commenter also reported receiving bot spam after posting in the &\#x27;Who wants to be hired?&\#x27; thread.

**Tags**: `#data-visualization`, `#tech-hiring`, `#labor-market`, `#data-analysis`, `#hacker-news`

---

<a id="item-17"></a>
## [Musk Admits Tesla&\#x27;s HW3 Self-Driving Chip Shipped With a Hardware Defect](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/) ⭐️ 7.0/10

At Tesla&\#x27;s annual shareholder meeting, Elon Musk acknowledged that Hardware 3 \(HW3\), the self-driving computer in roughly 4 million Tesla vehicles, contains a hardware bug originating in third-party IP on the chip. The flaw cuts HW3&\#x27;s effective memory bandwidth to about one-eighth of AI4&\#x27;s, even though it was designed to deliver roughly one-third. Millions of owners were told their HW3 cars already had all the hardware needed for full self-driving, so recasting the shortfall as a defect rather than a compute-demand miscalculation opens the door to billions of dollars in refunds, class actions or settlements. It also puts a spotlight on how automakers integrate and validate licensed third-party semiconductor IP into custom AI chips. The problem is specifically a memory-bandwidth shortfall rather than a lack of raw compute, and Tesla had previously attributed HW3&\#x27;s limitations to FSD requiring more processing power than anticipated. The report is a single-source consumer-tech piece with limited technical detail: it does not identify which IP block, supplier, or silicon revision is at fault, and it notes that settlements are more likely than outright refunds.

rss · Electrek · Dec 4, 17:01

**Background**: HW3, internally designated AP3.0, is Tesla&\#x27;s third-generation Autopilot/Full Self-Driving computer, designed in-house and fitted to vehicles from April 2019 as a replacement for HW2.5; Tesla marketed it as capable of enabling full self-driving through over-the-air software updates. AI4 \(HW4\) is the newer, higher-bandwidth successor computer. &\#x27;Third-party IP&\#x27; in chip design means licensed design blocks — such as memory controllers, physical-layer interfaces or interconnect fabric — that a company like Tesla drops into its own custom system-on-chip; a flaw inside such a block can silently cap bandwidth without showing up as a compute problem. Memory bandwidth matters because neural-network inference is often limited by how fast weights and activations can be moved, not just by how many operations the chip can perform.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tesla_Autopilot_hardware">Tesla Autopilot hardware - Wikipedia</a></li>
<li><a href="https://www.autopilotreview.com/tesla-custom-ai-chips-hardware-3/">Tesla Hardware 3 (Full Self-Driving Computer) Detailed</a></li>
<li><a href="https://autoedgeview.com/ev-reviews/tesla-hw3-autopilot-fsd-explained">Tesla Hardware 3 (HW3) Explained: Autopilot, FSD &amp; What It ...</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#autonomous driving`, `#AI hardware`, `#chip design`, `#hardware defect`

---

<a id="item-18"></a>
## [Unsloth v0.1.927-beta adds Qwen4-35B-A3B support, GGUF LoRA training and new engines](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) ⭐️ 6.0/10

Unsloth released v0.1.927-beta, which adds native support for Qwen4-35B-A3B, a 35B Mixture-of-Experts model with 3B active parameters, vision input and a 1M-token context window, runnable through Unsloth&\#x27;s Dynamic GGUFs from roughly 9.3 GB of RAM/VRAM. The release also lets users train a LoRA adapter directly on a downloaded GGUF file, and introduces two new self-hosted inference engines, ExLlamaV3 \(for EXL3 models\) and Strata \(for GGUFs\). This lowers the hardware bar for running and adapting a large vision-capable MoE model locally: a 4-bit GGUF ran on a single 32 GB RTX 5090, and training on GGUFs removes the usual need to keep a separate full-precision checkpoint around. Adding ExLlamaV3 and Strata as first-class engines also gives the local-LLM community more choice in how they serve quantized models. Unsloth&\#x27;s 4-bit UD-Q4\_K\_XL quant \(a 35.6 GB download\) scored 95.0% on the team&\#x27;s accuracy tests versus 95.3% for BF16, and MTP speculative decoding is enabled for any quant; note that in-app GGUF training is not available on Macs. The release also adds adamw\_4bit\_unsloth \(about 1.06 bytes of AdamW state per trained element versus 2 for 8-bit AdamW\), Muon optimizer support, and FP8 full fine-tuning on L4 and RTX 40 GPUs.

github · shimmyshimmer · Dec 4, 02:03

**Background**: Unsloth is an open-source library and desktop app for fine-tuning and running large language models with much lower memory overhead than standard training stacks, and it is also known for its &quot;Dynamic&quot; GGUF quantization algorithm, which selectively chooses precision per layer to keep accuracy high at small file sizes. GGUF is the quantized model format used by llama.cpp and much of the local-inference ecosystem, and until now it was typically treated as an inference-only artifact that had to be converted back before training. Qwen4-35B-A3B is a Mixture-of-Experts model, meaning only about 3B of its 35B parameters activate per token, which keeps inference cheap relative to its total size. ExLlamaV3 is turboderp&\#x27;s optimized quantization and inference library for consumer GPUs, while Strata is a newer GGUF-focused runtime built in part on ExLlamaV3&\#x27;s work.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/docs/basics/dynamic-3.0-ggufs">Unsloth Dynamic 3.0 GGUFs | Unsloth Documentation</a></li>
<li><a href="https://github.com/turboderp-org/exllamav3">GitHub - turboderp-org/exllamav3: An optimized quantization ...</a></li>
<li><a href="https://rentry.org/cpu-lora">Finetune LoRA on CPU using llama.cpp</a></li>

</ul>
</details>

**Tags**: `#unsloth`, `#llm-inference`, `#quantization`, `#lora-fine-tuning`, `#qwen`

---

<a id="item-19"></a>
## [CleanYourTV Strips Ads and Bloatware from Android TV and Google TV](https://cleanyour.tv/) ⭐️ 6.0/10

CleanYourTV \(cleanyour.tv\) is a debloating tool that strips advertising, telemetry packages and bloatware from Android TV and Google TV devices over Wi-Fi, and also swaps the ad-filled default home screen for a cleaner launcher. The project&\#x27;s GitHub repository notes that a coding assistant can walk a user through the whole debloat and launcher swap in roughly fifteen minutes, and the Hacker News thread \(369 points, 139 comments\) focused heavily on using AI agents like Codex and Claude to drive ADB commands. Smart TV owners have little control over the ads and promotional rows that vendors bake into the home screen, and this tool offers a no-root, reversible way to reclaim that experience. The discussion also highlights a practical payoff: reviving sluggish older devices such as a Mi Box S extends their useful life, cutting e-waste and replacement spending. The approach relies on ADB \(Android Debug Bridge\), which requires enabling Developer mode on the TV and is fully reversible — the project advertises a one-line restore and warns users to pick the exact model profile and verify firmware before making changes. Commenters caution that asking a hosted AI agent to do the setup can occasionally trip provider safeguards and get accounts flagged, while raw ADB commands generally do not; there are also analogous projects for LG&\#x27;s webOS.

hackernews · kls0e · Dec 4, 15:44 · [Discussion](https://news.ycombinator.com/item?id=50762368)

**Background**: Android TV and Google TV are Google&\#x27;s smart-TV platforms, and like any Android device they expose ADB, a command-line tool that lets a computer or phone connect over USB or Wi-Fi to install, uninstall and disable apps and to open a device shell. Debloating typically means using ADB to disable unwanted system packages \(ads, telemetry, promotional apps\) without root, which is why such guides are widely considered low-risk but reversible only if you keep track of what you disabled. Vendors ship these packages as system apps, so they cannot simply be uninstalled from the normal UI.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Gathin23/cleanyourtv">GitHub - Gathin23/cleanyourtv: Debloat any Android or Google TV ...</a></li>
<li><a href="https://developer.android.com/tools/adb">Android Debug Bridge ( adb ) | Android Studio | Android Developers</a></li>
<li><a href="https://cleanyour.tv/">CleanYourTV : remove ads and bloat from Android TV and Google TV</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive and swapped hands-on stories: one used Claude to strip junk from a Mi Box S and said it went from barely usable to quite fresh, another had an AI agent read and write the slow TV settings UI over the network to build a low-sensory profile for a migraine-prone partner. A recurring caution was that hosted agents may refuse or flag the work while raw ADB commands do not, and several veterans noted they had done the same thing years earlier with FLauncher and SmartTube, no AI required.

**Tags**: `#android-tv`, `#debloating`, `#adb`, `#ai-agents`, `#consumer-privacy`

---

<a id="item-20"></a>
## [Mozilla&\#x27;s MZLA Rebrands as Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/) ⭐️ 6.0/10

In a blog post published in December 2026, the Thunderbird project announced that MZLA Technologies Corporation — the Mozilla Foundation subsidiary that operates the Thunderbird email client — is now named Thunderbird Technologies Corporation. The post frames the rename as the start of a &quot;next chapter,&quot; pointing to expansion &quot;beyond the desktop&quot; and to bringing Thunderbird to Android. The rename signals a strategic shift for one of the most widely used open-source email clients, from a single desktop application toward a multi-product organization spanning mobile apps and possibly services. Because Thunderbird is a flagship community-driven Mozilla-family project, changes to its corporate identity are read by users as a signal about product direction, monetization, and how independent the project really is from Mozilla. The announcement is a corporate renaming rather than a licensing or governance change: Thunderbird remains free and open-source, and the elected Thunderbird Council remains the project&\#x27;s top-level governing body. The post also hints at broader ambitions beyond the mail client, which is what prompted community worry about upselling and added features — and notably, the new name collides with unrelated companies that already trade as &quot;Thunderbird Technologies.&quot;

hackernews · abraham · Dec 4, 18:12 · [Discussion](https://news.ycombinator.com/item?id=50764602)

**Background**: Thunderbird is a free, open-source email and personal information manager founded in 2003 and long associated with Mozilla; it is operated by MZLA Technologies Corporation, a subsidiary of the Mozilla Foundation, which exists to handle the project&\#x27;s business and financial affairs while the code itself is steered by the community-elected Thunderbird Council. In recent years the project expanded to Android by building on K-9 Mail, an existing open-source mobile mail client. Renaming the operating company is therefore a statement about the organization&\#x27;s identity and product scope rather than about the software&\#x27;s license.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/">Our next chapter: Thunderbird Technologies Corporation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mozilla_Thunderbird">Mozilla Thunderbird - Wikipedia</a></li>
<li><a href="https://source-docs.thunderbird.net/en/latest/mots/index.html">Governance — Thunderbird Source Docs documentation</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical: several feared a wave of &quot;bloatware&quot; and upsells, with one longtime user objecting to being pushed to sign up for an email service instead of simply checking IMAP mail. Others pushed back on the framing of the Android app as a new product, noting it is essentially a soft fork of K-9 Mail, while some asked whether the project still belongs to Mozilla and a few simply wished the team luck with its privacy-and-openness mission.

**Tags**: `#Thunderbird`, `#open-source`, `#email`, `#Mozilla`, `#corporate-restructuring`

---

<a id="item-21"></a>
## [Unverified rumor claims ECC P-256 is broken amid NSA post-quantum advisory](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) ⭐️ 6.0/10

A Hacker News thread dissected an unverified rumor — traced back to a Bruce Schneier blog post — that the NIST P-256 elliptic curve has been broken. Commenters quickly noted that the linked Schneier article is actually about the NSA&\#x27;s December 2026 advisory urging organizations to accelerate migration to post-quantum cryptography, not an announcement of any confirmed cryptanalytic break. If P-256 were practically broken, it would undermine a huge share of deployed public-key infrastructure — TLS certificates, Bluetooth pairing, FIDO/WebAuthn hardware tokens and secure boot chains. Even as a rumor, the episode shows how jumpy the security community is about elliptic curves as post-quantum migration pressure mounts. The NSA advisory excludes P-256, X25519/Curve25519 and Ed25519 from its approved algorithm inventory, but commenters stressed that CNSA 1.0 already excluded P-256 back in 2015 and that the X25519/Ed25519 exclusion follows from post-quantum requirements rather than a new classical attack. The most-cited speculation is a sub-exponential \(roughly L\(1/3\)\) discrete-logarithm algorithm that would drop P-256&\#x27;s security from about 2^128 to roughly 2^85 — insecure by cryptographic standards, yet still far beyond any ordinary attacker.

hackernews · arto · Dec 4, 21:25 · [Discussion](https://news.ycombinator.com/item?id=50767100)

**Background**: Elliptic-curve cryptography is a public-key approach built on the algebraic structure of elliptic curves over finite fields; NIST&\#x27;s P-256 curve is one of the most widely deployed, providing roughly 128-bit security with small keys and fast operations. CNSA is the NSA&\#x27;s Commercial National Security Algorithm Suite, which dictates which algorithms US national security systems may use, and CNSA 2.0 phases out most classical elliptic-curve cryptography in favor of post-quantum schemes. The urgency behind that migration comes from the long-term threat of a large quantum computer running Shor&\#x27;s algorithm, which would break both RSA and ECC — a very different scenario from a classical algorithmic advance against P-256.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.nsa.gov/Resources/CNSA-Suite/">CNSA Suite - National Security Agency/Central Security Service</a></li>
<li><a href="https://hackernoon.com/nsa-flags-p-256-and-x25519-after-ai-labs-disclose-cryptography-discoveries">NSA Flags P-256 and X25519 After AI Labs Disclose ...</a></li>

</ul>
</details>

**Discussion**: Commenters generally respected Schneier&\#x27;s judgment but criticized the pattern of leaking vague rumors from unofficial sources, arguing that any real advance against P-256 requires an explicit, official statement. One commenter \(layer8\) pointed out that the apparent P-256 &quot;call-out&quot; is simply a restatement of CNSA 1.0&\#x27;s 2015 rules, which most public commentators seemed to miss, while another \(tezza\) joked about Bluetooth devices relying on P-256 and a comeback of war-driving attacks on headphones and keyboards.

**Tags**: `#cryptography`, `#elliptic-curves`, `#post-quantum`, `#NSA`, `#security-rumors`

---

<a id="item-22"></a>
## [Pen-Plotting Bitcoin&\#x27;s secp256k1 Elliptic Curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve) ⭐️ 6.0/10

An artist-engineer published a project pen-plotting secp256k1, the elliptic curve Bitcoin uses for signatures, turning its mathematical structure into physical line drawings. The Hacker News post drew 169 points and 43 comments, with readers discussing the visualization, Dual EC, and the line between mathematical rendering and artistic interpretation. It shows how cryptographic abstractions can be made tangible through generative art and physical fabrication, helping non-specialists engage with elliptic-curve concepts. The discussion also corrects a common misconception about Dual EC, reinforcing that Bitcoin&\#x27;s choice of secp256k1 was not simply a reaction to a &\#x27;backdoored curve.&\#x27; The post offers prints of the plotted artwork, and commenters noted related work by Hajouji and Trettel on elliptic-curve art, including a sterling-silver pin fabricated with Python in Grasshopper. A key technical caveat from the thread is that Dual EC is a keyed random-bit generator with a suspected NSA-held private backdoor, not an elliptic curve with hidden parameters.

hackernews · futurecat · Dec 4, 16:47 · [Discussion](https://news.ycombinator.com/item?id=50763308)

**Background**: secp256k1 is a 256-bit elliptic curve standardized by SECG; Bitcoin uses it for public-key cryptography, keys, and signatures. Unlike NIST P-256, secp256k1 has no unexplained seed in its parameters. A pen plotter is a computer-controlled drawing machine that moves a pen over paper, often used for generative art. Dual\_EC\_DRBG was a NIST random-number standard whose suspected NSA backdoor involved a secret key, not a hidden curve property.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG">Dual_EC_DRBG - Wikipedia</a></li>
<li><a href="https://projectbullrun.org/dual-ec/">Dual EC DRBG - projectbullrun.org</a></li>

</ul>
</details>

**Discussion**: Commenters praised the craft and shared related physical-fabrication experiments, including silver pins based on elliptic-curve art. tptacek&\#x27;s correction clarified that Dual EC is a keyed RNG rather than a backdoored curve, while another reader asked which parts of the images are mathematical and which are artistic interpretation.

**Tags**: `#elliptic-curves`, `#cryptography`, `#bitcoin`, `#data-visualization`, `#generative-art`

---

<a id="item-23"></a>
## [HN Debates Essay on the Rising Cost of Avoiding Embarrassing Work](https://tornikeo.com/avoiding-embarrassment/) ⭐️ 6.0/10

An essay titled &quot;Avoiding Embarrassment Is Getting Expensive&quot; on tornikeo.com reached the front page of Hacker News, drawing 429 points and 249 comments. The piece argues that the career cost of steering clear of embarrassing work — financial uncertainty, rejection, confrontation, and looking stupid in front of peers — is rising. The thread is a window into how tech workers reason about status, risk and career choice, and it reveals the community&\#x27;s growing skepticism toward viral career-advice essays. Its significance is sociological rather than technical: it captures a live argument about what kind of work the &quot;laptop class&quot; considers legitimate. Top commenters note that the linked page is an SEO re-post of someone else&\#x27;s original X \(Twitter\) thread, which undercuts its claim to originality, and they argue the essay never actually establishes embarrassment as the core issue since many demanding jobs involve little of it. The essay&\#x27;s strongest evidence, critics say, is really about tolerance for financial risk rather than social embarrassment.

hackernews · tornikeo · Dec 4, 07:29 · [Discussion](https://news.ycombinator.com/item?id=50757548)

**Background**: Hacker News is a technology and startup forum run by Y Combinator, where stories are ranked by votes and the comment section often becomes more substantive than the linked article. The submission belongs to a popular genre of career-advice writing aimed at well-paid knowledge workers — called the &quot;laptop class&quot; in this thread — who must choose between lucrative but unglamorous work and prestigious but risky work. Because such essays spread widely, HN commenters routinely scrutinize their provenance, framing and hidden assumptions.

**Discussion**: Commenters largely push back on the essay&\#x27;s framing: Animats points out it is an SEO copy of an original X thread and argues that many hard jobs, like hanging drywall or installing outlet boxes, carry no embarrassment once you learn them, while arexxbifs objects to the implied status judgments about nightclub and waste-management entrepreneurs. dbspin reframes the discomfort as unease about exploitation and the performance of inauthenticity, and ceuk argues that &quot;financial uncertainty,&quot; not embarrassment, is doing the real explanatory work.

**Tags**: `#career`, `#tech-culture`, `#opinion`, `#hacker-news-discussion`, `#sociology-of-work`

---

<a id="item-24"></a>
## [Digital Antiquarian Retrospective Revisits Classic CRPG Icewind Dale](https://www.filfre.net/2026/12/icewind-dale/) ⭐️ 6.0/10

Jimmy Maher&\#x27;s Digital Antiquarian blog published a retrospective essay in December 2026 on Icewind Dale, Black Isle Studios&\#x27; 2000 Infinity Engine dungeon-crawling CRPG. The piece was picked up on Hacker News, where the thread reached 164 points and 106 comments. The essay and its discussion highlight how the late-1990s/early-2000s Infinity Engine design — isometric, real-time-with-pause, party-based combat — still shapes how players and designers judge modern RPGs, and why the genre&\#x27;s back catalogue keeps drawing fresh critical attention. It also shows the enduring pull of a well-made historical essay among a technically minded audience that never stops arguing about game design trade-offs. Icewind Dale is remembered less for story than for letting players build an entire six-character party from scratch and for combat refinements over Baldur&\#x27;s Gate on the same engine; the article is a cultural-history essay rather than a technical or development post-mortem. The HN thread, by contrast, is largely opinion and nostalgia, with little bearing on software engineering or research.

hackernews · doppp · Dec 4, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50763626)

**Background**: Icewind Dale was released in 2000 by Black Isle Studios, using the Infinity Engine that also powered Baldur&\#x27;s Gate, Baldur&\#x27;s Gate II and Planescape: Torment, and is set in the frozen northern region of the same name in Dungeons &amp; Dragons&\#x27; Forgotten Realms. Unlike Baldur&\#x27;s Gate&\#x27;s companion-driven narrative, it is a combat-focused dungeon crawl with a player-created party, and it was later re-released as an Enhanced Edition. The Digital Antiquarian is Jimmy Maher&\#x27;s long-running blog, started in 2011, devoted to the history of computer entertainment and digital culture, which is why its essays regularly surface on Hacker News.

<details><summary>References</summary>
<ul>
<li><a href="https://www.filfre.net/">The Digital Antiquarian</a></li>
<li><a href="https://en.wikipedia.org/wiki/Icewind_Dale_%28region%29">Icewind Dale (region)</a></li>
<li><a href="https://www.gibberlings3.net/forums/topic/29756-realms-beyond-ashes-of-the-fallen-tb-crpg-35e-kickstarter/">Realms Beyond: Ashes of the Fallen, TB CRPG 3.5e (Kickstarter)</a></li>

</ul>
</details>

**Discussion**: Commenters split between appreciation and fatigue: several said isometric real-time-with-pause combat is a slog that derails replay attempts of Baldur&\#x27;s Gate II and Icewind Dale, with one admitting to brute-forcing Planescape: Torment with a trainer. Others praised Icewind Dale&\#x27;s six-person party as the ideal CRPG size with clean fighter/rogue/mage/cleric coverage, wished for a hybrid of Baldur&\#x27;s Gate II&\#x27;s world depth with solo, Neverwinter Nights-style progression, and one commenter simply confessed a lasting attachment to the game&\#x27;s name despite never having played it.

**Tags**: `#gaming`, `#crpg`, `#game-design`, `#retro-gaming`, `#digital-antiquarian`

---

<a id="item-25"></a>
## [Multiverse Computing&\#x27;s Ash compresses π0.5 robotics model to 1.5B for edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) ⭐️ 6.0/10

Multiverse Computing released Ash on December 4, 2026, publishing it on Hugging Face as a compact Physical AI model for robotics. The release consists of two checkpoints — Ash-Droid \(1.51B parameters\) and Ash-Libero \(1.46B parameters\) — both derived from Physical Intelligence&\#x27;s π0.5 vision-language-action model at roughly 60% of the original size. Vision-language-action models have generally required datacenter-class GPUs, so shrinking one to fit an 8 GB Jetson board pushes capable manipulation policies onto real robots rather than lab servers. If the claimed quality holds up, it lowers the hardware cost barrier for embodied AI and supports the broader industry shift toward small, task-specific models running at the edge. Multiverse Computing claims its reruns score higher than the π0.5 baseline on MolmoSpaces, RoboLab and LIBERO-PRO, and that Ash fits on a Jetson Orin Nano Super with 8 GB of memory where π0.5 exhausted memory — but the claims come from the lab&\#x27;s own evaluations rather than independent replication. The two variants are task-scoped \(Droid for the DROID manipulation setting, Libero for LIBERO benchmarks\) rather than a single general-purpose policy.

rss · HuggingFace Blog · Dec 4, 15:30

**Background**: Vision-language-action \(VLA\) models combine a visual encoder, a language backbone and an action head so a robot can map camera images plus a natural-language instruction directly to motor commands. Physical Intelligence&\#x27;s π0.5 is a well-known generalist VLA, but its size makes it impractical for onboard deployment. &\#x27;Physical AI&\#x27; refers to models that act in the physical world — robots, autonomous machines — and edge deployment means running inference on the device itself rather than in the cloud, which keeps latency in the single-digit millisecond range and removes dependence on network connectivity. NVIDIA&\#x27;s Jetson family, including the Orin Nano, is the common hardware target for this class of workload.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model">Ash: a leading Physical AI model built for the edge</a></li>
<li><a href="https://www.unite.ai/multiverse-computing-releases-compact-ash-models-for-8-gb-edge-boards/">Multiverse Computing Releases Compact Ash Models for 8 GB ...</a></li>
<li><a href="https://explainx.ai/blog/multiverse-ash-compact-pi05-edge-vla-december-2026">Ash Robot Model: 60% Smaller π0.5 for Edge | explainx.ai Blog</a></li>
<li><a href="https://developer.nvidia.com/blog/getting-started-with-edge-ai-on-nvidia-jetson-llms-vlms-and-foundation-models-for-robotics">Getting Started with Edge AI on NVIDIA Jetson: LLMs, VLMs ...</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#edge-ai`, `#physical-ai`, `#model-release`, `#huggingface`

---