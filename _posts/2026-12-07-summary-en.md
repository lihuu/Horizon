---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 14 items, 9 important content pieces were selected

---

1. [Tencent&\#x27;s Hy4 and HyProver solve 65 of 140 open math problems](#item-1) ⭐️ 8.0/10
2. [Bitter Lesson for Agent Memory: Store Raw Experience, Skip Hand-Built Abstractions](#item-2) ⭐️ 8.0/10
3. [Intel Confirms Unfixable Hyper-Threading Erratum in Alder, Raptor and Meteor Lake CPUs](#item-3) ⭐️ 8.0/10
4. [ecdlp.live: a leaderboard for breaking elliptic-curve discrete logs](#item-4) ⭐️ 7.0/10
5. [LLM &\#x27;UI Smells&\#x27; Gist Sparks Debate on AI-Generated Interface Design](#item-5) ⭐️ 7.0/10
6. [Blog argues local open-weight models are now good enough](#item-6) ⭐️ 7.0/10
7. [Datasette Apps lets you build sandboxed HTML+JS apps on your data](#item-7) ⭐️ 7.0/10
8. [Blogger cracks Zürich law firm&\#x27;s window cryptogram, sparking LLM-era debate](#item-8) ⭐️ 6.0/10
9. [Mt. Gox creditors still unpaid 12 years after exchange collapse](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Tencent&\#x27;s Hy4 and HyProver solve 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s HyMath team reported that its open-source Hy4 model \(800B total parameters, 50B active\) solved 52 of the 140 problems in its HYM140 open-problem benchmark on its own, and 13 more when paired with HyProver, a multi-agent theorem-proving system that uses the Lean proof assistant as a feedback loop, for 65 total. Tencent released the Hy4 weights on Hugging Face along with 416 raw chain-of-thought reasoning traces on GitHub, and reported 26.4% pass@1 accuracy with a 9.5% false-proof rate on the benchmark. The result is a notable data point for mid-tier open-weight models in AI-for-mathematics, suggesting that structured orchestration plus formal verification can extract real research-grade output from models that rank far below frontier systems on general intelligence benchmarks. It also adds public evidence and reasoning traces to the debate over whether formal proof assistants or the models themselves deserve the credit for AI-generated mathematics. The 65-problem total breaks down into 52 solved by standalone Hy4 and 13 added by the HyProver workflow, and Tencent has not disclosed HyProver&\#x27;s agent role topology, message protocol, or details of how proofs are kernel-checked. The reported 9.5% false-proof rate is the second-lowest among seven models evaluated, which matters because a plausible-looking but invalid Lean proof is the main failure mode in this setting.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an open-source proof assistant and functional programming language in which mathematicians can write fully formal proofs that a small trusted kernel checks almost instantly, so a proof is either accepted or rejected with no ambiguity. Because of this, LLM systems can use Lean as an automated trial-and-error loop: the model proposes a proof step, Lean reports an error, and the model retries, potentially consuming large numbers of tokens until it succeeds. Multi-agent theorem-proving systems wrap this loop in orchestration — splitting a theorem into subgoals, dispatching them to separate agents, and reassembling the pieces — which is the approach HyProver takes on top of the Hy4 base model.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>
<li><a href="https://aiera.blog/tencent-hy4-hyprover-math-problems/">Hy4 HyProver: Tencent AI Solves 52 Open Math Problems</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were split on attribution: the top concern was that these systems are not solving problems through pure reasoning but by running Lean as a trial-and-error loop until a solution appears, making the result largely a function of an organization&\#x27;s available time and tokens, with Lean rather than the model as the real star. Others were impressed precisely because Hy4 scores only around 35 on the Artificial Analysis Intelligence Index and is far smaller than the models it is compared against, with one commenter betting that recent local Qwen models with the right harness could find similar results, while an independent AutoFormBench test found Hy4-Flash behind Astra 6.2 on Lean formalization \(32% vs 74%\). Commenters also clarified the 65-problem breakdown and asked how difficult or notable the solved problems actually are.

**Tags**: `#AI for Mathematics`, `#Theorem Proving`, `#Lean`, `#Open-Source LLMs`, `#Multi-Agent Systems`

---

<a id="item-2"></a>
## [Bitter Lesson for Agent Memory: Store Raw Experience, Skip Hand-Built Abstractions](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

An essay published on hatchery.build argues that agent memory systems should follow Richard Sutton&\#x27;s &quot;bitter lesson&quot; — keep raw experience \(logs, transcripts, interactions\) and let models and context windows scale, instead of building elaborate hand-engineered memory pipelines that summarize, extract, and restructure information. The post by an author posting as &quot;gradienthiker&quot; drew 553 points and 172 comments on Hacker News, well beyond what the author expected. Memory is one of the central bottlenecks for LLM agents that need to persist state across sessions, and a large amount of current engineering effort goes into memory frameworks that compress, graph, or otherwise post-process experience. If the bitter lesson applies here, much of that bespoke abstraction work could be outcompeted simply by retaining more raw context as models and context windows improve, which would reshape how teams design and invest in agent infrastructure. The author&\#x27;s central reframing is that memory is simply information that reduces uncertainty about the future — updating a model&\#x27;s frozen world representation \(including its model of the user\) with what is learned during interaction — which he says makes much of the perceived complexity in memory design dissolve. Commenters countered that raw retention raises real cost and retrieval problems, and that results showing &quot;dreaming&quot;/event-processing adds nothing over raw logs in strong models may not generalize to all settings.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**Background**: The &quot;bitter lesson&quot; is an observation named in a 2019 essay by Richard Sutton: across 70 years of AI research, general methods that leverage ever-cheaper computation have consistently beaten approaches built on domain-specific human knowledge, because they scale better as compute gets cheaper. Agent memory is the part of an LLM agent that carries information across sessions — commonly implemented today by summarizing past interactions, extracting facts into a structured store, or building a knowledge graph that is retrieved at inference time. This essay argues those abstractions are the AI equivalent of hand-coded knowledge, and that they will lose in the long run to simply keeping the raw record.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://bitterlesson.ai/">The Bitter Lesson</a></li>
<li><a href="https://github.com/topoteretes/cognee">GitHub - topoteretes/cognee: Cognee is the open-source AI memory ...</a></li>

</ul>
</details>

**Discussion**: The thread was unusually substantive: the author joined to clarify the uncertainty-reduction framing, while vintermann generalized the argument into a broader principle — &quot;don&\#x27;t throw away information until you absolutely have to&quot; — citing ML practice such as not binarizing images before OCR or feeding PCA output into a model. nfw2 pushed back with thought experiments suggesting the empirical claim may not be universally true, and peterbell\_nyc argued that naive memory systems fail because people rarely specify temporality or scope, so agents over-generalize and then &quot;lawyer&quot; against later requests, favoring claim-classification pipelines and ontologies with human review.

**Tags**: `#AI agents`, `#agent memory`, `#bitter lesson`, `#LLM`, `#machine learning`

---

<a id="item-3"></a>
## [Intel Confirms Unfixable Hyper-Threading Erratum in Alder, Raptor and Meteor Lake CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) ⭐️ 8.0/10

Intel has documented a new Hyper-Threading erratum marked &quot;No Fix&quot; that affects 12th-, 13th- and 14th-generation Core processors \(Alder Lake, Raptor Lake\) as well as some Core Ultra chips based on Meteor Lake. Under certain microarchitectural conditions, when one logical thread on a physical core executes long-latency instructions, the sibling thread sharing that core can experience delayed instruction execution. Because the flaw spans three CPU generations and Intel says it will not be fixed in silicon, it affects a very large installed base of desktop, mobile and embedded systems where Hyper-Threading is enabled by default. It also feeds a broader debate about how transparent Intel is regarding processor defects, echoing past episodes such as the FDIV \(Pentium floating-point\) recall. Intel classifies the issue as &quot;No Fix&quot;, meaning no microcode or silicon revision is planned, although BIOS/firmware-level workarounds may still be offered by OEMs and the real-world performance impact is currently unknown. Because the described behavior resembles ordinary SMT resource contention, it is still unclear whether it is a genuine correctness bug or an unusually long worst-case stall condition.

hackernews · lucamark · Dec 6, 07:53 · [Discussion](https://news.ycombinator.com/item?id=50781892)

**Background**: Hyper-Threading is Intel&\#x27;s implementation of simultaneous multithreading \(SMT\): a single physical core exposes two logical processors to the operating system and shares execution units, caches and buffers between them, which improves throughput when one thread stalls. An &quot;erratum&quot; is a documented hardware bug listed in Intel&\#x27;s specification updates, often worked around in microcode or by software. Alder Lake \(12th gen, 2021\) introduced the hybrid P-core/E-core design, Raptor Lake \(13th gen, 2022, and 14th gen, 2023\) is its successor, and Meteor Lake \(2023\) is Intel&\#x27;s first chiplet-based client design used in Core Ultra parts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.makeuseof.com/intel-finds-a-new-hyper-threading-bug-affecting-several-cpu-generations-but-admits-it-has-no-fix/">Intel says its new hyper-threading bug won&#x27;t be fixed ... - MUO</a></li>
<li><a href="https://wccftech.com/intel-discovers-hyper-threading-bug-that-affected-multiple-cpu-generations/">Intel Lists A Hyper-Threading Bug Hitting 12th, 13th, 14th ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Intel_CPU_microarchitectures">List of Intel CPU microarchitectures - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters added primary sources by linking directly to Intel&\#x27;s errata documents and to the original TechPowerUp report that seeded the story. Several readers were skeptical that the symptom is a real bug at all, arguing that a stalled sibling thread is simply how SMT contention works and may reflect a scheduler placing mismatched workloads on the same core; others invoked Intel&\#x27;s long-standing internal emphasis on candor about processor issues, using the FDIV affair as a case study, and noted it seems at odds with a &quot;No Fix&quot; designation. One commenter also recalled recent reports of startlingly long instruction runtimes and a DEF CON talk that exploits this behavior to break SMM.

**Tags**: `#hardware`, `#CPU architecture`, `#Intel`, `#hyper-threading`, `#errata`

---

<a id="item-4"></a>
## [ecdlp.live: a leaderboard for breaking elliptic-curve discrete logs](https://ecdlp.live/) ⭐️ 7.0/10

A new site at ecdlp.live, apparently built by Nick Sullivan, presents an interactive leaderboard-style benchmark of how fast the elliptic-curve discrete logarithm problem \(ECDLP\) can actually be broken across a range of curves and parameter sizes, and it drew a technical discussion on Hacker News. The site frames the problem as a gradient of attack cost rather than a simple secure/insecure verdict. Bit-security numbers for elliptic curves are usually quoted abstractly, so a public, measurable cost gradient makes it easier for practitioners to judge how much real-world margin curves such as P-256 or BN254 actually have. It also creates a shared reference point for comparing new attack ideas against the generic baseline. The interesting signal is the cost curve: as commenter tptacek notes, a demonstrated break of a curve at roughly 80 bits of security is still an eight-figure proposition \(perhaps seven figures with AI assistance\), so the leaderboard realistically covers toy and model curves rather than production curves like P-256. The site also displays work factors for curves used in practice, including BN254 at around 2^100.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**Background**: Elliptic-curve cryptography rests on the hardness of ECDLP: given a base point P and a point Q = kP on the curve, recovering the secret scalar k should be computationally infeasible. The best known generic attack is Pollard&\#x27;s rho algorithm, which needs on the order of the square root of the group order, so a 256-bit curve yields roughly 128-bit security. Because van Oorschot–Wiener style parallelization scales rho almost linearly with the number of machines, attack cost is best understood as a monetary and energy budget rather than a single machine&\#x27;s runtime.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Pollard&#x27;s_rho_algorithm_for_logarithms">Pollard&#x27;s rho algorithm for logarithms - Wikipedia</a></li>
<li><a href="https://ece.uwaterloo.ca/~p24gill/Projects/Cryptography/Pollard&#x27;s_Rho_and_Lambda/Project.pdf">Solving Elliptic Curve Discrete Logarithm Problem Using ...</a></li>

</ul>
</details>

**Discussion**: Thomas Ptacek read the site as Nick Sullivan betting that a Python-demonstrable break of a toy curve with a new attack will soon be valuable, while stressing that P-256 remains far out of reach and that the site&\#x27;s real value is the effort/cost gradient it shows. Other commenters raised a BN254 production deployment at a 2^100 work factor alongside an Ethereum Foundation warning that it is no longer safe, recalled distributed.net&\#x27;s old cracking competitions, wished for a hand-calculable challenge, and complained that the typography makes 2^126 render ambiguously as &quot;2^1 26&quot;.

**Tags**: `#cryptography`, `#elliptic-curves`, `#ECDLP`, `#security`, `#benchmarking`

---

<a id="item-5"></a>
## [LLM &\#x27;UI Smells&\#x27; Gist Sparks Debate on AI-Generated Interface Design](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A short, hastily written gist cataloging common &quot;UI smells&quot; in LLM-generated interfaces reached the front page of Hacker News, drawing 636 points and 270 comments. The author, who says the note was written only to be pasted at a coding agent producing &quot;slop UI,&quot; was surprised by the attention and called the framing a quick internal memo rather than an essay. As AI coding agents take over more frontend work, their default aesthetic — generic visual flourish layered over weak state communication — risks becoming the baseline for a large share of new software. The thread turns a lightweight checklist into a broader conversation about whether design clarity is being eroded by AI defaults and by pre-existing UX trends. The gist&\#x27;s central claim is that in UI/UX, visual flourish and layout should exist solely to orient the user, communicate state, and reduce cognitive friction. Commenters pointed out that the described problems long predate AI \(naming Apple as an example\), and the author&\#x27;s film-school analogy about camera panning was challenged as imprecise since unmotivated pans can serve expository or dramatic purposes.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**Background**: A &quot;smell&quot; in software engineering is a surface-level pattern that hints at a deeper underlying problem, a term popularized by code smells in refactoring literature. The gist applies this idea to interfaces, arguing that certain recurring visual choices in AI-generated UIs signal that the underlying design thinking was skipped. Because large language models tend to produce the most statistically average response to a prompt, their design output often converges on a bland, generically &quot;professional&quot; look.

**Discussion**: The author opened the thread by saying he was mortified that an internal note aimed at an agent was being read as a polished argument. Commenters largely agreed the problem is real but argued AI is exacerbating rather than causing a trend already visible in mainstream UX, including at Apple; one widely echoed framing described agent output as the centroid of a design cluster that a human must deliberately push toward the edges, while another pushed back on the cinema camera analogy as too reductive.

**Tags**: `#LLM-generated UI`, `#UI/UX design`, `#AI coding agents`, `#frontend design`, `#Hacker News discussion`

---

<a id="item-6"></a>
## [Blog argues local open-weight models are now good enough](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

A blog post on potluria.com argues that open-weight local LLMs such as Qwen 3.8-27B are now capable enough to replace paid frontier-model subscriptions, triggering a Hacker News discussion with 492 points and more than 400 comments. The debate matters because it frames the local-vs-hosted choice around context-specific evaluations, privacy, cost, and control rather than raw benchmark leadership, which affects developers and organizations deciding whether to keep paying for API or subscription access. Commenters push back on the post&\#x27;s anecdotal evidence by citing Epoch AI ECI scores that compare Qwen 3.8-27B with Opus 4.5, and they note that a nearly identical &\#x27;local models are good now&\#x27; argument appeared six months earlier around Gemma 4 26B A4B. Others stress that local hardware economics remain unfavorable for many users unless privacy or control requirements justify the upfront GPU and RAM costs.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**Background**: Open-weight models are models whose trained parameters are released for download, so users can run them on their own hardware or in a private cloud instead of accessing a closed model only through a vendor API. Local inference can offer stronger data privacy, freedom from per-token fees, and resilience against provider changes, but it requires sufficient GPU memory and may lag the largest hosted models on difficult tasks. Qwen is Alibaba&\#x27;s model family, and a 27-billion-parameter model is in the range that enthusiasts can run on high-end workstation or consumer hardware, especially with quantization.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen / Qwen 3 . 8 - 27 B · Hugging Face</a></li>
<li><a href="https://console.groq.com/docs/model/qwen/qwen3.8-27b">Qwen 3 . 8 27 B - GroqDocs</a></li>
<li><a href="https://mljourney.com/should-i-run-llms-locally/">Should I Run LLMs Locally ? - ML Journey</a></li>

</ul>
</details>

**Discussion**: The comment thread is broadly skeptical of the post&\#x27;s sweeping claim: one commenter says their positive Qwen 3.8-27B experience is &\#x27;not normal&\#x27; and that the model trades blows with Haiku rather than frontier models, while another calls it déjà vu and compares ECI scores with Opus 4.5. Others reframe &\#x27;good enough&\#x27; as something each user must define through their own evals and control requirements, including privacy, cost, and resiliency. A recurring counterpoint is that local deployment&\#x27;s economics are weak while GPU and RAM prices remain high, except for privacy-sensitive use cases.

**Tags**: `#local-llms`, `#open-weight-models`, `#model-evaluation`, `#inference-costs`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [Datasette Apps lets you build sandboxed HTML+JS apps on your data](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison announced datasette-apps, a new plugin introduced on day 6 of the Datasette Advent series, which lets users host self-contained HTML+JavaScript applications inside Datasette that run in a sandboxed iframe with controlled, read-only SQL query access to attached databases. The announcement was accompanied by a video demo in which he builds a custom dashboard app on top of iNaturalist pelican sightings data. Datasette has long been used by journalists, researchers and open-data publishers to share data, but building custom interactive front-ends previously meant writing a separate application and backend; this plugin closes that gap by letting small, shareable apps live directly alongside the data with built-in access control. It also lowers the barrier for LLM-assisted app generation, since the plugin can export a schema prompt that models like Claude or Gemini can use to write a complete app. Apps execute read-only SQL by default, while write-enabled apps rely on Datasette&\#x27;s stored-query feature — recently upgraded in Datasette 1.0a31 — to whitelist specific insert or update statements. The plugin registers granular permissions including create-app, view-app, edit-app, delete-app, manage-app-access and apps-set-csp, and the owner of an app can always view, edit or delete it and manage who else has access.

rss · Simon Willison · Dec 6, 21:40

**Background**: Datasette is Simon Willison&\#x27;s open-source tool for exploring and publishing data, which turns CSV, JSON and SQLite files into interactive websites and JSON APIs without requiring a custom backend. It is widely used by data journalists, researchers and archivists, and it supports plugins that extend its behaviour. iNaturalist, the data source used in the demo, is a nonprofit citizen-science platform where naturalists and biologists record and share biodiversity observations from around the world.

<details><summary>References</summary>
<ul>
<li><a href="https://artfeed.net/en/storie/datasette-apps-run-sandboxed-html-js-apps-with-sql-access">Datasette Apps : Run Sandboxed HTML+JS Apps with SQL Access</a></li>
<li><a href="https://headlinesbriefing.com/dev/hacker-news/datasette-launches-sandboxed-html-app-plugin-a3c9dd33">Datasette launches sandboxed HTML app plugin</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi- tool for exploring and publishing data</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#web apps`, `#sandboxing`, `#data visualization`, `#open data`

---

<a id="item-8"></a>
## [Blogger cracks Zürich law firm&\#x27;s window cryptogram, sparking LLM-era debate](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 6.0/10

A blogger published a write-up documenting how they deciphered a substitution cryptogram displayed in a Zürich law firm&\#x27;s window, walking through the solving process and presenting the result with an interactive symbol chart. The post reached the front page of Hacker News with 385 points and 67 comments. The piece resonated not because the technique is novel — hand-solving substitution ciphers is classic cryptanalysis — but because it triggered a broader conversation about the pedagogical value of puzzles you can work out with pen and paper, and about the fact that modern LLMs now one-shot such puzzles effortlessly, which raises uncomfortable questions about what remains of human puzzle-solving as a pursuit. Substitution cryptograms preserve word lengths, spacing and punctuation, which gives solvers structural footholds in addition to letter-frequency clues — but as commenters noted, the whole exercise depends on knowing the plaintext language, and at least one reader said they would have given up had the text been Latin. Commenters also observed that ChatGPT can now solve such puzzles in one shot, complete with a polished explanation.

hackernews · thetrustworthy · Dec 6, 16:20 · [Discussion](https://news.ycombinator.com/item?id=50785014)

**Background**: A cryptogram is typically a monoalphabetic substitution cipher: each letter of the alphabet is replaced by a different letter, number or symbol, while punctuation and spacing often stay unchanged as hints for the solver. The classic human method is frequency analysis — noting how often each symbol appears and matching it against letter frequencies in the target language — a technique first described by Al-Kindi in a manuscript on deciphering cryptographic messages around 850 AD. Modern computational attacks instead use beam search paired with neural language models to score candidate plaintext hypotheses, assuming the plaintext language is known.

<details><summary>References</summary>
<ul>
<li><a href="https://www.boxentriq.com/ciphers/cryptogram">Cryptogram Guide &amp; Tools | Boxentriq</a></li>
<li><a href="https://en.wikipedia.org/wiki/Substitution_cipher">Substitution cipher - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The tone was warm and nostalgic: one commenter urged everyone to re-read Poe&\#x27;s &quot;The Gold Bug,&quot; calling it under 30 pages of classic awesomeness that offers a step-by-step intro to solving substitution ciphers, while another praised games that let players manually assign letters via a built-in &quot;codex&quot; function as genuinely fun. A more wistful thread ran underneath — one commenter lamented that ChatGPT can now one-shot such puzzles with a nice presentation, and another reflected that machine-made perfection now feels synthetic and junk-like compared with imperfect, organic things, a shift they extended to puzzles and elegant math proofs.

**Tags**: `#cryptography`, `#puzzles`, `#substitution-cipher`, `#llm-capabilities`, `#blog`

---

<a id="item-9"></a>
## [Mt. Gox creditors still unpaid 12 years after exchange collapse](https://blog.everstrike.io/mt-gox-repayment-timeline/) ⭐️ 6.0/10

A Hacker News discussion revisits the fact that Mt. Gox creditors are still waiting for full repayment roughly 12 years after the exchange collapsed in February 2014, with participants sharing first-hand accounts of the claims and payout process. One commenter reported turning a few hundred dollars of bitcoin bought at $8 into about $100,000 after an 11-year wait, while another said they had given up after KYC photo submissions were repeatedly rejected. The case is the longest-running saga in cryptocurrency insolvency history and a precedent for how later bankruptcies such as FTX and Celsius structure creditor repayments in volatile assets. Because distributions are made partly in bitcoin, the timing and size of each tranche can also move markets and affect every holder, not just the roughly tens of thousands of eligible creditors. The trustee has repeatedly pushed back the repayment deadline, moving it from October 31, 2023 to October 31, 2024 and later to 2025, and distributions are being routed through designated exchanges that verified customer accounts. Claims were originally calculated using a fixed dollar value per bitcoin at the time of the collapse, which is why many creditors are recovering only a fraction of their coins&\#x27; current worth.

hackernews · martin\_hansen · Dec 6, 14:28 · [Discussion](https://news.ycombinator.com/item?id=50784058)

**Background**: Mt. Gox, originally short for &quot;Magic: The Gathering Online Exchange,&quot; grew into the world&\#x27;s largest bitcoin exchange before losing hundreds of thousands of coins to hacks and insolvency, filing for bankruptcy in Tokyo in February 2014. The case moved from bankruptcy into civil rehabilitation in 2018, an unusual back-and-forth under Japanese law that has complicated and slowed distributions. A court-appointed trustee controls the recovered assets and coordinates payouts through partner exchanges, subject to repeated deadline extensions.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptoslate.com/mt-gox-extends-creditor-repayment-deadline-to-2025/">Mt . Gox extends creditor repayment deadline to 2025</a></li>
<li><a href="https://cryptonews.com/news/mt-gox-tests-transactions-to-cold-wallets-ahead-of-creditors-repayments-via-bitstamp/">Mt . Gox Tests Transactions to Cold Wallets Ahead of Creditors ...</a></li>
<li><a href="https://blog.wizsec.jp/2021/02/mtgox-claim-calculator.html">WizSec: MtGox payout guide and calculator</a></li>

</ul>
</details>

**Discussion**: Sentiment was a mix of astonishment, frustration and grim humor: several commenters were surprised the case is still open despite bitcoin&\#x27;s price gains, one detailed the Kafkaesque KYC experience of unreadable-ID rejections and broken-English notices, and another corrected the article by noting that claims could be sold years ago to Fortress Investment Group for roughly 10% of face value, with Fortress&\#x27;s payout ending up close to what Mt. Gox actually paid.

**Tags**: `#Mt. Gox`, `#Bitcoin`, `#cryptocurrency`, `#bankruptcy`, `#creditor repayment`

---