---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 42 items, 20 important content pieces were selected

---

1. [Redis confirms GitHub accounts hijacked to reach package signing key](#item-1) ⭐️ 8.0/10
2. [Cockroach Labs turns new CockroachDB releases closed source](#item-2) ⭐️ 8.0/10
3. [Google launches Gemini Helium, a faster, token-efficient Gemini model](#item-3) ⭐️ 8.0/10
4. [Anthropic Releases Rattle, a Rust-Like Language Built for Verified AI-Written Code](#item-4) ⭐️ 8.0/10
5. [libjpeg-turbo Maintainer Warns of Uncertain Future and Funding Gaps](#item-5) ⭐️ 8.0/10
6. [HMRC hack exposed data of 8.5 million people, but victims were never told](#item-6) ⭐️ 8.0/10
7. [Hamel&\#x27;s Critique: AI Benchmarks Are Unreliable and Easily Gamed](#item-7) ⭐️ 8.0/10
8. [Anna&\#x27;s Archive Goes Dark, Renewing Debate Over Digital Book Preservation](#item-8) ⭐️ 8.0/10
9. [ATor Dashboard Triages the Health of Anna&\#x27;s Archive&\#x27;s Torrent Swarms](#item-9) ⭐️ 7.0/10
10. [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Vision-Language Model](#item-10) ⭐️ 7.0/10
11. [chonk.cpp hits 107.9 tok/s on one RTX 3090 with Mistral 5 Nano 95B](#item-11) ⭐️ 7.0/10
12. [OpenAI ships GPT-Live-1.2 with full-duplex video in ChatGPT and API](#item-12) ⭐️ 7.0/10
13. [Gemma 4 runs 1.5x faster with 13.2x less energy via LiteRT accelerators](#item-13) ⭐️ 7.0/10
14. [Ask HN: Do Licenses Still Mean Anything When AI Ingests Everything?](#item-14) ⭐️ 7.0/10
15. [Datasette Advent Day 18: plugins to search Socrata portals and import data from URLs](#item-15) ⭐️ 7.0/10
16. [Unsloth v0.1.937-beta adds MCP app connections and faster inference](#item-16) ⭐️ 6.0/10
17. [Report Claims GTA VI Runs at 30 FPS on Linux Via Proton](#item-17) ⭐️ 6.0/10
18. [Swarmholler: Offline SQLite Search Over Anna&\#x27;s Archive Catalog Dumps](#item-18) ⭐️ 6.0/10
19. [Ask HN: Should Hacker News add its own native /meet page?](#item-19) ⭐️ 6.0/10
20. [NVIDIA Shows Arabic Prompts Can Cut Nemotron 3.5 Transcribe Arabic WER](#item-20) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Redis confirms GitHub accounts hijacked to reach package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed that hijacked GitHub accounts were used to push malicious workflows that dumped secrets, and that the intrusion reached the signing key used for its Linux APT package repository. The disclosure follows a widely-read Hacker News thread \(428 points, 104 comments\) about the compromise of a major open-source project&\#x27;s release pipeline. Redis is a widely deployed open-source data store, so control of its package signing key puts every downstream user who installs or updates via the APT repository at risk of receiving a tampered package. The incident reinforces that CI/CD secrets and release credentials are now a primary supply-chain attack surface, not a secondary operational concern. The attack path ran through malicious GitHub Actions workflows pushed from compromised accounts, which exfiltrated secrets that ultimately provided access to the signing key behind the Linux APT repository. The practical consequence is that consumers must treat packages signed during the exposure window as untrusted until Redis publishes rotation details and updated fingerprints.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**Background**: Package signing attaches a cryptographic signature to a software package so that users and package managers can verify its origin and confirm it was not altered after release; the protection only holds if the signing key stays secret. CI/CD systems such as GitHub Actions must hold powerful credentials to publish artifacts and deploy infrastructure, which makes them a recurring target: a compromised account or a malicious workflow can quietly read those secrets. Because distributions like Debian and Ubuntu trust a project&\#x27;s repository key, a leak of that key undermines the entire trust chain from maintainer to end user.

<details><summary>References</summary>
<ul>
<li><a href="https://nhimg.org/glossary/package-signing/">What Is Package Signing? Definition &amp; Examples</a></li>
<li><a href="https://infisical.com/blog/secrets-management-cicd">How to manage secrets in CI/CD pipelines? - infisical.com</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.01262018.pdf">Security Considerations for Code Signing - NIST</a></li>

</ul>
</details>

**Discussion**: Commenters converged on the view that CI/CD secrets are the perennial weak point, with one arguing that a second factor for sensitive read/write credentials, especially for package publishing and infrastructure deployment, should become standard practice. Others noted that GitHub-hosted workflows and tests are a common attack vector, and one asked pointedly why a personal GitHub account seems better protected than corporate ones.

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#github`, `#ci-cd`

---

<a id="item-2"></a>
## [Cockroach Labs turns new CockroachDB releases closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs published a blog post announcing that future versions of CockroachDB will be released as closed source, ending the open-core distribution model the company has used since it moved the database to the Business Source License in 2019. The change applies to new releases; code already published under the BSL that has since converted to Apache 2.0 remains open. CockroachDB is a widely deployed distributed SQL database, so removing source access affects teams that depend on it for security auditing, emergency patching, and building internal forks. The move also fits a broader industry pattern of infrastructure vendors tightening licenses, following similar shifts from HashiCorp and Elastic, and it leaves community and vendor forks as the main open alternatives. Community members noted that v23.1.28 was the last Business Source release and that it was re-licensed as Apache 2.0 in April 2026, meaning previously published code stays permissively licensed even as new versions go proprietary. They also identified Oxide Computer&\#x27;s fork tracking version 22.1 and a private CockroachDB fork maintained by Cloudflare, whose Durable Objects product depends on it.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**Background**: CockroachDB is a distributed SQL database that stores data in a transactional, consistent key-value layer designed to survive machine and datacenter failures, and it is wire-compatible with PostgreSQL so existing drivers and tools work with it. Under the open-core model, a company ships a free core product while selling proprietary enterprise features or add-ons, a strategy used by GitLab, Confluent, and Elastic. Cockroach Labs previously used the Business Source License, a source-available license that restricts commercial use but automatically converts each release to Apache 2.0 after a set period, so the code eventually became fully open source.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open-core_model">Open-core model - Wikipedia</a></li>
<li><a href="https://www.stackmatix.com/blog/open-core-business-model">Open Core Business Model: What It Is and How It Makes Money</a></li>

</ul>
</details>

**Discussion**: Commenters focused on cataloging which forks survive, listing Oxide&\#x27;s 22.1 fork and Cloudflare&\#x27;s private fork, and one pointed out the timing of a Cloudflare hiring post for engineers to work on that fork. Others were blunt that the decision is simply better for the business, while a prominent counterargument held that closed source is security through obscurity and that AI-assisted reverse engineering of compiled code makes that obscurity a weaker defense than before.

**Tags**: `#databases`, `#open-source-licensing`, `#cockroachdb`, `#business-strategy`, `#security`

---

<a id="item-3"></a>
## [Google launches Gemini Helium, a faster, token-efficient Gemini model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new Gemini model available today in the Gemini API, Google AI Studio, the Gemini app, and Google Search. Google says it matches Gemini 4 Hydrogen&\#x27;s top intelligence score at the default thinking level while using over 40% fewer output tokens. The release targets high-volume, latency-sensitive and agentic workloads such as coding, document analysis and parallel subagents, where output-token efficiency directly lowers cost. It also intensifies competition among frontier model providers on price-performance rather than raw capability alone. Helium supports configurable thinking levels and is positioned for mixed-length video processing and parallel subagent workflows; Google says it uses fewer output tokens at lower cost than Hydrogen. It is not presented as a wholesale capability leap, and the token-efficiency claims depend on default thinking settings and workload mix.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Gemini is Google&\#x27;s family of large language models used across its consumer app, search and developer APIs. Google has recently used element-like names such as Hydrogen and Helium for Gemini model variants, alongside thinking levels that let developers trade latency and cost against reasoning depth.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-helium/">Gemini Helium - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters praised Helium&\#x27;s speed/intelligence balance and audio/perception strengths, with one reporting it as the best-performing Google model on a multi-agent Minecraft benchmark. A recurring criticism was Google&\#x27;s opaque and overcrowded model naming, which commenters said makes it hard to compare Gemini variants with rival providers.

**Tags**: `#Google Gemini`, `#LLM`, `#model release`, `#AI benchmarks`, `#product branding`

---

<a id="item-4"></a>
## [Anthropic Releases Rattle, a Rust-Like Language Built for Verified AI-Written Code](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic published &\#x27;Rattle&\#x27; on GitHub as an early research-preview programming language, bundled with a proof assistant called AnTT and a formal model of x86 processors running Linux. The language targets end-to-end formal verification down to executable x86 bytes, positions itself as expressive as Rust for low-level systems work, and aims for roughly 10x faster debug builds with under 100ms from edit to binary in incremental mode. A major AI lab shipping a language whose selling point is machine-checkable proof of correctness signals a bet that formal verification becomes practical precisely because LLMs can help mechanize the proofs. If that bet holds, it reshapes how security-critical systems software is built and reviewed, and it puts Anthropic in the same arena as established verified-systems efforts rather than just model APIs. The repository is explicitly a research artifact meant to share ideas and gather feedback rather than a production toolchain, and its README frames the design as scaling &\#x27;with increasing model intelligence.&\#x27; The verification story rests on a refinement theorem, but the documentation of its assumptions is thin — reviewers note the compiler docs enumerate one-off unsupported cases instead of stating which notion of fairness \(strong or weak\) is assumed, which makes the strength of the verification claims hard to judge.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**Background**: Formal verification means proving that a program satisfies a formal specification of its behavior, rather than merely testing it on sample inputs; it spans approaches from type systems to interactive theorem proving. &\#x27;Refinement&\#x27; is the standard technique for relating an abstract specification to a concrete implementation, showing the implementation behaves consistently with the spec. Rattle bundles its own proof assistant \(AnTT\) and a machine model of x86 hardware so that the chain of reasoning extends all the way down to the bytes a processor actually executes — an unusually ambitious scope, since most verified systems stop at a high-level model of the machine.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026">Anthropic Rattle: Verified Rust-Like Language Explained ...</a></li>
<li><a href="https://traictory.com/news/2026-12-19-anthropic-rattle">Anthropic&#x27;s Rattle verifies code down to the bytes. The proof ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is largely constructive: the authors \(Ben Driscoll, Rohan Yadav and Sujayakar\) showed up for Q&amp;A and framed the release as an early research artifact seeking feedback, while the author of a competing language, Cinch, chimed in to compare goals. The sharpest critique came from johnbender, who argued the refinement theorem&\#x27;s fairness assumptions are underspecified, making the verification claims hard to evaluate; others suggested a &\#x27;human understanding&\#x27; pillar for languages in the AI era and speculated that Anthropic is racing to formally secure its own dependency stack.

**Tags**: `#programming-languages`, `#Anthropic`, `#formal-verification`, `#compilers`, `#research-artifact`

---

<a id="item-5"></a>
## [libjpeg-turbo Maintainer Warns of Uncertain Future and Funding Gaps](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

In GitHub Discussion \#959, the libjpeg-turbo maintainer laid out the project&\#x27;s uncertain future and funding struggles, asking companies that depend on the library whether his 17 years of work on the codebase is worth supporting. libjpeg-turbo is a foundational JPEG codec used across browsers, operating systems, and image pipelines, so maintainer burnout and funding gaps threaten critical infrastructure that many companies rely on but few directly pay for. The debate reflects a broader open source sustainability problem: critical projects often depend on one or a few unpaid or underfunded maintainers. The post asks benefiting companies to decide whether 17 years of codebase experience is worth funding, and the maintainer says the answer so far has been no; the thread also includes pushback from a commenter who says they filed a 2024 security report despite the claim that such reports have dried up.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: libjpeg-turbo is a high-performance JPEG image codec that uses SIMD instructions to accelerate baseline and progressive JPEG compression and decompression on common CPU architectures, and it is generally 2–6x faster than the original libjpeg. It is an independent open source project under BSD-style licenses, widely used as a drop-in replacement for libjpeg in operating systems, browsers, and image software, and it relies on patronage and funded development to remain independent. It is also an ISO/IEC and ITU-T reference implementation of the JPEG standard.

<details><summary>References</summary>
<ul>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg-turbo | Main / libjpeg-turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg-turbo/libjpeg-turbo: Main libjpeg-turbo ... libjpeg-turbo · GitHub Documentation - libjpeg-turbo libjpeg-turbo/libjpeg-turbo | DeepWiki libjpeg-turbo, a codec for encoding and decoding JPEG images FreshPorts -- graphics/jpeg-turbo: SIMD-accelerated JPEG ...</a></li>

</ul>
</details>

**Discussion**: Commenters broadly sympathize with the maintainer and see the writeup as a clear diagnosis of open source sustainability, but they split on remedies: some predict a shift to &\#x27;one-way open source&\#x27; where contributions require vetted membership, while others advise letting forks compete and treating donations as a poor measure of a project&\#x27;s importance. Several also push back on the maintainer&\#x27;s account of security reports and on how much obligation multibillion-dollar beneficiaries should bear.

**Tags**: `#open-source`, `#sustainability`, `#libjpeg-turbo`, `#maintainer-burnout`, `#community-discussion`

---

<a id="item-6"></a>
## [HMRC hack exposed data of 8.5 million people, but victims were never told](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 8.0/10

The UK tax authority HMRC suffered a data breach affecting roughly 8.5 million people, with the stolen information reportedly including callers&\#x27; names, addresses, and the dates and times they contacted the agency. HMRC did not inform the affected individuals, and the incident has since become the subject of an enforcement action by the UK&\#x27;s Information Commissioner&\#x27;s Office \(ICO\). The case puts a spotlight on whether government agencies can unilaterally decide that a breach is too &quot;low sensitivity&quot; to disclose, and it leaves millions of taxpayers unaware that their contact details may already be circulating among fraudsters. It also raises broader questions about accountability and public trust in how the state handles citizen data compared with private-sector breach-notification norms. According to the reporting, HMRC&\#x27;s reasoning for non-disclosure leaned partly on the argument that notifying people could cause them &quot;distress,&quot; and the agency appears to have assessed the exposed fields as low-sensitivity data. Commenters argue the opposite: names, addresses, and precise records of when someone contacted the tax office are exactly the details needed to make a convincing HMRC impersonation scam.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**Background**: HMRC \(His Majesty&\#x27;s Revenue and Customs\) is the UK government department that collects taxes, pays out some state benefits and tax credits, and issues national insurance numbers, so it holds unusually rich personal and financial data on nearly every adult in the country. Under the UK&\#x27;s data protection regime \(UK GDPR and the Data Protection Act 2018\), organisations must notify the regulator of qualifying breaches within 72 hours and must tell affected individuals when a breach is likely to result in a high risk to their rights and freedoms. The ICO, the UK&\#x27;s independent data regulator, can respond with reprimands, enforcement notices and fines, and its published decisions are a key public record of how disclosure duties are interpreted.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/HM_Revenue_and_Customs">HM Revenue and Customs - Wikipedia</a></li>
<li><a href="https://taxconfident.campaign.gov.uk/tax-basics/intro-to-tax/who-we-are/">Who are HMRC and what do we do? - Tax Confident</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment is scepticism toward HMRC&\#x27;s &quot;low sensitivity&quot; framing, with commenters arguing the data is ideal metadata for scams impersonating the tax agency and that judging disclosure by what is valuable to HMRC rather than to a fraudster is backwards. Others asked where the full text of the ICO reprimand can be found, compared HMRC unfavourably with the Canada Revenue Agency&\#x27;s stricter login and dual-2FA setup, and flagged that the FCA developer portal had been down for days without coverage.

**Tags**: `#cybersecurity`, `#privacy`, `#data-breach`, `#government`, `#HMRC`

---

<a id="item-7"></a>
## [Hamel&\#x27;s Critique: AI Benchmarks Are Unreliable and Easily Gamed](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

Hamel published a blog post arguing that AI benchmarks are often misleading and easy to game, sparking a Hacker News discussion with roughly 460 points and 170 comments. The debate centered on why rigorously evaluating frontier models has become so difficult as aggregate leaderboard scores fail to reflect real-world capability. Benchmark scores are routinely used by labs to claim progress, by enterprises to choose models, and by regulators to assess risk, so flawed measurements can distort purchasing decisions, research priorities, and safety claims. The discussion underscores a shift toward task-specific and domain-grounded evaluation as standard leaderboards lose their ability to differentiate top models. Commenters highlighted two structural problems: test leakage, where models may have memorized benchmark data during pretraining or can trivially satisfy visible tests, and “jagged” capability profiles, where a model strong on aggregate may be weak in specific areas that matter to a given user. One commenter proposed using per-question, per-run data to compute a benchmark&\#x27;s signal-to-noise ratio as a quick way to identify low-quality evaluations.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**Background**: Benchmarks are standardized test sets — such as coding puzzles, math problems, or multiple-choice knowledge questions — used to compare AI models on a common scale. A central concern is benchmark contamination: if a model&\#x27;s training data includes the test questions and answers, a high score may reflect memorization rather than reasoning. Because building fresh, contamination-free benchmarks is expensive and quickly saturated by new models, researchers increasingly supplement static tests with human review, LLM-as-a-judge scoring, and agentic task evaluations in live workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2406.04244">Benchmark Data Contamination of Large Language Models: A Survey</a></li>
<li><a href="https://scale.com/blog/frontier-model-evaluation">Advancing Frontier Model Evaluation | Scale AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/LLM-as-a-Judge">LLM-as-a-Judge - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The overall sentiment was skeptical of leaderboard numbers rather than of benchmarking as a whole. Commenters argued that frontier models are too “jagged” for aggregate scores to be meaningful and that practitioners must test models on their own tasks; that coding benchmarks inevitably collapse into either trivially passed tests or guess-the-hidden-test games; and that AI lacks the experimental rigor of mature sciences, with rigor needing to come from careful control of variables rather than more theory. One commenter proposed a concrete, simpler heuristic — computing signal-to-noise ratio from released per-question run data.

**Tags**: `#ai-benchmarks`, `#model-evaluation`, `#machine-learning`, `#experimental-methodology`, `#llm`

---

<a id="item-8"></a>
## [Anna&\#x27;s Archive Goes Dark, Renewing Debate Over Digital Book Preservation](https://murugappan.com/long-live-annas-archive/) ⭐️ 8.0/10

Anna&\#x27;s Archive, the shadow-library metasearch engine that indexed records from Z-Library, Sci-Hub and Library Genesis, has gone offline after reportedly losing access to its servers, prompting a widely shared commentary post titled &quot;Long Live Anna&\#x27;s Archive&quot; and a Hacker News discussion of roughly 1,100 points and 298 comments. The piece examines what the shutdown means for digital book preservation, access, and decentralized archiving. The takedown removes the single most convenient entry point to a vast corpus of scanned books and academic papers, pushing users back toward torrents, mirrors and rival shadow libraries. It also sharpens a broader question for the open-access and library communities: who actually preserves digital culture when legal repositories are constrained by licensing and paywalls? According to commenters, the collection&\#x27;s BitTorrent bundles reportedly remain available, but finding one specific book inside those large torrents is currently very difficult or impossible, so practical recovery depends on volunteer seeders and better indexing. Status trackers list the site as degraded, and users point to alternate front-ends such as WeLib as still reachable.

hackernews · illo · Dec 18, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50951237)

**Background**: Anna&\#x27;s Archive launched in 2022 under the pseudonym &quot;Anna,&quot; shortly after law enforcement efforts shut down Z-Library, and it operated as a search engine over records from Z-Library, Sci-Hub and Library Genesis, linking users to third-party sources rather than hosting files itself. Shadow libraries are large, unauthorized collections of books and papers that fill gaps left by paywalled publishers and limited library e-book licensing. Because a single domain and server set is a single point of failure, preservation-minded projects increasingly lean on BitTorrent and other decentralized distribution to keep copies alive.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://open-slum.org/annas.html">Anna &#x27; s Archive - Shadow Library Uptime Monitor (SLUM)</a></li>
<li><a href="https://annas-archive.info/?library=zlibrary">Anna&#x27;s Archive Mirror Index - Find working mirrors for shadow libraries</a></li>

</ul>
</details>

**Discussion**: Commenters focused on practical workarounds: one noted that WeLib is still active and claims to contain all of Anna&\#x27;s Archive plus its own collection, while another argued that seeding torrents is pointless without a way to locate individual books inside them, proposing a larger pool of volunteer seeders and splitting the giant torrents. Others expressed relief at having downloaded books before the closure, and one drew a darker parallel to a scene in Blood Meridian about erasing an original drawing after copying it.

**Tags**: `#Anna&\#x27;s Archive`, `#digital preservation`, `#shadow libraries`, `#torrents`, `#open access`

---

<a id="item-9"></a>
## [ATor Dashboard Triages the Health of Anna&\#x27;s Archive&\#x27;s Torrent Swarms](https://project-elyx.github.io/ATor/) ⭐️ 7.0/10

A new open-source web dashboard called ATor \(Anna&\#x27;s Archive Torrent Swarm Triage\) went live to assess the health of the torrent swarm that carries Anna&\#x27;s Archive&\#x27;s data — 25,386 torrents spanning roughly 167 million files — sorting them by seeder availability so volunteers can prioritize which ones to rescue. The project reports that 86% of those torrents currently have five or fewer seeders. Triage dashboards like this turn a diffuse preservation problem into a prioritized to-do list, making it much easier for volunteers with spare disk space and bandwidth to keep obscure, low-demand files from silently disappearing. Because Anna&\#x27;s Archive is one of the highest-profile shadow libraries, how its swarm is maintained will likely become a reference model for other large-scale community archiving efforts. The dashboard&\#x27;s categories are based on seeder counts reported by trackers and the DHT, which is a rough proxy: a torrent listed as having zero seeders can still be almost fully available across leechers. According to the project&\#x27;s own page, Anna&\#x27;s Archive was taken down on December 16, 2026 by enforcement action, which is why the torrent swarm — not the website — is now the primary copy of the data.

hackernews · rendx · Dec 18, 18:06 · [Discussion](https://news.ycombinator.com/item?id=50955002)

**Background**: Anna&\#x27;s Archive is a non-profit &quot;shadow library&quot; search engine launched in 2022 by the pseudonymous Anna, which indexes metadata from Z-Library, Sci-Hub and Library Genesis and points users to third-party sources; it also distributes large bulk datasets over BitTorrent. In BitTorrent, a &quot;swarm&quot; is the full set of peers sharing one torrent, &quot;seeders&quot; are peers holding a complete copy, and &quot;leechers&quot; are peers still downloading pieces from others. If the last seeder leaves and no leecher has every piece, the content becomes impossible to reassemble through the network until someone re-uploads it. Anna&\#x27;s Archive frames its mission around two goals — backing up all human knowledge and culture, and making it accessible to anyone.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://github.com/Project-ELYX/ATor">GitHub - Project-ELYX/ATor: Anna&#x27;s Archive torrent state ...</a></li>
<li><a href="https://tldr.tech/story/048be43c-6036-47bd-86e6-d869ef2b2532">ATor — Torrent Swarm Triage | TLDR</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the tool but pushed back on its terminology, arguing that labeling a torrent &quot;dead&quot; is misleading because an unseeded torrent may still be 99% complete and merely &quot;sleeping&quot; or &quot;unseeded.&quot; Others shared preservation war stories — one user re-uploaded a 100+ GB Humble Bundle collection to The Pirate Bay after the company ignored a security report, and it is still alive thanks to dedicated seeders — while pointing to a more frequently updated fork that refreshes its data bucket every 15 minutes, sharing cheap seedbox deals, and suggesting that a P2P distributed filesystem, where contributors donate capacity without choosing which chunks they host, might preserve unpopular items better than torrents.

**Tags**: `#torrents`, `#p2p`, `#digital-preservation`, `#distributed-storage`, `#annas-archive`

---

<a id="item-10"></a>
## [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Vision-Language Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta released Muse Glimmer 1.5, a 30B dense, open-weights vision-language model now available on Hugging Face, reporting substantial gains over Muse Glimmer 1.0 and benchmark results roughly competitive with Mistral 5 Nano and Qwen4-35B-A3B. The release drew strong community attention on Hacker News \(222 points, 69 comments\) within a day of publication. Meta shipping a capable open-weights vision-language model strengthens the fast-growing open-model ecosystem, giving developers a locally runnable option for screenshot, document, and UI understanding instead of relying on closed APIs. Because it is a dense 30B model rather than an MoE, its performance-per-unit-of-hardware profile differs meaningfully from the efficient MoE releases it is being benchmarked against, which matters for anyone planning local deployment. The model is fully dense at 30B parameters, so it engages all weights for every token, whereas Mistral 5 Nano activates only about 7B and Qwen4-35B-A3B routes roughly 3B per token — meaning Glimmer 1.5 may be slower on identical hardware despite similar benchmark scores. Tooling is arriving quickly: Artificial Analysis has published an evaluation, and Unsloth has its main repository up, though GGUF quantizations were not yet available at the time of discussion.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open weights means a model&\#x27;s trained parameters are publicly released so anyone can download, inspect, and run it on their own hardware, though the full training data and code are often not included. A dense model activates all of its parameters for every token, while a mixture-of-experts \(MoE\) model stores many more total parameters but routes each token through only a small subset — for example, Qwen4-35B-A3B holds 35B parameters on disk while activating about 3B per token, trading memory capacity for faster inference. A vision-language model adds an image encoder to a text model so it can read screenshots, scanned documents, charts, and photos alongside text prompts. Muse Glimmer is Meta&\#x27;s line of these multimodal models, and 1.5 is the successor to the original 1.0 release.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://llmcheck.net/blog/moe-vs-dense-llm-explained/">MoE vs Dense LLMs Explained: Why It Matters for... — LLM Check</a></li>
<li><a href="https://devtake.dev/article/qwen-3-6-35b-a3b-beats-opus-on-laptop/">Qwen 3.6-35B- A 3 B : the open MoE beating Opus... — devtake.dev</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive, framing the release as further evidence that open-weights models are &quot;really taking off,&quot; while noting that Glimmer 1.5&\#x27;s benchmark parity with Mistral 5 Nano comes at the cost of being fully dense and therefore likely slower on the same hardware. A linen.ai image-to-HTML evaluation was cited as a huge improvement over 1.0 that nonetheless remains &quot;barely usable&quot; for real front-end work — it captures basic structure but lacks finesse. Others highlighted that Unsloth and Artificial Analysis had already published support and evals, praised the model&\#x27;s capability relative to the MoE Qwen4-35B-A3B, and asked for a Qwen4-27B comparison; some also complained that Meta did not directly link the Hugging Face model page.

**Tags**: `#open-weights`, `#LLM`, `#Meta`, `#vision-language`, `#model-release`, `#benchmarks`

---

<a id="item-11"></a>
## [chonk.cpp hits 107.9 tok/s on one RTX 3090 with Mistral 5 Nano 95B](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The new chonk.cpp inference project reports 107.9 tokens per second on a single RTX 3090 running Mistral 5 Nano 95B, and its v1.1 release lifts 32K-context prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s using Q8\_0 and MTP-2. If the numbers hold up, this brings a 95B-parameter mixture-of-experts model into interactive territory on a single 24GB consumer GPU, which could make large local coding and agent workloads more practical for developers who cannot use datacenter hardware. It also adds momentum to the wave of lightweight local inference tools that let hobbyists and small teams run large models without cloud APIs. The reported 107.9 tok/s is separate from the v1.1 32K-context benchmark, which uses Q8\_0 and MTP-2 with a prompt that repeats a paragraph and a Python function; a Q6\_K 4K mixed-prose run reached 1,605 tok/s prefill, so results depend heavily on quantization, context length, and workload. The thread leaves open whether the setup fits a 16GB RTX 5070 Ti, and one RTX 4090 user reported about 70 tok/s after getting it running.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**Background**: chonk.cpp is a new local inference project in the same broad category as llama.cpp, which implements LLM inference in C/C++ with minimal setup and broad hardware support. Mistral 5 Nano here refers to NemoChonk-Nano-95B-A7B, a 95B-parameter mixture-of-experts model with about 7B active parameters that Mistral positions for small GPUs and that reportedly adds vision support. In LLM serving, prefill processes the prompt in parallel, while decode generates output tokens one at a time, so prefill throughput is normally much higher than decode throughput.

<details><summary>References</summary>
<ul>
<li>Prefill vs Decode: LLM Inference Phases Explained - Redis</li>
<li>mistralai/NemoChonk-Nano-95B-A7B-Preview - Hugging Face</li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic but focused on practical adoption: one asked whether it can run on a 16GB RTX 5070 Ti, another asked about Linux support, and an RTX 4090 user reported roughly 70 tok/s after getting it working. Others compared it with Qwen3.8 and Inkling-2-Mini for coding within a 24GB VRAM budget and wondered whether Mistral 5 Nano&\#x27;s vision support and MoE offloading make it worth trying, while one commenter questioned why Nvidia has not released a comparable tool itself.

**Tags**: `#local LLM inference`, `#performance optimization`, `#Mistral`, `#RTX 3090`, `#Show HN`

---

<a id="item-12"></a>
## [OpenAI ships GPT-Live-1.2 with full-duplex video in ChatGPT and API](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI announced GPT-Live-1.2, which extends the GPT-Live full-duplex architecture from audio to video so the model can listen, speak and see at the same time. The release adds live camera video and phone screen sharing, improves reasoning and instruction following, and introduces 15 new voices in ChatGPT, with availability in both ChatGPT and the OpenAI API. This pushes real-time multimodal assistants from turn-based &quot;show me a photo&quot; interactions toward continuous, always-on visual companionship, a direction also pursued by academic systems such as Artic and ROMA. If it holds up in practice, it changes what voice assistants can do in gaming, hands-on tasks, customer support and accessibility scenarios, and it raises the bar for competing real-time video models. The model keeps processing speech and video streams while responding, rather than pausing to take a turn, and it can delegate harder questions to a frontier model in the background while continuing the conversation. The announcement positions it as a ChatGPT and API product rather than a research preview, though no benchmark numbers or latency figures were highlighted in the discussion.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**Background**: Full-duplex is a communications term for a channel that carries signals in both directions simultaneously, as in a phone call; half-duplex systems such as walkie-talkies must take turns. In AI assistants, full-duplex voice meant the model could listen and talk at once instead of waiting for the user to finish, and speech models made that shift around 2024. GPT-Live-1.2 applies the same idea to video, so the model ingests a live visual stream continuously while speaking. GPT-Live itself was introduced by OpenAI in July 2026 as its voice-focused live model.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT-Live-1.2 with full-duplex video | OpenAI</a></li>
<li><a href="https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661">Introducing GPT‑Live‑1.2 with full-duplex video</a></li>
<li><a href="https://www.subvolts.com/glossary/full-duplex/">Full-duplex: what it means in AI, explained plainly | Subvolts</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed: one commenter celebrated hooking GPT-Live 1.2 into a homemade PS5 MCP setup so the agent receives the full H.264 stream and acts as an in-game companion, while others were confused by the term &quot;full-duplex video&quot; \(expecting a human-looking avatar\) or unsure who the product is for. Several users reported perceived quality and latency regressions versus earlier OpenAI audio models, and one non-technical commenter questioned how an LLM could judge things like cake batter thickness from training data alone.

**Tags**: `#OpenAI`, `#multimodal AI`, `#real-time video`, `#product announcement`, `#AI assistants`

---

<a id="item-13"></a>
## [Gemma 4 runs 1.5x faster with 13.2x less energy via LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google announced new LiteRT accelerators that let the portable Gemma 4 E2B model run on Apple&\#x27;s Neural Engine for desktop document summarization, completing the task 1.5x faster while using 13.2x less energy than LiteRT&\#x27;s GPU path on a MacBook Pro with an M4 Pro chip. The update brings NPU-accelerated LLM inference to everyday desktop hardware rather than leaving it to data-center GPUs. Energy efficiency, not raw speed, is often the real bottleneck for always-available local LLMs, so a 13.2x power reduction makes on-device summarization practical on battery-powered laptops. It also signals that Google is treating LiteRT as a serious multi-vendor NPU runtime, which matters for anyone betting on local, private AI over cloud APIs. The headline benchmark is prefill-heavy \(summarizing 16k tokens down to 128\), which is exactly the workload NPUs handle well, whereas decode throughput tends to favor GPUs; on shared-memory devices a hybrid pipeline that uses the NPU for preprocessing and the GPU for token generation is a plausible next step. The demo uses the small E2B variant of Gemma 4, so gains on larger models are not established.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**Background**: LiteRT is the successor to TensorFlow Lite, Google&\#x27;s runtime for running machine learning and generative AI models directly on devices, with backends for CPU, GPU and NPU. Gemma is Google DeepMind&\#x27;s family of lightweight open models built from the same technology as Gemini. An NPU \(neural processing unit\) is a dedicated accelerator tuned for the dense matrix math in neural networks: it is extremely power-efficient but has narrower operator support and less memory flexibility than a GPU. LLM inference splits into prefill \(processing the whole prompt in parallel, compute-bound\) and decode \(generating one token at a time, memory-bandwidth-bound\), and NPUs are typically much stronger at the former.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert">LiteRT: High-Performance On-Device Machine Learning Framework ...</a></li>
<li><a href="https://github.com/google-ai-edge/litert">GitHub - google-ai-edge/LiteRT: LiteRT, successor to ...</a></li>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Commenters found the energy savings impressive and highlighted that the benchmark is deliberately prefill- and power-oriented, which plays to the NPU&\#x27;s strengths while leaving open how it fares on decode; one suggested a hybrid split with the NPU handling preprocessing and the GPU handling decode on shared-memory devices. Others praised how far consumer hardware has come for local LLMs and argued the smaller Gemma models are underrated because attention has been fixated on coding tasks, while a couple of commenters simply asked when Gemma 5 will arrive.

**Tags**: `#on-device AI`, `#LLM inference`, `#Gemma`, `#hardware accelerators`, `#Apple Neural Engine`

---

<a id="item-14"></a>
## [Ask HN: Do Licenses Still Mean Anything When AI Ingests Everything?](https://news.ycombinator.com/item?id=50954030) ⭐️ 7.0/10

An Ask HN thread \(125 points, 191 comments\) posed a blunt question: if essentially every AI lab ingests human-produced data, art, and code regardless of license terms, why should anyone respect a license anymore? The discussion drew a wide range of answers, from calls to abolish copyright for commercial models to technical arguments that training ingestion is not itself infringement. The thread cuts to whether open-source licensing, copyright, and attribution remain enforceable mechanisms when the dominant use of published work is training rather than copying. The answer shapes the economics of open source, the leverage of individual creators, and how AI labs source data in the coming years. Commenters like skybrian and layer8 argued that &quot;ingesting&quot; data is not a copyright violation, that model weights are not text, and that an LLM is not a compression format because decompression does not actually reproduce the original; infringement would require output substantially similar to the source. Others, such as jacobgold, countered that models function as a &quot;compression loophole for stealing&quot; and proposed requiring all commercialized models to be public domain, while modeless reframed the debate around copyright&\#x27;s constitutional purpose of promoting progress rather than blocking copying.

hackernews · p-o · Dec 18, 16:59

**Background**: Copyright protects a specific form of expression — source code, a recording, a manuscript — rather than the underlying knowledge or ideas, and a license is a grant of permission conditioned on terms such as attribution or share-alike. AI training raises the unresolved question of whether ingesting copyrighted works to build a model is fair use, with recent US litigation such as Bartz v. Anthropic treating training itself as fair use while finding the use of pirated source copies infringing, and the US Copyright Office publishing a multi-part report on generative AI training and licensing. Because most existing open-source and content licenses were written before large-scale training existed, it is unclear how clauses like attribution or ShareAlike propagate through a training pipeline.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_intelligence_and_copyright">Artificial intelligence and copyright - Wikipedia</a></li>
<li><a href="https://astraea.law/insights/ai-training-data-copyright">AI Training Data Copyright: Fair Use and Licensing</a></li>
<li><a href="https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf">Copyright and Artificial Intelligence, Part 3: Generative AI Training ...</a></li>

</ul>
</details>

**Discussion**: Sentiment is split between calls for sweeping copyright reform and technical correctives. jacobgold and modeless frame the issue around outdated law and copyright&\#x27;s purpose of promoting progress, while skybrian and layer8 push back that ingestion is not infringement, that licenses exist to save you the work of reimplementation, and that AI may simply reduce the value of licenses rather than render them void.

**Tags**: `#copyright`, `#AI training data`, `#licensing`, `#open source`, `#tech policy`

---

<a id="item-15"></a>
## [Datasette Advent Day 18: plugins to search Socrata portals and import data from URLs](https://simonwillison.net/2026/Dec/18/search-open-data-portals/) ⭐️ 7.0/10

As the Day 18 entry of the Datasette Advent calendar, Simon Willison released two new plugins: datasette-import-from-url, which adds a UI for pasting in a URL pointing at CSV, TSV or JSON data and importing it into a table, and datasette-open-data-search, which searches Socrata government open data portals for data URLs and pre-populates the import form to kick off those imports. Both can be tried immediately in Datasette Lite in the browser via the ?install=datasette-open-data-search parameter. The pairing removes most of the friction between finding open government data and actually exploring it, letting data journalists, analysts and civic developers go from a Socrata portal search to a queryable Datasette table without leaving the browser. It also plugs the large Socrata ecosystem of municipal, state and federal portals into Datasette&\#x27;s publishing and API workflow, strengthening Datasette&\#x27;s position as a lightweight end-to-end tool for open data. The import plugin covers CSV, TSV and JSON sources reached by URL, while the search plugin is scoped specifically to Socrata-backed portals rather than open data catalogues in general. Because both run inside Datasette Lite — the full Datasette Python application compiled to WebAssembly via Pyodide — imports happen client-side in the browser, with caching making repeat visits faster.

rss · Simon Willison · Dec 18, 21:31

**Background**: Datasette is Simon Willison&\#x27;s open source Python tool for exploring and publishing data: point it at a SQLite database and it generates browsable web pages plus a JSON API for every table, which made it popular with data journalists, archivists and local governments. Socrata is a business-to-government open data platform, now part of Tyler Technologies, whose Socrata Open Data API powers open data portals for many government agencies and NGOs. Datasette Lite is a build of the full server-side Datasette application that runs entirely in the browser using the Pyodide distribution of Python compiled to WebAssembly.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Socrata">Socrata - Wikipedia</a></li>
<li><a href="https://lite.datasette.io/">Datasette</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#open-data`, `#plugins`, `#data-import`, `#Socrata`

---

<a id="item-16"></a>
## [Unsloth v0.1.937-beta adds MCP app connections and faster inference](https://github.com/unslothai/unsloth/releases/tag/v0.1.937-beta) ⭐️ 6.0/10

Unsloth released v0.1.937-beta, which lets users connect 26 external apps directly to Unsloth — including GitHub, Notion, Linear, Google Workspace and Telegram — by importing existing MCP connections or choosing different MCP servers for chats and scheduled tasks. The release also ships preliminary Mistral NemoChonk support with GGUFs, claims up to 1.3x faster prompt processing for DeepSeek V4 and Qwen4, and bundles more than 100 training, UI, UX, reload and inference bug fixes. By adopting MCP, Unsloth moves beyond being a pure fine-tuning library toward a single environment where users can train, chat with and let models act on external services — the same agentic pattern that proprietary assistants already offer. The memory and context-window improvements matter most to hobbyists and small teams running models on consumer 8–10GB GPUs, where every gigabyte of headroom determines whether a workflow is practical. Training gains GRPO support directly from the Train page with user-supplied prompts and built-in rewards for answer correctness, formatting and response length, plus LoRA+ and PiSSA options in advanced settings. Notably, Qwen4-35B-A3B can now handle up to 48K context on select 8–10GB NVIDIA GPUs under Linux \(given sufficient system RAM\), and the performance numbers cited come from a single RTX 5070 test, so they should be treated as indicative rather than general benchmarks for a beta build.

github · danielhanchen · Dec 18, 12:21

**Background**: Unsloth is an open-source library for fine-tuning large language models faster and with far less memory than standard training stacks, largely through optimized LoRA and QLoRA implementations. The Model Context Protocol \(MCP\) is an open standard for letting LLMs call external tools and data sources, so the new &quot;Connected apps&quot; section effectively lets a locally run model read and reply through services like Telegram. GGUF is the binary model format used by the llama.cpp ecosystem for fast local inference, which is why new architectures such as Mistral&\#x27;s NemoChonk — the codename for Mistral&\#x27;s open-weight Mistral 5 Flash and Nano preview models — need explicit format support before they can run locally.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/GGUF">GGUF - Wikipedia</a></li>
<li><a href="https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview">mistralai/ NemoChonk -Nano-95B-A7B-Preview · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#Unsloth`, `#LLM fine-tuning`, `#MCP`, `#inference optimization`, `#release notes`

---

<a id="item-17"></a>
## [Report Claims GTA VI Runs at 30 FPS on Linux Via Proton](https://portwatch-vi.xyz/) ⭐️ 6.0/10

A site called portwatch-vi.xyz reports that GTA VI is playable at roughly 30 FPS on Linux, only about 25 days after the game&\#x27;s executable first surfaced, and the claim is currently unverified. The post has drawn attention mostly for its comment thread, where a user reports far higher framerates on an RX 9070 XT and Ryzen 9 9950X3D setup after correcting an FP16 shader rounding mode in Mesa&\#x27;s radv driver. If accurate, it would be a striking demonstration of how quickly Valve&\#x27;s Proton compatibility layer and the open-source Mesa/radv driver can absorb a major new Windows title, and it highlights how community shader-level fixes can unlock performance that official tooling misses. It also matters as a case study in how unverified, possibly machine-generated benchmark sites shape the Linux gaming conversation. The only concrete technical lead comes from commenters, one of whom says they exceed 30 FPS at native 4K on current Mesa/radv after patching LarpCity&\#x27;s FP16 shader runtime test to force radv into the correct rounding mode, and who typically runs 1440p upscaled with FSR Quality instead. Others point out that average FPS alone is misleading and that 1% low frametimes — the periodic drop to a 5 FPS slideshow — determine whether a game actually feels playable.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**Background**: Proton is Valve&\#x27;s Wine-based compatibility layer that lets Windows games run on Linux and SteamOS, bundling components such as DXVK alongside a patched Wine. Mesa&\#x27;s radv is the open-source Vulkan driver for AMD Radeon GPUs, and it is where low-level fixes such as FP16 format support and shader rounding-mode handling get implemented. FP16 rounding modes matter because shaders that compute in half precision can differ in both accuracy and speed depending on which rounding behavior the driver selects. Framerate reporting also has its own conventions: 1% and 0.1% lows describe the slowest frames in a run, exposing stutter that average FPS hides.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Mesa-RADV-GFX8-FP16-Gaming">Mesa RADV Change Satisfies More Steam Play Games ... - Phoronix</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proton_%28software%29">Proton (software) - Wikipedia</a></li>
<li><a href="https://www.howtogeek.com/892766/why-1-lows-matter-in-video-games-and-what-are-they/">Why &quot;1% Lows&quot; Matter in Video Games (And What Are They?) What are 1% Lows? How to monitor (and fix) stutters in your ... 1% Low FPS Explained: What It Means &amp; Why It Matters 1% Lows Explained: Why Average FPS Hides Stutter (2026) 1% Low FPS Explained: The Hidden Truth Behind Game Stutters 1% Low FPS Explained: What Are 1% and 0.1% Lows? (2026) Why 1% Lows Matters In Gaming? - Tech News Today</a></li>

</ul>
</details>

**Discussion**: Sentiment is split between astonishment and skepticism: one commenter marvels that GTA VI could be playable on PC within a month or two and says Rockstar should be worried, while another calls the source site gratingly LLM-generated boilerplate with the same recycled UI as similar sites. A third praises the information but demands 1% low data rather than average FPS, and a hardware owner reports substantially better-than-30 FPS results after fixing the FP16 rounding mode, with another linking handheld footage on a Ryzen AI Max+ 395 running SteamOS.

**Tags**: `#linux-gaming`, `#mesa-radv`, `#proton-compatibility`, `#performance-benchmarking`, `#shaders`

---

<a id="item-18"></a>
## [Swarmholler: Offline SQLite Search Over Anna&\#x27;s Archive Catalog Dumps](https://github.com/emberian/swarmholler) ⭐️ 6.0/10

Swarmholler is a newly open-sourced local search engine that builds SQLite indexes from Anna&\#x27;s Archive database dumps and other book and paper catalogs, letting users search them offline from a browser or terminal. When a user selects a file, it locates the torrent containing it, fetches only the needed pieces, and verifies the result against the catalog hash, with an OpenAlex lookup as a fallback for open-access PDFs identified by DOI. The tool demonstrates a notable pattern for large-scale offline search: heavy metadata is compressed into a portable SQLite index while bulk content is retrieved on demand through BitTorrent piece selection rather than full downloads. It also shows how shadow-library catalogs and legitimate open bibliographic data such as OpenAlex can be combined in a single client, a design that could be reused by other archival and preservation projects. Because the underlying collections overlap, a search for a popular title can return duplicate results once per collection, and the README does not specify whether copies are merged by ISBN or kept separate so users can choose one with active seeders. The torrent route depends on live peers for the relevant pieces, and the OpenAlex fallback only helps for papers that actually have an open-access PDF tied to their DOI.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**Background**: Anna&\#x27;s Archive is a search engine for shadow libraries launched in 2022 by a pseudonymous operator, indexing records from sources such as Z-Library, Sci-Hub, and Library Genesis and linking users to third-party copies. OpenAlex is a free, CC0-licensed bibliographic catalog of roughly half a billion scholarly works, launched in January 2022 by OurResearch as a successor to Microsoft Academic Graph. BitTorrent splits files into hashed pieces, so a client can verify each piece independently as it arrives, which is what makes selective retrieval of a single file from a large torrent technically feasible.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenAlex">OpenAlex - Wikipedia</a></li>
<li><a href="https://exlite.net/how-a-transfer-works/pieces-and-verification/">Pieces, hashes and why the file arrives intact - exlite.net</a></li>

</ul>
</details>

**Discussion**: Commenters asked how results from overlapping collections are ranked or deduplicated, and whether copies are merged by ISBN or kept separate so users can pick one with seeders. Others debated whether hosting shadow-library metadata alone is legal, noted that the metadata dumps are already widely mirrored, and one commenter said they had built a similar PostgreSQL-based index while noting the unfortunate timing of the release.

**Tags**: `#offline-search`, `#sqlite`, `#torrents`, `#digital-libraries`, `#open-source-tools`

---

<a id="item-19"></a>
## [Ask HN: Should Hacker News add its own native /meet page?](https://news.ycombinator.com/item?id=50950472) ⭐️ 6.0/10

The creator of meet.hn returned to Hacker News to renew his pitch for a native /meet page, recalling that moderator dang described himself as “open to the idea long-term” when contacted back in September 2024. In the thread, dang replied that the feature has been “on my mind for many years” and confirmed he has been actively working on a new API recently that would make such a feature possible. Hacker News is one of the most influential technical forums, so a built-in way to find local peers could turn its large readership into real-world connections and even collaborations or startups — the thread cites Zapier&\#x27;s co-founders meeting through a similar site. It also tests whether HN&\#x27;s famously minimal, anti-engagement design can absorb a social feature without changing its character. dang pointed readers to an Algolia search of his past comments and clarified that “ask again when the new API is out” was not a roundabout way of saying “never,” though no timeline was given. Commenters also noted that private messaging is unlikely for legal reasons, so any /meet feature would probably have to rely on public, opt-in, location-scoped listings instead.

hackernews · sirobg · Dec 18, 12:25

**Background**: Hacker News is a link-and-discussion site run by Y Combinator and moderated chiefly by Daniel Gackle \(dang\); it deliberately offers almost no social features, with no direct messages, no reply notifications, and no profile pages beyond a submission history. meet.hn is an independent, unofficial site where users add themselves to a city on a map so HN readers can find each other locally. The official Hacker News API, built with Firebase, currently exposes only read access to stories, comments, polls and users, which constrains what third-party tools or new first-party features like /meet can do.

<details><summary>References</summary>
<ul>
<li><a href="https://meet.hn/">meet.hn</a></li>
<li><a href="https://github.com/HackerNews/API">Hacker News API Hacker News Official API | Hacker News HN Search API | HN Search powered by Algolia HackerNews API — API Key, Docs &amp; Examples | PublicAPIs.io API Reference | HackerNews/API | DeepWiki Hacker News API HackerNews API | Documentation | Postman API Network</a></li>
<li><a href="https://hn.algolia.com/api">HN Search API | HN Search powered by Algolia</a></li>

</ul>
</details>

**Discussion**: quesera praised HN&\#x27;s defining trait of never encouraging engagement — no notifications, no DMs, no algorithmic filtering — implying a /meet feature risks that ethos, while aktenlage welcomed the idea but worried that tying a hometown to a public posting history would make many users easily identifiable, proposing that location forums be visible only to members who joined. Others such as sjs382 argued for a descriptive rather than prescriptive path: let people post “Meet HN:” threads first and add the feature only if it organically takes off.

**Tags**: `#hacker-news`, `#online-communities`, `#meetups`, `#privacy`, `#api`

---

<a id="item-20"></a>
## [NVIDIA Shows Arabic Prompts Can Cut Nemotron 3.5 Transcribe Arabic WER](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts) ⭐️ 6.0/10

NVIDIA published a Hugging Face blog post analyzing how the language and wording of the instruction prompt affect Arabic transcription quality with its open-weight Nemotron 3.5 Transcribe model. Third-party write-ups of the post report that the choice of prompt language shifted Arabic word error rate substantially, with one comparison moving from 56.55% WER to 45.27% WER on a SADA-style Arabic evaluation. The finding reframes the prompt as part of the model configuration rather than a cosmetic wrapper, which matters for teams deploying multilingual ASR where a few points of WER translate directly into costly human correction work. It is especially relevant for Arabic, a language whose dialect diversity and orthographic inconsistency already make recognition unusually hard, and it gives practitioners a cheap, no-retraining lever for improving accuracy. The post&\#x27;s key caveat is that the benefit depended heavily on wording, so no single number describes a universal gain — a careless Arabic prompt can still lose to a careful English one. The underlying model is the 30B-A4B Nemotron 3.5 Transcribe, an open-weight speech LLM with a 65,536-token context that handles up to one hour of audio across 40 languages and supports verbatim or written-form output, speaker attribution, and word timestamps.

rss · HuggingFace Blog · Dec 18, 05:00

**Background**: Arabic ASR is notoriously difficult because the language spans Modern Standard Arabic and many regional dialects, with frequent code-switching and no fully standardized orthography, which limits usable training data. Nemotron 3.5 Transcribe is an instruction-controlled speech LLM that combines a parallel ASR and speaker encoder with a Nemotron 3.5 Lightning hybrid Mamba-Transformer mixture-of-experts backbone, letting users select transcription behavior through a natural-language instruction. Because that instruction is free-form text, research on multilingual prompt engineering has shown that prompt language, register, and phrasing can measurably change model outputs.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B">NVIDIA-Nemotron-3.5-Transcribe-30B-A4B - Hugging Face</a></li>
<li><a href="https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Transcribe/">NVIDIA Nemotron 3.5 Transcribe: Intelligent Transcription ...</a></li>
<li><a href="https://explainx.ai/blog/nemotron-3-5-transcribe-arabic-prompt-language-wer-56-to-45-sada-december-2026">Arabic ASR Prompt Language: 56.55% to 45.27% WER | explainx ...</a></li>

</ul>
</details>

**Tags**: `#ASR`, `#Arabic NLP`, `#prompt engineering`, `#speech recognition`, `#NVIDIA Nemotron`

---