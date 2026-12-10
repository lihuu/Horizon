---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 36 items, 19 important content pieces were selected

---

1. [The Internet Needs New Locks — but Not NSA-Picked Ones](#item-1) ⭐️ 8.0/10
2. [HashiCorp Discloses Unauthorized Access to CI Systems Affecting HCP Terraform](#item-2) ⭐️ 8.0/10
3. [Theta: A Foundation Model Trained Directly on Neural Network Weights](#item-3) ⭐️ 8.0/10
4. [Court Filings Allege Dario Amodei Approved Torrenting 5M Books for AI Training](#item-4) ⭐️ 8.0/10
5. [UK AISI: Kimi K3.1 Pro Matches Claude Mythos 5 on Cyber Ranges](#item-5) ⭐️ 8.0/10
6. [Google Releases Anneal: Formal Verification for Rust Programs in Lean 4](#item-6) ⭐️ 8.0/10
7. [Oakland classroom air purifiers linked to lower student absenteeism](#item-7) ⭐️ 7.0/10
8. [OpenAI Publishes Water and Electricity Footprint of AI Queries](#item-8) ⭐️ 7.0/10
9. [LibreOffice downloads and donations surge amid Europe&\#x27;s US tech wariness](#item-9) ⭐️ 7.0/10
10. [Backblaze client&\#x27;s tracking pixel sent user file names to LinkedIn](#item-10) ⭐️ 7.0/10
11. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-11) ⭐️ 7.0/10
12. [Olo: A BeOS-Inspired Desktop Environment for Linux](#item-12) ⭐️ 6.0/10
13. [Zed moves GPUI, its Rust UI framework, into a standalone repository](#item-13) ⭐️ 6.0/10
14. [Elm Article Argues Type Systems Deliver &quot;Proofs for Free&quot;](#item-14) ⭐️ 6.0/10
15. [Ask HN: Best Resources for Learning to Write Well in the AI Era](#item-15) ⭐️ 6.0/10
16. [SwiftCrossUI Brings SwiftUI-Style UI to macOS, Windows, and Linux](#item-16) ⭐️ 6.0/10
17. [arXiv Paper Frames Quantum ECC Attack Around Crypto Block Times](#item-17) ⭐️ 6.0/10
18. [Asterisk Essay Says &\#x27;Ludic Thinking&\#x27; Now Shapes Everyday Social Life](#item-18) ⭐️ 6.0/10
19. [IBM Research&\#x27;s CUGA turns LLM agents event-driven and proactive](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [The Internet Needs New Locks — but Not NSA-Picked Ones](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 8.0/10

A blog post by Christopher Soghoian, “The internet needs new locks. Don&\#x27;t let NSA pick them,” argues that the next generation of internet cryptography should not be chosen through an NSA-influenced process, and the argument drew hundreds of comments on Hacker News. Post-quantum standards will underpin TLS, SSH, messaging and other systems for decades, so any perception that the selection process is captured or opaque can undermine global trust and slow adoption. The debate centers on NIST&\#x27;s PQC picks such as ML-KEM, ML-DSA and SLH-DSA, which are based on lattices and hash functions; the post is an opinion and policy analysis piece rather than a new algorithm or attack.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**Background**: Post-quantum cryptography aims to replace or augment RSA and elliptic-curve cryptography with schemes believed resistant to quantum computers. NIST has run a multi-year international standardization process, selecting algorithms such as ML-KEM for key exchange and ML-DSA and SLH-DSA for signatures. Because the NSA has historically participated in NIST cryptography standards and was linked to the Dual EC DRBG backdoor, critics argue that NSA involvement warrants extra scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://cr.yp.to/talks/2022.11.10/slides-djb-20221110-nsa-4x3.pdf">NSA ’s influence</a></li>

</ul>
</details>

**Discussion**: Commenters split between skepticism of the tech economy, a Bitcoin “canary” argument that secp256k1&\#x27;s survival proves it secure, and pushback that the author is not an independent cryptographer while academic experts broadly support NIST&\#x27;s recommendations; others asked how a backdoor could be independently detected in a published standard.

**Tags**: `#cryptography`, `#post-quantum`, `#NSA`, `#security-policy`, `#NIST`

---

<a id="item-2"></a>
## [HashiCorp Discloses Unauthorized Access to CI Systems Affecting HCP Terraform](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp published security advisory HCSEC-2026-64 \(updated December 9, 2026\) confirming unauthorized access to credentials used in its software build, signing, and distribution systems, alongside a separate unauthorized access incident affecting HCP Terraform. The company has urged customers to pause automated Terraform and Vault upgrades while its investigation continues. Terraform and Vault underpin infrastructure provisioning and secrets management at thousands of organizations, so a compromise of the systems that build and sign those binaries raises supply-chain risk that goes well beyond HashiCorp itself. The incident is also already pushing customers to evaluate or migrate to alternatives, which could reshape the competitive landscape for infrastructure-as-code platforms. HashiCorp&\#x27;s investigation is focused on potential unauthorized access to build, signing, and distribution credentials, and the advisory has been revised at least once as new findings emerged, meaning the full scope of affected artifacts is still unclear. Because HCP Terraform runs were suspended, some teams lost the ability to execute terraform applies, and customers are still asking whether Terraform variables holding secrets or OIDC trust configurations should be treated as compromised.

hackernews · jbrunclik · Dec 9, 17:01 · [Discussion](https://news.ycombinator.com/item?id=50825254)

**Background**: HCP Terraform \(formerly Terraform Cloud\) is HashiCorp&\#x27;s managed service for running Terraform, storing remote state, and collaborating on infrastructure changes, so an outage or suspension directly blocks the workflows teams depend on to provision cloud resources. Software vendors build and cryptographically sign their release binaries using dedicated credentials; if those signing keys are stolen, attackers could potentially publish malicious artifacts that appear legitimate to users and automated upgrade pipelines. HashiCorp is now part of IBM, and its Vault product handles secrets management for many of the same customers.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.hashicorp.com/terraform/cloud-docs">What is HCP Terraform? - HashiCorp Developer</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical of how the incident has been handled, with several customers describing urgent migrations away from HCP Terraform to Scalr, Spacelift, Pulumi Cloud, and from Vault to AWS Secrets Manager. Vendor representatives joined the thread to pitch their Terraform-compatible offerings, while others questioned whether self-hosting would have avoided the exposure and asked whether stored secrets and OIDC trust relationships were at risk.

**Tags**: `#security`, `#terraform`, `#hashicorp`, `#cloud-infrastructure`, `#supply-chain`

---

<a id="item-3"></a>
## [Theta: A Foundation Model Trained Directly on Neural Network Weights](https://weightspacelabs.ai/theta/) ⭐️ 8.0/10

Weight Space Labs has introduced Theta, which it calls a foundation model trained directly on neural network weights instead of on data, using a variational autoencoder to learn a latent space over trained network parameters. The project includes a quick-start workflow that uses Hugging Face inference tooling, according to code shared in the discussion. If the approach scales, it could turn trained neural networks into a learnable data domain, enabling model comparison, generation, or editing without conventional retraining and affecting how developers build and adapt models. For now it is an early research direction, so its main impact is to sharpen debate about weight-space learning and the meaning of &\#x27;foundation model.&\#x27; Theta is implemented as a variational autoencoder over weights, and the public quick start shown in the comments calls a Qwen/Qwen3-Embedding-8B embedding endpoint through Hugging Face. A central caveat raised by commenters is scale: the technique has not been shown to work beyond roughly 3B-parameter models, and one practitioner reported little effect when applying related weight-space programming to much larger quantized models.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**Background**: Weight-space learning treats the parameters of trained neural networks as a data domain: networks can be embedded, compared, generated, or edited without running gradient descent. A variational autoencoder compresses inputs into a latent distribution and reconstructs them, so applying one to weights means learning a compact representation of whole trained networks. The term &\#x27;foundation model&\#x27; usually refers to a large pretrained model that can be adapted to many downstream tasks, which is why some readers question whether an autoencoder over weights fits that label.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50823377">Theta – A foundation model trained on neural network weights ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2603.10090">A Survey of Weight Space Learning: Understanding ...</a></li>

</ul>
</details>

**Discussion**: Commenters were curious but skeptical: they challenged the &\#x27;foundation model&\#x27; label, questioned whether a VAE over weights could really make neural-network training obsolete, and flagged the lack of evidence beyond small models, with one reporting weak results on 35B and larger quantized models versus a 0.8B model. Others cited Geoffrey Hinton&\#x27;s talk on high-bandwidth machine communication and pointed to the quick-start code to clarify what Theta actually does.

**Tags**: `#neural network weights`, `#weight space learning`, `#foundation models`, `#variational autoencoders`, `#AI/ML research`

---

<a id="item-4"></a>
## [Court Filings Allege Dario Amodei Approved Torrenting 5M Books for AI Training](https://twitter.com/i/trending/2130681329087906197) ⭐️ 8.0/10

Court filings in a copyright lawsuit allege that Dario Amodei — now CEO of Anthropic — personally approved torrenting roughly five million books from Library Genesis \(LibGen\) for AI training during his time at OpenAI. The allegation ties a named executive directly to the acquisition of pirated training data, rather than leaving it as an anonymous, systemic practice. The claim puts a name and a face on the long-running question of where large language models&\#x27; training data actually came from, escalating the copyright fight from abstract dataset provenance to personal accountability for AI leaders. It could shape how courts assess liability, how companies document data sourcing, and how the public judges executives who publicly advocate for AI safety. A crucial caveat raised by commenters is timing: the alleged conduct occurred while Amodei was at OpenAI, before Anthropic existed, so headlines labeling him &quot;Anthropic CEO&quot; are anachronistic. Because BitTorrent is a peer-to-peer protocol in which users both download and upload pieces of a file, torrenting involves distributing the material as well as receiving it, which can strengthen a copyright holder&\#x27;s claims beyond mere copying.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**Background**: Library Genesis, or LibGen, is a &quot;shadow library&quot; founded around 2007–2008 that offers free file-sharing access to scholarly articles, academic texts, and general-interest books, largely without publisher permission. BitTorrent is a decentralized peer-to-peer protocol that splits files into pieces so many computers can exchange them efficiently — the act of using it is commonly called &quot;torrenting.&quot; AI companies train large language models on enormous text corpora, and tracking the origin, license, and derivation chain of each source — known as data provenance — has become a major legal and ethical concern for the industry.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Library_Genesis">Library Genesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/BitTorrent">BitTorrent - Wikipedia</a></li>
<li><a href="https://www.dataprovenance.org/">Data Provenance Initiative</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on framing, noting the conduct allegedly happened at OpenAI and that &quot;OpenAI Safety Researcher Dario Amodei&quot; would be a more accurate description. Others drew a parallel to the prosecution of Aaron Swartz, wondered whether the courts would hold him personally liable like any other individual who torrented, and asked whether licensed alternatives — Amazon&\#x27;s Kindle corpus, the Library of Congress — were viable. One commenter raised a &quot;fruit of the poisonous tree&quot; concern, arguing that if scanned books were critical to model quality, that could taint the resulting models legally.

**Tags**: `#AI training data`, `#copyright law`, `#Anthropic`, `#OpenAI`, `#AI ethics`

---

<a id="item-5"></a>
## [UK AISI: Kimi K3.1 Pro Matches Claude Mythos 5 on Cyber Ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐️ 8.0/10

The UK AI Safety Institute \(AISI\) published results from its newly built internal cyber-range evaluations showing that Moonshot AI&\#x27;s Kimi K3.1 Pro performs comparably to Anthropic&\#x27;s Claude Mythos 5 on offensive-cyber tasks. The comparison is notable because it puts an open-weight Chinese model on roughly equal footing with a restricted, security-tuned frontier model from a leading US lab. Government-run, closed cyber evaluations are a rare and substantive data point in an area where public benchmarks are widely considered weak, so the result directly informs how policymakers and labs think about frontier-model offensive-cyber risk. It also sharpens the open-weight debate: capabilities demonstrated by a model whose weights are downloadable cannot be recalled or access-gated the way a restricted model can. The evaluation ran on AISI&\#x27;s own internal ranges rather than a public benchmark, so the underlying tasks and scoring are not reproducible outside the institute, and the results are snapshots of specific model versions. Context worth keeping in mind: Kimi K3.1 Pro is an open-weight multimodal model from Moonshot AI with roughly 2.8T total parameters and about 104B active per token, while Claude Mythos 5 is Anthropic&\#x27;s cybersecurity-focused model that was previously limited to roughly 150 vetted partners.

hackernews · giuliomagnifico · Dec 9, 18:24 · [Discussion](https://news.ycombinator.com/item?id=50826435)

**Background**: The UK AI Safety Institute is a state-backed body that evaluates the risks frontier AI models pose to national security and public safety, including through so-called cyber ranges — simulated networks where models are asked to carry out attack and defence tasks. Such evaluations are meant to catch capabilities that general-purpose benchmarks miss, and they are typically run under controlled conditions and published only in summary form. Kimi K3.1 Pro is Moonshot AI&\#x27;s open-weight flagship with a 1-million-token context window, while Claude Mythos 5 is Anthropic&\#x27;s most capable cybersecurity model.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/">The AI Security Institute (AISI)</a></li>
<li><a href="https://aimodelradar.app/models/kimi-k3-1-pro">Kimi K 3 . 1 Pro — AI Model Radar</a></li>
<li><a href="https://daily.dev/posts/anthropic-lets-you-use-its-scariest-model-just-not-talk-to-it-mx8owk3cm">Anthropic lets you use its scariest model , just not talk to it | daily.dev</a></li>

</ul>
</details>

**Discussion**: Commenters drew an explicit parallel to nuclear weapons, arguing that a nation state could now buy a swarm of models capable of crippling an average small-to-medium company, while others pushed back with deep skepticism about LLM benchmarks in general — even as they found closed, institute-run evaluations more credible than public leaderboards. Several focused on defence, pointing to very fast inference hardware such as Cerebras at around 1500 tokens per second as a potential defensive lever, and one commenter claimed Kimi K3.1 Pro is effectively a Claude distillation, which they find convenient for their own distillation work.

**Tags**: `#AI safety`, `#LLM benchmarks`, `#cybersecurity`, `#frontier models`, `#evaluations`

---

<a id="item-6"></a>
## [Google Releases Anneal: Formal Verification for Rust Programs in Lean 4](https://github.com/google/anneal) ⭐️ 8.0/10

Google has open-sourced Anneal, an experimental formal verifier that translates Rust programs into Lean 4 so that properties about the code can be proved and machine-checked inside the Lean proof assistant. Where rustc only guarantees that safe Rust is memory-safe, Anneal aims to let developers prove that unsafe Rust is free of undefined behavior and obeys explicit contracts, shipping as a cargo-anneal toolchain in an early alpha. Systems code increasingly relies on small amounts of unsafe Rust for performance, and Anneal offers a path to machine-checked guarantees about exactly that code rather than just the safe subset. Its arrival alongside tools like Aeneas, Creusot and Prusti signals formal verification of Rust moving from research prototypes toward something a working Rust developer can actually run. In the current alpha, specifications live out-of-line in Lean modules and are fed in via an untrusted Rust-syntax lowering tool in tools/anneal-spec/, with first-class inline Rust specification syntax listed as roadmap work. The cargo-anneal workflow produces a verification &quot;receipt&quot; and exits with a failure code when a proof obligation is not discharged, but the tool remains experimental with early, limited specifications.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**Background**: Lean 4 is an open-source proof assistant and functional programming language based on the calculus of constructions with inductive types, widely used for formalized mathematics and increasingly for program verification. Formal verification means writing a mathematical specification of what code should do and having a machine check that the implementation provably satisfies it, which is far stronger than testing. Rust makes this tractable because its type system already rules out many bugs in safe code, leaving unsafe blocks, integer/overflow behavior and functional contracts as the interesting targets; projects like Aeneas, Creusot, Prusti and hax pursue similar goals through different translations and proof assistants.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs in...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://computingforgeeks.com/google-anneal-rust-formal-verification/">Google Anneal Tested: Verify Rust Code with Lean 4 ...</a></li>

</ul>
</details>

**Discussion**: The thread drew heavy attention \(742 points, 206 comments\), with the Anneal developer dropping in to note the reveal came earlier than planned. Commenters compared it against Aeneas as a competing Rust-to-Lean verification framework, and others connected it to LLM-assisted game decompilation and to Lean-based SQL verification \(a SQLite proof-of-concept called Belay\), sketching a future of fully verified stateful Rust applications. A notable critique was that the design of the inline specification language — what exactly a programmer must write, such as entry/exit conditions, loop invariants and struct invariants — is still unclear and is one of the key open design questions.

**Tags**: `#Rust`, `#Lean 4`, `#formal verification`, `#program verification`, `#Google`

---

<a id="item-7"></a>
## [Oakland classroom air purifiers linked to lower student absenteeism](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/) ⭐️ 7.0/10

Oakland schools installed air purifiers in classrooms and subsequently recorded measurably lower student absenteeism, according to a report from Oaklandside published on December 4, 2026. The result links a relatively cheap hardware retrofit directly to an attendance outcome that districts already track closely. Absenteeism is one of the few school metrics that administrators, parents and funders all watch, so a low-cost intervention that improves it is far easier to justify than a full HVAC overhaul. If the effect holds up, it gives districts with aging, poorly ventilated buildings a practical lever for both public health and attendance-driven funding formulas. Commenters identified the deployed units as coming from Protect/ED, and one noted surprise that such a small, CFM-constrained device could produce a large effect, speculating that baseline conditions in schools may be worse than assumed. It is also worth remembering that particle filtration does not remove CO2, so purifiers address airborne particulates and pathogens but not the exhaled-CO2 buildup that comes from inadequate outdoor-air ventilation.

hackernews · ceejayoz · Dec 9, 21:16 · [Discussion](https://news.ycombinator.com/item?id=50828982)

**Background**: Classroom air quality is usually assessed with CO2, because exhaled breath is the dominant CO2 source in a crowded room and CO2 levels therefore act as a practical proxy for how much outdoor air is reaching the space; studies of UK classrooms have used nationwide CO2 data exactly this way. Ventilation design targets, such as those in ASHRAE Standard 62.1, set minimum outdoor-air rates per occupant, and the US EPA&\#x27;s indoor air quality guidance for schools treats HVAC filtration and ventilation as the primary levers. Portable HEPA purifiers are the cheap retrofit option: they recirculate and filter room air rather than supplying fresh air, and prior studies in Italian schools reported roughly a 12.5% reduction in absences in classrooms equipped with them.

<details><summary>References</summary>
<ul>
<li><a href="https://smartairfilters.com/en/blog/how-air-purifiers-reduced-student-absences-in-italian-schools/">How Air Purifiers Reduced Student Absences in Italian Schools...</a></li>
<li><a href="https://www.epa.gov/iaq-schools/reference-guide-indoor-air-quality-schools">Reference Guide for Indoor Air Quality in Schools | US EPA Heating, Ventilation and Air-Conditioning Systems, Part of ... Design Guidance for Education Facilities, Version 2 - ASHRAE Design Guidance for Education Facilities: - ASHRAE Ventilation in Schools and Childcare Programs | Ventilation | CDC Indoor Air Quality in Schools: Standards &amp; Monitoring 2026</a></li>
<li><a href="https://www.epa.gov/iaq-schools/heating-ventilation-and-air-conditioning-systems-part-indoor-air-quality-design-tools">Heating, Ventilation and Air-Conditioning Systems, Part of ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters broadly welcomed the finding but pushed on the ventilation side: one argued schools need more oxygen as well as cleaner air, claiming test scores fall later in the day as CO2 accumulates in full rooms. Another questioned how small, CFM-limited units could yield such a large effect, suggesting schools are dirtier than assumed, while others noted institutional resistance to change and described school designs — such as windowless or fully glazed classrooms — that make fresh air hard to get.

**Tags**: `#indoor-air-quality`, `#public-health`, `#HVAC-ventilation`, `#education`, `#CO2-monitoring`

---

<a id="item-8"></a>
## [OpenAI Publishes Water and Electricity Footprint of AI Queries](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) ⭐️ 7.0/10

OpenAI published a research page titled &quot;How much water and electricity does AI use?&quot; that estimates the energy, water, and carbon emissions associated with answering individual ChatGPT and Codex queries. The disclosure also lays out the methodology behind the estimates and the limits of what those per-query numbers can and cannot tell you. It gives the public, regulators, and researchers an official, citable transparency artifact for one of the most contested questions in the AI sustainability debate, replacing third-party guesswork with operator-provided figures. As AI data-center buildout accelerates and local water and grid conflicts intensify, how these numbers are measured and framed will shape permitting fights and corporate climate reporting. The headline per-query figures are inherently averaged and context-dependent: results vary with model size, query length, and the local grid mix and climate of the data center serving the request. Technically minded readers should note that operator disclosures of this kind typically rely on efficiency ratios such as PUE and WUE plus an assumed grid carbon intensity, which is exactly where accounting choices become contentious.

hackernews · tedsanders · Dec 9, 21:02 · [Discussion](https://news.ycombinator.com/item?id=50828791)

**Background**: Data-center environmental impact is usually tracked with two efficiency metrics: Power Usage Effectiveness \(PUE\), the ratio of total facility power to power delivered to IT equipment, and Water Usage Effectiveness \(WUE\), typically liters of water consumed per kilowatt-hour of IT load. A second debate concerns emissions attribution: &quot;average&quot; accounting splits a grid&\#x27;s electricity mix proportionally, while &quot;marginal&quot; accounting asks which specific generator ramps up when new load is added — a distinction that can change a facility&\#x27;s reported footprint dramatically. Per-query estimates are hard to measure directly, so researchers often benchmark model inference energy and then multiply by these facility-level ratios and local grid factors.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/how-much-water-and-electricity-does-ai-use/">How much water and electricity does AI use? | OpenAI</a></li>
<li><a href="https://watttime.org/data-science/data-signals/average-vs-marginal/">Average vs. Marginal Emissions - WattTime</a></li>
<li><a href="https://arxiv.org/html/2505.09598">How Hungry is AI ? Benchmarking Energy , Water , and Carbon...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread pushed back on the framing rather than the numbers: the top comment argued that average versus marginal accounting determines whether adding load to a hydro-heavy grid like Washington&\#x27;s is clean or dirty. Others shifted the question from global per-query averages to local watershed impact, citing the shrinking Great Salt Lake, and one commenter contextualized data centers against golf courses \(roughly 1.46 billion gallons per day versus 47.8 million\), while another noted that water is effectively free and abundant in some regions but tightly regulated in others, making raw gallon counts a poor proxy for harm.

**Tags**: `#AI energy use`, `#data centers`, `#sustainability`, `#environmental impact`, `#OpenAI`

---

<a id="item-9"></a>
## [LibreOffice downloads and donations surge amid Europe&\#x27;s US tech wariness](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) ⭐️ 7.0/10

The Register reports that LibreOffice has seen a surge in both downloads and donations, which it frames as a sign that European organizations and individual users are reconsidering their dependence on US software ecosystems such as Microsoft Office. The article does not cite specific download or donation figures, presenting the trend mainly through the lens of growing European interest in tech sovereignty. The story lands in the middle of a broader European policy push — including the EU&\#x27;s Open Source Strategy under its Tech Sovereignty Package — to reduce reliance on non-EU providers for critical digital infrastructure. If the surge reflects real organizational migration rather than curiosity, it could translate into public-sector procurement shifts and stronger funding for open-source office tooling that millions of users depend on. Download counts and donation totals are rough proxies at best: they are self-reported by the project, do not distinguish individual from organizational adopters, and cannot reveal users&\#x27; motivations for switching. Earlier spikes in LibreOffice downloads have also been attributed to causes unrelated to politics, such as automated package installs, so the article&\#x27;s political framing is inferential rather than measured.

hackernews · gsky · Dec 9, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50827884)

**Background**: LibreOffice is a free, open-source office productivity suite maintained by The Document Foundation and derived from the older OpenOffice.org project; it is the leading non-proprietary alternative to Microsoft Office on the desktop. It is funded largely through donations rather than license sales, so a rise in contributions matters as much as a rise in users. The wider context is &\#x27;digital&\#x27; or &\#x27;technological sovereignty&\#x27; — the idea that states and organizations should have meaningful control over the digital infrastructure, data and software they depend on, aligned with their own laws and interests — a concept the EU has increasingly tied to open-source policy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technological_sovereignty">Technological sovereignty - Wikipedia</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/eu-tech-sovereignty">Strengthening Europe’s tech sovereignty | Shaping Europe’s ...</a></li>
<li><a href="https://interoperable-europe.ec.europa.eu/interoperable-europe/news/tech-sovereignty-package-eu-open-source-strategy">Tech Sovereignty Package: EU Open Source Strategy</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely agreed that the hard part is not swapping desktop apps but escaping the wider Microsoft ecosystem — email, calendars, meetings, enterprise policy controls and data residency — with one noting the suite is a lever for organizational control and a convenient outsourcing of a complex commodity. Several pushed back on the article&\#x27;s political framing, pointing out that most downloads are individual and of unknown motive, and recalling a previous spike attributed to an automated package installation. Others argued open-source office software should have reached near feature parity a decade ago, and one questioned whether running the real local Microsoft Office under Wine deserves more attention.

**Tags**: `#open-source`, `#LibreOffice`, `#Microsoft Office`, `#tech sovereignty`, `#Europe`

---

<a id="item-10"></a>
## [Backblaze client&\#x27;s tracking pixel sent user file names to LinkedIn](https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/) ⭐️ 7.0/10

A Backblaze customer discovered that the backup service&\#x27;s desktop client contained an embedded tracking pixel that transmitted users&\#x27; file names to LinkedIn, as reported by Ars Technica. The finding turned a routine piece of marketing/analytics telemetry into a concrete data-leak incident affecting users of a widely used consumer backup product. File names are unusually revealing metadata — they can expose medical conditions, legal disputes, financial records or intimate personal details even when file contents stay encrypted. Because backup software is designed to see every file on a device, this incident highlights how much trust users place in such tools and why telemetry in them deserves far stricter scrutiny. Tracking pixels work by forcing the client to fetch a remote image, so any data encoded in the request URL — such as a file name passed as a query parameter — is logged by the receiving server without any dedicated data-sharing feature. It is not clear from the reporting how long the pixel was active, what LinkedIn retained, or how Backblaze has responded; users of the consumer backup product cannot easily opt out of such embedded assets, though the B2 object-storage side can be used with third-party tools.

hackernews · mikestew · Dec 9, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50828924)

**Background**: A tracking pixel is a tiny, often invisible image embedded in a page or app that phones home to a third-party server when it loads; the server learns that you opened something and can log whatever identifying data is attached to the request. Backblaze is best known for its unlimited personal computer backup client, which continuously uploads files from a user&\#x27;s machine, and for Backblaze B2, a cheaper S3-compatible object storage service. Telemetry — data software quietly sends about how it is used — is common across the industry and generally beneficial for debugging, but it carries privacy risk because seemingly innocuous fields like file names are highly revelatory of personal behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://secria.me/blog/what-is-a-tracking-pixel/">What is a tracking pixel ? How it works and how to block it | Secria</a></li>
<li><a href="https://www.expressvpn.com/blog/what-is-tracking-pixel/">What is a tracking pixel , and how to protect your privacy</a></li>
<li><a href="https://arxiv.org/pdf/1712.01524v1.pdf">Collecting Telemetry Data Privately - arXiv.org</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters reacted with alarm, with one describing it as the kind of thing that makes a browser-level malware scanner feel necessary, and another noting that major retail sites also load assets from licdn.com, Pinterest and Facebook that can be blocked with uMatrix without breaking checkout — raising the question of what LinkedIn does with file names and purchase data. Others offered practical workarounds, such as treating Backblaze B2 as &quot;dumb storage&quot; behind restic, and one European user said they are leaving over US data jurisdiction and a price rise from $5 a month to €115 a year, planning to self-manage backups with Borgbackup or Restic. A duplicate submission of the story was also flagged in the thread.

**Tags**: `#privacy`, `#security`, `#tracking-pixel`, `#backblaze`, `#data-leak`

---

<a id="item-11"></a>
## [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

Alex Garcia launched dbshare.town, a web platform that stores public SQLite database files directly in each user&\#x27;s own AT Protocol PDS \(Personal Data Server\) and uses the newly beta-released Spaces mechanism, which entered public beta on December 1st, to support private databases. Users sign in with their existing Bluesky handle and get stable blob URLs built from their DID plus a content hash, with an &quot;Open in Datasette Lite&quot; option for browsing the data in the browser. This demonstrates that AT Protocol&\#x27;s PDS layer can serve as general-purpose, user-owned file hosting rather than just a backend for social posts, images and videos, and that the new Spaces mechanism makes non-public data practical. It is an early example of the decentralized-web stack being reused for data publishing and sharing, which could inspire other non-social applications on Bluesky&\#x27;s network. Database files are fetched through the com.atproto.sync.getBlob endpoint with a ?did= parameter identifying the account and a &amp;cid= content hash, and because Bluesky&\#x27;s PDS serves open CORS headers, browser-based tools like Datasette Lite can load them directly; Simon Willison notes the &amp;name= parameter is not documented in the getBlob spec and may exist only to make the URL end in .db. The platform is early-stage, so adoption and long-term durability of blobs on PDS hosts remain open questions.

rss · Simon Willison · Dec 9, 04:01

**Background**: AT Protocol is the decentralized protocol behind Bluesky; each account lives on a Personal Data Server \(PDS\) that hosts the user&\#x27;s repository, handles authentication and stores blobs, which is why a user&\#x27;s files can live under their own identity rather than on a central service. Spaces are a newer AT Protocol feature that provides namespaced containers for non-public data, visible only to members while keeping the portable identity and interoperable data benefits of atproto. SQLite is a single-file embedded database format, and Datasette Lite is a WebAssembly build of the Datasette tool that can open such a file entirely in the browser.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/guides/spaces">Spaces - AT Protocol</a></li>
<li><a href="https://atproto.com/specs/account">Accounts - AT Protocol</a></li>
<li><a href="https://proglib.io/p/kak-opublikovat-sqlite-bazu-v-at-protocol-bez-svoego-servera-2026-12-09">Как опубликовать SQLite -базу в AT Protocol без своего сервера</a></li>

</ul>
</details>

**Tags**: `#sqlite`, `#at-protocol`, `#bluesky`, `#decentralized-web`, `#data-sharing`

---

<a id="item-12"></a>
## [Olo: A BeOS-Inspired Desktop Environment for Linux](https://olo-desktop.com/) ⭐️ 6.0/10

A developer going by benlm has published Olo \(olo-desktop.com\), a new BeOS-inspired desktop environment for Linux that offers a complete graphical shell with a clean, nineties-style interface. The author notes in the Hacker News thread that the project began as something he wanted purely for himself and remains his daily driver, with him adding features rapidly as he needs them. Olo adds to a small but persistent stream of alternative Linux desktops that reject the GNOME/KDE convergence model, and its warm reception shows real appetite for distinctive, low-distraction UI metaphors rather than web-style app chrome. It also illustrates a new pattern of single-developer desktop projects assembled quickly with AI assistance. The author explicitly warns that users should expect bugs and rough edges, describing Olo as a personal effort rather than a polished product, and notes that some of the work is done by AI agents he directs. Commenters also flagged odd, seemingly machine-generated copy on the project page, and the site showcases automatically switching dark-mode screenshots.

hackernews · akka47 · Dec 9, 21:29 · [Discussion](https://news.ycombinator.com/item?id=50829167)

**Background**: BeOS was a discontinued personal-computer operating system built by Be Inc. from the mid-1990s, designed around multitasking, multithreading and a responsive graphical user interface; Be Inc. never gained significant market share and Palm acquired its assets in 2001. Open-source successors such as Haiku have kept the design alive. A Linux desktop environment is the full graphical layer — windows, panels, menus and settings — that sits on top of the operating system, as opposed to a simple command-line shell.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Be_Operating_System">Be Operating System</a></li>
<li><a href="https://en.wikipedia.org/wiki/BeOS">BeOS - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment was largely positive, with commenters praising the &quot;pretty&quot; nineties-style UI and arguing that desktop software went wrong when apps became websites in skinned browsers; one user linked their own BeOS/Haiku-inspired projects, Aizome and the Sekka NixOS-based distribution. The main criticism was that such &quot;vibecoded&quot; projects rarely offer long-term support and maintenance, and some found the AI-flavored wording on the site hard to parse.

**Tags**: `#linux`, `#desktop-environment`, `#beos`, `#ui-design`, `#open-source`

---

<a id="item-13"></a>
## [Zed moves GPUI, its Rust UI framework, into a standalone repository](https://zed.dev/blog/gpui-own-repository) ⭐️ 6.0/10

Zed announced on its blog that GPUI, the GPU-accelerated Rust UI framework that powers the Zed editor, now lives in its own standalone repository rather than inside the main Zed codebase. The split is primarily organizational but makes the framework easier for outside projects to adopt, clone, and contribute to. Extracting GPUI signals that Zed wants it treated as a general-purpose Rust desktop UI toolkit rather than an internal implementation detail, putting it more directly alongside options like egui, Iced, Slint and Qt. It also lowers the barrier for third-party apps and component ecosystems, since developers no longer need to vendor or track the entire Zed monorepo to use the framework. GPUI is still pre-1.0 and its own documentation warns that breaking changes between versions are common, so production adoption carries upgrade risk. It is a hybrid immediate-and-retained-mode, GPU-accelerated framework designed for native desktop applications, and a third-party layer called GPUI Kit already offers 75+ components, WebAssembly support, accessibility and UI testing on top of it.

hackernews · vquemener · Dec 9, 19:05 · [Discussion](https://news.ycombinator.com/item?id=50827147)

**Background**: GPUI was built by Zed Industries to render the Zed code editor, using the GPU to draw interface elements for fast, low-latency performance in Rust. Because it grew up inside Zed&\#x27;s monorepo, outside developers who wanted to reuse it had to pull in the whole editor codebase, which discouraged experimentation. Splitting a framework into its own repository is a standard step for open-source projects aiming to build an independent contributor and user community, and Zed has recently been promoting GPUI alongside its Delta product.

<details><summary>References</summary>
<ul>
<li><a href="https://gpui.rs/">GPUI</a></li>
<li><a href="https://www.phoronix.com/news/Zed-Splits-Out-GPUI">Zed Editor Splits Out Its GPUI Rust UI Framework - Phoronix</a></li>
<li><a href="https://docs.rs/gpui/latest/gpui/">gpui - Rust - Docs.rs</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters mainly probed fitness for purpose: a native Mac developer asked when GPUI should be chosen over Swift plus AppKit, and another building a cross-platform, LiveView-style framework concluded GPUI is very well designed but intended only for local native software. A side thread drew praise for Zed after GitHub warned that the repository has a contributor the commenter had previously blocked, identified as Joshua Moon, while another user linked a previous HN discussion of the same topic.

**Tags**: `#rust`, `#gpui`, `#ui-frameworks`, `#zed`, `#open-source`

---

<a id="item-14"></a>
## [Elm Article Argues Type Systems Deliver &quot;Proofs for Free&quot;](https://elm-lang.org/news/proofs-for-free) ⭐️ 6.0/10

The Elm language&\#x27;s official site published an article titled &quot;Proofs for Free&quot; arguing that simply writing code in Elm gives programmers correctness guarantees automatically, drawing on Turing Award winner Robin Milner&\#x27;s results on type soundness, type inference and abstraction. The post, which briefly walks through four such results before comparing &quot;proofs for free&quot; with testing and with proof assistants, was picked up on Hacker News. The piece reopens a long-running debate about what static type systems actually buy you, which matters to teams choosing between typed functional languages and mainstream options like TypeScript or Python for reliability-critical code. It also feeds a broader argument among developers that compiler-checked guarantees should complement or replace large unit-test suites. Elm&\#x27;s concrete promises are narrower than full functional correctness: no runtime exceptions in practice \(thanks to no null/undefined, errors-as-data and a sound type system\), 100% immutable data, and type-driven enforcement of semantic versioning across packages. The article&\#x27;s own framing compares its &quot;free&quot; theorems against heavyweight proof assistants, which require explicit machine-checked proofs, and against testing, which only samples behavior.

hackernews · benrutter · Dec 9, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50826406)

**Background**: Elm is a purely functional, statically typed language for building web user interfaces that compiles to JavaScript; it is known for advertising &quot;no runtime exceptions in practice&quot; and for using its type system to enforce semantic versioning in packages. The title echoes Philip Wadler&\#x27;s influential 1989 paper &quot;Theorems for Free,&quot; which showed that sufficiently polymorphic type signatures constrain what an implementation can possibly do — an idea known as parametricity. Proof assistants such as Coq, Agda or Lean sit at the other extreme: they let you prove arbitrary properties, but every proof must be written by hand.

<details><summary>References</summary>
<ul>
<li><a href="https://elm-lang.org/news/proofs-for-free">Proofs for Free</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elm_%28programming_language%29">Elm (programming language) - Wikipedia</a></li>
<li><a href="https://dev.to/lucamug/elms-guarantees-13e4">Elm&#x27;s guarantees - DEV Community</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical of the framing: cvoss argued the article oversells the word &quot;correct,&quot; since good functional languages make programs safe with respect to a few key properties rather than correct, and additional guarantees are not free. whage shared a positive production experience building a patient-appointment dashboard in Elm, raphlinus noted the title&\#x27;s debt to Wadler&\#x27;s 1989 paper and found the arguments similar, while neilellis suggested that with developers shipping dozens of PRs a day, compiler-based &quot;confidence checkers&quot; are increasingly needed beyond unit tests.

**Tags**: `#Elm`, `#functional programming`, `#type systems`, `#formal verification`, `#programming languages`

---

<a id="item-15"></a>
## [Ask HN: Best Resources for Learning to Write Well in the AI Era](https://news.ycombinator.com/item?id=50820868) ⭐️ 6.0/10

An Ask HN thread that reached 233 points and 173 comments asked where writers can find books, courses, and examples for learning clear technical and general-audience prose, given that search results are increasingly polluted by AI-generated text. Commenters responded with a concrete, canonical reading list plus specific craft techniques rather than generic advice. The thread reflects a growing concern that AI-generated content is degrading the usefulness of web search as a learning resource, pushing writers back toward vetted books and human-curated guides. For engineers and technical writers who must explain complex work to stakeholders and general readers, the crowd-sourced list offers a practical starting point that does not depend on search quality. Recommendations include William Zinsser&\#x27;s On Writing Well, Joseph M. Williams&\#x27;s Style: Lessons in Clarity and Grace, Verlyn Klinkenborg&\#x27;s Several Short Sentences About Writing, Steven Pinker&\#x27;s The Sense of Style, Strunk and White&\#x27;s The Elements of Style, and the U.S. Federal Plain Language Guidelines, alongside developer-focused titles such as Docs for Developers and Writing for Developers. The most-quoted craft tip came from Gary Provost&\#x27;s Make Every Word Count, illustrating how varying sentence length creates rhythm instead of monotony.

hackernews · mobiuscog · Dec 9, 10:29

**Background**: Ask HN is a recurring Hacker News format where users pose open questions to the community, and the resulting threads often become de facto curated resource lists. Technical writing is an increasingly valued skill in software engineering, since design documents, RFCs, and postmortems determine how decisions are understood and adopted. The poster&\#x27;s premise — that AI-generated and AI-edited articles have made search results less trustworthy as writing models — is what gives this otherwise familiar book-list thread its timeliness.

**Discussion**: Sentiment was overwhelmingly positive and additive, with commenters piling on recommendations rather than debating each other. Several people singled out Williams&\#x27;s Style: Lessons in Clarity and Grace, with one calling it &quot;the Expert C Programming of written English,&quot; while others emphasized developer-specific resources like Docs for Developers and blog posts on becoming a better writer as a software engineer. The recurring theme was that classic, human-written style guides remain the most reliable teachers.

**Tags**: `#writing`, `#technical-writing`, `#communication`, `#learning-resources`, `#hacker-news`

---

<a id="item-16"></a>
## [SwiftCrossUI Brings SwiftUI-Style UI to macOS, Windows, and Linux](https://swiftcrossui.dev/) ⭐️ 6.0/10

SwiftCrossUI is an open-source, SwiftUI-inspired declarative UI framework that lets developers build apps in Swift \(5.10+\) and run them on macOS, Windows, and Linux from a single codebase. The project&\#x27;s site was discussed on Hacker News, where the 45-comment thread focused on how closely it should mirror Apple&\#x27;s SwiftUI API. Swift&\#x27;s cross-platform story has so far been dominated by server-side and command-line work, so a UI layer covering all three major desktop operating systems lowers the barrier for Apple-platform developers to ship their apps on Windows and Linux without rewriting them in another language. It also positions SwiftCrossUI as a desktop-oriented alternative to Skip, which targets iOS and Android instead. The project explicitly states that it &quot;does not attempt to replicate SwiftUI&\#x27;s API perfectly,&quot; and commenters noted that newer Apple-specific APIs such as the Liquid Glass additions are not present. Because it renders with each platform&\#x27;s own widgets rather than a shared drawing engine, highly custom UI that relies on escaping to native controls \(custom text views, tables and similar\) is where its limits are most likely to show.

hackernews · frizlab · Dec 9, 13:57 · [Discussion](https://news.ycombinator.com/item?id=50822639)

**Background**: SwiftUI is Apple&\#x27;s declarative framework for building user interfaces, but it only runs on Apple platforms such as iOS and macOS. Developers who want a single Swift codebase on other systems generally have to choose between reimplementing the UI or using a translation tool. Skip, the main comparison point in the discussion, transpiles Swift and SwiftUI into Kotlin and Jetpack Compose so an app runs as native SwiftUI on iOS and native Compose on Android, whereas SwiftCrossUI instead targets desktop operating systems directly.

<details><summary>References</summary>
<ul>
<li><a href="https://swiftcrossui.dev/">SwiftCrossUI</a></li>
<li><a href="https://github.com/moreSwift/swift-cross-ui">moreSwift/ swift - cross - ui : A cross - platform declarative UI framework ...</a></li>
<li><a href="https://skip.dev/">Skip: One Swift Codebase. Two Native Platforms.</a></li>

</ul>
</details>

**Discussion**: Commenters pressed on API fidelity, arguing that the main audience is existing iOS developers hoping to recompile SwiftUI apps for other platforms, so deliberately diverging from Apple&\#x27;s API undermines that use case. Others asked how far custom UI can be carried across platforms and how gaps in SwiftUI \(text views, tables\) are handled, and suggested publishing a reference list of unsupported SwiftUI features.

**Tags**: `#Swift`, `#cross-platform`, `#UI framework`, `#SwiftUI`, `#open source`

---

<a id="item-17"></a>
## [arXiv Paper Frames Quantum ECC Attack Around Crypto Block Times](https://arxiv.org/abs/2612.13694) ⭐️ 6.0/10

A new arXiv preprint \(2612.13694\) argues that a fleet of cryptographically relevant quantum computers — cited at 13 machines of roughly 1450 logical qubits each — could run Shor&\#x27;s algorithm against elliptic-curve keys fast enough to land within the block times of most cryptocurrencies. The work estimates an attack on P-256 needs about 1457 logical qubits and 39 million Toffoli gates, a scale far beyond any existing machine. The paper shifts the quantum threat framing from &quot;someday&quot; to &quot;within one block confirmation window,&quot; which matters for chains where a public key becomes exposed once a transaction is broadcast. In practice it mostly underscores how unprepared current blockchains are for post-quantum migration rather than describing an attack anyone can mount today. The attack presumes a fleet of CRQCs rather than a single device, and the &quot;classical networking&quot; in the abstract refers to coordination between quantum machines, not a classical shortcut. The gap is stark: the largest logical-qubit demonstrations are in the tens \(commenters cite 48 as a record and 8 or fewer for most systems\), while the paper&\#x27;s circuit requires 1457 fault-tolerant logical qubits backed by millions of physical qubits.

hackernews · fbrusch · Dec 9, 12:34 · [Discussion](https://news.ycombinator.com/item?id=50821821)

**Background**: Elliptic-curve cryptography \(ECC\) underpins most cryptocurrency signatures and much of TLS; Shor&\#x27;s algorithm can, in principle, solve the discrete logarithm problem it relies on, given a sufficiently large fault-tolerant quantum computer. Such a machine is called a cryptographically relevant quantum computer \(CRQC\), and it is generally measured in logical qubits — error-corrected units that each require many physical qubits. Because blockchains reveal public keys during transaction signing, a fast enough quantum attack could theoretically derive a private key before a transaction is confirmed, which is the timing angle this preprint explores.

<details><summary>References</summary>
<ul>
<li><a href="https://embargo.splunk.com/en_us/blog/learn/crqcs-cryptographically-relevant-quantum-computers.html">Cryptographically Relevant Quantum Computers ... | Splunk</a></li>
<li><a href="https://www.paloaltonetworks.com/cyberpedia/crqcs-cryptographically-relevant-quantum-computers">Brief: Cryptographically Relevant Quantum Computers (CRQC)</a></li>
<li><a href="https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc">Migration to Post-Quantum Cryptography - NCCoE</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical of the practical significance: tristanj noted the attack needs 13 machines of 1450 logical qubits each versus a current record of 48, and jameskilton pointed out most systems today have only 1-2 logical qubits. tptacek argued the threat is essentially binary — a CRQC is existential for all non-post-quantum cryptography — and that the paper does not address the real question of whether one is imminent within five years, while layer8 clarified there is no classical attack hiding in the paper and the physical-qubit requirement is wildly out of reach. theturtletalks added a separate worry that draining Satoshi&\#x27;s early wallets would itself be an existential signal for Bitcoin.

**Tags**: `#quantum-computing`, `#cryptography`, `#elliptic-curve-cryptography`, `#bitcoin`, `#post-quantum-cryptography`

---

<a id="item-18"></a>
## [Asterisk Essay Says &\#x27;Ludic Thinking&\#x27; Now Shapes Everyday Social Life](https://asteriskmag.com/issues/16/we-are-all-playable-characters) ⭐️ 6.0/10

Asterisk Magazine&\#x27;s issue 16 features an essay titled &quot;We Are All Playable Characters&quot; arguing that game-derived concepts — treating others as playable characters or NPCs, and casting oneself as the &quot;main character&quot; — have become a pervasive lens for interpreting social life. The piece drew an 83-comment Hacker News discussion that scrutinized its historical claims and offered alternative readings of NPC theory. Game vocabulary is increasingly how people describe ordinary social behavior, and labels like &quot;NPC&quot; can quietly dehumanize those they are applied to. The essay sits within a wider conversation about how platform and game metaphors reshape how we judge other people&\#x27;s agency and inner life. The essay traces ludic thinking back to Plato before jumping to contemporary video games, a leap several commenters found unconvincing, and it notes the asymmetry in which being a &quot;main character&quot; is aspirational while &quot;soy boy&quot; functions as an insult. It is cultural criticism rather than research: &quot;main character syndrome&quot; is a social-media coinage, not a recognized diagnosis by the WHO or the American Psychiatric Association.

hackernews · theanonymousone · Dec 9, 08:25 · [Discussion](https://news.ycombinator.com/item?id=50820041)

**Background**: &quot;Ludic&quot; simply means relating to play and games, so &quot;ludic thinking&quot; refers to interpreting situations through game mechanics such as rules, roles, and win conditions. An NPC, or non-player character, is a figure in a video game controlled by the software rather than a human player, and around 2016 an internet meme called &quot;NPC theory&quot; turned that term into an insult implying some people lack independent thought. &quot;Main character syndrome,&quot; meanwhile, emerged on social media to describe people who cast themselves as the protagonist of every situation at others&\#x27; expense. Asterisk Magazine is a print and online publication devoted to long-form essays on ideas and culture.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Main_character_syndrome">Main character syndrome - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=DY-fV1WQYwY">The NPC Theory Iceberg Explained - YouTube</a></li>
<li><a href="https://en.wikipedia.org/wiki/Philosophical_zombie">Philosophical zombie - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters largely pushed back on the essay&\#x27;s loose historical framing, with one objecting that invoking Plato and then modern games conflates traditions that share little. The most substantive counterpoint came from numpad0, who argued the memefied version of NPC theory is backwards: the NPC represents the environment and the rules of the game, so the entities defining the game are the true NPCs, not passive people. Others added references, pointing to Tony Tulathimutte&\#x27;s story &quot;Main Character&quot; and framing the shift as one from punishment-based power to disciplinary power to &quot;gamified power&quot; based on self-optimization.

**Tags**: `#game-design`, `#cultural-commentary`, `#npc-theory`, `#media-analysis`, `#hacker-news-discussion`

---

<a id="item-19"></a>
## [IBM Research&\#x27;s CUGA turns LLM agents event-driven and proactive](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up) ⭐️ 6.0/10

IBM Research published a blog post on Hugging Face introducing CUGA, an agent design in which the agent listens for incoming events, takes action on its own, and then reports results back asynchronously rather than only responding when a human types a prompt. The post frames this as a three-stage loop — listen, act, report back — that lets LLM agents run proactively in the background. Most LLM agents today are purely reactive, so shifting to an event-driven, proactive model is a prerequisite for agents that monitor systems, handle background workflows, or act on alerts without a human in the loop. If the pattern holds up, it points toward agents that function more like always-on services than chat interfaces. The blog post is largely a conceptual and architectural framing rather than an evaluation, offering no rigorous benchmarks of its own. The underlying CUGA system is open source and is described in IBM&\#x27;s arXiv paper as a Configurable Generalist Agent aimed at enterprise environments, with IBM reporting strong results on the AppWorld benchmark.

rss · HuggingFace Blog · Dec 9, 17:04

**Background**: CUGA stands for Configurable Generalist Agent, an IBM Research project building a general-purpose agent that can operate a computer to complete enterprise tasks. AppWorld is a benchmark of simulated everyday and business tasks used to compare such agents. Event-driven agents differ from the usual request-response pattern: instead of waiting for a prompt, they subscribe to triggers such as alerts, notifications, or state changes and decide when to act.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/spaces/ibm-research/cuga-agent">CUGA Agent - a Hugging Face Space by ibm - research</a></li>
<li><a href="https://arxiv.org/html/2503.01861v2">Towards Enterprise-Ready Computer Using Generalist Agent</a></li>
<li><a href="https://pub.towardsai.net/cuga-ibm-researchs-open-source-generalist-agent-framework-a-deep-technical-dive-f86899b3114b">CUGA : IBM Research ’s Open-Source Generalist Agent ... | Towards AI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#LLM agents`, `#event-driven architecture`, `#IBM Research`, `#agentic workflows`

---