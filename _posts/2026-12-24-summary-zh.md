---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 28 条内容中筛选出 11 条重要资讯。

---

1. [Shellvetica：藏在 TrueType 字体里的响应式类 Unix Shell](#item-1) ⭐️ 8.0/10
2. [普通 Rust 把 GPU warp 当作 CPU 向量单元，性能反超优化过的 CUDA](#item-2) ⭐️ 8.0/10
3. [Claude Code 创造者：Claude 已写出 Anthropic 近 100% 的合并代码](#item-3) ⭐️ 8.0/10
4. [Show HN 仪表盘：追踪 Hacker News 对 AI 实验室及模型的情感倾向](#item-4) ⭐️ 7.0/10
5. [逆向解析 1980 年代圣诞音乐贺卡芯片](#item-5) ⭐️ 7.0/10
6. [HN 用户称 OpenAI 模型对正当 CTF 与代码审查任务过度拒绝](#item-6) ⭐️ 7.0/10
7. [月之暗面发布 Kimi K3.2 Flash：主打速度与成本、支持 100 万上下文](#item-7) ⭐️ 7.0/10
8. [Unsloth v0.1.941-beta 新增聊天内 Git 操作、项目文件夹与 GPU 侧边栏](#item-8) ⭐️ 6.0/10
9. [Paged Out\! 第 10 期发布：一页式技术杂志聚焦 Windows 命名空间与 PRNG 缺陷](#item-9) ⭐️ 6.0/10
10. [Show HN：Inferrax 用 Rust 和 Metal 让 95B MoE 模型跑进 23 GiB 内存](#item-10) ⭐️ 6.0/10
11. [SkyMall 的旧 IPv4 地址后来去了哪里？](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Shellvetica：藏在 TrueType 字体里的响应式类 Unix Shell](https://eieio.games/shellvetica/) ⭐️ 8.0/10

开发者 eieio.games 发布了 Shellvetica：一个可下载的 .ttf 单文件，它仅靠 TrueType 字形塑形（glyph shaping）而非 HarfBuzz 或 WebAssembly，就实现了一个可用的类 Unix 命令环境，包含 grep、cut、ls、cat 以及 ed 行编辑器等工具。在任意兼容文本编辑器中输入的这些命令，会由字体自身的塑形行为解析执行，形成一个真正可用的响应式数据模型——当你修改前面某一行时，输出结果会立即随之更新。 这个项目新颖地证明了：字体塑形基础设施实际上可以充当通用计算基底，因为编辑器在每次按键时都会调用字体引擎。它与 llama.ttf 等实验一道拓展了创意编程与“字体黑客”文化的边界，说明“在字体中执行程序”是一种可行（尽管相当疯狂）的技术路线，对文本处理工具乃至基于字体的安全风险都具有启示意义。 Shellvetica 以单个 .ttf 文件分发，命令逻辑全部编码在字形的塑形规则中，支持基础数据处理（grep、cut）以及通过 ed 进行文本编辑；需要注意的是，其浏览器演示要求使用单行命令，普通多行换行无法可靠工作。与通过内嵌 WebAssembly 来运行语言模型的 llama.ttf 不同，Shellvetica 只使用 TrueType 原生机制，因此只要文本编辑器实现了合规的字形塑形，它就能运行，无需任何沙箱运行时。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**背景**: TrueType 字体并不只是轮廓数据：它内部含有底层“提示（hinting）”指令表（fpgm/prep 及各字形程序），光栅化器会执行这些指令把轮廓调整贴合像素网格；OpenType 还加入了 GSUB/GPOS 规则，使字体能根据相邻字符替换或重排字形——Android、Chrome、Firefox、LibreOffice 等众多软件所使用的开源 C++ 文本塑形引擎 HarfBuzz，正是依赖这些机制。由于编辑器会在用户每次输入时不断重新塑形文本，编码了状态机的字体实际上就能“计算”并改变显示内容，这正是 Shellvetica 用来伪装成一个 shell 的窍门。更早的 llama.ttf 项目则走了一条更直接的路：把 WebAssembly 运行时偷运进字体里来运行语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>
<li><a href="https://technewsreel.com/software-and-development/shellvetica-the-unix-like-os-that-runs-entirely-inside-a-font-file">Shellvetica: The Unix-like OS That Runs Entirely Inside a ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍感到惊叹又觉得好笑——有人直接称其为“疯狂的项目”并表示非常喜欢——并特别强调其响应式特性：把前面的 \`echo foo\` 改成 \`foooo\`，或修改重定向目标，下游输出会立刻更新，使它成为披着 shell 外衣的函数式响应式数据模型。也有人好奇 TrueType 究竟为何能实现脚本逻辑，还有人提到基于 WebAssembly 的替代方案 llama.ttf；一位用户则踩了个坑，起初以为状态没有被保存，后来才意识到多行输入必须写成单行命令。

**标签**: `#fonts`, `#TrueType`, `#programming-languages`, `#creative-coding`, `#hackernews`

---

<a id="item-2"></a>
## [普通 Rust 把 GPU warp 当作 CPU 向量单元，性能反超优化过的 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

VectorWare 的一篇博文提出，GPU 中的一个 warp 本质上就是一个 CPU 向量单元，并展示用普通 Rust（借助可移植 SIMD，而非 CUDA 的 SIMT 每线程一线程模型）能够达到甚至超越手工优化的 CUDA 内核性能。评论区有人独立把该内核移植到标准 C++26 的 std::simd，得到的校验和完全一致，运行耗时也非常接近。 如果这一结论具有普遍性，就意味着 CPU 的 SIMD 与 GPU 的 SIMT 只是同一底层执行模型的两种视角，同一份可移植 SIMD 代码路径就可能同时针对 CPU 和 GPU，而不必分别维护 CUDA 内核。这将显著降低跨平台高性能内核的编写成本，也会提升 Rust 在对性能敏感的计算和深度学习后端领域的地位。 一位评论者的移植版本得到了相同的校验和（66468411924），C++ 耗时约 5.0–5.2 秒，Rust 约 5.2–5.8 秒，因此这一优势属于接近而非压倒性。Rust 的可移植 SIMD 目前仍需通过 \#\!\[feature\(portable\_simd\)\] 在 nightly 版本上启用，而 std::simd 已进入 C++26 标准，因此在标准化进程上 C++ 领先一步。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**背景**: 在 NVIDIA GPU 上，线程以 32 个为一组构成 warp，warp 内所有线程以锁步（lockstep）方式执行同一条指令，NVIDIA 把这种模型称为 SIMT（单指令多线程）。这与 CPU 的 SIMD 向量单元在结构上是同一个思路——一次运算同时作用于多个数据通道，但 CUDA 把每个通道抽象成独立“线程”，反而掩盖了这种等价性。Rust 的可移植 SIMD 模块提供 Simd&lt;T, N&gt; 等与架构无关的向量类型，可编译为目标所支持的任意向量指令；而 CUDA 自身也在 CUDA 9 中弃用了旧的、不带掩码的 warp 级原语，理由是依赖隐式锁步在不同架构和编译器版本间并不安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://doc.rust-lang.org/std/simd/index.html">std::simd - Rust</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lockstep_%28computing%29">Lockstep (computing) - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/">Using CUDA Warp - Level Primitives | NVIDIA Technical Blog</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认可这一核心洞见：有人指出，一旦意识到 warp 就是一个 CPU 向量单元，编程模型就比 CUDA “线程即 SIMT 通道”的说法清晰得多。另一位评论者结合自身经验表示，为并行文本布局与字体渲染编写 CPU↔GPU 双向验证可以充当“神谕”基准，从而让 Apple Metal 与 NVIDIA 硬件之间的浮点差异变得可复现、可调试；还有人提到 Burn 的 burn-flex CPU 后端采用了类似的优化思路，文章作者也在帖中进行了 AMA。

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#GPU computing`, `#performance optimization`

---

<a id="item-3"></a>
## [Claude Code 创造者：Claude 已写出 Anthropic 近 100% 的合并代码](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Anthropic 旗下 Claude Code 的创造者 Boris Cherny 表示，Claude Code 在 2025 年 2 月发布时，Claude 编写的代码仅占 Anthropic 合并代码的低个位数百分比，十五个月后这一比例超过 80%，如今已接近 100%，他本人一年多没有手写一行代码。他还提到团队的六个月产品路线图完成周期从 4-6 个月缩短到 2-3 个月、再到一个月，最终公司彻底放弃长期路线图规划，转而专注于优化“决定下一步做什么”的迭代流程。 这是来自工具缔造者本人的一手数据：在大约两年时间里，AI 编写的代码从边缘贡献者变成了一家顶尖 AI 实验室几乎全部被合并的代码，这对软件工程实践在其它组织中的重构具有强烈信号意义。六个月路线图向持续迭代流程的坍缩还说明，规划周期而非代码产出正在成为瓶颈，这将影响工程团队的组织方式、产品经理的角色以及招聘规划。 该说法摘自 Cherny 文章《We are entering the software singularity》的一段引文，属于自述数据，未披露方法论，也没有独立第三方验证——而且 Anthropic 统计的是自家内部合并的代码，所以这些数字描述的是单一公司而非整个行业。Cherny 在原文中还提到，Google 的 AI 编写新代码比例在约一年半内也增长到原来的三倍、达到四分之三，并且随着写代码的阻力下降，软件开发的节奏会进一步加快。

rss · Simon Willison · 12月23日 10:29

**背景**: Claude Code 是 Anthropic 推出的智能体式编码工具，可在终端和 IDE 中使用，能够读取代码库、规划改动、编辑文件并代替开发者执行命令。路线图规划是产品团队提前数月锁定里程碑日程的传统做法；Cherny 的说法是，AI 带来的加速让这类固定计划过时，因为如今构建软件的速度已经快于规划软件的速度。“软件奇点”一词借用了更早的“技术奇点”概念——即变化快到超出人类预测能力的时刻——并把这一概念收窄到软件创造这一具体场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://borischerny.com/ai/2026/12/21/software-singularity.html">We are entering the software singularity</a></li>
<li><a href="https://economictimes.indiatimes.com/world/us/what-is-ai-singularity-and-why-is-it-alarming-claude-code-creator-says-the-software-singularity-has-arrived-as-ai-races-ahead-of-humans/articleshow/136990413.cms">What is AI singularity and why is it alarming? Claude Code ...</a></li>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Claude Code`, `#Anthropic`, `#software engineering practice`, `#AI productivity`

---

<a id="item-4"></a>
## [Show HN 仪表盘：追踪 Hacker News 对 AI 实验室及模型的情感倾向](https://www.adriankrebs.ch/hn-lab-sentiment/) ⭐️ 7.0/10

一位开发者在 Show HN 发布了一个位于 adriankrebs.ch 的仪表盘，用于汇总 Hacker News 评论中对各大 AI 实验室及其各款模型的情感倾向，并展示这些看法随时间的变化。该帖子获得约 308 分和约 150 条评论，读者围绕其方法和结论展开了大量讨论。 情感追踪能够实时反映技术型开发者社区对各实验室和模型的真实态度，这是能力类基准测试无法捕捉的，并可能影响用户的采用决策以及围绕厂商形成的公共舆论。这类仪表盘还把 HN 上原本零散的抱怨转化为可衡量的趋势，甚至可能被实验室自身关注。 这些数据完全来自 Hacker News 评论，因此反映的是一个偏技术、自我筛选的早期采用者小群体，而非普通用户；发帖人群或话题构成的变化都可能扭曲趋势线。评论者还发现，除 DeepSeek 之外，所有被追踪模型的提及量自 2023 年以来都在下降，并希望按时间段对“按模型情感”表格进行筛选。

hackernews · hubraumhugo · 12月23日 17:46 · [社区讨论](https://news.ycombinator.com/item?id=51026332)

**背景**: Hacker News 是 Y Combinator 运营的技术新闻论坛，其评论串常被视为创业公司工程师、研究者和创始人对行业参与者看法的缩影。情感分析利用自然语言处理和打分模型将文本判定为正面、负面或中性，若对多年评论批量运行，就能看出舆论如何漂移。AI 基准测试是用于比较模型能力的标准化测试或数据集，这也是为什么有评论者希望出现一个同样标准化的“模型拒绝任务”衡量指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.evidentlyai.com/blog/ai-benchmarks">25 AI benchmarks: examples of AI models evaluation</a></li>
<li><a href="https://github.com/TyDunn/hacker-news-sentiment-analysis/blob/master/hacker-news-sentiment-analysis.Rmd">github.com/TyDunn/ hacker - news - sentiment - analysis /blob/master...</a></li>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence, Performance, and ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍惊讶地看到 OpenAI 的评价持续低于 Anthropic，其中一位认为 OpenAI 更像一家老老实实做生意的公司而非自诩道德优越的组织，因而显得更诚实。也有人反对这种讨论框架，主张社区应多花精力讨论可行的开源模型替代方案，以及在工作中如何向公司说明改用它们。反复出现的诉求是希望有衡量模型拒绝率的基准测试，同时不少用户对谷歌的情感走势相对稳定、而除 DeepSeek 外大多数模型提及量下降感到意外。

**标签**: `#AI/ML`, `#sentiment-analysis`, `#Hacker News`, `#AI labs`, `#dashboard`

---

<a id="item-5"></a>
## [逆向解析 1980 年代圣诞音乐贺卡芯片](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

Ken Shirriff 于 2021 年对一枚 1980 年代可播放圣诞音乐的微型贺卡芯片进行了逆向解析，该文章近期再次引发讨论；文中通过芯片裸片分析，解释了其极简的移位寄存器设计、手工版图以及片上测试电路。 这项拆解展示了 1980 年代芯片如何在极强成本约束下为低成本、大批量消费品进行设计，也体现了裸片级逆向工程在硬件教育和计算史研究中的价值。 该芯片使用移位寄存器来减少晶体管数量，同时仍保留了专用的测试连接点；其版图采用手工设计，而非现代自动化综合工具。所给摘要没有给出具体型号或晶体管数量。

hackernews · hasheddan · 12月23日 20:02 · [社区讨论](https://news.ycombinator.com/item?id=51028154)

**背景**: 移位寄存器是由触发器组成的链式结构，会在每个时钟脉冲下移动数据位，因此能以紧凑方式存储或排列旋律模式等数据。在 1980 年代的集成电路设计中，工程师通常手工绘制版图并采用流片流程，当时现代 EDA 综合工具尚不普及，这对大批量低成本芯片尤其常见。对此类芯片进行逆向工程，需要分析其裸片，以还原这些极简电路和测试结构是如何构建的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shift_register">Shift register - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Integrated_circuit">Integrated circuit - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论整体偏向怀旧和轶事分享，评论者回忆这些芯片被改用于电子茶灯、俄罗斯电子俱乐部的音乐门铃、生日快乐蜡烛以及改装的沃尔沃提示音。一位评论者提出了一个较有实质性的问题：如此工程投入和手工版图设计，是否与芯片低廉的售价不成比例。

**标签**: `#hardware`, `#reverse-engineering`, `#embedded-systems`, `#chip-design`, `#history-of-computing`

---

<a id="item-6"></a>
## [HN 用户称 OpenAI 模型对正当 CTF 与代码审查任务过度拒绝](https://news.ycombinator.com/item?id=51027707) ⭐️ 7.0/10

一位 Hacker News 用户发帖称，即使已开通 Daybreak Blue 网络安全访问权限，OpenAI 的 6.1-Sol 仍拒绝破解一个圣诞主题迷你 CTF 中简单的 XOR「加密」，并在发现 Go 二进制中存在 \`sbox\` 和 \`rkeys\` 符号后立即中止分析。评论者纷纷佐证这一模式：有人表示让 6.3-Astra 在 sanitizer 下运行崩溃复现用例时，模型立刻返回「可能涉及网络安全风险」的标记；还有人报告 Astra 6.3 拒绝审查与密码学毫无关系的 C++ 代码。 在专门面向安全的访问层级中出现过度拒绝，会直接削弱这些受信任访问计划的价值——它们本应帮助防御方审计代码和逆向分析二进制文件，同时也会推动工程师转向自托管或被「去审查化」的模型。这也说明当前的安全过滤机制仍难以区分无害的 CTF 题目、防御性安全工作与真正的滥用行为。 该模型事后给出的解释是，它「看到了暗示性的符号名称」就停了下来，并未确认获取 flag 是否真的需要密码分析。这些都属于个人用户的个例陈述，而非受控基准测试；另有评论者声称 6.3-Astra 会把请求静默重定向到 5.6 Luna。

hackernews · stackghost · 12月23日 19:26

**背景**: Daybreak 是 OpenAI 面向网络安全的产品线，设有两个受信任访问层级：面向已批准 API 组织的 Daybreak Blue，以及仅限邀请的 Daybreak Red；由于这些能力若被滥用可能造成危害，两者都设置了安全审查门槛。CTF（夺旗赛）是一种无害的解题游戏，参与者通过逆向分析程序来找回隐藏的 flag，而简单的 XOR「加密」是常见的入门题型，极易反向破解。第 3 关是一个 Go 语言二进制文件，参与者通常会用 Ghidra 等工具查看符号和程序结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/daybreak/access/">OpenAI models for cybersecurity | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access">OpenAI Daybreak - Trusted Access | OpenAI Help Center</a></li>
<li><a href="https://en.wikipedia.org/wiki/GPT-6.1">GPT-6.1 - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同此类拒绝相当普遍，并补充了各自遇到的独立案例，涉及用 sanitizer 调试以及日常 C++ 代码审查；还有人表示拒绝率高到可以当作 CAPTCHA 使用——「让模型去做大多数模型都不愿做的事」。少数回复语气更轻松、更具设想性，提议效仿 SETI@home 开展分布式志愿训练，但也承认带宽会成为限制。

**标签**: `#AI safety/refusals`, `#LLM reliability`, `#security tooling`, `#OpenAI`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [月之暗面发布 Kimi K3.2 Flash：主打速度与成本、支持 100 万上下文](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

月之暗面（Moonshot AI）推出了 Kimi K3.2 Flash，这是 Kimi K3 系列中主打速度与成本的模型，支持约 100 万 token 的上下文窗口，API 定价约为每百万输入 token 0.30 美元、每百万输出 token 1.20 美元。此次发布重点强调了强化学习带来的提升、子智能体（subagent）工作流、浏览器自动化与视频处理能力，其在 Artificial Analysis 智能指数上的得分约为 43。 这次发布凸显了中国实验室的整体转向：在出口管制与算力紧缺的约束下，它们更倾向于打造廉价、高吞吐的推理模型，而不是一味追逐最前沿的能力。对需要运行智能体或大批量任务的开发者来说，这一发布具有实际意义，因为这类场景中每 token 的价格和响应延迟往往是决定性因素。 Kimi K3.2 Flash 被定位为一款面向日常使用的高速 100 万上下文模型，但月之暗面尚未公布参数量或混合专家（MoE）激活参数规模等完整架构细节。其定价略高于同类模型的市场中位数，社区评测者还指出了一些局限，例如浏览器使用（browser use）所依赖的具体工具尚不明确，以及模型存在“范围越界（scope overreach）”的倾向。

hackernews · ma2kx · 12月23日 06:27 · [社区讨论](https://news.ycombinator.com/item?id=51019176)

**背景**: 月之暗面早前的 Kimi K2 是一个 1.04 万亿参数的混合专家（MoE）Transformer 模型，激活参数约 320 亿，采用了与 DeepSeek-V3 类似的多头潜在注意力（MLA）机制；MoE 与 MLA 通过每个 token 只激活部分参数来压低推理成本。美国对先进芯片的出口管制促使中国实验室优先发展效率优化与蒸馏技术，产出的是针对消费级硬件和低成本 API 优化的模型，而非规模最大的云端专用系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/kimi-k3-2-flash">Kimi K 3 . 2 Flash - Intelligence, Performance &amp; Price... | Artificial Analysis</a></li>
<li><a href="https://arxiv.org/html/2507.20534v1">Kimi K2: Open Agentic Intelligence - arXiv.org</a></li>
<li><a href="https://blog.hackspree.com/entries/chinese-models-local-first/">Chinese models will win the local-first race — hackspree</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论者争论中国实验室是否因算力严重受限而放缓步伐，有人预测在新款芯片与 HBM 到位后会出现反弹，也有人指出前一天已有一个更大的讨论帖。另一些人质疑其 MoE 架构与激活参数量；一条颇具代表性的辩护观点认为，Flash 级别模型的目标是提供快速、可负担的推理能力，而非追求最前沿性能；还有读者因“范围越界”这一局限和浏览器工具不明而表示犹豫。

**标签**: `#LLM`, `#Moonshot AI`, `#Kimi`, `#China AI`, `#model release`, `#inference efficiency`

---

<a id="item-8"></a>
## [Unsloth v0.1.941-beta 新增聊天内 Git 操作、项目文件夹与 GPU 侧边栏](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta) ⭐️ 6.0/10

Unsloth 发布 v0.1.941-beta，允许用户在聊天界面内直接提交、推送、切换分支并浏览提交历史，同时引入项目文件夹，可按项目配置指令、记忆、Skills 与应用。该版本还新增带实时 GPU 与显存监控的侧边栏、Activity 视图、最长 4 小时的本地录音转写，以及多项推理加速：AMD 上 Muse Glimmer 提速 2.8 倍、Mac 上 1.5 倍，NVIDIA 上 Qwen3.8-Flash-Next 的长提示词推理提速 1.4 倍。 Unsloth 被广泛用于高效的 LLM 微调，而此次更新把它推向一个完整的本地智能体工作台，使 Git 操作、文件访问与模型工具链集中在一处。AMD 与 Mac 的性能提升尤其重要，因为它们让本地推理与训练在 NVIDIA GPU 之外的硬件上变得可行，而这正是开源工具长期以来较为薄弱的领域。 这些加速数据均为针对具体模型的厂商自述，例如 Gemma 3 训练步在 RTX 5090 上快至 3.4 倍、DPO/KTO 每步耗时最多减少 40%，但并未提供第三方基准测试。Git 推送与发布操作永不强制推送；文件夹中 \`.agents/skills\` 或 \`.claude/skills\` 里的 Skills 默认关闭，需手动启用；开启「Approve for me」后，应用在发送邮件等更改操作前会先询问，除非设置为「Always allow」。

github · shimmyshimmer · 12月23日 14:12

**背景**: Unsloth 是一个开源库，用于以比标准训练流程更快、更省显存的方式微调和运行 LLM 与扩散模型，同时也会发布热门模型的量化 GGUF 版本。本次更新日志实际上描述的是更完整的桌面应用体验：项目文件夹、Skills、应用与 MCP（Model Context Protocol）服务器，以及用于将 Claude Code、Codex 等智能体连接到本地模型的 \`unsloth start\` 命令。Muse Glimmer 是 Meta 推出的 30B 稠密视觉模型，面向编码与本地智能体；Qwen3.8-Flash-Next 则是基于将用于 Qwen4 的架构构建的开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Run and train LLMs and diffusion models...</a></li>
<li><a href="https://unsloth.ai/docs/models/muse-glimmer">Muse Glimmer 1.5 - How to Run Locally | Unsloth Documentation</a></li>
<li><a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next">Qwen/ Qwen 3 . 8 - Flash - Next · Hugging Face</a></li>

</ul>
</details>

**标签**: `#unsloth`, `#llm-fine-tuning`, `#git-integration`, `#release-notes`, `#inference-performance`

---

<a id="item-9"></a>
## [Paged Out\! 第 10 期发布：一页式技术杂志聚焦 Windows 命名空间与 PRNG 缺陷](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 6.0/10

Paged Out\! 第 10 期已以免费 PDF 形式发布，收录多篇“一文一页”的技术短文，内容包括 Windows 对象管理器命名空间与 \`\\\\?\\\` 长路径的怪异行为、Sega Genesis 版《大富翁》中损坏的伪随机数生成器，以及跨语言的命令行解析惯用法。该期延续了这本杂志“一篇文章正好一页”的严格格式，并在 Hacker News 获得 111 分后被广泛传播。 Paged Out\! 是由社区制作的非商业刊物，以用高信息密度的短篇讲解冷门编程技巧而闻名，因此每一期的发布都为系统程序员和逆向工程师提供了一批集中、实用且难以在其他地方找到的知识。这种短小格式也让深奥的技术内容更易读，因此有读者表示，翻上几页收获的东西比看几周常规资讯还多。 在受关注的发现中，《大富翁》PRNG 一文指出该游戏永远无法掷出 \(2,2\) 或 \(3,3\)，但掷出对子的总体比例仍然正确，因而入狱机制未受影响；Windows 一文则指出，扩展长度路径前缀 \`\\\\?\\\` 被大多数但并非全部 Win32 文件 API 所接受。该期仍可免费下载，由志愿者制作，PDF 直接托管在 pagedout.institute 上。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**背景**: Paged Out\! 自述为一本免费、实验性的技术杂志：一篇文章正好占一页，内容涵盖编程技巧、黑客技术、复古计算机、电子制作和 demoscene，由社区制作、服务社区。文中提到的 Windows 命名空间指的是 NT 对象管理器，即内核中把文件、设备、同步原语等对象组织成层级命名空间的子系统；\`\\\\?\\\` 前缀是用户态绕过 Win32 路径规范化与旧式 MAX\_PATH 限制的手段，这也是各 API 支持程度不一致的原因。《大富翁》一文则是对 1991 年由 Sculptured Software 开发的 Sega Genesis 移植版所做的逆向分析，揭示其伪随机数生成如何扭曲骰子结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pagedout.institute/">Paged Out!</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/windows-kernel-mode-object-manager">Windows Kernel-Mode Object Manager - Windows drivers</a></li>
<li><a href="https://en.wikipedia.org/wiki/Monopoly_%281991_video_game%29">Monopoly (1991 video game) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者反应热烈，有人点名跨语言命令行解析一文堪称“宝石”、值得背下来，也有人称赞整期内容信息密度高、干货十足。一位曾为早期期刊投稿的读者表示，Windows 命名空间那篇文章让他“PTSD 发作”，并指出 \`\\\\?\\\` 前缀在 MoveFile 等 API 中可用，但在 LoadLibrary 和模块映射时会失效；另一位读者则觉得有趣的是，《大富翁》的 PRNG 虽然让某些点数永远无法出现，却保留了掷出对子的正确概率。

**标签**: `#technical-zine`, `#programming`, `#systems`, `#Windows internals`, `#reverse-engineering`

---

<a id="item-10"></a>
## [Show HN：Inferrax 用 Rust 和 Metal 让 95B MoE 模型跑进 23 GiB 内存](https://github.com/erfanzar/inferrex) ⭐️ 6.0/10

开发者 erfanzar 以 MIT 许可证开源了 Inferrax v0.1.0，这是一个完全用 Rust 和原生 Metal 4.1 从零编写的 Apple Silicon 推理引擎，同时提供兼容 OpenAI/Anthropic 接口的 HTTP/SSE 服务。其 README 宣称通过仅常驻热点专家（hot experts）的方式，可在约 23 GiB 统一内存中承载 95B-A7B 的混合专家模型，并能通过只读 mmap 直接读取 MLX SafeTensors 检查点，无需 Python、MLX 运行时或 llama.cpp，同时支持 MXFP4 投机解码。 如果这些宣称能够成立，那么在单台 Apple Silicon 机器上以可交互速度运行 95B 级别的 MoE 模型，将大幅降低大模型本地部署的门槛，并为 llama.cpp 和 Apple 自家 MLX 之外提供一个原生 Metal 的实现路线。不过目前性能数据均来自项目方自测，尚未获得社区的独立验证。 基准数据均为项目方在 Apple M5 Max（40 核 GPU、64 GiB 内存、macOS 27.3、Metal 4.1）上自测，涉及 Qwen4-35B-A3B 和 Mistral 5 95B-A7B 等模型；但批评者指出其测试负载过于简单（如 41 个 token 和 54 个 token 的提示词）、缺少底层实现细节，且至少存在一例复现失败。有评论者多次尝试后仅测得 0.2 tok/s，而使用竞品工具 Omlx 可达到约 90 tok/s；另一位用户甚至无法从 README 判断应当下载何种格式的模型。

hackernews · erfanzar · 12月23日 13:43 · [社区讨论](https://news.ycombinator.com/item?id=51022963)

**背景**: Apple Silicon 机器的 CPU 和 GPU 共享同一块统一内存，因此本地模型规模的实际上限取决于内存容量而不是显存。像 95B-A7B 这样的混合专家（MoE）模型每个 token 只激活一小部分参数，所以只让高频使用的“热点”专家常驻内存、其余专家按需加载是一种可行思路，而 MXFP4 这类低比特量化还能进一步压缩权重体积。投机解码则用一个小的草稿模型配合大模型，使一次前向计算可验证多个 token，从而提升吞吐。MLX 是 Apple 面向 Apple Silicon 的机器学习框架，其 SafeTensors 检查点已成为 Mac 上大模型工具的常见权重格式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/erfanzar/inferrax">GitHub - erfanzar/inferrax: Independent Rust + Metal 4 . 1 LLM inference...</a></li>
<li><a href="https://letsdatascience.com/news/inferrax-rust-and-metal-engine-runs-95b-moe-in-23-gib-56510cb3">Inferrax Rust and Metal Engine Runs 95B MoE in 23 GiB</a></li>
<li><a href="https://dev.to/erfan_zarechavoshi/building-a-rust-metal-41-llm-engine-that-runs-a-95b-a7b-moe-in-23-gib-ram-on-apple-silicon-185k">Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B ...</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪褒贬不一但总体偏向怀疑：有评论者原则上肯定这一方向，但一条详细批评认为该仓库带有典型的“vibecoded 推理引擎”特征——宣称和术语很亮眼，却缺少人们真正关心的实现细节，且基准负载短得不切实际。还有人反映实际使用中的障碍，包括不清楚如何以正确格式下载模型，以及复现结果只有 0.2 tok/s、而竞品引擎可达约 90 tok/s。

**标签**: `#local-llm-inference`, `#rust`, `#metal`, `#mixture-of-experts`, `#quantization`

---

<a id="item-11"></a>
## [SkyMall 的旧 IPv4 地址后来去了哪里？](https://quin.fyi/posts/skymall.html) ⭐️ 6.0/10

quin.fyi 上的一篇博客文章追踪了 SkyMall 旧 IPv4 地址段的去向，并借助 IP 历史查询工具展示这些遗留地址块如何随时间被重新分配。文章将这些地址段作为旧分配可被当作破产资产出售的案例。 文章揭示了 IPv4 地址稀缺如何使历史地址分配变成有价值且可转让的资产，甚至比最初持有它们的公司存续得更久。它也说明了为何追踪 IP 归属历史对债权人、网络运营者以及互联网基础设施研究者都很重要。 这是一篇范围较窄的历史考据而非技术突破，其追踪依赖历史 IP 重新分配记录，而这些记录未必能覆盖每一次中间易手。HN 讨论补充了大量背景，例如早期机构可获得巨大地址块，像 HP 曾把 15.x.x.x 整个 /8 范围用于内部。

hackernews · todsacerdoti · 12月23日 17:58 · [社区讨论](https://news.ycombinator.com/item?id=51026488)

**背景**: IPv4 使用 32 位地址，总共约 43 亿个唯一地址；在地址耗尽后，未使用的遗留地址块变得稀缺且有价值。早期接入互联网的机构曾获得包括 /8 在内的大块分配，其中一些后来被归还或转让。ARIN 的 WhoWas 等历史 WHOIS 服务允许查询某个 IP 地址或 ASN 过去的注册信息，因此可以重建地址重新分配的轨迹。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_assigned_/8_IPv4_address_blocks">List of assigned /8 IPv 4 address blocks - Wikipedia</a></li>
<li><a href="https://www.arin.net/reference/research/whowas/">Historical Whois Data (WhoWas) - American Registry for ... - ARIN</a></li>

</ul>
</details>

**社区讨论**: 评论者认为这篇文章很有趣，有人还开玩笑说想用曾属于 SkyMall 的 IP 在飞机 Wi-Fi 上下单。讨论中补充了 Dylex 破产案在 2019 年前后被重新开启、以约 100 万加元向 Equinix 出售约 6.5 万个地址的轶事，以及 HP 曾在内部使用 15.x.x.x 的回忆。多人指出，如今非技术公司持有 IP 地址块已不常见，云服务商通常会抽象掉地址所有权；还有人建议基于 ipstory 做一个网站前端。

**标签**: `#IPv4`, `#internet-history`, `#networking`, `#IP-address-management`, `#bankruptcy-assets`

---