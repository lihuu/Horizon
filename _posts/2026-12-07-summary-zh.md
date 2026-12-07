---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 14 条内容中筛选出 9 条重要资讯。

---

1. [腾讯 Hy4 与 HyProver 攻克 140 道开放数学难题中的 65 道](#item-1) ⭐️ 8.0/10
2. [智能体记忆的“苦涩教训”：保留原始经验，放弃手工抽象](#item-2) ⭐️ 8.0/10
3. [英特尔确认 Alder Lake、Raptor Lake 与 Meteor Lake 存在无法修复的超线程缺陷](#item-3) ⭐️ 8.0/10
4. [ecdlp.live：一个比拼破解椭圆曲线离散对数的排行榜网站](#item-4) ⭐️ 7.0/10
5. [LLM“UI 坏味道”清单引发关于 AI 生成界面设计的争论](#item-5) ⭐️ 7.0/10
6. [博客称本地开源权重模型如今已足够好用](#item-6) ⭐️ 7.0/10
7. [Datasette Apps 发布：可在沙箱中构建基于自有数据的 HTML+JS 应用](#item-7) ⭐️ 7.0/10
8. [博主破解苏黎世律所橱窗密码谜题，引发 LLM 时代的讨论](#item-8) ⭐️ 6.0/10
9. [Mt. Gox 崩盘 12 年后，债权人仍未拿回全部赔付](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [腾讯 Hy4 与 HyProver 攻克 140 道开放数学难题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯 HyMath 团队公布，其开源模型 Hy4（总参数 800B、激活参数 50B）在其 HYM140 开放问题基准上独立解出 140 道题中的 52 道；再配合以 Lean 证明助手作为反馈回路的多智能体定理证明系统 HyProver 后，额外解出 13 道，合计 65 道。腾讯已在 Hugging Face 上发布 Hy4 权重，并在 GitHub 公开 416 条原始思维链推理轨迹，同时报告该基准上的 pass@1 准确率为 26.4%，假证明率为 9.5%。 这一结果对中等规模的开源权重模型在“AI for Mathematics”领域具有重要意义：它表明结构化编排加形式化验证，能让通用智能评测排名远低于前沿系统的模型产出真正具备研究价值的成果。同时，公开的证明与推理轨迹也为“功劳应归于形式化证明助手还是模型本身”这一争论提供了实证材料。 65 道题的构成是：独立 Hy4 解出 52 道，HyProver 工作流再贡献 13 道；腾讯并未披露 HyProver 的智能体角色拓扑、消息协议，以及证明如何通过内核校验等细节。报告的 9.5%假证明率在参与评测的七个模型中位列第二低，这一点很关键，因为“看起来合理但无法通过 Lean 校验的证明”正是此类任务的主要失败模式。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**背景**: Lean 是一个开源证明助手兼函数式编程语言，数学家可以在其中写出完全形式化的证明，并由一个小型可信内核几乎瞬时完成校验，因此证明要么被接受、要么被拒绝，不存在模糊地带。正因如此，大模型系统可以把 Lean 当作自动化的试错回路：模型提出一步证明，Lean 返回错误信息，模型据此重试，直到成功为止，期间可能消耗大量 token。多智能体定理证明系统则在这一回路外再套一层编排——把定理拆成子目标、分派给不同智能体、再把结果拼装起来——HyProver 正是在 Hy4 基座模型之上采用了这种思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>
<li><a href="https://aiera.blog/tencent-hy4-hyprover-math-problems/">Hy4 HyProver: Tencent AI Solves 52 Open Math Problems</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论在“功劳归属”上分歧明显：最主要的质疑是，这些系统并非靠纯粹的推理与思考解题，而是把 Lean 当作试错回路反复运行直到出现解，因此结果很大程度上取决于机构可投入的时间与 token，真正的主角是 Lean 而非模型。另一些人则恰恰因为 Hy4 在 Artificial Analysis 智能指数上仅约 35 分、规模远小于对比模型而感到振奋；有评论者认为，配上合适的外部框架，近期本地可跑的 Qwen 模型也可能取得类似发现。与此同时，一项独立的 AutoFormBench 测试显示 Hy4-Flash 在 Lean 形式化上落后于 Astra 6.2（32%对 74%）。评论中还澄清了 65 道题的构成，并追问这些题目本身的难度与重要性究竟如何。

**标签**: `#AI for Mathematics`, `#Theorem Proving`, `#Lean`, `#Open-Source LLMs`, `#Multi-Agent Systems`

---

<a id="item-2"></a>
## [智能体记忆的“苦涩教训”：保留原始经验，放弃手工抽象](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

hatchery.build 上的一篇文章提出，智能体记忆系统应当遵循 Richard Sutton 的“苦涩教训”——保留原始经验（日志、对话记录、交互内容），让模型能力和上下文窗口随规模扩展去消化这些信息，而不是构建复杂的、手工设计的记忆流水线来摘要、抽取和重构信息。这篇由署名“gradienthiker”的作者发布的文章在 Hacker News 上获得 553 分和 172 条评论，热度远超作者预期。 记忆是需要在多轮会话间保持状态的 LLM 智能体的核心瓶颈之一，而当前大量工程投入都集中在做压缩、图谱化或其他后处理的记忆框架上。如果“苦涩教训”在此同样成立，那么随着模型能力和上下文窗口的提升，直接保留更多原始上下文就可能胜过这些定制化的抽象设计，这将改变团队设计智能体基础设施和分配投入的方式。 作者的核心重新表述是：记忆本质上就是能够降低未来不确定性的信息——用交互过程中获得的内容去更新模型对世界（包括对用户）的冻结表征，他认为这样可以消解记忆设计中大部分的复杂性。评论者则反驳说，保留原始数据会带来实际的成本和检索难题，而且“强模型下事件处理（即‘做梦’）相对原始日志没有优势”这一实验结论未必能推广到所有场景。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**背景**: “苦涩教训”是 Richard Sutton 在 2019 年一篇文章中提出的观察：在 70 年的人工智能研究中，利用日益廉价算力的通用方法，总是稳定地战胜基于领域人工知识构建的方法，因为随着算力变便宜，通用方法扩展得更好。智能体记忆指的是 LLM 智能体在不同会话之间携带信息的部分，目前常见做法是摘要历史交互、把事实抽取到结构化存储中，或构建在推理时检索的知识图谱。这篇文章认为，这些抽象等价于 AI 时代的“手工编码知识”，长期来看会输给直接保留原始记录的做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://bitterlesson.ai/">The Bitter Lesson</a></li>
<li><a href="https://github.com/topoteretes/cognee">GitHub - topoteretes/cognee: Cognee is the open-source AI memory ...</a></li>

</ul>
</details>

**社区讨论**: 讨论质量相当高：作者亲自参与，澄清了“降低不确定性”这一框架；vintermann 则把论点推广为一条更普遍的原则——“在你不得不丢弃之前，不要丢弃信息”，并举出 OCR 前不要二值化图像、不要把 PCA 输出喂给模型等机器学习实践为例。nfw2 用思想实验提出反驳，认为该实证结论未必普遍成立；peterbell\_nyc 则认为朴素记忆系统之所以糟糕，是因为人们陈述时很少说明时间和适用范围，导致智能体错误泛化、并在后续请求上“抠字眼”，因此他支持对陈述做分类、建立数据本体，并引入人工审核环节。

**标签**: `#AI agents`, `#agent memory`, `#bitter lesson`, `#LLM`, `#machine learning`

---

<a id="item-3"></a>
## [英特尔确认 Alder Lake、Raptor Lake 与 Meteor Lake 存在无法修复的超线程缺陷](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) ⭐️ 8.0/10

英特尔记录了一个新的超线程（Hyper-Threading）勘误，并将其标记为“不予修复”（No Fix），影响第 12、13、14 代酷睿处理器（Alder Lake、Raptor Lake）以及部分基于 Meteor Lake 的 Core Ultra 芯片。在某些微架构条件下，当同一物理核心上的一个逻辑线程执行长延迟指令时，与该核心共享资源的另一个逻辑线程可能会出现指令执行被延迟的情况。 由于该缺陷横跨三代 CPU，且英特尔表示不会在硅片层面修复，因此会影响数量庞大的台式机、移动端和嵌入式系统——这些系统默认都开启超线程。这也加剧了外界对英特尔在处理器缺陷问题上是否足够透明的讨论，让人联想到当年 FDIV（奔腾浮点除法）事件。 英特尔将该问题归类为“不予修复”，意味着不会推出微码或硅片层面的修订，不过 OEM 厂商仍有可能提供 BIOS/固件层面的缓解措施，而实际性能影响目前尚不清楚。由于所描述的行为与普通 SMT 资源争用十分相似，目前仍难以断定它究竟是真正的正确性缺陷，还是一种异常糟糕的最坏情况停顿。

hackernews · lucamark · 12月6日 07:53 · [社区讨论](https://news.ycombinator.com/item?id=50781892)

**背景**: 超线程是英特尔对同步多线程（SMT）的实现方式：一个物理核心向操作系统呈现两个逻辑处理器，二者共享执行单元、缓存和缓冲区，从而在一个线程停顿时提升吞吐量。所谓“勘误”（erratum）是指记录在英特尔规格更新文档中的硬件缺陷，通常通过微码或软件方式规避。Alder Lake（第 12 代，2021 年）引入了大小核混合架构，Raptor Lake（第 13 代，2022 年；第 14 代，2023 年）是其继任者，而 Meteor Lake（2023 年）则是英特尔首个基于芯粒（chiplet）的客户端设计，用于 Core Ultra 产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.makeuseof.com/intel-finds-a-new-hyper-threading-bug-affecting-several-cpu-generations-but-admits-it-has-no-fix/">Intel says its new hyper-threading bug won&#x27;t be fixed ... - MUO</a></li>
<li><a href="https://wccftech.com/intel-discovers-hyper-threading-bug-that-affected-multiple-cpu-generations/">Intel Lists A Hyper-Threading Bug Hitting 12th, 13th, 14th ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Intel_CPU_microarchitectures">List of Intel CPU microarchitectures - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者补充了一手资料，直接贴出了英特尔的勘误文档链接以及最早报道此事的 TechPowerUp 原文。一些读者怀疑这一现象是否真属于缺陷，认为某个同核线程被拖慢本就是 SMT 资源争用的正常表现，也可能只是调度器把不匹配的工作负载放到了同一核心上；另一些人则提到英特尔内部长期强调对处理器问题保持坦诚，并以 FDIV 事件作为案例，认为“不予修复”的定性与此相矛盾。还有评论者回忆起不久前关于指令运行时间异常漫长的报道，以及一场利用该行为攻破 SMM 的 DEF CON 演讲。

**标签**: `#hardware`, `#CPU architecture`, `#Intel`, `#hyper-threading`, `#errata`

---

<a id="item-4"></a>
## [ecdlp.live：一个比拼破解椭圆曲线离散对数的排行榜网站](https://ecdlp.live/) ⭐️ 7.0/10

新上线的网站 ecdlp.live（据讨论推测由 Nick Sullivan 构建）以交互式排行榜的形式，展示在一系列不同曲线和参数规模上实际破解椭圆曲线离散对数问题（ECDLP）所需的时间与成本，并在 Hacker News 上引发了技术讨论。该网站把问题呈现为一条“攻击成本梯度”，而不是简单的安全或不安全结论。 椭圆曲线的“比特安全强度”通常只是抽象引用，而一个公开、可量化的成本梯度能让工程实践者更直观地判断 P-256、BN254 等曲线在现实中究竟留有多少安全余量。它也为评估新攻击思路相对于通用攻击基线的进展提供了一个共同参照。 真正有信息量的是成本曲线：正如评论者 tptacek 所指出的，即便只是攻破一条约 80 比特安全强度的曲线，仍需要八位数的成本（借助 AI 或许能降到七位数），因此排行榜现实中覆盖的是玩具曲线和模型曲线，而不是 P-256 这类生产级曲线。网站还列出了实际在用曲线的工作因子，其中包括约 2^100 的 BN254。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**背景**: 椭圆曲线密码学的安全性建立在 ECDLP 的困难性之上：给定曲线上的基点 P 和点 Q = kP，要反推出秘密标量 k 在计算上应当不可行。目前已知最好的通用攻击是 Pollard 的 rho 算法，其复杂度约为群阶的平方根，因此 256 位曲线大约提供 128 比特安全性。由于 van Oorschot–Wiener 式并行化能让 rho 算法的耗时随机器数量近似线性下降，攻击成本更适合用金钱和能源预算来衡量，而不是单机运行时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Pollard&#x27;s_rho_algorithm_for_logarithms">Pollard&#x27;s rho algorithm for logarithms - Wikipedia</a></li>
<li><a href="https://ece.uwaterloo.ca/~p24gill/Projects/Cryptography/Pollard&#x27;s_Rho_and_Lambda/Project.pdf">Solving Elliptic Curve Discrete Logarithm Problem Using ...</a></li>

</ul>
</details>

**社区讨论**: Thomas Ptacek 认为，这个网站体现的是 Nick Sullivan 的一个判断：用 Python 演示某种新攻击攻破玩具曲线，很快会变得有价值；但他同时强调 P-256 仍遥不可及，网站真正的价值在于展示了努力与成本之间的梯度。其他评论者提到 BN254 以约 2^100 的工作因子被用于生产环境，并援引以太坊基金会称其已不再安全的警告；还有人回忆起 distributed.net 当年的破解竞赛，希望有能手工计算的挑战，并抱怨排版让 2^126 看上去像“2^1 26”。

**标签**: `#cryptography`, `#elliptic-curves`, `#ECDLP`, `#security`, `#benchmarking`

---

<a id="item-5"></a>
## [LLM“UI 坏味道”清单引发关于 AI 生成界面设计的争论](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

一份仓促写成的简短 gist 列出了 LLM 生成界面中常见的“UI 坏味道”，登上 Hacker News 首页，获得 636 分和 270 条评论。作者表示这份笔记原本只是为了丢给生成“垃圾 UI”的编码智能体看，并未打算公开发布，看到它被当作正式文章阅读感到非常尴尬。 随着 AI 编码智能体承担越来越多前端工作，它们默认的审美——在薄弱的状态传达之上堆砌泛化的视觉花哨——有可能成为大量新软件的基线。这轮讨论把一份轻量清单升级为更广泛的议题：设计清晰度究竟是被 AI 的默认输出侵蚀，还是早已被既有的 UX 潮流所削弱。 该 gist 的核心主张是：在 UI/UX 中，视觉装饰与布局的唯一目的应当是为用户定位、传达状态并降低认知摩擦。评论者指出，文中描述的问题早在 AI 之前就存在（并以苹果为例），而作者引用电影学院关于镜头横摇的类比也被质疑不够准确，因为无跟拍的横摇同样可以承担叙事交代或戏剧效果的作用。

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**背景**: 软件工程中的“坏味道”（smell）指的是暗示更深层问题的表层模式，这一说法因重构文献中的“代码坏味道”而流行。该 gist 将这一概念套用到界面上，认为 AI 生成 UI 中某些反复出现的视觉选择，说明底层的设计思考被跳过了。由于大语言模型倾向于对提示给出统计上最“平均”的回应，其设计产出往往收敛为一种平庸而泛化的“专业感”外观。

**社区讨论**: 作者在讨论中开场表示，这份本为智能体准备的内部笔记被当作一篇成熟论述来读，令他十分难堪。评论者大体认同问题真实存在，但认为 AI 是在加剧而非造成这一早已显现在主流 UX（包括苹果产品）中的趋势；一个被广泛认同的说法是，智能体的输出只是设计聚类中的质心，人类必须有意地把它推向聚类的边缘，另有人则批评电影镜头类比过于简单化。

**标签**: `#LLM-generated UI`, `#UI/UX design`, `#AI coding agents`, `#frontend design`, `#Hacker News discussion`

---

<a id="item-6"></a>
## [博客称本地开源权重模型如今已足够好用](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

potluria.com 上的一篇博客文章认为，像 Qwen 3.8-27B 这样的开源权重本地大语言模型如今已足够强大，可以替代付费的前沿模型订阅，由此在 Hacker News 引发了一场获得 492 分、400 多条评论的讨论。 这场讨论的重要性在于，它把本地部署与托管服务之间的选择，围绕具体场景评测、隐私、成本和控制权来展开，而不是只看基准测试排名；这会影响开发者与组织是否继续为 API 或订阅付费的决策。 评论者用 Epoch AI ECI 分数对比 Qwen 3.8-27B 与 Opus 4.5，以反驳文章中的轶事性证据，并指出大约六个月前围绕 Gemma 4 26B A4B 已出现过几乎相同的“本地模型现在够好了”的论调。还有人强调，对许多用户而言本地硬件经济性仍不划算，除非隐私或控制权需求足以证明前期 GPU 和内存成本是合理的。

hackernews · potluri · 12月6日 12:32 · [社区讨论](https://news.ycombinator.com/item?id=50783316)

**背景**: 开源权重模型是指训练好的参数被公开发布、可供下载的模型，用户可以在自己的硬件或私有云上运行，而不必只通过厂商 API 使用闭源模型。本地推理可以带来更强的数据隐私、免于按 token 计费以及对供应商变化的抵御能力，但它需要足够的 GPU 显存，并且在困难任务上可能落后于最大的托管模型。Qwen 是阿里巴巴的模型系列，270 亿参数规模的模型属于高端工作站或消费级硬件（尤其是经过量化后）可以运行的范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen / Qwen 3 . 8 - 27 B · Hugging Face</a></li>
<li><a href="https://console.groq.com/docs/model/qwen/qwen3.8-27b">Qwen 3 . 8 27 B - GroqDocs</a></li>
<li><a href="https://mljourney.com/should-i-run-llms-locally/">Should I Run LLMs Locally ? - ML Journey</a></li>

</ul>
</details>

**社区讨论**: 评论区对文章的整体论断普遍持怀疑态度：一位评论者表示，自己对 Qwen 3.8-27B 的良好体验“并不正常”，该模型大致只能与 Haiku 互有胜负，而非比肩前沿模型；另一位则称有似曾相识之感，并对比了它与 Opus 4.5 的 ECI 分数。还有人把“足够好”重新定义为每个用户必须通过自己的评测和控制需求（包括隐私、成本和韧性）来界定的东西。一个反复出现的反驳观点是，在 GPU 和内存价格居高不下的情况下，除非是隐私敏感场景，否则本地部署的经济性很弱。

**标签**: `#local-llms`, `#open-weight-models`, `#model-evaluation`, `#inference-costs`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [Datasette Apps 发布：可在沙箱中构建基于自有数据的 HTML+JS 应用](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison 在 Datasette Advent 系列第 6 天的文章中发布了新插件 datasette-apps，它允许用户在 Datasette 内部托管自包含的 HTML+JavaScript 应用，这些应用运行在沙箱 iframe 中，并只能以受控的只读方式对附加数据库执行 SQL 查询。随公告一同发布的还有一段视频演示，他在其中基于 iNaturalist 的鹈鹕目击数据构建了一个自定义仪表盘应用。 长期以来，记者、研究人员和开放数据发布者都用 Datasette 分享数据，但过去要构建自定义交互前端，就得另写一个应用和后端；这个插件填补了这一空白，让小型、可分享的应用直接与数据共存，并自带访问控制。它还降低了借助大模型生成应用的门槛，因为该插件可以导出一份描述数据库结构的提示词，供 Claude、Gemini 等模型据此生成完整应用。 应用默认只能执行只读 SQL；若要允许写入，则依赖 Datasette 的存储查询（stored query）功能——该功能在 Datasette 1.0a31 中刚刚得到升级——来把特定的 insert 或 update 语句加入白名单。插件注册了细粒度的权限，包括 create-app、view-app、edit-app、delete-app、manage-app-access 和 apps-set-csp；应用的所有者始终可以查看、编辑、删除自己的应用，并管理他人的访问权限。

rss · Simon Willison · 12月6日 21:40

**背景**: Datasette 是 Simon Willison 开发的开源数据探索与发布工具，它能把 CSV、JSON 和 SQLite 文件变成可交互的网站和 JSON API，无需自行编写后端。它在数据记者、研究人员和档案管理者中广泛使用，并支持通过插件扩展功能。演示中使用的数据源 iNaturalist 则是一个非营利的公民科学平台，自然爱好者和生物学家在上面记录并分享来自世界各地的生物多样性观测数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artfeed.net/en/storie/datasette-apps-run-sandboxed-html-js-apps-with-sql-access">Datasette Apps : Run Sandboxed HTML+JS Apps with SQL Access</a></li>
<li><a href="https://headlinesbriefing.com/dev/hacker-news/datasette-launches-sandboxed-html-app-plugin-a3c9dd33">Datasette launches sandboxed HTML app plugin</a></li>
<li><a href="https://datasette.io/">Datasette : An open source multi- tool for exploring and publishing data</a></li>

</ul>
</details>

**标签**: `#datasette`, `#web apps`, `#sandboxing`, `#data visualization`, `#open data`

---

<a id="item-8"></a>
## [博主破解苏黎世律所橱窗密码谜题，引发 LLM 时代的讨论](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 6.0/10

一位博主发表了一篇详细的破解记录，讲述自己如何一步步解开苏黎世一家律师事务所橱窗中展示的替换密码谜题，并用可交互的符号图表呈现了破译结果。该文章登上 Hacker News 首页，获得 385 分和 67 条评论。 这篇文章之所以引起共鸣，并不是因为所用技术新颖——手工破解替换密码属于经典密码分析——而是因为它引发了一场更广泛的讨论：那些可以用纸笔推理出来的谜题具有怎样的教学价值；以及现代大语言模型如今能毫不费力地一次性解出这类谜题，这让人们不禁质疑，人类解谜活动还剩下什么意义。 替换密码谜题会保留词长、空格和标点，这为解题者提供了除字母频率之外的另一种结构性线索；但正如评论者所指出的，整个解题过程的前提是了解明文所用的语言，至少有一位读者表示，如果明文是拉丁文，自己早就放弃了。评论者还指出，ChatGPT 现在能一次性解出这类谜题，并给出条理清晰的讲解。

hackernews · thetrustworthy · 12月6日 16:20 · [社区讨论](https://news.ycombinator.com/item?id=50785014)

**背景**: 密码谜题（cryptogram）通常是一种单表替换密码：字母表中的每个字母都被替换成另一个字母、数字或符号，而标点和空格往往保持不变，作为给解题者的提示。经典的人工破译方法是频率分析——统计每个符号出现的频率，再与目标语言中的字母频率进行比对，该方法最早由阿尔·金迪（Al-Kindi）在约公元 850 年一篇关于破译密文的文稿中描述。现代的计算方法则改用集束搜索（beam search）配合神经语言模型，对候选明文假设进行打分，前提是已知明文所用的语言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.boxentriq.com/ciphers/cryptogram">Cryptogram Guide &amp; Tools | Boxentriq</a></li>
<li><a href="https://en.wikipedia.org/wiki/Substitution_cipher">Substitution cipher - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论氛围温暖而怀旧：一位评论者建议大家重读爱伦·坡的《金甲虫》，称这篇不到 30 页的经典之作堪称精彩，其中还循序渐进地介绍了如何破解替换密码；另一位评论者则称赞那些内置“codex”功能、允许玩家手动为字母指定对应关系的游戏，认为这种设计非常有趣。字里行间也透出一丝怅惘：一位评论者感叹 ChatGPT 如今能一次性解出这类谜题并给出漂亮的讲解；另一位则反思，机器制造的完美如今显得虚假廉价，反倒是那些不完美的、自然生成的事物更值得珍视，并把这种转变延伸到谜题和优雅的数学证明上。

**标签**: `#cryptography`, `#puzzles`, `#substitution-cipher`, `#llm-capabilities`, `#blog`

---

<a id="item-9"></a>
## [Mt. Gox 崩盘 12 年后，债权人仍未拿回全部赔付](https://blog.everstrike.io/mt-gox-repayment-timeline/) ⭐️ 6.0/10

Hacker News 上的一则讨论再次聚焦：Mt. Gox 交易所于 2014 年 2 月崩盘，约 12 年后的今天，债权人依然没有拿到全部赔付，参与者分享了各自申报债权和领取赔付的亲身经历。一位评论者称自己在比特币 8 美元时买入的几百美元最终在 11 年后变成约 10 万美元，另一位则表示因身份证照片被反复判定为“不清晰”而放弃了整个流程。 这是加密货币破产史上持续时间最长的案件，也为后来 FTX、Celsius 等破产案如何以波动性资产向债权人分配赔付提供了先例。由于部分赔付以比特币形式发放，每一批资金的时间与规模都可能影响市场行情，受影响的不只是那数万名合格债权人，而是所有持币者。 受托管理人已多次推迟赔付截止日期，从 2023 年 10 月 31 日延到 2024 年 10 月 31 日，之后又延至 2025 年，赔付通过几家核实过用户账户的指定交易所发放。债权金额最初是按崩盘时每枚比特币的固定美元价格折算的，因此许多债权人最终拿回的只是其比特币当前价值的一小部分。

hackernews · martin\_hansen · 12月6日 14:28 · [社区讨论](https://news.ycombinator.com/item?id=50784058)

**背景**: Mt. Gox 全称原为“Magic: The Gathering Online Exchange”，最初只是《万智牌》线上交易平台，后来成长为全球最大的比特币交易所，最终因黑客攻击与资不抵债损失数十万枚比特币，并于 2014 年 2 月在东京申请破产。该案在 2018 年从破产程序转入民事重整程序，这种在日本法律下颇为罕见的来回切换令赔付过程更加复杂、缓慢。由法院指定的受托管理人掌控追回资产，并通过合作交易所协调赔付，截止日期已多次延长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptoslate.com/mt-gox-extends-creditor-repayment-deadline-to-2025/">Mt . Gox extends creditor repayment deadline to 2025</a></li>
<li><a href="https://cryptonews.com/news/mt-gox-tests-transactions-to-cold-wallets-ahead-of-creditors-repayments-via-bitstamp/">Mt . Gox Tests Transactions to Cold Wallets Ahead of Creditors ...</a></li>
<li><a href="https://blog.wizsec.jp/2021/02/mtgox-claim-calculator.html">WizSec: MtGox payout guide and calculator</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪夹杂着惊讶、无奈和黑色幽默：几位评论者对案件至今仍未了结感到意外，有人认为受托管理人本应更快完成赔付；一位详细描述了因“身份证照片无法辨认”和英文不通的通知而卡在 KYC 环节的经历；还有人以事实纠正文章说法，指出多年前债权人就可以把债权以约面值 10% 的价格卖给 Fortress Investment Group，而 Fortress 最终拿到的赔付与 Mt. Gox 实际支付的金额相当接近。

**标签**: `#Mt. Gox`, `#Bitcoin`, `#cryptocurrency`, `#bankruptcy`, `#creditor repayment`

---