---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 21 items, 10 important content pieces were selected

---

1. [Backdoor Found in Upstream Anacron 2.3-46 to 2.3-53](#item-1) ⭐️ 9.0/10
2. [Arm Hackintosh on System76 Thelio Astra Runs macOS with a Custom Metal Driver for AMD RDNA3 GPUs](#item-2) ⭐️ 8.0/10
3. [Dutch Court Orders Meta to Halt Smart Glasses Sales in the Netherlands](#item-3) ⭐️ 8.0/10
4. [Jensen Huang: Nvidia Will Become a Frontier AI Model Company](#item-4) ⭐️ 8.0/10
5. [Essay Argues C/C++ Header Files Are a Model for Concise APIs](#item-5) ⭐️ 7.0/10
6. [Notre Dame Assay Diagnoses Four Deadly Diseases in an Hour from a Drop of Blood](#item-6) ⭐️ 7.0/10
7. [OpenAI Codex/Astra now refuses to generate original music via MIDI, notation, and code](#item-7) ⭐️ 7.0/10
8. [Ars Technica&\#x27;s IBM Mainframe Explainer Resurfaces With HN Debate](#item-8) ⭐️ 6.0/10
9. [Show HN: 5.3 km Berlin Wall Rebuilt in 3D with Recreated 1984 Graffiti](#item-9) ⭐️ 6.0/10
10. [dbshare.town Shares SQLite Databases Over Bluesky&\#x27;s AT Protocol](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream Anacron 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

An audit of Debian packages uncovered a backdoor in upstream anacron affecting versions 2.3-46 through 2.3-53, introduced starting in December 2025, which lets an attacker execute a 4KB payload matching a specific SHA-256 hash as root. This is another upstream supply-chain compromise in the mold of the XZ Utils incident, where malicious code inherits the trust of a routine package update and flows into downstream distributions. Ubuntu 26.10 — including the desktop edition, which installs anacron by default — along with its 27.04 daily images, Kali Linux and Debian testing/sid all shipped affected versions. Debian stable releases are not affected, since trixie only ships anacron 2.3-43, so exposure is limited to testing/sid and the distributions named above. The backdoor is a local privilege escalation: an attacker who can place a 4KB file in /tmp matching the hard-coded SHA-256 hash gets it executed as root, and detection is complicated because anacron appends mail headers that inflate the file to roughly 4300 bytes, defeating a naive 4096-byte search — grepping /tmp/anacron-\* for the embedded Message-ID string is more reliable, unless the file has already been deleted.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: Anacron is a periodic command scheduler for machines that are not running 24/7: unlike cron, it keeps per-job timestamps and runs missed daily, weekly or monthly jobs at the next boot instead of skipping them. It is a small, decades-old utility that nevertheless ships by default on many desktops and installation images, making it an attractive — and low-profile — target for supply-chain attacks. The XZ Utils backdoor of March 2024 is the reference case for this class of attack, in which a malicious change introduced upstream is inherited by downstream distributions as a normal package update.

<details><summary>References</summary>
<ul>
<li><a href="https://seclists.org/">SecLists.Org Security Mailing List Archive</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>
<li><a href="https://linuxconfig.org/how-to-run-commands-periodically-with-anacron-on-linux">Use Anacron on Linux: Schedule Tasks Easily - LinuxConfig.org anacron (8) - Linux manual page - man7.org Anacron - legacy.redhat.com 9.8. Scheduling Asynchronous Tasks: anacron Configuring anacron Jobs - docs.oracle.com</a></li>

</ul>
</details>

**Discussion**: Commenters focused on exposure scope, noting Debian stable is safe because trixie only has 2.3-43 while Ubuntu 26.10 desktop, its 27.04 dailies and Debian testing live images ship the affected package, and many asked why maintainers merged such a large change into an old, stable package that &quot;added no real value&quot; — suspecting rubber-stamping. Others questioned why the attacker limited the backdoor to local privilege escalation and asked what access a machine would need to be exploited, while one commenter reported that the 4096-byte search heuristic misses files already processed by anacron and shared a more precise grep for the embedded Message-ID.

**Tags**: `#security`, `#supply-chain`, `#backdoor`, `#linux`, `#vulnerability`

---

<a id="item-2"></a>
## [Arm Hackintosh on System76 Thelio Astra Runs macOS with a Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling published a detailed write-up of a Hackintosh-style setup on System76&\#x27;s arm64 Thelio Astra workstation, where macOS runs on non-Apple Arm hardware and drives a discrete AMD RDNA3 GPU through a custom, self-authored native Arm Metal driver he calls &quot;Windfall.&quot; He describes the driver as having been &quot;vibecoded&quot; and says it works in combination with the Pectin or Project Malum virtualization/boot approaches, with theoretical support extending to Polaris-class cards. It shows that Hackintosh experimentation has survived Apple&\#x27;s shift to Apple Silicon and the end of x86 macOS, migrating to arm64 platforms where Apple provides no public GPU driver specifications. Because Apple never documents Metal for outside driver authors, projects like this one are essentially reverse-engineering efforts that expand what non-Apple hardware can do with macOS. The Thelio Astra provides the PCIe slots needed for a discrete GPU, which is what made the experiment possible. The Metal driver is described as native Arm code written against an API with no public documentation, and its Polaris-class compatibility is explicitly framed as theoretical rather than verified, so RDNA3 remains the demonstrated target.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**Background**: The System76 Thelio Astra is a Linux desktop built around Ampere Altra and Altra Max arm64 server CPUs, starting at around $3,299 with a 64-core Altra Q64-22, ECC DDR4 memory and a discrete graphics card, which makes it one of the few arm64 machines with real PCIe expansion for GPUs. Historically, Hackintosh meant booting macOS on commodity Intel PCs, but Apple&\#x27;s move to Apple Silicon and the eventual drop of Intel macOS support was widely assumed to end the practice; newer projects such as HackintARM and Snapintosh have instead brought unmodified macOS to non-Apple Arm hardware. Metal is Apple&\#x27;s low-level graphics API, and unlike Vulkan it ships with no public specification for third-party driver authors, so anyone writing a Metal driver for an AMD GPU must infer behavior from Apple&\#x27;s own drivers and from conformance testing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://system76.com/tech-docs/models/thelio-astra-a1-n1/specs">Thelio Astra (thelio-astra-a1-n1) | System76 Technical ...</a></li>
<li><a href="https://github.com/HackSucks/HackintARM">GitHub - HackSucks/HackintARM: Boot retail macOS on non-Apple ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic, with several noting they had assumed Apple Silicon and the Intel support cutoff would kill off Hackintosh efforts. Developer steelbrain pointed to his metal2vulkan conformance suite as a way to validate such a driver against Metal&\#x27;s undocumented behavior, while one commenter argued Apple&\#x27;s hardware is best-in-class and that it is the OS holding things back. A few threads drifted into retro computing, such as AI helping squeeze compact code onto vintage Macs.

**Tags**: `#hackintosh`, `#arm64`, `#metal`, `#gpu-drivers`, `#reverse-engineering`

---

<a id="item-3"></a>
## [Dutch Court Orders Meta to Halt Smart Glasses Sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court in summary proceedings \(kort geding\) issued an injunction ordering Meta to immediately stop selling its smart glasses in the Netherlands, ruling that bystanders cannot reasonably be expected to identify a pair of ordinary-looking glasses as a Meta device and verify whether its LED recording indicator is lit. The case was brought by The Firewall, the Dutch organization behind the &quot;Offlimits&quot; campaign against covert smart-glass recording. This is one of the first judicial rulings to halt sales of a mainstream consumer smart-glasses product on bystander-privacy grounds, so it could become a reference point for AR and wearable regulation across Europe and beyond. Meta&\#x27;s Ray-Ban glasses are among the best-selling smart glasses globally, meaning any precedent that shifts legal risk onto the manufacturer rather than the wearer directly affects how the whole wearable-camera category can be sold and marketed. The order was granted in kort geding — a fast-track Dutch civil procedure in which an interim relief judge \(voorzieningenrechter\) can impose an immediate provisional measure in urgent matters, so it is a preliminary injunction rather than a final ruling on the merits. The court&\#x27;s reasoning centers on the practical impossibility of the LED indicator working as an effective consent mechanism, since it sits on the right temple and can be missed in a brief blink.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Smart glasses such as the Ray-Ban Meta include a built-in camera that can capture photos and video, and Meta&\#x27;s design relies on a small LED on the right temple to signal to people nearby when recording is active. Dutch law and several other European legal systems already restrict covertly filming or recording people in public spaces, which is why privacy advocates argued that a device designed to look like ordinary eyewear effectively defeats that protection. Kort geding proceedings are widely used in the Netherlands to obtain urgent injunctions quickly when a matter cannot wait for a full trial.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomsguide.com/computing/smart-glasses/this-is-the-blink-and-youll-miss-it-sign-that-meta-glasses-are-recording">How to tell if Meta smart glasses are recording you | Tom&#x27;s Guide</a></li>
<li><a href="https://www.maak-law.com/litigation-netherlands/kort-geding-dutch-summary-proceedings-for-urgent-legal-relief/">Summary Proceedings in the Netherlands (Kort Geding) | MAAK</a></li>
<li><a href="https://www.atlanticcouncil.org/dispatches/smart-glasses-are-the-blind-spot-in-us-privacy-law/">Smart glasses are the blind spot in US privacy law</a></li>

</ul>
</details>

**Discussion**: Commenters were sharply divided but generally engaged with the ruling&\#x27;s logic: many praised the court for recognizing that the LED indicator is an unreliable disclosure mechanism, while others argued the decision sets an unenforceable privacy expectation in a world already saturated with shop CCTV, phone cameras, and concealed recorders. A notable counterpoint raised in the thread was that Dutch criminal law \(Articles 139a–b and 441b\) already bans secretly filming or recording strangers in public, so the ruling&\#x27;s defenders see it as consistent with existing, court-tested rules rather than a novel restriction on photography.

**Tags**: `#privacy`, `#smart-glasses`, `#Meta`, `#regulation`, `#wearable-tech`, `#surveillance`

---

<a id="item-4"></a>
## [Jensen Huang: Nvidia Will Become a Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang said Nvidia &quot;is gonna be a frontier AI model company,&quot; claiming existing frontier status in physical AI, robotics and biology while now pushing for the frontier in language models. He also said Nvidia will move from selling chips to renting them, stating that &quot;wherever there are questions, we will retain ownership of our technology through the entire supply chain.&quot; Nvidia is the world&\#x27;s most valuable chipmaker, and this puts it on a collision course with its own largest customers — OpenAI, Anthropic, Google and the hyperscalers — which are both the buyers of its GPUs and the incumbents it would now challenge as a model developer. At the same time, converting one-off hardware sales into recurring rental revenue could fundamentally reshape how the AI compute economy is priced. Huang framed the ownership retention as conditional on end-use questions rather than a blanket ban on sales, positioning the shift as a way to answer regulators&\#x27; demands to know where advanced chips end up. Nvidia has not announced any specific language model, benchmark, release date or team for the frontier-model effort, and separately reported rental proposals would have Nvidia take roughly the first $5 an hour of GPU rental revenue from cloud partners before revenue sharing kicks in.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Background**: A &quot;frontier AI model company&quot; is one that builds the most capable models available at a given time — currently a small club that includes OpenAI, Anthropic, Google DeepMind and a few others — so Huang&\#x27;s statement puts Nvidia into that peer group rather than its traditional role as the supplier of GPUs and CUDA software. Nvidia&\#x27;s historic model has been to sell chips outright to cloud providers and server makers who then rent the compute, so hardware-as-a-service would change both its revenue cadence and its relationship with those intermediaries. The comment about retaining ownership &quot;through the entire supply chain&quot; lands against a backdrop of U.S. export controls that have pressed chipmakers to track and verify where advanced hardware ultimately goes. Edge inference — running models locally on devices or on-premises servers instead of in the cloud — is the technical context behind the robotics discussion, since factories need low latency and independence from network outages.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Edge_inference">Edge inference - Wikipedia</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/23/news-nvidias-jensen-huang-sees-huge-recurring-revenue-potential-in-gpu-rentals-but-utilization-risks-remain/">[News] NVIDIA Jensen Huang Sees Huge Recurring Revenue...</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**Discussion**: Commenters largely read the rental pivot as Nvidia turning chip-tracking and export-control scrutiny into a subscription growth engine, with several praising Huang for converting a bad hand into a new revenue line. A recurring warning was that competing with your own customers has a grim precedent — 3dfx — though others countered that Nvidia faces existential risk anyway if OpenAI, Anthropic and others build their own GPUs and ASICs; the robotics angle drew agreement that factory inference will stay on-premises for latency, safety and continuity, and multiple readers argued talent, not compute or cash, is the real bottleneck for a new frontier lab.

**Tags**: `#Nvidia`, `#AI industry`, `#business strategy`, `#LLM`, `#hardware`

---

<a id="item-5"></a>
## [Essay Argues C/C++ Header Files Are a Model for Concise APIs](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html) ⭐️ 7.0/10

A blog essay titled &quot;An Ode to Header Files&quot; argues that C/C++ header files provide a useful model for concise public interface documentation and explores how that model relates to modern languages and tooling. The essay contributes to ongoing API and language-design debates about separating interface specifications from implementation details, a concern that surfaces with C++20 modules, Rust crates, and AI-assisted large codebases. The author reports that the idea held up in practice and that he built a tool to generate a per-crate foo.hdr.rs interface file for Rust crates. Commenters note that C++ still forces private member variables and functions into class bodies in headers, leaking implementation details despite the interface-focused ideal.

hackernews · faresahmed · Dec 24, 18:33 · [Discussion](https://news.ycombinator.com/item?id=51041097)

**Background**: In C and C++, header files are typically .h files included with \#include that declare functions, macros, constants, and types so multiple source files can share a common interface. They support code reuse and separate interface from implementation, but because they are textually included, heavy use can slow builds and expose implementation details. Modern languages instead use interfaces, traits, modules, and package metadata to describe public APIs, and C++20 introduced modules as a faster, more robust alternative to traditional headers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/cpp/header-files-in-c-c-with-examples/">Header Files in C++ - GeeksforGeeks</a></li>
<li><a href="https://www.learncpp.com/cpp-tutorial/header-files/">2.11 — Header files – Learn C++ - LearnCpp.com</a></li>
<li><a href="https://learn.microsoft.com/en-us/cpp/build/compare-inclusion-methods?view=msvc-170">Compare header units, modules, and precompiled headers</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back that Java interfaces and Rust traits already deliver the concise interface model, with one arguing that header files are literally included text rather than true interface specifications and another citing Ada spec files as an earlier example. The author replied that he has since built a generator producing foo.hdr.rs files for Rust crates, while another commenter highlighted the unsolved C++ problem of private members leaking into public class declarations.

**Tags**: `#C++`, `#header files`, `#API design`, `#programming languages`, `#software engineering`

---

<a id="item-6"></a>
## [Notre Dame Assay Diagnoses Four Deadly Diseases in an Hour from a Drop of Blood](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

Researchers at the University of Notre Dame demonstrated a microfluidic technology that can diagnose four deadly diseases in about an hour using only a tiny blood sample, by measuring how the Brownian motion of metal-coated &quot;Janus&quot; beads changes when they bind to disease-related exosomes. The work was published in Nature Biomedical Engineering \(with the full text available on PubMed Central\) and is described as an isolation-free, rapid and sensitive assay. If it generalizes, this kind of point-of-care assay could move screening for cancer and other serious diseases out of centralized laboratories and into clinics or low-resource settings, where speed and low sample volume matter most. It also avoids the lengthy ultracentrifugation step normally needed to isolate exosomes, a major bottleneck in exosome-based diagnostics. The assay uses roughly one-micron fluorescent beads coated with a thin gold layer on a single hemisphere, so a bead &quot;blinks&quot; only when the metal side faces away from the detector; rotational Brownian motion frequency scales inversely with the cube of particle diameter, so binding a vesicle sharply slows the blinking while smaller proteins generate no signal, providing selectivity. Notable caveats are that the demonstration covers only the initial four diseases and relies on a still-new optical readout that will need clinical validation on real patient cohorts.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**Background**: Exosomes are tiny lipid vesicles that cells release for signaling, and those shed by diseased tissue carry proteins and nucleic acids that make them candidate biomarkers for cancer, neurodegenerative disease and other conditions. Conventional exosome analysis requires isolating the vesicles from blood, typically via multi-step ultracentrifugation, which is slow and needs specialized laboratory equipment. Microfluidic point-of-care devices aim to shrink such workflows onto a chip so that tests are simple, cheap and instrument-independent. Janus particles are micro-scale beads whose two halves have different physical or chemical properties — here, one fluorescent side and one gold-coated side — which allows their orientation-dependent optical behavior to serve as a sensor.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13595086/">Rapid and sensitive detection of cancer-derived small ...</a></li>
<li><a href="https://www.nature.com/articles/s41551-026-01632-8">Rapid and sensitive detection of cancer-derived small ...</a></li>
<li><a href="https://proceedings.aiche.org/conferences/aiche-annual-meeting/2023/proceeding/paper/27aq-quantifying-plasma-exosomes-early-cancer-detection-using-rotational-brownian-motion-janus">(27aq) Quantifying Plasma Exosomes for Early Cancer Detection ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but probing: one linked the published study and explained the bead-blinking mechanism in plain terms, while others questioned why blood volume is treated as a constraint, arguing they would rather give 10 mL for a more accurate and comprehensive panel. Some asked how far the technique generalizes beyond the first four diseases, and at least one raised the reflexive &quot;Theranos 2.0?&quot; skepticism about blood-testing-from-a-few-drops claims, though with the caveat that the underlying science here looks legitimate.

**Tags**: `#biomedical-diagnostics`, `#microfluidics`, `#point-of-care-testing`, `#research-breakthrough`, `#exosome-biomarkers`

---

<a id="item-7"></a>
## [OpenAI Codex/Astra now refuses to generate original music via MIDI, notation, and code](https://github.com/openai/codex/issues/70477) ⭐️ 7.0/10

A GitHub issue on the openai/codex repository \(issue \#70477\) reports that Codex/Astra now refuses to generate original music whether the request is framed as MIDI note data, notation, or code. The change appears deliberate: when a user publicly asked an OpenAI employee on X why Astra was &quot;blocked from writing MIDI notes on its own&quot; and whether that was intended, the employee answered &quot;Yes.&quot; This is a clear example of a leading vendor silently narrowing what a frontier model will do on a legitimate creative-coding task, which erodes developer trust and predictability for anyone building music-related tooling on top of Codex. It also hands a concrete argument to proponents of open-weight models, who can point out that locally run weights let users remove or bypass such refusals. Commenters note the restriction is not airtight in practice: one user reports that prompting Astra to use a pre-built &quot;skill&quot; \(e.g., a Logic Pro production skill\) still gets it to map tracks and reconstruct songs, while another says Anthropic&\#x27;s Claude Opus 5.6 — a model not trained on audio — composed a two-minute track in a custom &quot;super-MIDI&quot; format after being asked to design it. These are anecdotal user reports rather than documented policy, and no official OpenAI statement or terms update explaining the rationale has been cited.

hackernews · zacalot · Dec 24, 20:02 · [Discussion](https://news.ycombinator.com/item?id=51042083)

**Background**: Codex is OpenAI&\#x27;s coding agent and model family, and per OpenAI&\#x27;s own release notes the newest generation, GPT-6.3 Astra, is rolling out across ChatGPT, Codex, and the API with native audio and video understanding. Guardrails are the trained or configured refusal behaviors that make a model decline certain requests — here, requests to produce music in machine-readable or notated form. Music generation is legally sensitive territory, since AI-composed melodies, lyrics, and imitations of artists raise US copyright questions, which is a common reason vendors add restrictions. Open-weight models such as Qwen, Gemma, Llama, and GLM instead publish their weights so anyone can download and run them locally, where a vendor&\#x27;s refusal behavior is far harder to enforce.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.chatgpt.com/docs/whats-new/gpt-63-astra">GPT-6.3 Astra | ChatGPT Learn</a></li>
<li><a href="https://arxiv.org/abs/2606.26111">[2606.26111] Generative AI and Copyright Infringement: A ...</a></li>
<li><a href="https://getotium.ai/learn/open-vs-proprietary-models">Open - weight vs . proprietary models — Otium</a></li>

</ul>
</details>

**Discussion**: The discussion is largely critical but split on consequences: one top viewpoint concedes the refusal &quot;sucks&quot; yet argues it is ultimately good for the ecosystem because repeated refusals push users toward open-weight models where they invest effort in improving local models. Others focus on practical workarounds and cross-model comparisons, showing that skill-based prompts still get Astra to produce music and that a competing model \(Claude Opus\) happily complies, while one commenter notes a similar copyright-driven refusal when asking a model to download a Counter-Strike mod.

**Tags**: `#AI policy`, `#OpenAI Codex`, `#model guardrails`, `#AI and music`, `#copyright`, `#open-weight models`

---

<a id="item-8"></a>
## [Ars Technica&\#x27;s IBM Mainframe Explainer Resurfaces With HN Debate](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 6.0/10

An Ars Technica explainer originally published in July 2023 on how IBM mainframes work and why they remain in production was reposted and drew moderate engagement — roughly 107 points and 38 comments on Hacker News. Rather than breaking news, the thread turned into a technical discussion of mainframe-class reliability, the reinvention of mainframe ideas in Kubernetes and cloud platforms, and whether LLMs could finally make COBOL migration practical. Mainframes still underpin a large share of the world&\#x27;s banking, insurance, airline and government transaction processing, so a clear walkthrough of how they achieve their reliability is valuable reference material for engineers working on the modern equivalents. The discussion highlights a live architectural debate: whether cloud-native orchestration and fault-tolerant clusters are genuinely reinventing mainframe principles or only approximating them. The piece is not new — it was originally discussed in July 2023 in a much larger Hacker News thread \(item 36846195\) with 192 comments, so the repost adds commentary rather than information. Commenters also raised practical barriers, including the high cost of IBM mainframe certification courses aimed at companies rather than individuals, and the career risk of investing in such training without a guaranteed job.

hackernews · abixb · Dec 24, 03:58 · [Discussion](https://news.ycombinator.com/item?id=51032936)

**Background**: IBM Z mainframes run 64-bit z/Architecture processors and the z/OS operating system, and they achieve availability through two distinctive technologies. First-layer virtualization, handled by hardware firmware called PR/SM \(Processor Resource/Systems Manager\), splits a physical machine into logical partitions \(LPARs\), each running its own operating system instance. Parallel Sysplex then clusters multiple mainframes so they act as a single system image, letting workloads fail over without application changes. The long-lived COBOL codebases running on these systems are famously expensive and risky to rewrite, which is a major reason the platform persists.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Logical_partition">Logical partition - Wikipedia</a></li>
<li><a href="https://www.mainframes.com/Sysplex.html">Sysplex : IBM Systems Complex - Mainframes .com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Z/Architecture">z / Architecture - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The tone was respectful and technically curious rather than dismissive. One commenter noted that higher-end IBM Power systems \(running AIX\) share mainframe virtues such as surviving the loss of a clock, a service processor, or even a whole CPU core; another argued that Kubernetes is essentially reinventing mainframe computing on rackmount servers, and that decades-old mainframe liquid cooling still looks better than today&\#x27;s designs. Others focused on the human and business side, citing prohibitive certification costs and wondering whether LLMs could remove the migration bottleneck that has kept COBOL workloads on mainframes — a view framed as potentially the last nail in the mainframe&\#x27;s coffin.

**Tags**: `#ibm-mainframe`, `#systems-architecture`, `#reliability`, `#legacy-systems`, `#cobol`

---

<a id="item-9"></a>
## [Show HN: 5.3 km Berlin Wall Rebuilt in 3D with Recreated 1984 Graffiti](https://mackgrenfell.com/berlin-wall) ⭐️ 6.0/10

A developer has launched an explorable browser-based 3D reconstruction of 5.3 km of the Berlin Wall, featuring graffiti recreated from 1984, presented as a Show HN project at mackgrenfell.com/berlin-wall. The project shows how WebGL and generative reconstruction can make cultural heritage explorable on the web, while raising unresolved questions about copyright, historical fidelity, and the ethics of algorithmically reproducing personal street art. The experience covers 5.3 km and recreates 1984 graffiti without using original photographs because of copyright concerns; commenters note that many murals appear simplified or missing compared with reference photos, and some question whether algorithmically repackaging decades-old personal graffiti is appropriate.

hackernews · mektrik · Dec 24, 11:07 · [Discussion](https://news.ycombinator.com/item?id=51035998)

**Background**: The Berlin Wall divided East and West Berlin from 1961 until 1989, and its western side became a canvas for graffiti and murals that are now part of the city’s historical memory. Copyright in street art and graffiti is legally messy, especially when original photographs of the wall are owned by photographers or archives, which helps explain why the project relies on recreated rather than sourced imagery. WebGL is a royalty-free browser API for hardware-accelerated 3D graphics, making interactive reconstructions like this technically feasible without plugins.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wipo.int/en/web/economics/w/blogs/street-art-graffiti-and-intellectual-property-who-owns-art-on-the-walls">Street Art, Graffiti and Intellectual Property: Who Owns Art ...</a></li>
<li><a href="https://publications.lawschool.cornell.edu/jlpp/2021/02/01/whose-right-is-it-anyway-the-messy-intersection-of-graffiti-street-art-and-copyright-law/">Whose Right Is It Anyway?: The Messy Intersection of Graffiti ...</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial">WebGL tutorial - Web APIs | MDN</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the ambition and nostalgia but largely critical of the reconstructions: several said the graffiti is simplified, loses meaning, or is missing compared with reference photos, and others argued that copyright limits and algorithmic commodification undermine the project’s essence. One commenter also recalled walking Berlin in 1990–91 after the wall fell.

**Tags**: `#Show HN`, `#3D reconstruction`, `#cultural heritage`, `#generative AI`, `#web graphics`

---

<a id="item-10"></a>
## [dbshare.town Shares SQLite Databases Over Bluesky&\#x27;s AT Protocol](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia&\#x27;s dbshare.town, a service for publishing SQLite databases on top of the AT Protocol that underpins Bluesky, is showcased in the Day 24 video of Simon Willison&\#x27;s Datasette Advent series. The demo walks through how databases are published into a user&\#x27;s own AT Protocol account and queried in the browser through Datasette Lite. Because the database files live in each user&\#x27;s Personal Data Server rather than on the service operator&\#x27;s infrastructure, dbshare.town can host a sharing platform without bearing storage or bandwidth costs for the data itself. Pairing that with Datasette Lite means a shared database can be opened and queried directly in a browser, showing how AT Protocol&\#x27;s data hosting can be reused for non-social, data-centric applications. dbshare.town publishes databases under the handle a user already uses, and the AT Protocol Personal Data Server mechanism — though mostly used for posts and media — can store arbitrary file types such as SQLite files. The demonstration appears as a video in the Datasette Advent 2026 series rather than as a written technical deep dive.

rss · Simon Willison · Dec 24, 22:58

**Background**: The AT Protocol is the open, decentralized protocol behind Bluesky: instead of a company holding all data, each account has a Personal Data Server \(PDS\) that stores its signed repository of records, with identity tied to a DID and handles. Datasette is Simon Willison&\#x27;s open-source tool for exploring data and publishing SQLite databases as web applications, and Datasette Lite re-implements it so the entire Python application runs inside the browser via Pyodide, a WebAssembly build of Python. That combination makes it practical to query a remote SQLite file by URL with no server involved.

<details><summary>References</summary>
<ul>
<li><a href="https://dbshare.town/">dbshare.town</a></li>
<li><a href="https://github.com/bluesky-social/pds">GitHub - bluesky-social/pds: Bluesky PDS (Personal Data ... How It Works | Bluesky Protocol Services Self-Hosting Bluesky PDS: Complete Guide to Your Own AT ... AT Protocol Explained: Self-Hosting a Bluesky PDS What Is the AT Protocol and How Bluesky Handles Work Bluesky and the AT Protocol, explained | Bluesky.bot Host your own Bluesky Personal Data Server (PDS) tutorial</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>

</ul>
</details>

**Tags**: `#sqlite`, `#datasette`, `#at-protocol`, `#bluesky`, `#datasette-lite`

---