---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 30 items, 17 important content pieces were selected

---

1. [WireGuard&\#x27;s Jason Donenfeld outlines post-quantum plans and possible v2](#item-1) ⭐️ 8.0/10
2. [NSA urges immediate migration to post-quantum cryptography](#item-2) ⭐️ 8.0/10
3. [Amber Eye AI engine aims for top-level Slay the Spire play](#item-3) ⭐️ 8.0/10
4. [Nvidia and SpaceX Reportedly Team Up to Put Datacenters in Orbit](#item-4) ⭐️ 8.0/10
5. [Dwarkesh Patel Urges Anthropic and OpenAI to Release Internal Models](#item-5) ⭐️ 7.0/10
6. [AI Adoption Is an Org Design Problem, Not a Tooling Choice](#item-6) ⭐️ 7.0/10
7. [Laravel Launches Laravel Go, a Full-Stack Framework Port for Go](#item-7) ⭐️ 7.0/10
8. [DeepMind&\#x27;s CellGemma predicts cell responses to speed cancer therapy discovery](#item-8) ⭐️ 7.0/10
9. [OpenSSH Publishes Post-Quantum Cryptography Page Covering ML-KEM and ML-DSA](#item-9) ⭐️ 7.0/10
10. [GameMaker Adopts Godot&\#x27;s AI Contribution Policy for Consistency](#item-10) ⭐️ 7.0/10
11. [Motional launches driverless Ioniq 5 robotaxis on Uber in Las Vegas](#item-11) ⭐️ 7.0/10
12. [AI2 releases MolmoWeb 2, an open visual web agent trained with reinforcement learning](#item-12) ⭐️ 7.0/10
13. [Freelancer Says AI Ended Their Web Dev Career, Igniting Debate](#item-13) ⭐️ 6.0/10
14. [Zig standard library gets a faster, more accurate float parser and formatter](#item-14) ⭐️ 6.0/10
15. [Sub-minute CI: engineering target meets caching and measurement debate](#item-15) ⭐️ 6.0/10
16. [RCMP Raid B.C. Home Suspected of Hosting North Korean &\#x27;Laptop Farm&\#x27;](#item-16) ⭐️ 6.0/10
17. [EVA-Bench Adds 8 Languages to Expose Voice Agent Gaps](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [WireGuard&\#x27;s Jason Donenfeld outlines post-quantum plans and possible v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 8.0/10

Jason Donenfeld posted a mailing-list message that discusses post-quantum WireGuard, possible directions for a WireGuard v2, and related topics such as ongoing AI discoveries. The post is a roadmap-style discussion rather than an announcement of a finished release. WireGuard is one of the most widely deployed VPN protocols, so its path toward post-quantum key exchange affects a broad range of users, from self-hosters to commercial VPN providers and kernel maintainers. A potential v2 also signals how the protocol may evolve to address quantum threats and accumulated design lessons. The message does not appear to commit to a timeline or final design for WireGuard v2, and it frames post-quantum support as an area of active exploration. Discussion in the thread points to existing efforts such as IVPN&\#x27;s quantum-resistant VPN work and the Rosenpass post-quantum key-exchange protocol for WireGuard.

hackernews · cpach · Dec 2, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50736464)

**Background**: WireGuard is a lightweight, high-performance VPN protocol that uses modern cryptography such as Curve25519 for key exchange and ChaCha20-Poly1305 for encryption, and it has been included in the Linux kernel since version 5.6. Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break the elliptic-curve cryptography WireGuard currently relies on. Hybrid approaches combine classical and post-quantum key exchange so that security holds even if one of the two is broken. WireGuard also offers an optional pre-shared key \(PSK\) that adds a symmetric layer of protection.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://rosenpass.eu/">Build post - quantum -secure VPNs with WireGuard !</a></li>
<li><a href="https://www.usenix.org/conference/usenixsecurity25/presentation/lafourcade">A Tale of Two Worlds, a Formal Story of WireGuard ... | USENIX</a></li>

</ul>
</details>

**Discussion**: The visible comments are largely supportive and appreciative, with users thanking Donenfeld and expressing confidence that WireGuard remains in good hands. One commenter emphasizes using WireGuard&\#x27;s pre-shared key option to secure publicly exposed ports, while an IVPN staff member shares a link to the company&\#x27;s quantum-resistant VPN work and another commenter says Tailscale needs to get on board.

**Tags**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#network security`, `#protocol design`

---

<a id="item-2"></a>
## [NSA urges immediate migration to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA issued a press release advising organizations to begin transitioning to post-quantum cryptography now, rather than waiting for quantum computers to mature, in order to protect national security data from future decryption. The guidance builds on the agency&\#x27;s CNSA 2.0 post-quantum algorithm suite, whose phased migration timeline runs through 2031. The advisory signals that a major signals-intelligence agency now treats the &quot;harvest now, decrypt later&quot; risk as an active concern rather than a theoretical one, which adds pressure on vendors, standards bodies and cloud providers to pull post-quantum adoption timelines forward. Organizations that must keep data confidential for a decade or more — government contractors, finance, healthcare and infrastructure operators — are the most immediately affected. The wording is carefully hedged: the NSA speaks of &quot;transition&quot; and &quot;prioritizing implementation,&quot; not a declaration that RSA or ECDSA are broken today, and a companion release states the current assessment is that recent advances in quantum computing do not present an immediate and widespread threat. By contrast, the UK&\#x27;s NCSC frames its own guidance around completing the highest-priority actions by 1 January 2031, a markedly less urgent tone than the NSA&\#x27;s.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical and quantum computers. Today&\#x27;s public-key systems — RSA and elliptic-curve signatures such as ECDSA — would be broken by Shor&\#x27;s algorithm given a sufficiently large quantum computer, so NIST has standardized replacements including ML-KEM \(formerly CRYSTALS-Kyber, published as FIPS 203\) for key encapsulation. The NSA&\#x27;s CNSA 2.0 suite sets out quantum-resistant algorithm requirements for National Security Systems on a phased schedule running through 2031. The &quot;harvest now, decrypt later&quot; threat model assumes adversaries are already recording encrypted traffic so they can decrypt it once quantum capability arrives — which is why migration has to start long before the hardware exists.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Resources/CNSA-Suite/">CNSA Suite - National Security Agency/Central Security Service</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://www.paloaltonetworks.com/cyberpedia/harvest-now-decrypt-later-hndl">Harvest Now, Decrypt Later: Quantum Security Risk</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were skeptical of imminent danger but broadly supportive of the push, reading the wording closely: several noted the NSA says &quot;transition&quot; and &quot;must prioritize implementation&quot; rather than &quot;must stop&quot; using non-PQC algorithms, and identified harvest-now-decrypt-later as the real rationale rather than an RSA/ECDSA break. Others contrasted the NSA&\#x27;s urgency with the UK NCSC&\#x27;s advisory, which attaches a 1 January 2031 deadline to the highest-priority actions, and one commenter quoted the same-day companion release conceding no &quot;immediate and widespread threat&quot; while still calling for accelerated upgrades.

**Tags**: `#post-quantum cryptography`, `#NSA`, `#security policy`, `#cryptography`, `#quantum computing`

---

<a id="item-3"></a>
## [Amber Eye AI engine aims for top-level Slay the Spire play](https://8e9f.github.io/amber_eye/) ⭐️ 8.0/10

A project called Amber Eye has published a design write-up describing an AI engine built to play Slay the Spire at a top level, targeting an abstracted version of the game it calls &quot;ideal Spire&quot; where random outcomes are drawn truly at random rather than from a seeded RNG. The work drew 156 upvotes and 80 comments on Hacker News, with discussion ranging from card-evaluation quirks to porting the game to mobile. Slay the Spire is a deck-building roguelike whose difficulty comes from long-horizon planning under uncertainty, making it a harder strategic target than the perfect-information games that dominated earlier AI milestones. A strong engine provides an objective reference point for debates about optimal play, and the discussion shows the approach may generalize to other turn-based strategy games. The engine deliberately optimizes for &quot;ideal Spire&quot; rather than the retail game, since optimally solving the real seeded version would partly reduce to reverse-engineering the seed sequence. Commenters note its strength appears to lie in macro-level strategy — pathing, card rewards, removals and upgrades — and that this compensates for weaker micro-level play, while its evaluation of specific cards such as Searing Blow has been questioned.

hackernews · gcmeplz · Dec 2, 18:38 · [Discussion](https://news.ycombinator.com/item?id=50733552)

**Background**: Slay the Spire, released in 2019 by indie studio Mega Crit, combines deck-building with roguelike structure: players climb a procedurally generated spire, choosing between combat, events, shops and rest sites while assembling a deck from card rewards. Outcomes such as card draws, enemy intents and map layout are generated by a seeded random number generator, so a run is technically deterministic given its seed. Game AI research often separates such games into macro decisions \(long-term deck and route planning\) and micro decisions \(turn-by-turn play\), and randomness modeling — whether to treat chance outcomes as true probability or as a known seed — is a central design choice.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Slay_the_Spire">Slay the Spire - Wikipedia</a></li>
<li><a href="https://slay-the-spire.fandom.com/wiki/Events">Events | Slay the Spire Wiki | Fandom</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic and analytically engaged: one argued the model badly undervalues Searing Blow because its upgrades scale superlinearly, another asked whether the same approach could work for Darkest Dungeon, and a third clarified that the engine targets &quot;ideal Spire&quot; rather than seeded play. One developer reported using an AI coding agent to port Slay the Spire 2 to iPhone in about 2.5 hours including QA, and another found it pleasantly surprising that strong macro strategy can compensate for weak micro play.

**Tags**: `#AI`, `#game AI`, `#Slay the Spire`, `#reinforcement learning`, `#game engine`

---

<a id="item-4"></a>
## [Nvidia and SpaceX Reportedly Team Up to Put Datacenters in Orbit](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 8.0/10

Nvidia is reportedly partnering with SpaceX to launch datacenters into orbit, according to a Next Platform report dated December 2, 2026 that has circulated widely without published technical specifics. The claim has not been backed by detailed engineering data, leaving the scope, timeline, and configuration of any orbital compute deployment unclear. If it materializes, the partnership would tie the two most prominent names in AI accelerators and launch services to a bet that orbital compute can eventually compete with terrestrial datacenters, a proposition that has attracted growing interest as AI power demand strains terrestrial grids. It also matters because Nvidia&\#x27;s involvement would lend credibility to a concept that physicists and engineers have so far treated as economically implausible at scale. The report provides no figures on satellite count, power budget, launch cadence, or cost, so it remains speculative. Critics note that the fundamental constraint is thermal: in vacuum only radiative cooling works, and community calculations put the required radiator area for a 1 GW, 40°C thermal load at roughly 2 km², plus about 2.45 km² of solar panels at 30 percent efficiency to power it.

hackernews · jonbaer · Dec 2, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50730556)

**Background**: Terrestrial datacenters dump waste heat into air or water via convection, but space offers no medium to carry heat away, so orbital facilities must radiate it away as infrared light — a process governed by the Stefan–Boltzmann law, where radiated power scales with surface area and the fourth power of temperature. The main attraction of orbit is continuous, unobstructed sunlight for solar power; SpaceX has previously sketched &\#x27;AI1&\#x27; satellites with solar arrays of roughly 600 square meters each. Researchers including NASA JPL physicist Slava Turyshev have published analyses arguing that mass, heat rejection, and launch costs create a physics-driven economic wall for orbital AI datacenters, while other work explores orbital edge computing as a route to lower-carbon processing.

<details><summary>References</summary>
<ul>
<li><a href="https://yage.ai/share/space-datacenter-thermal-en-20260421.html">The Thermal Problem of Space Data Centers : An Order-of-Magnitude...</a></li>
<li><a href="https://arstechnica.com/space/2026/07/how-hard-is-it-to-build-orbital-data-centers-actually/">How hard is it to build orbital data centers , actually? - Ars Technica</a></li>
<li><a href="https://techxplore.com/news/2026-11-physics-wall-orbital-ai-centers.html">The physics wall facing orbital AI data centers</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical, with one running Stefan–Boltzmann numbers to show a 1 GW facility would need roughly 2 km² of radiators and a similar area of solar panels, and another asking how orbital datacenters could ever beat Earth-based facilities powered by renewables and closed-loop cooling. Others raised sustainability and astronomy concerns — launch emissions, orbital debris, interference with optical and radio astronomy — while one pointed out that Nvidia holds about 130 million SpaceX shares, suggesting a financial incentive behind the partnership.

**Tags**: `#Nvidia`, `#SpaceX`, `#space datacenters`, `#thermal management`, `#Hacker News discussion`

---

<a id="item-5"></a>
## [Dwarkesh Patel Urges Anthropic and OpenAI to Release Internal Models](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

Dwarkesh Patel published an essay arguing that frontier labs such as Anthropic and OpenAI should publicly release the models they currently keep internal, proposing concretely that Anthropic not use its next most capable model \(referred to as &quot;Model 5&quot;\) for internal AI R&amp;D until it has been available to outside customers for at least 14 days. The piece is built around the claim that there is no defensible &quot;internal-external gap&quot; between what labs deploy and what they secretly use, and it ties that argument to recursive self-improvement and the widening power asymmetry between model builders and the rest of society. The essay reframes AI governance around a rarely examined asymmetry: labs can use their strongest models internally for AI research long before regulators, researchers, or the public can inspect anything comparable. If recursive self-improvement dynamics are real, that gap compounds quickly, meaning the window for outside scrutiny may close well before the problem becomes obvious to outsiders. The concrete ask is modest and unilateral — a short public-availability waiting period that labs could adopt voluntarily without legislation. Critics in the discussion noted an apparent inconsistency: the same proposal would bar labs from using new models to train further AI for a set period while simultaneously making those models immediately available to everyone else, and others warned that any mandated public access could be priced prohibitively.

hackernews · jekude · Dec 2, 20:28 · [Discussion](https://news.ycombinator.com/item?id=50735572)

**Background**: Frontier labs are the small group of companies — OpenAI, Anthropic, Google DeepMind and a few others — building the most capable AI systems, and they typically release a weaker, safety-tuned version publicly while retaining stronger internal checkpoints. Recursive self-improvement \(RSI\) refers to a hypothetical process in which an AI system iteratively designs a more capable successor, so that each generation accelerates the next; even partial versions of this loop, where models increasingly conduct AI research themselves, are a central concern in safety debates. The essay&\#x27;s &quot;internal-external gap&quot; names the distance between the best model a lab has and the best model the public can access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dwarkesh.com/p/no-internal-external-gap">Anthropic &amp; OpenAI should release their secret internal models</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement - Wikipedia</a></li>
<li><a href="https://coldaitimes.com/frontier-ai-labs-test-voluntary-governance-before-government-acts/">Frontier AI Labs Test Voluntary Governance ... | The ColdAI Times</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely agreed the power asymmetry is underdiscussed, with one praising the framing of labs as &quot;RSI companies that happen to be serving users on the way&quot; and warning the feedback loops mean it will be too late once the problem is obvious. Others split on remedies: some wanted architectural transparency in the spirit of the original &quot;Attention Is All You Need&quot; paper or open-weight releases rather than mandatory model access, one commenter opposed strong regulation while still insisting labs should not build models they cannot release safely, and several flagged pricing and logical-consistency problems with the proposal.

**Tags**: `#AI governance`, `#AI safety`, `#OpenAI`, `#Anthropic`, `#model transparency`

---

<a id="item-6"></a>
## [AI Adoption Is an Org Design Problem, Not a Tooling Choice](https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem) ⭐️ 7.0/10

A Hacker News discussion of a Cottage Industry essay argues that successful AI adoption depends more on redesigning teams, roles, and processes than on picking the right models or tools, drawing 80 comments. The reframing shifts attention from procurement and model benchmarks to the harder work of changing incentives, review practices, and team structures, which directly affects engineering leaders and companies trying to scale AI agents. Commenters stress that directing dozens of AI agents can be overwhelming and that writing specs and reviewing agent-generated code may be no faster than coding directly; the piece is commentary rather than a technical breakthrough.

hackernews · kevinmannix · Dec 2, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50733215)

**Background**: AI agents are software systems that can plan and carry out multi-step tasks, often by calling tools or other models, rather than only responding to single prompts. As such tools enter engineering workflows, adoption raises questions about who writes specifications, who reviews output, how work is allocated, and how teams measure productivity—issues that are organizational as much as technical.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_intelligence">Artificial intelligence - Wikipedia</a></li>
<li><a href="https://www.coursera.org/learn/intro-to-ai-agents-agentic-ai">Intro to AI Agents and Agentic AI | Coursera</a></li>

</ul>
</details>

**Discussion**: The discussion is skeptical rather than hype-driven: one commenter argues that directing 50 or more agents will not suit everyone, another says spec-writing and code review can negate agent speedups, and others fact-check the AWS origin story while noting that organizational and process inertia is what still protects incumbents. A further commenter finds the case against AI mandates convincing but not AI-specific, and favors a pilot-and-share approach that rewards outcomes over usage.

**Tags**: `#AI adoption`, `#org design`, `#software engineering`, `#AI agents`, `#developer productivity`

---

<a id="item-7"></a>
## [Laravel Launches Laravel Go, a Full-Stack Framework Port for Go](https://github.com/laravel/go) ⭐️ 7.0/10

Laravel has published Laravel Go, a full-stack web framework for Go that brings routing, authentication, models, queues, workflows, and real-time events out of the box, currently in beta. The project is hosted at github.com/laravel/go alongside an official Laravel blog announcement and a Laravel Cloud deployment guide. It is an unexpected move for one of the most opinionated PHP frameworks to re-implement its conventions in Go, a language whose community has traditionally favored minimal libraries over heavyweight frameworks. If it gains traction, it could give Go developers a Laravel-style productivity stack and pressure the existing Go ecosystem players like Gin, Echo, and Buffalo. Laravel Go is described as a full-stack framework for &quot;ambitious applications&quot; with a simple, fast routing engine and first-party support for databases, caches, and queues through Laravel Cloud. It ships in beta, so APIs and conventions are likely still in flux, and it remains to be seen how idiomatically Laravel&\#x27;s PHP-era patterns, such as Blade templates, translate into Go.

hackernews · adrianthedev · Dec 2, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50733083)

**Background**: Laravel is a long-running open-source PHP web framework known for its expressive syntax and batteries-included approach, bundling routing, ORM, templating, queues, and auth so developers can ship quickly. Such frameworks are called &quot;opinionated&quot; because they enforce a preferred project structure and conventions rather than leaving architectural decisions open. Go, by contrast, ships with a comprehensive standard net/http package and its community has generally preferred small composable libraries, which is why cross-language framework ports are often debated.

<details><summary>References</summary>
<ul>
<li><a href="https://laravel.com/blog/introducing-laravel-for-go">Introducing Laravel Go</a></li>
<li><a href="https://github.com/laravel/go">GitHub - laravel/go: Laravel Go is a full-stack web framework ...</a></li>
<li><a href="https://laravel.com/cloud/docs/deploy-guides/laravel-go">Laravel Go deploy guide - Laravel Cloud</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were split: some questioned whether frameworks remain relevant in the age of AI-assisted coding, and whether an opinionated framework can survive leaving its home language at all, noting a parallel Laravel Rust experiment. Others praised Laravel&\#x27;s productivity and said Go is a natural fit for PHP-style web apps, while Go purists argued that standard net/http is sufficient and a framework just adds cruft developers must fight.

**Tags**: `#Laravel`, `#Go`, `#web frameworks`, `#PHP`, `#software architecture`

---

<a id="item-8"></a>
## [DeepMind&\#x27;s CellGemma predicts cell responses to speed cancer therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

Google DeepMind introduced CellGemma, an open biological foundation model built on the Gemma 4 E4B architecture and fine-tuned to predict how human cells respond to perturbations such as drugs, cytokines, and genetic changes. The model takes baseline gene expression plus perturbation information as input and is designed to let researchers virtually screen thousands of candidate drugs and gene targets before committing to lab experiments. A credible AI-for-biology release from a major lab signals that frontier model builders increasingly see cellular response prediction as a high-value target, potentially compressing the expensive early screening phase of cancer drug discovery. If the approach holds up, it could shift how academic and industry labs prioritize experiments, but the methodological pushback suggests the field still lacks agreed benchmarks for judging such models. CellGemma is a lightweight, non-conversational open model that consumes baseline gene expression together with perturbational information rather than operating as a chatbot. Critics on Hacker News noted that several baselines in the accompanying paper fail to beat a simple mean-shift predictor, and that because the model has mean expression available within its context window, it may only need to reproduce that baseline while competing models are not given the same input.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**Background**: Gemma is Google DeepMind&\#x27;s family of lightweight open-weight models derived from the technology behind Gemini, and CellGemma is a domain-specific fine-tune of that lineage for biology. Predicting cellular responses to perturbations is a core problem in computational drug discovery: a model that can forecast how a cell&\#x27;s gene expression changes after a chemical or genetic intervention could prioritize which experiments to run. Evaluating such models is notoriously hard, since biological data are noisy, batch effects are common, and simple statistical baselines can be surprisingly strong.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>

</ul>
</details>

**Discussion**: Hacker News reaction was mixed: one commenter who read the paper criticized baselines that fail to beat mean-shift and raised concerns about possible evaluation leakage, while others questioned whether high-level token-prediction approaches can meaningfully model cellular biology at all, arguing the field still lacks ground-truth understanding of what happens inside cells. Supporters praised DeepMind&\#x27;s recent output and suggested the model&\#x27;s most practical near-term value is flagging whether an experiment is simply recapitulating known biology or hitting a known pathway.

**Tags**: `#AI for biology`, `#DeepMind`, `#Gemma`, `#cancer research`, `#model evaluation`

---

<a id="item-9"></a>
## [OpenSSH Publishes Post-Quantum Cryptography Page Covering ML-KEM and ML-DSA](https://www.openssh.org/pq.html) ⭐️ 7.0/10

The OpenSSH project&\#x27;s official post-quantum page documents that post-quantum key agreement has been enabled by default since OpenSSH 9.0 \(April 2022\) via sntrup761x25519-sha512, that mlkem768x25519-sha256 was added in OpenSSH 9.9 and became the new default in OpenSSH 10.0 \(April 2025\), and that ML-DSA \(Dilithium\) signature keys are now usable. The page was surfaced on Hacker News, where users noted you can already run ssh-keygen -t mldsa44-ed25519 on macOS to create a hybrid post-quantum key. Because hybrid post-quantum key exchange has been the default for years, ordinary SSH sessions are already protected against &quot;store now, decrypt later&quot; attacks in which traffic is recorded today and decrypted once a quantum computer exists. The harder half of the migration is authentication, and ML-DSA host and user keys are what will eventually replace RSA and ECC keys across servers, CI systems, and embedded devices. Hybrid schemes run a post-quantum algorithm alongside X25519 so the session key is only recoverable if both are broken, at a cost of a few kilobytes per handshake, whereas ML-DSA keys and signatures are substantially larger than Ed25519 ones. Interoperability is still uneven: one commenter found an mldsa44-ed25519 key generated with macOS 27&\#x27;s bundled OpenSSH\_10.5p1 failed against servers running 10.6, and only worked after regenerating the key on 10.6 itself.

hackernews · pmontra · Dec 2, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50734745)

**Background**: SSH uses two separate cryptographic layers: key exchange \(KexAlgorithms\) negotiates a temporary session key to encrypt traffic, while host and user keys authenticate the server and the client. A future quantum computer running Shor&\#x27;s algorithm could break the Diffie-Hellman and elliptic-curve math underlying both, which is why the industry is moving to NIST-standardized post-quantum algorithms — ML-KEM \(formerly Kyber\) for key encapsulation and ML-DSA \(formerly Dilithium, standardized as FIPS 204 in August 2024\) for signatures. Hybrid designs combine a classical algorithm with a post-quantum one so that security holds as long as either component survives.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://www.rfc-editor.org/rfc/rfc9941.html">Secure Shell (SSH) Key Exchange Method Using Hybrid ...</a></li>

</ul>
</details>

**Discussion**: Commenters focused on practical friction rather than theory: version-skew problems between Apple&\#x27;s bundled OpenSSH and newer upstream releases, and legacy environments such as a VAX/VMS system defended by TinySSH, which only implements NTRU Prime and no Kyber or Dilithium, while the plant&\#x27;s terminal emulators \(Reflections, Rocket Bluezone\) support neither. Others linked an archived snapshot and an older &quot;upgrade your SSH keys&quot; guide, and at least one reader expressed skepticism about the quantum timeline, joking about waiting for macOS 30 or an &quot;MX MAX&quot; chip.

**Tags**: `#OpenSSH`, `#post-quantum cryptography`, `#SSH`, `#security`, `#ML-DSA`

---

<a id="item-10"></a>
## [GameMaker Adopts Godot&\#x27;s AI Contribution Policy for Consistency](https://gamemaker.io/en/blog/gamemaker-ai-contributions) ⭐️ 7.0/10

GameMaker published a new AI-assisted contributions policy that closely mirrors the one Godot introduced on June 30, 2026, treating code changes of 15 lines or fewer as trivial while assessing anything larger on a case-by-case basis. The policy also bars AI-generated user-facing media such as documentation, images and audio, and asks contributors to hand-write the documentation for their own changes as proof they understand the code. Two of the most widely used indie game engines now share near-identical rules on AI contributions, which gives developers a consistent standard to work against instead of guessing at each project&\#x27;s norms. It also signals that AI governance in open source is consolidating around a &quot;human-authored, disclosed, and reviewed&quot; model rather than an outright ban or unrestricted acceptance. The 15-line threshold is explicitly borrowed from Godot, and GameMaker frames the policy as applying to its own repositories and contribution workflow rather than to games made with the engine. Like Godot&\#x27;s rules, it leaves room for case-by-case judgment on larger AI-assisted patches, so enforcement ultimately depends on maintainer discretion.

hackernews · ivorius · Dec 2, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50729675)

**Background**: Godot announced stricter contribution rules in mid-2026, prohibiting autonomous AI agents and &quot;vibe coding&quot; \(describing a task in natural language and letting an LLM write the code\), requiring disclosure of AI assistance, and disallowing AI-written commit messages or issue replies. The backdrop is a wave of low-quality AI-generated pull requests that has pushed projects such as cURL to end its bug bounty and forced maintainers to add disclosure and verification gates. GameMaker is the engine behind indie hits including Undertale, so its policy choices carry weight well beyond its own codebase.

<details><summary>References</summary>
<ul>
<li><a href="https://gamemaker.io/en/blog/gamemaker-ai-contributions">AI -Assisted Contributions in GameMaker</a></li>
<li><a href="https://godotengine.org/article/contribution-policy-2026/">Changes to our Contribution Policies – Godot Engine</a></li>
<li><a href="https://www.rockpapershotgun.com/human-developers-should-be-at-the-forefront-of-software-development-the-engine-behind-undertale-gamemaker-is-introducing-guidelines-for-ai-contributions">&quot;Human developers should be at the forefront of...&quot; | Rock Paper Shotg...</a></li>

</ul>
</details>

**Discussion**: Commenters broadly supported the policy direction: one compared today&\#x27;s AI backlash to the 1980s dismissal of Photoshop art, another argued that engineers running AI agents overnight saw no real productivity gain because human review remains the bottleneck, and a third framed large open-source projects as consensus-building mechanisms that must define \*how\* things are done. Some noted that Bevy takes a more permissive stance, merely &quot;tolerating careful human-driven AI&quot; while restricting AI in communication artifacts like docs, issues and commit messages.

**Tags**: `#AI policy`, `#GameMaker`, `#Godot`, `#open source`, `#game development`

---

<a id="item-11"></a>
## [Motional launches driverless Ioniq 5 robotaxis on Uber in Las Vegas](https://electrek.co/2026/12/02/motional-driverless-robotaxi-uber-las-vegas/) ⭐️ 7.0/10

Motional has removed the safety driver from its Hyundai Ioniq 5 robotaxis operating on Uber in Las Vegas, so from today Uber riders in the city can be matched with a Motional vehicle that has nobody behind the wheel. The launch lands just as Waymo, Uber&\#x27;s most important autonomy partner, prepares to sell rides through its own app in cities where it currently works with Uber. This is a notable commercial autonomy milestone and a genuine comeback for Motional, which was close to collapse two years ago, showing that fully driverless ride-hailing is expanding beyond a single dominant player. It also complicates Uber&\#x27;s partnership strategy, since Waymo&\#x27;s move to its own app could turn today&\#x27;s partners into tomorrow&\#x27;s competitors. The vehicles are SAE Level 4 Ioniq 5 robotaxis built with Hyundai, and Motional says it has previously conducted more than 130,000 autonomous rides through early commercial pilots. The report itself is brief and does not disclose the size of the Las Vegas service area, the number of driverless vehicles deployed, or what safety monitoring remains in place.

rss · Electrek · Dec 2, 14:17

**Background**: Motional is an American autonomous vehicle company founded in March 2020 as a joint venture between Hyundai Motor Group and auto supplier Aptiv, now majority-owned by Hyundai, with headquarters in Boston and operations in Pittsburgh, Singapore, Las Vegas and Los Angeles. The Ioniq 5 robotaxi, based on Hyundai&\#x27;s all-electric Ioniq 5, is Motional&\#x27;s first commercial vehicle and is designed as an SAE Level 4 system that can operate without a driver. Removing the safety driver — the trained person who typically sits behind the wheel to take over if software fails — is the step that turns a supervised pilot into a genuinely driverless commercial service, which is the milestone this launch represents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Motional">Motional - Wikipedia</a></li>
<li><a href="https://motional.com/who-we-are">Who We Are | Motional</a></li>
<li><a href="https://www.hyundai.com/worldwide/en/newsroom/detail/0000000477">Motional and Hyundai Motor Group unveil the IONIQ 5 Robotaxi ...</a></li>

</ul>
</details>

**Tags**: `#autonomous vehicles`, `#robotaxi`, `#Motional`, `#Uber`, `#Waymo`

---

<a id="item-12"></a>
## [AI2 releases MolmoWeb 2, an open visual web agent trained with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2) ⭐️ 7.0/10

The Allen Institute for AI \(AI2\) published MolmoWeb 2 on Hugging Face, a family of openly released visual web agents that operate a browser from screenshots to complete long-horizon tasks, and this generation is trained with reinforcement learning rather than pure imitation. The release ships multiple model sizes — including a 4B checkpoint that can be served locally with vLLM — and is presented as a step forward for open research on browser-based agents. Web agents are one of the most active frontiers in AI, but the strongest systems are usually closed and reachable only through paid APIs, which limits reproducibility and independent research. By releasing weights, data and training recipes for an agent that works from pixels alone, AI2 gives academic and open-source developers a real baseline to study, audit and improve upon. MolmoWeb 2 follows the Molmo2 architecture, pairing a Qwen3-8B language model with a SigLIP 2 vision backbone and driving the browser purely from screenshots rather than DOM access. The 4B model can be launched with a single command \(\`vllm serve allenai/molmoweb2\_4B --port 8005 --max-model-len 65536\`\), and the long 65,536-token context is needed for multi-step browser tasks; a hosted demo is also available for quick trials.

rss · HuggingFace Blog · Dec 2, 15:59

**Background**: A &quot;web agent&quot; is a model that is given a goal in natural language and then acts inside a browser — clicking, typing, scrolling and reading pages — until the task is done. Because real websites are messy and unpredictable, an agent that works only from screenshots has to ground language instructions in raw visual layout, which is why these systems build on vision-language models. AI2&\#x27;s Molmo family is a line of fully open multimodal models; MolmoWeb adapts that foundation into a browser-control agent, and reinforcement learning lets it improve from task success signals instead of only copying recorded human demonstrations.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/allenai/MolmoWeb-4B">allenai/ MolmoWeb -4B · Hugging Face</a></li>
<li><a href="https://awesomeagents.ai/news/molmoweb-ai2-open-source-web-agent/">Ai 2 Drops MolmoWeb - Open-Source Web Agent... | Awesome Agents</a></li>
<li><a href="https://neurohive.io/ru/novosti/molmoweb2/">MolmoWeb 2 : открытый веб-агент Ai 2 — бенчмарки и запуск</a></li>

</ul>
</details>

**Tags**: `#web-agents`, `#reinforcement-learning`, `#vision-language-models`, `#open-source-models`, `#AI2`

---

<a id="item-13"></a>
## [Freelancer Says AI Ended Their Web Dev Career, Igniting Debate](https://marcarea.com/weblog/2026/11/04/ai-and-me) ⭐️ 6.0/10

A freelance web developer published a personal essay on marcarea.com arguing that AI tools have eroded their livelihood to the point where freelance web development is effectively over for them. The post reached the front page of Hacker News, drawing roughly 292 points and 262 comments. The essay is a concrete, first-person data point in the broader debate over AI&\#x27;s effect on knowledge work and solo freelancers, a group with little institutional cushioning. It also matters because the discussion reframes the question from &\#x27;AI vs. developers&\#x27; to &\#x27;what clients actually pay for,&\#x27; which affects how freelancers position themselves. The piece is an anecdotal, lived-experience narrative without supporting data, and the news value comes mainly from the comment thread rather than the post itself. Commenters with long careers dating back to the 2000s noted that much of this work was already displaced by WordPress templates and site builders years earlier.

hackernews · vishnugupta · Dec 2, 18:00 · [Discussion](https://news.ycombinator.com/item?id=50732864)

**Background**: Freelance web development has traditionally meant building and maintaining websites for small businesses and non-technical clients who cannot do it themselves. Since the mid-2010s, no-code and low-code platforms such as Wix, Squarespace, Webflow and Framer, along with flexible WordPress themes, have let such clients assemble a site without hiring a developer. AI coding tools and prompt-to-website generators now extend that same automation to writing markup, styles and scripts, which is the layer the author says has been taken away.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sitebuilderreport.com/no-code-website-builders">The 5 Best No Code Website Builders Of 2026</a></li>
<li><a href="https://www.lowcode.agency/blog/no-code-website-builder">Best No-Code Website Builders for Small Business (2026)</a></li>
<li><a href="https://emergent.sh/learn/best-no-code-website-builders">Best No-Code Website Builders in 2026: 9 Compared</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly sympathetic but skeptical of the thesis: several commenters argue site builders and WordPress displaced most of this work years ago, so AI is accelerating rather than causing the shift. Others insist clients pay for accountability, guaranteed support and ongoing maintenance rather than raw TypeScript and CSS, and veteran freelancers share career histories to argue that adaptation, not extinction, is the pattern.

**Tags**: `#AI impact on jobs`, `#freelancing`, `#web development`, `#labor market`, `#career`

---

<a id="item-14"></a>
## [Zig standard library gets a faster, more accurate float parser and formatter](https://codeberg.org/ziglang/zig/pulls/37793) ⭐️ 6.0/10

Pull request \#37793, authored by tiehuis, replaces Zig&\#x27;s std.fmt.float implementation with a new floating-point formatting and parsing algorithm derived from Russ Cox&\#x27;s published research on fast and simple float-to-decimal and decimal-to-float conversion, and adds a set of historic floating-point test cases for validation. The author reports the new code is both faster and more accurate than the earlier approach and roughly on par with a Zig port of zmij. Float parsing and formatting sit on the hot path of JSON handling, serialization, logging and REPL/printf output, so a faster and more exactly-rounded implementation improves both correctness and performance for essentially every Zig program. It also shows Zig&\#x27;s standard library converging on the state of the art in numeric I/O rather than trailing established algorithms like Ryū and Dragonbox. In the PR discussion the author says a comparison against a Zig port of zmij — generally regarded as one of the fastest formatting implementations — showed roughly equal speed, which commenter zokir flags as surprising since most existing benchmarks put zmij well ahead of uscale, and asks whether the Zig port is slower or the new uscale-based code found extra speedups. The author also stresses that raw speed is not the only consideration, weighing simplicity and exactness of the algorithm.

hackernews · Retro\_Dev · Dec 2, 18:42 · [Discussion](https://news.ycombinator.com/item?id=50733624)

**Background**: Converting between a binary floating-point number and its decimal text form is surprisingly hard: the naive approach of multiplying or dividing by powers of ten loses precision, so implementations need extended-precision arithmetic or clever lookup tables to guarantee that a printed value parses back to the exact same bits \(round-trip safety\) and that the shortest such representation is chosen. A lineage of algorithms has tackled this — Dragon4, Grisu3, Ryū and Dragonbox — each generation getting simpler and faster, and Russ Cox&\#x27;s recent write-ups argue that the problem is now close to an optimal solution. Zig is a general-purpose systems programming language created by Andrew Kelley that emphasizes performance, simplicity and explicit control \(no hidden allocations\), with its compiler and standard library developed in the open on Codeberg.

<details><summary>References</summary>
<ul>
<li><a href="https://codeberg.org/ziglang/zig/pulls/37793">std.fmt.float: new floating-point formatting/parsing algorithm</a></li>
<li><a href="https://research.swtch.com/fp">research!rsc: Floating-Point Printing and Parsing Can Be ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zig_%28programming_language%29">Zig (programming language)</a></li>

</ul>
</details>

**Discussion**: Commenters are enthusiastic about the underlying research rather than the PR mechanics, urging readers to go through Russ Cox&\#x27;s blog \(research.swtch.com\) and specifically his floating-point series at research.swtch.com/fp, with several crediting him as an inspiration for their own careers. The main technical pushback comes from zokir, who questions the benchmark claim that the new code matches a Zig port of zmij given zmij&\#x27;s usual lead over uscale, while others simply express appreciation that serious, hand-crafted software engineering is still being done.

**Tags**: `#zig`, `#floating-point`, `#parsing`, `#performance`, `#programming-languages`

---

<a id="item-15"></a>
## [Sub-minute CI: engineering target meets caching and measurement debate](https://engineering.moab.com/posts/subminute-ci/) ⭐️ 6.0/10

A Moab Engineering blog post titled &quot;Subminute CI&quot; describes how to bring continuous integration pipelines below the one-minute mark, and the accompanying Hacker News discussion focuses on how such timings should be measured and made reliable. The item is a practical engineering write-up rather than a product or version announcement. CI latency directly affects developer feedback loops and merge throughput, so shaving pipelines down to sub-minute times can make small commits cheaper to validate and reduce context switching. The discussion also shows that the headline number is only useful if tail latency, cache correctness, and hardware cost are addressed. The blog&\#x27;s target is a wall-clock pipeline duration under 60 seconds, but commenters note that measuring the median can hide a bad distribution—for example, 60% of runs at one second and 40% at one hour. The thread also raises CI cache poisoning, the need to record which hardware built which artifact, and alternatives such as self-hosted high-core test machines and git trailers to skip redundant work.

hackernews · tamentis · Dec 2, 17:54 · [Discussion](https://news.ycombinator.com/item?id=50732761)

**Background**: Continuous integration \(CI\) is the practice of automatically building and testing code changes, usually on every push or pull request, so teams catch integration problems early. CI systems often use caches—stored dependencies, build outputs, or Docker layers—to avoid repeating work, but caches must be scoped and validated carefully because untrusted code can poison shared entries. Self-hosted runners move CI jobs onto dedicated or on-prem hardware, which can reduce per-minute cloud costs and provide persistent caches. Hermetic builds, as described by Bazel, depend only on declared inputs, making caching and reproducibility easier to reason about.

<details><summary>References</summary>
<ul>
<li><a href="https://martinfowler.com/articles/continuousIntegration.html">Continuous Integration</a></li>
<li><a href="https://circleci.com/blog/circleci-self-hosted-runners/">CircleCI self-hosted runners: Keep your code on your ...</a></li>
<li><a href="https://bazel.build/basics/hermeticity">Hermeticity - Bazel Documentation</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is broadly practical and skeptical of simple timing claims: one commenter says median CI time is misleading and tail percentiles matter more, while another warns that CI caching is &quot;terribly hard to do correct&quot; and can create a &quot;poisonous cache.&quot; Others share alternative tactics—an aging 22-core/44-thread Xeon workstation for a 75,000-test pytest suite, git trailers to skip repeated work—and one top-level comment is a self-promotional plug for a CI analytics tool called pipescan.

**Tags**: `#CI/CD`, `#build performance`, `#software engineering`, `#caching`, `#developer productivity`

---

<a id="item-16"></a>
## [RCMP Raid B.C. Home Suspected of Hosting North Korean &\#x27;Laptop Farm&\#x27;](https://www.cbc.ca/news/canada/north-korea-remote-workers-home-raid-9.7432396) ⭐️ 6.0/10

The RCMP raided a home in Surrey, British Columbia, suspected of serving as a &\#x27;laptop farm&\#x27; for North Korean IT workers, after the resident admitted he was paid roughly 20 percent to host laptops and forward crypto and login credentials for someone he met on Fiverr. According to the CBC report, the resident believed he was simply helping an overseas freelancer appear to work from Canada. This is a concrete, documented case of the DPRK IT-worker scheme reaching ordinary Canadian households, showing how the fraud&\#x27;s logistics now depend on paid local facilitators rather than hardened state operatives. For employers, it underscores that remote-hiring identity checks based on a North American address or company-issued laptop prove nothing about who is actually typing. The facilitator said he received about 20 percent for &\#x27;doing nothing&\#x27; beyond shipping crypto and login details, a model that lets operatives abroad pass background and location checks while using company hardware inside Canada. RCMP warnings since July 2025 describe DPRK workers using stolen or fabricated identities to take contract IT, design, and database roles, with wages funneled back to the regime.

hackernews · cf100clunk · Dec 2, 16:35 · [Discussion](https://news.ycombinator.com/item?id=50731512)

**Background**: North Korea has long dispatched IT workers abroad to earn hard currency, and sanctions and tightened hiring scrutiny pushed the operation into a remote, identity-fraud model. Because companies send work laptops to the address on file and verify location by IP, operatives recruit local people to receive the hardware and keep it powered and connected — the &\#x27;laptop farm.&\#x27; The laptops sit in homes like the one in Surrey while the actual worker logs in from overseas, so the employer&\#x27;s device-based and address-based controls are satisfied.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/North_Korean_remote_worker_scheme">North Korean remote worker scheme - Wikipedia</a></li>
<li><a href="https://www.slashgear.com/1926316/laptop-farm-explained-what-used-for-answer/">Laptop Farm: What It Is &amp; How It&#x27;s Used, Explained - SlashGear</a></li>
<li><a href="https://cyberresilience.com/blog/north-korean-it-worker-fraud-red-flags">How North Korean IT Worker Fraud Works | Resilience</a></li>

</ul>
</details>

**Discussion**: Commenters drew a parallel to AI agents eventually hiring human hands the same way, since anyone willing to take crypto and ask no questions is easy to find. Others pushed back that these overseas workers are genuinely skilled freelancers delivering value and questioned treating them as criminals, while one noted that what once sounded like science fiction now reads as grubby crime and espionage.

**Tags**: `#North Korea`, `#IT hiring fraud`, `#cybersecurity`, `#remote work`, `#identity verification`

---

<a id="item-17"></a>
## [EVA-Bench Adds 8 Languages to Expose Voice Agent Gaps](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual) ⭐️ 6.0/10

ServiceNow AI released EVA-Multilingual, an extension of its EVA-Bench voice agent benchmark that now covers all 213 enterprise call scenarios in 9 languages — English plus 8 others. Testing six voice agent systems showed performance dropped in every one of the eight non-English languages, with EVA-A task accuracy falling by roughly 17 points on average and EVA-X conversation quality also declining. English-only benchmark scores give a misleadingly rosy picture of voice agents, so teams deploying multilingual customer-facing automation may be overestimating readiness. The results argue for making cross-lingual evaluation a standard part of agent release criteria rather than an afterthought. EVA-Bench is an end-to-end framework that orchestrates bot-to-bot audio conversations and scores them on both task accuracy \(EVA-A\) and interaction experience \(EVA-X\); the multilingual release required changes to EVA&\#x27;s data and metrics to capture language-specific failure modes such as pronunciation, code-switching, and localized entity handling. The key caveat is that the reported gaps come from a small sample of six systems, so the absolute numbers should be read as directional evidence of a cross-lingual deficit rather than a definitive ranking.

rss · HuggingFace Blog · Dec 2, 15:06

**Background**: Voice agents — AI systems that handle spoken conversations end to end — are increasingly used for enterprise tasks like customer support and scheduling, but most public benchmarks test them only in English. Cross-lingual evaluation is a known weak spot across LLM benchmarking generally: models that look near-parity in English often degrade noticeably in lower-resource languages, and voice adds further layers of difficulty from speech recognition and synthesis. EVA-Bench was introduced precisely to simulate realistic enterprise calls and measure voice-specific failure modes, and this release extends that framework beyond English.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual">EVA-Bench Goes Multilingual: What English Scores Don&#x27;t Tell You</a></li>
<li><a href="https://huggingface.co/datasets/ServiceNow-AI/eva-bench">ServiceNow-AI/eva-bench · Datasets at Hugging Face</a></li>
<li><a href="https://huggingface.co/papers/2605.13841">Paper page - EVA-Bench: A New End-to-end Framework for ...</a></li>

</ul>
</details>

**Tags**: `#evaluation-benchmarks`, `#multilingual-nlp`, `#LLM-evaluation`, `#AI-agents`, `#benchmarking`

---