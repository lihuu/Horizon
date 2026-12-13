---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 15 items, 10 important content pieces were selected

---

1. [OpenAI preprint claims abc conjecture proof with Lean formalization](#item-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](#item-2) ⭐️ 9.0/10
3. [GPU image matching uncovers reused figures across Alzheimer&\#x27;s papers](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 Ships Critical Security Fix for orjson Flaws](#item-4) ⭐️ 8.0/10
5. [TableTop-Beamer Brings Open-Source Projection Mapping to Tabletop Board Games](#item-5) ⭐️ 7.0/10
6. [Unsloth v0.1.934-beta brings faster Qwen4 GGUF training, Mac speedups and a live Monitor page](#item-6) ⭐️ 6.0/10
7. [Acorn Computers co-founder Chris Curry, whose BBC Micro seeded ARM, dies at 80](#item-7) ⭐️ 6.0/10
8. [Show HN: Hobbyist P2P &\#x27;Internet&\#x27; Project Sparks Decentralization Debate](#item-8) ⭐️ 6.0/10
9. [Interactive map shows where people live—and where they don’t](#item-9) ⭐️ 6.0/10
10. [Blog: QEMU Lacks Deterministic Time Control, Rewind Hypervisor Offers a Fix](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

An OpenAI math preprint dated December 11, 2026, posted on GitHub, claims a proof of the abc conjecture and is accompanied by machine-checked Lean formalizations plus related results such as the Extended Riemann Hypothesis. Commenters note that the full Lean development is roughly 100,000 lines \(about 27,000 for abc and 70,000 for Transcendence\), excluding mathlib. If the claims withstand scrutiny, a proof of the abc conjecture would resolve one of number theory&\#x27;s central open problems and imply many known results; the accompanying Lean formalizations also signal a potential shift toward AI-assisted, formally verified mathematics. The reported ERH proof and a separate RH proof within three weeks have intensified interest in what these tools can achieve. The Lean development is large but not self-contained: the roughly 100kloc figure excludes mathlib, and formal verification only guarantees that the proof terms check against the stated definitions and axioms, not that the informal claims have been peer-reviewed. Community notes also say the OpenAI ERH proof appears independent of Levent Alpöge&\#x27;s earlier GRH proof, while Alpöge pre-announced on December 7, 2026, that he and a colleague used Claude on related Lean problem statements but had not released results.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, proposed by Joseph Oesterlé and David Masser in 1985, concerns coprime positive integers a+b=c and says the product of the distinct prime divisors of abc \(the radical\) cannot usually be much smaller than c; a proof would imply many famous results, including Fermat&\#x27;s Last Theorem for sufficiently large exponents. Lean is a proof assistant and functional programming language based on dependent type theory, used to write formal proofs that a machine can check. The Extended Riemann Hypothesis generalizes the classical Riemann Hypothesis to Dedekind zeta functions of number fields; for the rational numbers it reduces to the classical RH.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>

</ul>
</details>

**Discussion**: Commenters are largely impressed by the breadth of the claimed results and by the connection between number theory and the Euclidean geometry of tensors, while noting that two apparently independent Riemann Hypothesis proofs appeared within three weeks. Some are skeptical of Levent Alpöge&\#x27;s December 7 pre-announcement and failure to release results, seeing it as sloppy and likely to spur competing labs.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Lean`, `#formal-verification`, `#Riemann-hypothesis`, `#AI-for-math`

---

<a id="item-2"></a>
## [MediaTek mt\_wifi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

A disclosure posted to the oss-security mailing list describes a cluster of vulnerabilities in MediaTek&\#x27;s proprietary mt\_wifi access-point driver, including WPA2/WPA3 authentication bypass, recovery of SAE session keys, and pre-authentication denial of service. The author published a detailed technical write-up titled &quot;SAEnguine&quot; alongside the mailing-list post, showing that an attacker can complete WPA2/WPA3 authentication for a device that never actually knows the passphrase. MediaTek Wi-Fi chips power a huge share of consumer routers, access points, and OpenWrt-compatible hardware, so a flaw in its closed-source driver can affect millions of networks that users cannot simply patch themselves. Because fixes must come from MediaTek and then be merged by each router vendor, remediation is likely to be slow and uneven across the market. One bypass works by reusing a stale SAE login: an association claiming the MAC address of a WPA3 client that previously connected and has since left is accepted with no SAE exchange and no PMKID. The WPS code path is the root of the problem — it skips more than a check, also failing to copy the client and AP MAC addresses into the handshake state and never installing a pairwise master key on WPA3, and the attack still works even when WPS is disabled in the configuration.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA3 replaces WPA2&\#x27;s pre-shared-key handshake with SAE \(Simultaneous Authentication of Equals\), a password-authenticated key exchange designed to resist offline dictionary attacks and to give each client a unique session key. WPS is an older convenience feature that lets users join a network with a PIN or push button, and it has a long history of serious design flaws. Most routers run a vendor-supplied closed-source Wi-Fi driver on top of the chipset vendor&\#x27;s firmware, which means security bugs in that driver are invisible to router makers and to open-source projects such as OpenWrt, and can only be fixed upstream by the chip vendor.

<details><summary>References</summary>
<ul>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by how severe and far-reaching the issue is, with one noting that MediaTek is practically the default supplier for access points and routers worldwide and is heavily used by OpenWrt. Several readers focused on the WPS angle, recalling an authentication-bypass WPS flaw from roughly 15 years ago that also worked on routers where WPS was supposedly disabled, while another asked whether prosumer gear such as UniFi, TP-Link Omada, Firewalla, and MikroTik is affected or whether the impact is limited to consumer hardware.

**Tags**: `#security`, `#Wi-Fi`, `#MediaTek`, `#vulnerability`, `#WPA3`

---

<a id="item-3"></a>
## [GPU image matching uncovers reused figures across Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer published a forensic investigation in which a GPU matched every image region in one Alzheimer&\#x27;s researcher&\#x27;s published papers against every other image region from the same author, flagging cases where the same pixels appear in two different papers. The pipeline explicitly tolerates cropping, rescaling, rotation, mirroring, recolouring and contrast inversion, so matches survive the kinds of cosmetic edits that defeat naive duplication checks. The work shows that cheap, commodity GPU compute can turn image-integrity checking from a hand-crafted, expert-driven audit into a routine, automatable screen across a whole literature. If such screening becomes standard, it could reshape trust in published figures, affect retraction and funding decisions, and cast doubt on findings built on reused data — a live issue given how much Alzheimer&\#x27;s research rests on image-heavy pathology and imaging work. The all-vs-all, author-scoped approach is notable because it does not depend on metadata or on the original figure files, and commenters note it could plausibly be extended to corpus-wide matching unfiltered by authorship. Important caveats remain: matching regions can reflect legitimate reuse such as shared control panels or lab reagents, retracted papers often lose their figure files, and many NIH author manuscripts never deposited them at all.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: In biomedical publishing, figures are supposed to show distinct experiments, so identical or near-identical image panels appearing under different labels can indicate fabrication or sloppy reuse. Historically this has been caught by sharp-eyed readers and sites like PubPeer, and computational efforts such as the 2021 work on learning to identify image manipulations in scientific publications have tried to automate part of it. The Alzheimer&\#x27;s angle matters because the long-dominant amyloid hypothesis — the idea that amyloid-beta buildup drives the disease — has been the subject of intense debate over whether research misconduct contributed to the field&\#x27;s focus.

<details><summary>References</summary>
<ul>
<li><a href="https://ar5iv.labs.arxiv.org/html/2102.01874">Learning to identify image manipulations in scientific publications</a></li>
<li><a href="https://www.statnews.com/2025/02/11/amyloid-hypothesis-alzheimers-research-lecanemab-aduhelm/">Who is benefiting from the amyloid hypothesis of Alzheimer ’ s ? | STAT</a></li>
<li><a href="https://neurotorium.org/slidedeck/neurobiology-and-aetiology/slide/15-ad-neurobiology-aetiology/">Amyloid hypothesis - Neurotorium</a></li>

</ul>
</details>

**Discussion**: A self-identified Alzheimer&\#x27;s researcher \(h-index 35\) pushed back on a common misconception, arguing that the amyloid hypothesis rests on one of the most replicated findings in medicine and was not created by a handful of falsified papers. Other commenters expected AI to eventually force a systematic integrity review of every paper ever written, with some sympathy for the damage that might cause, while one reader suggested extending the method to all-images-vs-all-images matching regardless of authorship and another lamented that Handmer&\#x27;s usually strong prose reads like AI-generated text here.

**Tags**: `#scientific-integrity`, `#research-misconduct`, `#alzheimers-research`, `#image-forensics`, `#ai-for-science`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 Ships Critical Security Fix for orjson Flaws](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant released version 2026.12.2 on December 11, 2026 as a critical security update, one day after Trail of Bits publicly disclosed critical vulnerabilities in orjson, the fast Python JSON library that Home Assistant relies on for JSON handling. The release is an out-of-band security patch rather than a routine feature update. Home Assistant is one of the most widely deployed open-source home automation platforms, so a remotely exploitable flaw in a core dependency puts a large number of always-on, internet-adjacent installations at risk. The disclosure also highlights a broader supply-chain problem: when a widely used library ships unpatched vulnerabilities, every downstream project must scramble to mitigate on its own. According to Trail of Bits, the orjson flaws remained unpatched upstream at the time of disclosure and could enable arbitrary code execution and JSON cache poisoning, including forging administrator-level JSON Web Tokens; the researchers also suggested migration options such as meteorjson. That upstream status means Home Assistant&\#x27;s protection in 2026.12.2 likely comes from application-level mitigation rather than an official orjson fix, so users should upgrade promptly and consider limiting exposure of their instances.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a third-party Python library written in C that serializes and deserializes JSON several times faster than the standard library, which is why performance-sensitive projects like Home Assistant adopt it. Home Assistant itself is free, open-source home automation software that acts as a central hub for thousands of device integrations, typically running on a Raspberry Pi or local server with local control and privacy as its selling points. Because such a hub parses JSON constantly — from APIs, integrations, and webhooks — a flaw in the JSON layer is directly reachable from untrusted input.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2 - Home Assistant</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/orjson: Fast, correct Python JSON library ... Unpatched critical vulnerabilities in orjson - The Trail of ... Orjson Library in Python - GeeksforGeeks Critical Python JSON Library orjson Flaws Let Hackers Execute ... Python orjson.loads () Method - GeeksforGeeks Unpatched orjson flaws expose Python apps to code execution ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News were largely positive about the upgrade experience, with one noting that Home Assistant is among the easiest software to update because it takes a backup and patches with a single click, while another said their WireGuard-only access already limited exposure. A more skeptical thread questioned whether a monolith that is &quot;a million things in a trenchcoat&quot; still makes sense, with one user suggesting AI-assisted tooling might make assembling bespoke modules more attractive, though others expected most people to stick with Home Assistant out of inertia.

**Tags**: `#Home Assistant`, `#security`, `#vulnerability`, `#orjson`, `#open source`

---

<a id="item-5"></a>
## [TableTop-Beamer Brings Open-Source Projection Mapping to Tabletop Board Games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source GitHub project that combines a projector and camera aimed at a table to overlay atmospheric projection-mapping effects and interactivity onto physical board games. It includes an in-browser, WebGL-accelerated mesh-warp grid for aligning the projected image with the tabletop. The project shows how cheap projectors and cameras can turn ordinary board games into mixed-reality play spaces, potentially helping with onboarding, accessibility, and dramatic atmosphere. It also adds momentum to DIY tabletop human-computer interaction experiments, even if it remains a niche, setup-heavy tool rather than a mainstream product. The approach relies on careful projector-camera calibration and on a WebGL mesh-warp grid that users drag, rotate, and scale until the projection matches the physical table. Practical limitations include ambient light, shadows cast by players and objects, and the time needed to create or adapt visual assets for each game.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique for aligning projected images precisely onto physical surfaces so that virtual visuals appear to belong to real objects. In a tabletop setup, a camera can also observe the board and pieces, allowing software to react to game state or player actions. The concept overlaps with research systems such as Dynamicland/Realtalk and commercial attempts like Tilt Five&\#x27;s AR goggles, which also blend physical play with digital overlays.

**Discussion**: Commenters praised the project as impressive and potentially useful for niche applications, with comparisons to Dynamicland/Realtalk, Tilt Five, and a LIDAR-driven museum exhibit. The main critique was that elaborate projected effects could undermine the &\#x27;theatre of the mind&\#x27; and add hours of asset-making and scene-design burden on game masters, while others saw value in using such overlays to teach complex games and guide new players.

**Tags**: `#projection-mapping`, `#board-games`, `#human-computer-interaction`, `#diy-hardware`, `#computer-vision`

---

<a id="item-6"></a>
## [Unsloth v0.1.934-beta brings faster Qwen4 GGUF training, Mac speedups and a live Monitor page](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) ⭐️ 6.0/10

Unsloth released v0.1.934-beta, a patch aimed at fixing Qwen4 performance issues, which now lets Qwen4-35B-A3B UD-Q4\_K\_XL train on Kaggle&\#x27;s two T4 GPUs via \`offload\_layers = &quot;auto&quot;\` and cuts step time on 22 GB GPUs from 12.6 to 8.8 seconds \(about 1.4x faster\). The release also adds a live Monitor page, character voices with ten new starter characters, up to 72% faster Qwen4 on Mac via MLX \(96 to 165 tok/s on an M3 Max\), and int8 LoRA kernels for QLoRA on RTX 5090/4090 cards. These changes mainly lower the hardware barrier for fine-tuning and running large mixture-of-experts models such as Qwen4-35B-A3B, letting people train on free Kaggle T4s or consumer 22 GB GPUs instead of crashing or thrashing system RAM. The Mac and speculative-decoding gains also matter for local inference users, since Unsloth is one of the most widely used open-source fine-tuning libraries and its optimizations propagate to anyone working with Llama, Qwen or DeepSeek models. A notable fix is that \`load\_in\_4bit = True\` on Qwen4-35B-A3B and Qwen3.8-Flash-Next now quantizes only the routed experts when VRAM allows, shrinking the loss gap versus BF16 from 0.026 to 0.0065, and saving a LoRA merged into a split GGUF now streams directly to GGUF instead of through a 16-bit path. Unsloth also warns that users seeing slower inference after updating should restart the app, since the new kernels only take effect on a fresh start.

github · shimmyshimmer · Dec 12, 11:04

**Background**: Unsloth is an open-source LLM fine-tuning library created by Daniel and Michael Han that uses custom Triton kernels to deliver roughly 2x faster training with up to 70% less VRAM, and it supports hundreds of models including Llama, Qwen and DeepSeek. GGUF is the quantized file format used by llama.cpp-style runtimes, so training directly on GGUF weights lets people fine-tune the exact quantized model they plan to run locally; QLoRA is a related technique that trains low-rank adapters on top of a 4-bit quantized base model to save memory. Qwen4 is Alibaba&\#x27;s Qwen model series, and Qwen4-35B-A3B is a sparse mixture-of-experts model where only about 3B parameters are active per token, which is why offloading and expert-only quantization matter so much for fitting it on small GPUs. The release also involves MTP and DFlash2, speculative-decoding drafters that propose tokens ahead of the main model to speed up generation.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://vantaige.io/ai-tool/unsloth">Unsloth : 2x Faster LLM Fine - Tuning , 70% Less VRAM | Vantaige</a></li>
<li><a href="https://unsloth.ai/docs/get-started/fine-tuning-llms-guide">Fine - tuning LLMs Guide | Unsloth Documentation</a></li>

</ul>
</details>

**Tags**: `#LLM fine-tuning`, `#Unsloth`, `#Qwen`, `#GGUF/QLoRA`, `#release-notes`

---

<a id="item-7"></a>
## [Acorn Computers co-founder Chris Curry, whose BBC Micro seeded ARM, dies at 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o) ⭐️ 6.0/10

Chris Curry, co-founder of Acorn Computers, has died at the age of 80, the BBC reported. Acorn built the BBC Micro education computer and its engineering team went on to create the original ARM processor architecture. Acorn&\#x27;s BBC Micro put computers into most British schools in the 1980s, shaping a generation of UK programmers, and the ARM design spun out of Acorn now powers the vast majority of smartphones and embedded devices. Curry&\#x27;s death marks the passing of one of the figures behind both Britain&\#x27;s home-computing boom and the most widely licensed CPU architecture in the world. Acorn won the BBC&\#x27;s Computer Literacy Project contract with a rapidly prototyped system called the &quot;Proton&quot;, renamed the BBC Micro and launched in December 1981 in 16 KB Model A \(£299\) and 32 KB Model B \(£399\) versions, eventually selling over 1.5 million units. Acorn engineers used the BBC Micro as a development platform for their RISC work, and in 1990 Acorn, Apple and VLSI Technology formed the joint venture Advanced RISC Machines that became today&\#x27;s Arm.

hackernews · ninjascotsman · Dec 12, 01:44 · [Discussion](https://news.ycombinator.com/item?id=50861722)

**Background**: Acorn Computers was a Cambridge-based company founded in 1978 that became one of the defining names of the British home-computer era. Its BBC Micro, built for the BBC&\#x27;s Computer Literacy Project and nicknamed the &quot;Beeb&quot;, was known for sturdy construction, extensive connectivity such as Econet networking, and built-in BBC BASIC, making it a fixture in UK classrooms. Acorn&\#x27;s follow-up Archimedes machines ran RISC OS on ARM chips, and the ARM architecture — a reduced instruction set design — later became the dominant processor family in mobile devices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cw62p1pevy79o">Acorn Computers co-founder Chris Curry dies aged 80</a></li>
<li><a href="https://en.wikipedia.org/wiki/BBC_Microcomputer">BBC Microcomputer</a></li>
<li><a href="https://www.gamesindustry.biz/acorn-computers-co-founder-chris-curry-passes-away-at-80">Acorn Computers co-founder Chris Curry passes... | GamesIndustry.biz</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters shared warm personal memories: one recalled crashing an entire afternoon of school IT classes with a magazine program that disabled the Break key, while others described the Acorn Atom, BBC Model B and Archimedes as their first real machines and credited them with launching lifelong careers and friendships. Several recommended the 2009 BBC drama &quot;Micro Men&quot;, in which Chris Curry was portrayed by Martin Freeman, and one lamented that the news had drawn little attention when first submitted.

**Tags**: `#computing-history`, `#acorn-computers`, `#bbc-micro`, `#arm`, `#obituary`

---

<a id="item-8"></a>
## [Show HN: Hobbyist P2P &\#x27;Internet&\#x27; Project Sparks Decentralization Debate](https://github.com/plainprince/pwb) ⭐️ 6.0/10

A developer published pwb, a hobbyist peer-to-peer &\#x27;internet&\#x27; implementation, on GitHub and shared it in a Show HN post that drew 205 points and 120 comments. The project is an early-stage personal effort rather than a versioned release or major protocol breakthrough. It taps into the long-running debate over whether a decentralized web should be open and anonymous or built from smaller, trust-based communities, a question that affects privacy, censorship resistance, and moderation. The thread also situates the project among existing P2P networks, showing that new efforts are judged against I2P, Freenet, ZeroNet, and Reticulum. The item is an early-stage hobbyist project rather than a versioned release, and the discussion focused on architecture and trust models rather than benchmarks or production readiness. A commenter recommended attaching a &\#x27;signature type&\#x27; field to signed data so the cryptographic scheme can be upgraded if the current one fails.

hackernews · plainprince · Dec 12, 10:35 · [Discussion](https://news.ycombinator.com/item?id=50864434)

**Background**: Peer-to-peer networking is a distributed architecture in which participants share resources such as processing power, storage, and bandwidth directly, with each node acting as both client and server. The decentralized web is a related idea: a network of independent computers that aims to provide secure, censorship-resistant access without central servers or clouds. Projects such as I2P, Freenet, and ZeroNet are prior attempts to build P2P or anonymous overlay networks, and their tradeoffs around anonymity, moderation, and usability frame much of the discussion around new entrants. A web of trust is a decentralized model in which users vouch for one another&\#x27;s identities or keys, rather than relying on a central authority.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Peer-to-peer">Peer-to-peer - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Decentralized_web">Decentralized web - Wikipedia</a></li>
<li><a href="https://getdweb.net/">DWeb</a></li>

</ul>
</details>

**Discussion**: The thread was a mix of skepticism, historical comparisons, and experimentation: one commenter argued that an open anonymous P2P internet inevitably fills with illegal or immoral activity, and predicted a future of small overlapping VPNs built on a web of trust, adding that the problem is not technical. Others noted that P2P &\#x27;internet&\#x27; systems already exist, citing I2P, Freenet, and especially ZeroNet, while one developer said they planned to layer the project on top of Reticulum. A joke about &\#x27;Hooli&\#x27; taking 51% highlighted centralization concerns, and a technical comment recommended versioning signature types for future cryptographic upgrades.

**Tags**: `#peer-to-peer`, `#decentralized-web`, `#networking`, `#privacy`, `#open-source`

---

<a id="item-9"></a>
## [Interactive map shows where people live—and where they don’t](https://wherewelive.bogachev.fr/) ⭐️ 6.0/10

An interactive web visualization titled “Where we live, and where we don’t” maps inhabited versus uninhabited parts of Earth and was discussed on Hacker News. Readers examined its density-threshold method and added comparisons such as Siena’s historic center versus a Houston highway interchange. The visualization makes the extreme concentration of human settlement intuitive, which is useful for discussions of urban planning, land use, and infrastructure. It also shows how a simple threshold can shape public perception of what counts as inhabited land. The map’s classification appears to hinge on whether a 1 km² grid cell contains at least one resident, so it measures sparse occupancy rather than built-up land use; commenters noted that 66% of UK 1 km grid squares meet this bar even though only about 8% of England is developed.

hackernews · jonbaer · Dec 12, 15:10 · [Discussion](https://news.ycombinator.com/item?id=50866224)

**Background**: Population density is usually measured as residents per square kilometre, but a single average hides huge variation within countries and cities. Gridded population maps divide the world into cells and estimate how many people live in each, letting viewers zoom from global to local scales. A threshold such as “at least one person per cell” is a useful visual shortcut, but it can conflate occasional presence with actual settlement.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Population_density">Population density - Wikipedia</a></li>
<li><a href="http://luminocity3d.org/WorldPopDen/">World Population Density Interactive Map - LuminoCity3D</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were generally positive but focused on methodology: several stressed that the map really shows grid squares with at least one person per km², not built-up land use. They enriched the thread with vivid comparisons—Siena versus a Houston interchange, Iceland versus South Korea—and asked whether “too hot” regions should be treated separately from too-dry or remote ones.

**Tags**: `#data-visualization`, `#population-density`, `#urbanism`, `#geography`, `#land-use`

---

<a id="item-10"></a>
## [Blog: QEMU Lacks Deterministic Time Control, Rewind Hypervisor Offers a Fix](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time) ⭐️ 6.0/10

A blog post published on December 11, 2026 at fzakaria.com argues that QEMU&\#x27;s lack of deterministic time control makes it hard to reliably reproduce flaky tests in virtual machines. As a counterexample, the author points to Rewind, a lesser-known hypervisor that exposes a virtual clock so the guest&\#x27;s perception of time can be driven by the host rather than by real elapsed time. Reproducing a failing test is a prerequisite for debugging it, and any test that depends on timeouts, sleeps, or wall-clock timestamps can behave differently on every run inside a VM. If a hypervisor can make time a controlled input, it could turn entire classes of nondeterministic test failures into deterministic, replayable events — valuable for CI systems and for debugging distributed systems. QEMU already offers partial levers such as the -icount option and out-of-tree deterministic record/replay patches, but users report that variation still remains in practice. The post&\#x27;s central claim rests heavily on what &\#x27;deterministic&\#x27; means here, and the tool described is a niche, low-profile project rather than a mainstream virtualization stack.

hackernews · ingve · Dec 12, 17:52 · [Discussion](https://news.ycombinator.com/item?id=50867684)

**Background**: QEMU is a long-standing open-source machine emulator and virtualizer that lets you run a full guest operating system on top of a host, and it is the basis of much of the KVM-based virtualization world. Inside a normal VM, the guest reads time from host-backed clocks and timers, so code paths involving timeouts, scheduling, or timestamps are sensitive to real-world timing noise. A hypervisor that virtualizes the clock can instead advance guest time in controlled steps, decoupling execution from the host&\#x27;s real clock. Deterministic execution — making a run depend only on its inputs so it can be replayed exactly — has been a research goal for years, pursued by projects such as Antithesis and by QEMU record/replay work.

<details><summary>References</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/8128909/making-simulation-deterministic-simulator-based-on-qemu">c++ - Making simulation deterministic (simulator based on qemu )</a></li>
<li><a href="https://github.com/JulesWang/qemu-deterministic-replay">GitHub - JulesWang/ qemu - deterministic -replay: qemu deterministic ...</a></li>
<li><a href="https://system-design.space/en/chapter/virtualization-overview/">Virtualization: hypervisors and VMs — System Design Space</a></li>

</ul>
</details>

**Discussion**: The top comment argues the title is misleading, since the article is really about the Rewind tool rather than about QEMU wasting anyone&\#x27;s time. Others point to UserModeLinux&\#x27;s time-travel mode as an existing alternative, complain that Nix-based workflows demand whole-ecosystem adoption and that QEMU&\#x27;s drivers are outdated and buggy, and one commenter is skeptical of the &\#x27;deterministic&\#x27; label given how long Antithesis has worked on the same problem.

**Tags**: `#virtualization`, `#QEMU`, `#deterministic-execution`, `#hypervisor`, `#testing`

---