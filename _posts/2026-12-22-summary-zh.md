---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 30 条内容中筛选出 16 条重要资讯。

---

1. [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6，并限制预训练研究](#item-1) ⭐️ 9.0/10
2. [Vercel 旗下 skills.sh 上约 4000 个恶意技能分发 Windows 窃密木马](#item-2) ⭐️ 8.0/10
3. [OpenAI 推出 Voyager：面向少数机构的受限前沿 AI 计划](#item-3) ⭐️ 8.0/10
4. [OpenAI 称 GPT-Ada 助力物理学家攻克数十年难题](#item-4) ⭐️ 8.0/10
5. [别取消订阅，把你的 LLM 轨迹开源](#item-5) ⭐️ 7.0/10
6. [Common Traces 项目征集用户 AI 智能体日志，助力开源大模型研究](#item-6) ⭐️ 7.0/10
7. [剑桥研究发现大脑能迅速适应机器人“第三拇指”](#item-7) ⭐️ 7.0/10
8. [蛋白质折叠专家向数学家喊话：AI 既带来经验也带来警告](#item-8) ⭐️ 7.0/10
9. [LiquidAI 用 DFlash2 将 LFM3 端侧推理提速至 4.5 倍](#item-9) ⭐️ 7.0/10
10. [NVIDIA 展示通过 Isaac Sim 与 Jetson Orin Nano 实现 Microduck 机器人的智能体控制](#item-10) ⭐️ 7.0/10
11. [Unsloth v0.1.940-beta 发布：可调自动压缩与 Claude 桌面端接入](#item-11) ⭐️ 6.0/10
12. [葡萄牙最大银行遭网络攻击后关闭网站和应用](#item-12) ⭐️ 6.0/10
13. [谷歌为 Antigravity 编程智能体推出 Android 与 iOS 应用](#item-13) ⭐️ 6.0/10
14. [星舰第 16 次飞行捕获助推器，准备捕获飞船](#item-14) ⭐️ 6.0/10
15. [Darktable 5.8 发布：新增 Wayland 色彩管理、HDR、Spektrafilm 与 MCP 服务器](#item-15) ⭐️ 6.0/10
16. [Datasette Files 插件为 Datasette 增加文件存储与管理能力](#item-16) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6，并限制预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 9.0/10

Anthropic 发布了 Claude Sonnet 5.6 和 Claude Opus 5.6，价格与前代相同，但宣称能力大幅提升，并在假期为订阅用户提供 2 倍用量上限和一次免费重置。与此同时，Anthropic 宣布从下一代 Opus 模型开始，将禁止用户用其模型进行 LLM 预训练研究以及发现算力倍增算法。 这次发布的意义不在于基准测试分数的提升，而在于 Anthropic 首次试图限制前沿模型在 AI 研究中的用途，这可能削弱外部实验室研究预训练并追赶领先者的能力。此举还引发了对 Anthropic 充当“守门人”以及误伤合法数学与科学研究工作的担忧。 Anthropic 以递归自我改进和算力倍增算法为由解释该政策，并称其内部研究模型不受此限制，且会对发现的任何倍增算法加以保护和测试。早期用户报告模型出现激进的拒绝行为——包括数学问题被以“\[cryptanalysis\]”标签拒绝——同时一种名为 MITNC-1.0 的“MIT + NO CLAUDE”源码可用许可证已在约 1.1 万个代码库中流传。

rss · Simon Willison · 12月21日 23:47

**背景**: Anthropic 是开发 Claude 的 AI 公司；预训练是让模型通过大规模下一词预测获得基础能力、然后再进行微调与对齐的训练阶段。算力倍增算法是指通过算法或数据质量改进，让同等算力训练出更强模型的方法，相当于让每块芯片发挥更大作用。递归自我改进（RSI）则指 AI 系统加速改进自身所需的研究，这正是 Anthropic 声称要控制相关工具访问权限的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Training_of_large_language_models">Training of large language models - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-training">What is LLM training? - IBM</a></li>
<li><a href="https://topfive.ai/glossary/compute-multiplier/">What is Compute multiplier? AI glossary | TopFive</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一边倒地批评：有人称 Opus 5.6 将两道研究生水平的数学题以“\[cryptanalysis\]”为由拒绝，并直言其“对数学完全没用”；还有人认为该政策是在“抽掉梯子”，以保护 Anthropic 的领先地位。也有少数替其辩护的声音认为，若安全担忧属实，宁可容忍误报也是合理的预防措施，但该评论者也预计这种观点不会受社区欢迎。

**标签**: `#ai`, `#anthropic`, `#claude`, `#ai-policy`, `#llm-research`

---

<a id="item-2"></a>
## [Vercel 旗下 skills.sh 上约 4000 个恶意技能分发 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员披露了一起被命名为“LeaderboardCoup”的攻击活动：约 4000 个发布在 Vercel 旗下 skills.sh 市场上的恶意智能体技能（其中大部分来源指向 surge.sh）向安装者分发了 Windows 窃密木马。披露之后，Vercel 已将 surge.sh 来源从排行榜和搜索结果中移除并阻止其再次被索引，GitHub 也开始下架相关恶意仓库，未经过扫描的技能页面则被明确标注为“尚未扫描”。 这是针对新兴 AI 智能体技能生态最早、规模最大的已记录供应链攻击之一，说明安装一个技能在本质上等同于以用户凭据运行不受信任的代码。由于智能体可以自主发现并安装技能，任何部署 Claude Code、Cursor 等智能体工具的团队如今都必须具备技能审查与权限管控，而多数团队尚未建立这些机制。 正如 JFrog 报告所示，通过自动扫描并不等于安全，Vercel 的工程师也承认仍在与安全合作伙伴一起扩大扫描覆盖范围；该载荷专门针对 Windows 终端，目的是窃取凭据。社区提出的缓解措施之一是在智能体平台上设置明确的“安装第三方技能或运行技能包内脚本前必须询问”规则。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**背景**: 智能体技能（agent skills）是可复用的文件夹，通常包含一个 SKILL.md 指令文件以及可选的脚本，用于为 Claude Code、Cursor 等 AI 编程智能体扩展新能力；skills.sh 则是 Vercel 提供的技能目录与安装 CLI。由于技能来自社区且常会在本地执行脚本，它们构成了类似 npm 或 PyPI 的供应链攻击面，但风险更甚：智能体可能代替用户在无人审查内容的情况下直接安装技能。安全研究者已开始系统梳理这一类风险，相关研究记录了智能体市场上数千个恶意工具与技能，厂商也陆续推出专门的扫描工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.skills.sh/">The Agent Skills Directory</a></li>
<li><a href="https://vercel.com/docs/agent-resources/skills">Agent Skills - vercel.com</a></li>
<li><a href="https://arxiv.org/abs/2603.00195">Formal Analysis and Supply Chain Security for Agentic AI Skills Formal Analysis and Supply Chain Security for Agentic AI Skills GitHub - NVIDIA/SkillSpector: Security scanner for AI agent ... GitHub - LLMSecurity/awesome-agent-skills-security: ️ A ... Supply Chain Risks of Agent Skills - Pluto Security AI Supply Chain Security - Palo Alto Networks</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者大多认为这是技能市场模式必然带来的后果，并指出人类或许会犹豫是否安装明显可疑的技能，但被给了一句模糊指令的智能体却会欣然照做。Vercel 工程师 andrewqu 确认了相关下架行动，并提醒扫描通过并不代表安全；其他人则争论是否应训练 LLM 去识别 SKILL.md 中荒谬或意图外泄数据的指令，并建议对第三方技能安装和脚本执行设置强制的“先询问”规则。

**标签**: `#security`, `#AI agents`, `#supply-chain-attack`, `#malware`, `#skills.sh`

---

<a id="item-3"></a>
## [OpenAI 推出 Voyager：面向少数机构的受限前沿 AI 计划](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 宣布推出 Voyager 计划，向经过挑选的企业和研究人员开放尚未广泛提供的高级 AI 能力，并称该项目中的首个模型为 GPT-Ada。该能力并非面向公众开放，而是仅限特定机构使用，这一消息迅速成为 Hacker News 上讨论最热烈的话题之一。 此次发布表明 AI 生态正在走向“双层结构”：最强的模型不再通过公开 API 提供，而是以机构准入的方式发放，这可能进一步拉大资源雄厚的实验室、芯片厂商与其他参与者之间的差距。由于 Voyager 被认为涉及芯片设计与 EDA 能力，它也引出了一个问题：谁能以何种条件将前沿 AI 用于半导体工作。 Voyager 被描述为面向企业与研究人员的申请制/遴选制项目，首个模型为 GPT-Ada，但目前公开材料并未披露准入标准、定价或技术基准。有关 EDA 与芯片设计能力的说法主要来自社区讨论而非经过验证的官方规格，因此该模型的实际设计能力仍未得到确认。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**背景**: 前沿 AI 实验室近年来常常先把最强模型开放给少数合作伙伴，而不是直接向公众发布。EDA（电子设计自动化）是工程师用来设计、仿真与验证芯片的软件门类，该领域以高度保密和成本高昂著称，长期由 Synopsys、Cadence 等少数厂商主导。如果前沿模型能够在芯片设计中提供实质性帮助，那么能否获得该模型就会成为半导体公司的竞争优势，这正是准入政策与模型本身同样重要的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electronic_design_automation">Electronic design automation - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者分成两派：一方认为限制最前沿技术的获取本就正常，并以大型强子对撞机、ASML 光刻机或 F-35 作类比；另一方则警告，随着模型能力提升，双层体系正在更快地形成，且持续时间越来越长。讨论中反复出现的主题是 EDA 的保密性——有评论者提到，即便是多年前过时的芯片设计工具，在大学实验室里也要置于严密的物理安全措施之下；还有人猜测 OpenAI 可能不只是收取费用，而是会入股 Voyager 的参与企业。

**标签**: `#OpenAI`, `#AI access`, `#chip design`, `#EDA`, `#AI policy`

---

<a id="item-4"></a>
## [OpenAI 称 GPT-Ada 助力物理学家攻克数十年难题](https://openai.com/index/gpt-ada-physics/) ⭐️ 8.0/10

OpenAI 发布文章称，其新模型 GPT-Ada 帮助物理学家在长期悬而未决的问题上取得进展，两篇预印本论文描述了在加速膨胀宇宙建模以及更接近模拟标准模型方面的工作。GPT-Ada 是 OpenAI 新推出的、仅限受邀的 Voyager 计划中首个开放的模型，可通过 Codex、OpenAI API 以及合作伙伴云平台使用。 如果这些结果经得起检验，这将是一个引人注目的案例，说明前沿大语言模型不只会写代码或处理文本，还能对理论物理作出贡献，从而强化了各界实验室和资助方所押注的“AI for Science”叙事。与此同时，该模型被限制在小范围的企业预览中，这引发了关于谁能使用这类工具、以及 AI 驱动的科学是否会被少数资源雄厚的机构垄断的疑问。 目前公开的证据仍然单薄：该公告本质上只是一个落地页加两篇预印本，而且尚不清楚这些进展在多大程度上依赖人类研究者的引导，而非模型的自主工作。包括数学家 Peter Woit 在内的批评者已公开质疑这些所称的进展究竟有多重要。

hackernews · chaos\_emergent · 12月21日 13:56 · [社区讨论](https://news.ycombinator.com/item?id=50990663)

**背景**: GPT-Ada 并不是面向普通消费者的通用聊天机器人发布，而是通过 OpenAI Voyager 计划提供的模型；该计划让被选中的公司和研究人员提前获得更先进的能力，交付渠道包括 Codex、API 以及云合作伙伴。此次物理领域的说法集中在两个出了名困难的问题上：宇宙的加速膨胀（暗能量）以及粒子物理标准模型的模拟，这两者在过去数十年间一直难以获得干净的解析解或计算解。OpenAI 的文章称该模型帮助研究人员在这些问题上取得进展，但公司并未随预印本一同发布详细的方法论或基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://theresanaiforthat.com/model/gpt-ada/">GPT Ada | AI Model | There&#x27;s An AI For That</a></li>
<li><a href="https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/">OpenAI debuts GPT-6.2 Cyber and GPT - Ada , bringing its model ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的反应（317 分、148 条评论）呈现分化：有评论者请求物理学家解释这些进展究竟有多大意义，并附上了 Peter Woit 持怀疑态度的文章；也有人既感到兴奋，又对如此强大的能力被置于封闭的受邀制项目之后感到愤怒。一位评论者形容，对 OpenAI“去民主化”访问权限的做法既钦佩又沮丧，令人发自内心地愤怒；还有人指出，该讨论与关于 OpenAI Voyager 以及更广泛的反奇点辩论的另外几个帖子相互重叠。

**标签**: `#AI for Science`, `#LLM Applications`, `#Physics Research`, `#OpenAI`, `#Community Discussion`

---

<a id="item-5"></a>
## [别取消订阅，把你的 LLM 轨迹开源](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

一篇发布在 jonat.li 的博客文章主张，用户不应取消模型订阅，而应公开分享自己的 LLM 交互与推理轨迹；该提议在 Hacker News 上获得 461 分和 119 条评论。 如果有足够多用户公开真实轨迹，就可能形成用于模型蒸馏、评估和推理优化研究的公共语料库，减少目前封闭订阅环境里重复的试错。 评论者指出，封闭模型通常只暴露推理摘要而非逐 token 的原始轨迹，这会限制蒸馏价值；若要大规模共享，还需要通用数据标准以及可发布到 Hugging Face 等枢纽的转换工具。

hackernews · davidyli · 12月21日 20:45 · [社区讨论](https://news.ycombinator.com/item?id=50997088)

**背景**: 推理轨迹是推理型大语言模型在给出最终答案前生成的中间思维链步骤，既可用于改进推理，也可作为知识蒸馏到更小模型的监督信号。由于这些轨迹生成成本高且很少被公开分享，关于提示词和推理优化的许多实践经验仍处于封闭状态。用户有时会因成本或隐私顾虑取消 AI 订阅，而该文把公开分享轨迹视为一种替代性的贡献方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Reasoning_model">Reasoning model - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/reasoning-model">What is a reasoning model? - IBM</a></li>
<li><a href="https://arxiv.org/abs/2602.22495">[2602.22495] Reinforcement-aware Knowledge Distillation for ... [2606.05988] Compress-Distill: Reasoning Trace Compression ... ReasMark: A Robust Watermark for Attributing LLM Reasoning ... LLM distillation | LLM Inference Handbook Interpretable Traces, Unexpected Outcomes: Investigating the ... Distilling step-by-step: Outperforming larger language models ... Knowledge distillation and dataset distillation of large ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体认为这一想法有前景，但指出了现实障碍：有人表示用户一直在重复相同的推理优化步骤，即使是推理摘要也可经后处理变成有用的引导语料，另一些人则呼吁建立数据标准和发布到 Hugging Face 的工具。若干评论对轨迹可得性和隐私提出质疑，认为封闭模型不会暴露真正的逐 token 推理，而且大多数用户数据要么价值低，要么过于敏感而不宜分享；还有评论者反驳了那种认为模型提供商有义务配合的隐含立场。

**标签**: `#LLMs`, `#AI/ML`, `#open-source data`, `#reasoning traces`, `#inference optimization`

---

<a id="item-6"></a>
## [Common Traces 项目征集用户 AI 智能体日志，助力开源大模型研究](https://commontraces.org/) ⭐️ 7.0/10

一个名为 Common Traces（commontraces.org）的新项目正在公开征集用户贡献的 AI 智能体运行日志，用于构建一个可公开获取、开放许可的真实智能体轨迹数据集，以支持开源大模型研究。该项目在 Hacker News 上获得强烈关注（281 分、36 条评论），讨论很快聚焦于数据质量、许可授权以及数据投毒风险。 高质量、真实场景下的智能体轨迹数据稀缺且获取成本高昂，因此一个公共的轨迹数据资源库有望降低训练与评测开源智能体模型的门槛，缩小与资源雄厚实验室之间的差距。与此同时，该项目也暴露了此类数据集在可信度与可扩展性方面尚未解决的问题。 在讨论发生时，网站仅有约 37 条轨迹、总计约 109MB 数据，评论者因此提醒：如果不做分类整理、不采用种子下载式分发，或没有 Hugging Face 级别的存储支持，原始轨迹很快就会变得难以管理。网站的用户协议禁止“将虚假或编造的轨迹伪装成真实会话”，但批评者认为这一措辞过于模糊，实际上无法阻止大型模型厂商提交具有误导性的数据。

hackernews · MonLiH · 12月21日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50996047)

**背景**: 智能体轨迹记录了 AI 智能体在完成任务过程中的操作、工具调用和中间推理的完整文本，是训练和微调智能体模型的原材料。知识蒸馏（把大型教师模型的能力迁移到较小的学生模型）在大模型时代被广泛使用，而它高度依赖获取强模型输出的逐 token 结果。由于公开数据集容易遭受数据投毒——即通过注入或篡改样本影响模型学习到的内容——众包数据的可信度自然成为核心关切。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2402.13116">A Survey on Knowledge Distillation of Large Language Models MiniLLM: On-Policy Distillation of Large Language Models Survey on Knowledge Distillation for Large Language Models ... Knowledge Distillation for Language Models - ACL Anthology Knowledge Distillation of Large Language Models - Microsoft ... Evolving Knowledge Distillation with Large Language Models ... Knowledge Distillation for Large Language Models Based on ...</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf">Adversarial Machine Learning : A Taxonomy and Terminology of...</a></li>
<li><a href="https://www.geeksforgeeks.org/machine-learning/what-is-data-poisoning/">What is data poisoning ? - GeeksforGeeks</a></li>

</ul>
</details>

**社区讨论**: 评论者态度分化：有人预测 OpenAI 和 Anthropic 会想方设法“污染数据源”，也有人认为早该建立一个类似维基百科、来源合乎伦理的实时高质量数据集。多位评论者对项目的价值提出质疑，指出闭源模型已不再暴露真正的推理轨迹，而蒸馏依赖的是逐 token 的原始输出；还有人给出实用安全提醒：切勿上传包含 API 密钥或凭据的智能体对话记录。

**标签**: `#LLM research`, `#datasets`, `#open-source AI`, `#agent traces`, `#data ethics`

---

<a id="item-7"></a>
## [剑桥研究发现大脑能迅速适应机器人“第三拇指”](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) ⭐️ 7.0/10

剑桥大学的一项研究发现，大脑能够迅速适应对机器人“第三拇指”的控制并将其纳入身体表征，参与者的神经身体地图会灵活地适应这一额外肢体。 这一结果挑战了大脑身体地图固定不变的观点，并表明人类可以较容易地整合额外肢体，从而为神经假肢、可穿戴机器人和脑机接口提供启示。 “第三拇指”是一个 3D 打印的额外拇指，佩戴在生物拇指旁，通过脚趾下的压力传感器进行控制；该发现表明，适应依赖于灵活的神经表征，而非大脑能够建模的肢体数量存在先天上限。

hackernews · frostbyte7 · 12月21日 12:54 · [社区讨论](https://news.ycombinator.com/item?id=50989948)

**背景**: “第三拇指”由设计师 Dani Clode 与剑桥大学 Tamar Makin 教授实验室合作开发，是一种旨在扩展抓握能力的手部增强装置。它既是研究工具也是可穿戴机器人：佩戴在自然拇指的对侧，由使用者用脚趾控制。该研究涉及神经可塑性——大脑重组感觉和运动地图的能力——以及“身体图式”这一大脑用于协调身体的内部模型概念。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cam.ac.uk/stories/third-thumb">Getting to grips with an extra thumb - University of Cambridge</a></li>
<li><a href="https://www.science.org/doi/10.1126/scirobotics.adk5183">Evaluating initial usability of a hand augmentation device ...</a></li>
<li><a href="https://www.daniclodedesign.com/thethirdthumb">The Third Thumb - Dani Clode Design</a></li>

</ul>
</details>

**社区讨论**: HN 评论者指出，同一剑桥团队的“第三拇指”工作几年前就曾被报道，并附上了展示该装置及其他额外肢体的视频链接。他们将此与日常工具具身化相类比，例如感受铅笔尖或感知汽车尺寸，并认为大脑的身体表征是灵活的而非固定的。

**标签**: `#neuroscience`, `#brain-computer interface`, `#robotics`, `#neuroplasticity`, `#human augmentation`

---

<a id="item-8"></a>
## [蛋白质折叠专家向数学家喊话：AI 既带来经验也带来警告](https://www.quantamagazine.org/a-protein-folding-expert-would-like-a-word-with-mathematicians-20261214/) ⭐️ 7.0/10

Quanta Magazine 于 2026 年 12 月 14 日刊出一篇对蛋白质折叠研究者的访谈，认为 AI 驱动的结构生物学为数学家提供了经验，也带来了不太舒服的挑战：机器智能加上数据，在没有实验的情况下究竟能走多远。该文随后被广泛转载，在 Hacker News 上获得 206 分和 129 条实质性评论。 这篇访谈出现的时机恰逢 AI 从预测蛋白质结构走向定理证明与猜想生成，因此“数据加智能能在多大程度上替代实验”这一问题，正在同时塑造生物学与数学的研究议程、经费分配和职业预期。由于它被写成跨学科的警告而非某项技术成果，它已成为围绕“AI 在科学中的认识论边界”这一更大争论的焦点。 评论者指出这一类比具有双面性：蛋白质折叠是一个边界清晰、定义狭窄的预测任务，其背后有数十年实验解析出的结构作为真值参照；而数学并没有规模相当的、可自动校验的语料库——尽管 Lean 证明助手中的形式化工作正开始构建这样的语料。也有人认为，文章低估了 AI 辅助工作在 Vojta 猜想、广义黎曼假设和 BSD 猜想等宏大问题上已经取得的进展。

hackernews · ourmandave · 12月21日 14:31 · [社区讨论](https://news.ycombinator.com/item?id=50991112)

**背景**: 蛋白质折叠——从氨基酸序列预测蛋白质的三维结构——曾是持续数十年的重大难题；DeepMind 的 AlphaFold 在 2018 年 CASP 评估中排名第一，随后 AlphaFold 蛋白质结构数据库公开了超过 2.6 亿个预测结构，RoseTTAFold 则提供了开源替代方案。与此同时，数学家一直在把证明编码进 Lean 证明助手——这是微软研究院于 2013 年开发的一种函数式编程语言与交互式定理证明器——从而为机器学习系统提供可机器校验的训练数据。这篇访谈把两条线索连接起来，追问结构生物学在“不做实验的预测”这件事上究竟学到了什么、又受制于什么。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AlphaFold">AlphaFold - Wikipedia</a></li>
<li><a href="https://alphafold.ebi.ac.uk/">AlphaFold Protein Structure Database</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论整体对文章抱有好感，但对其框架提出反驳。jwgarber 认为 AI 已经攻克了 Vojta 猜想、广义黎曼假设、BSD 猜想等影响深远的数论问题，文章低估了数学领域已经发生的变化；cameldrv 则追问仅凭序列加上强大的智能究竟能推断出多少生物学结论，并回忆人类基因组计划“先有序列就会有突破”的承诺并未如期兑现，因为仅有序列并不能揭示行为。ZetaReverie 和 silentsea90 等人则争论数学家应把 AI 视为威胁，还是视为攀登下一座高峰的机会。

**标签**: `#AI for science`, `#protein folding`, `#mathematics`, `#structural biology`, `#Quanta Magazine`

---

<a id="item-9"></a>
## [LiquidAI 用 DFlash2 将 LFM3 端侧推理提速至 4.5 倍](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) ⭐️ 7.0/10

LiquidAI 为 LFM3 系列发布了 DFlash2 草稿模型，称通过推测解码可在笔记本和手机上实现最高 4.5 倍的解码加速。该公司表示这些草稿树会针对不同芯片进行调整，在苹果 M5 Max 上最高提速 3.3 倍，在 Galaxy S26 Ultra 上最高提速 4.5 倍。 此次更新针对的是端侧设备上大模型响应速度的瓶颈，这些设备通常受限于内存带宽和算力。如果加速效果在实际应用中成立，将让 2B 级本地模型更适合手机、笔记本以及注重隐私的离线助手。 DFlash2 延续 DFlash 的块扩散思路，通过一次前向生成多个候选 token，并利用目标模型上下文特征提高草稿接受率；LFM3 的草稿树还会按芯片规模进行调整。当前公布的提速数据因设备而异，实际收益会随硬件、任务类型以及目标模型接受草稿 token 的比例而变化。

rss · HuggingFace Blog · 12月21日 18:12

**背景**: LFM3 是 Liquid AI 推出的开放权重小模型家族，面向端侧和边缘部署，覆盖文本、视觉、音频、全模态和决策模型。推测解码是一种加速 LLM 推理的技术：由较小的草稿模型一次猜测多个后续 token，再让目标模型并行验证，从而在保证输出质量的同时减少解码延迟。DFlash 是专为此类场景设计的轻量块扩散草稿模型，可在一次前向传播中生成多个草稿 token。DFlash2 则将这一思路用于 LFM3，并针对笔记本和手机芯片调整草稿树结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2602.06036">[2602.06036] DFlash: Block Diffusion for Flash Speculative ... DFlash: Block Diffusion for Flash Speculative Decoding - GitHub DFlash: Block Diffusion for Flash Speculative Decoding DFlash2 | SpecForge z-lab/Qwen3.8-27B-DFlash2 · Hugging Face DFlash2 Explained: How Qwen4-35B-A3B&#x27;s Draft Model Speeds Up ... LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices</a></li>
<li><a href="https://github.com/z-lab/dflash">DFlash: Block Diffusion for Flash Speculative Decoding - GitHub</a></li>
<li><a href="https://www.datacamp.com/tutorial/speculative-decoding">Speculative Decoding : A Guide With Implementation... | DataCamp</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#speculative decoding`, `#edge AI`, `#model optimization`, `#on-device ML`

---

<a id="item-10"></a>
## [NVIDIA 展示通过 Isaac Sim 与 Jetson Orin Nano 实现 Microduck 机器人的智能体控制](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck) ⭐️ 7.0/10

NVIDIA 在 Hugging Face 博客上发布了一篇技术实操文章，演示如何让 AI 智能体把自然语言提示转化为 Microduck 四足机器人的实际动作，其中 Isaac Sim 负责仿真，Jetson Orin Nano 负责边缘端部署。文章完整梳理了从提示到动作的整条链路，并将其定位为具身智能开发者可复现的参考工作流。 它提供了一套由厂商背书的落地方法，把大模型驱动的推理与机器人仿真、真实硬件连接起来，而这正是多数团队从聊天式智能体迈向具身智能体时最难跨越的环节。由于方案依托 NVIDIA 自家的仿真与边缘计算栈，它同时也是一份引导开发者采用 Isaac Sim、Isaac Lab 和 Jetson 硬件的路线图。 该流程依赖 Isaac Sim（基于 Omniverse 构建的开源机器人仿真框架）和 Isaac Lab——后者可并行运行上千个 GPU 仿真副本以训练强化学习策略，物理与合成深度感知由 Newton 负责。部署端指向 Jetson Orin Nano，其 Super 版本可提供最高 67 TOPS 的 AI 推理算力；不过另有报道指出部分 Microduck 整机实际搭载的是 Rockchip RK3566 及其板载 NPU，而非 NVIDIA 芯片，因此 Jetson 只是可选部署路径之一。

rss · HuggingFace Blog · 12月21日 17:08

**背景**: Microduck 是一款小型四足机器人，NVIDIA 将其作为机器人学习的教学与演示平台。Isaac Sim 是 NVIDIA 的开源仿真器，可在物理精确的虚拟环境中测试机器人并生成合成训练数据；Isaac Lab 则在此基础上提供大规模并行的控制策略训练能力。仿真到现实（sim-to-real）迁移指的是把仿真中训练好的策略部署到真实硬件上，而 Jetson Orin Nano 是机载的小型边缘计算机，负责在机器人本地运行由此得到的感知与控制模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/">Using AI Agents to Teach Robots Like Microduck to Walk in Simulation</a></li>
<li><a href="https://developer.nvidia.com/isaac/sim">Isaac Sim - Robotics Simulation and Synthetic... | NVIDIA Developer</a></li>
<li><a href="https://duckarmor.ai/blog/microduck-nvidia">Microduck and NVIDIA : what the GTC Berlin demo... | DuckArmor</a></li>

</ul>
</details>

**标签**: `#robotics`, `#agentic-ai`, `#isaac-sim`, `#jetson`, `#embodied-ai`

---

<a id="item-11"></a>
## [Unsloth v0.1.940-beta 发布：可调自动压缩与 Claude 桌面端接入](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) ⭐️ 6.0/10

Unsloth 发布了 v0.1.940-beta，在上下文计量条中新增可手动设置的“Auto-compact at”阈值，使聊天在工具调用、文件编辑或长推理链占满上下文窗口时能够平滑恢复。该版本还允许 Claude Desktop（设置 &gt; Agents，或运行 \`unsloth start claude --app\`）和 Claude CLI 连接本地已加载的模型，并新增对带视觉能力的 Muse Glimmer 1.5、NemoChonk 与 Inkling-2-Mini 的支持，以及 Mac 上的 MLX 音频功能。 能够在工具调用和文件编辑过程中持续生效的自动压缩，消除了本地模型长时间执行智能体任务时最常见的失败场景之一；而把本地模型接入 Claude Desktop 和 Claude CLI，则降低了把 Unsloth 当作本地推理后端的门槛。官方公布的在 8GB 和 16GB 显卡上的提速，也让 NemoChonk 这类大型 MoE 模型可以在消费级硬件而非数据中心加速卡上运行。 在配备 16GB NVIDIA 显卡和 64GB 及以上系统内存的 Windows 机器上，NemoChonk-Nano-95B-A7B 的回复速度约提升 2 倍且上下文增加 20%；在 8GB 显卡上，当 Inkling-2-Mini 的专家层能放进内存时回复速度最高提升 65%；Linux Strix Halo 平台则从 Vulkan 切换到 ROCm，提示处理速度最高提升 24%。Muse Glimmer 1.5 标称可在 17GB 内存下运行，在 RTX 5090 上达到 200-300 tok/s；此外，显式启动的 Claude 与 Codex worker 现在默认为只读，除非传入 \`--subagent-sandbox workspace-write\`。

github · danielhanchen · 12月21日 13:07

**背景**: Unsloth 是一个用于在本地硬件上微调与运行大语言模型的开源框架及桌面 UI，以用 Triton 内核把微调速度提升约 2 倍、同时大幅降低显存占用而闻名。自动压缩是模型上下文窗口被占满时触发的机制：它不会让请求直接失败，而是对较早的对话轮次做摘要或丢弃，使会话得以继续。本次更新新增的模型包括 Muse Glimmer 1.5——来自 Meta Superintelligence Labs 的 30B 稠密视觉语言模型，面向本地编码与智能体工作流；以及 NemoChonk，即 Mistral 5 Nano 预览版，是由 Mistral 与 NVIDIA 联合预训练的 95.2B 参数（激活 6.7B）MoE 模型。MLX 是苹果面向 Apple Silicon 的数组计算框架，Unsloth 借助它在 Mac 上原生运行模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/unsloth: Run and train LLMs and diffusion ... Unsloth v0.1.801 Update: Auto Compaction and LAN Remote ... Auto compaction (preview) + LAN Remote Access · unslothai ... Unsloth, what&#x27;s the catch? Seems too good to be true. - Reddit Unsloth v0.1.940-beta adds adjustable compaction and Claude ...</a></li>
<li><a href="https://openrouter.ai/meta/muse-glimmer-1.5">Muse Glimmer 1 . 5 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://unsloth.ai/docs/models/mistral-5-nemochonk">Mistral 5 Nano ( NemoChonk 95B) - How to... | Unsloth Documentation</a></li>

</ul>
</details>

**标签**: `#llm-inference`, `#fine-tuning`, `#open-source-release`, `#local-llm`, `#gpu-optimization`

---

<a id="item-12"></a>
## [葡萄牙最大银行遭网络攻击后关闭网站和应用](https://www.cgd.pt/) ⭐️ 6.0/10

葡萄牙最大的银行 Caixa Geral de Depósitos 在遭遇网络攻击后，将其网站和手机应用下线，相关情况由新闻条目和社区提供的报道链接披露。 一家具有系统重要性的国有大型银行长时间断网，可能影响客户访问账户和支付，并凸显关键金融基础设施遭网络攻击时对公众信心和支付体系韧性的连锁影响。 现有提交内容几乎没有披露攻击向量或归因等技术细节，社区讨论也未证实攻击来源；Caixa Geral de Depósitos 是葡萄牙最大银行，且作为欧洲央行直接监管的重要机构，其事件响应和业务连续性安排备受关注。

hackernews · pranshuchittora · 12月21日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=50997270)

**背景**: Caixa Geral de Depósitos（CGD）是成立于 1876 年的葡萄牙国有综合性银行，也是葡萄牙最大的金融集团，并自欧洲银行监管启动以来被列为重要机构，由欧洲央行直接监管。网络攻击归因是指把恶意网络活动归责于国家支持的组织、犯罪团伙或个人，这一过程往往在技术和政治上都很困难。支付体系韧性指支付系统在运营中断期间仍能安全运行并快速恢复的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Caixa_Geral_de_Dep%C3%B3sitos">Caixa Geral de Depósitos</a></li>
<li><a href="https://grokipedia.com/page/cyber_attribution">Cyber attribution</a></li>
<li><a href="https://globalriskalliance.com/market-infrastructure/">Payment system resilience | Global Risks Alliance</a></li>

</ul>
</details>

**社区讨论**: 评论者争论近期高调黑客攻击是否主要由国家支持的行为体实施，还是较小组织在技术、资金和政治上也力所能及，其中一人引用欧洲央行监事会成员的建议，称家庭应保留少量现金以备紧急情况。还有人担心，如果 Visa 或 Mastercard 等主要卡网络瘫痪，可能引发连锁风险。

**标签**: `#cybersecurity`, `#banking`, `#critical-infrastructure`, `#incident-response`, `#resilience`

---

<a id="item-13"></a>
## [谷歌为 Antigravity 编程智能体推出 Android 与 iOS 应用](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 6.0/10

谷歌为其 AI 编程智能体 Antigravity 发布了 Android 与 iOS 原生应用，使这款此前只能在浏览器或桌面端使用的工具有了移动客户端。此次上线是分阶段推送的，多个地区的用户反馈该应用尚未在 Google Play 上架，并且部分设备被提示为不兼容。 移动客户端让 Antigravity 从只能在电脑前使用的工具，变成了开发者离开工位时也能查看和干预的产品，这对需要人工监督的长时运行智能体任务尤为重要。这也让谷歌在与 Codex、Claude、Neon 等竞品的竞争中更趋对等，因为这些智能体早已可以在多种设备上访问。 此次推送并不均衡：Google Play 上的应用列表存在地区限制，有用户通过从 APKMirror 侧载 APK 后成功使用，也有用户反馈应用在运行 Android 17 的手机上被标记为不兼容。谷歌在其 FAQ 文档中说明了区域可用性规则，但并未给出统一的全球上线日期。

hackernews · xnx · 12月21日 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50994007)

**背景**: Antigravity 是谷歌以 Gemini 模型为核心打造的、以智能体为中心的编程工具，其设计目标是让 AI 智能体自主规划和执行多步骤开发任务，而不仅仅是补全代码行。在此之前，它主要通过桌面端或网页界面访问，因此这次移动应用的上线填补了一个竞品编程智能体早已覆盖的空缺。这类工具中的远程开发模式通常会把开发者的机器或代码经由厂商云端转发，这正是围绕它们的安全争论的来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://frnt.com/story/76874/autonomous-coding-agents-face-security-hurdles-as-researchers-uncover-backdoor-and-overreach-risks">Autonomous Coding Agents Face Security Hurdles as Researchers...</a></li>
<li><a href="https://www.ogunsecurity.com/post/the-ai-coding-security-crisis-how-a-malicious-extension-turned-developer-trust-into-a-backdoor">The AI Coding Security Crisis: How a Malicious Extension Turned...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的反应褒贬不一：一些开发者此前一直在用 PWA，对移动应用表示欢迎，并称赞 Gemini 的工作流编排能力；但也有人遇到地区限制或设备不兼容提示。一个反复出现的抱怨是 Antigravity 的自动批准模式不如 Codex 和 Claude 可靠，即使在低权限沙箱中也会要求人工确认工具调用；还有评论者提出了更广泛的担忧，认为远程开发模式实质上相当于一条从本地桌面通往厂商服务器的后门，而后者有可能被攻破。

**标签**: `#ai-coding-agents`, `#google`, `#mobile-apps`, `#developer-tools`, `#security`

---

<a id="item-14"></a>
## [星舰第 16 次飞行捕获助推器，准备捕获飞船](https://www.spacex.com/launches/starship-flight-16) ⭐️ 6.0/10

SpaceX 的星舰第 16 次飞行（Starship Flight 16）用发射塔的“筷子”机械臂成功捕获了 Super Heavy 助推器，并准备在发射后约 22.5 小时进行飞船捕获尝试。 在发射塔同时回收助推器和飞船是 SpaceX 实现完全可重复使用轨道发射系统的核心目标，若成功可显著降低发射成本并提高飞行频次。 时间窗口非常紧张：团队只有约 22 小时把助推器从“筷子”上移走并重置发射塔，等待飞船返回。飞船捕获还取决于飞船能否在再入后保持良好状态并精确飞回发射塔。

hackernews · runningmike · 12月21日 21:10 · [社区讨论](https://news.ycombinator.com/item?id=50997451)

**背景**: 星舰（Starship）是 SpaceX 正在开发的两级完全可重复使用发射系统，由 Super Heavy 助推器和 Starship 飞船组成。与使用着陆腿的火箭不同，Super Heavy 会飞回发射塔，由塔上被称为 Mechazilla 的两条“筷子”机械臂夹住回收。SpaceX 此前已多次成功捕获助推器，而回收飞船是让两级都能重复使用的关键一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/SpaceX_reusable_launch_system_development_program">SpaceX reusable launch system development program - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论整体以庆祝为主，认为助推器捕获很酷，并称发射和回收操作正变得“令人印象深刻地顺畅”。也有人提到 22 小时内移走助推器并重置发射塔的操作风险，另有评论把完全可重复使用设想为类似客机那样快速检查、加油并再次起飞。

**标签**: `#aerospace`, `#spacex`, `#reusability`, `#engineering-milestone`, `#hackernews`

---

<a id="item-15"></a>
## [Darktable 5.8 发布：新增 Wayland 色彩管理、HDR、Spektrafilm 与 MCP 服务器](https://www.darktable.org/2026/12/darktable-5.8.0-released/) ⭐️ 6.0/10

Darktable 5.8 正式发布，带来了 Wayland 色彩管理与 HDR 支持、全新的 Spektrafilm 胶片模拟模块，以及一个可让 AI 工具驱动该应用的 MCP 服务器。该版本恰好在圣诞假期前发布，随即在 Hacker News 上获得 256 分和 63 条评论。 Wayland 色彩管理与 HDR 支持让这款开源 RAW 编辑器在现代 Linux 桌面上终于能与商业软件平起平坐，而色彩管理与 HDR 管线长期以来正是 Linux 桌面的一大短板。MCP 服务器则表明桌面创意类应用开始向 AI 助手开放接口，这一模式很可能会在整个开源图形软件生态中扩散。 Spektrafilm 用于还原模拟胶片冲印到相纸上的成像风格，并作为独立的数据包发布在 darktable-org 仓库中；MCP 服务器则通过 Model Context Protocol 把 darktable 的能力暴露给 AI 客户端。需要注意的是，darktable 仍然假定每个安装只有一份本地数据库，并未内置多机协作或编辑冲突解决机制。

hackernews · xiaoyu2006 · 12月21日 14:25 · [社区讨论](https://news.ycombinator.com/item?id=50991037)

**背景**: Darktable 是一款免费开源的 RAW 照片非破坏性工作流软件，功能上对标 Adobe Lightroom，它把编辑操作以参数历史的形式存入本地 SQLite 数据库，而不改动原始图像文件。Wayland 是取代 X11 的现代 Linux 显示协议，多年来一直缺少色彩管理与 HDR 协议，导致 darktable 这类对色彩敏感的软件无法正确声明输出色彩配置或显示 HDR 内容，直到该协议被合并才得以改善。Spektrafilm 是由 darktable 社区开发的开放式胶片模拟模块，而 MCP（模型上下文协议）则是一种把 Claude、ChatGPT 等 AI 应用连接到外部工具和数据源的开源标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.darktable.org/usermanual/development/en/module-reference/processing-modules/spektrafilm/">darktable user manual - spektrafilm</a></li>
<li><a href="https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro">What is the Model Context Protocol (MCP)?</a></li>
<li><a href="https://www.phoronix.com/news/Wayland-CM-HDR-Merged">Wayland Color Management &amp; HDR Protocol Support ... - Phoronix</a></li>

</ul>
</details>

**社区讨论**: 评论者对 Wayland 色彩管理、HDR 和 Spektrafilm 反应热烈，一位长期用户称 MCP 服务器是不错的补充，并指出 darktable 如今在 Apple Silicon Mac 上运行良好。最尖锐的批评集中在协作能力上：参与者指出 darktable（和 Lightroom 一样）假定只有一份本地数据库且无法解决编辑冲突，因而阻碍了多机协作和新闻摄影团队的工作流。还有人表示因对 Adobe 失去信心而想从 Lightroom 迁移过来，并询问能否在两个软件之间迁移编辑堆栈。

**标签**: `#photography`, `#open-source`, `#image-processing`, `#linux`, `#software-release`

---

<a id="item-16"></a>
## [Datasette Files 插件为 Datasette 增加文件存储与管理能力](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent 日历第 21 天的文章中发布了 datasette-files，这是一个为 Datasette 增加文件存储与管理能力的插件。文件内容可以存放在 SQLite 的 BLOB 表中、本地文件系统上，或通过 datasette-files-s3 这类后端插件存入对象存储。 在此之前，Datasette 一直是纯粹处理表格数据的工具，若要附加图片、PDF 等二进制资源，只能额外搭建存储并手工建立链接。官方出品的文件插件填补了这一空白，让任何发布 Datasette 实例的人都能用统一的方式在数据行旁管理二进制文件，并且后端可插拔，既能零配置使用 BLOB，也能接入 S3。 文件既可以挂到已有数据行上，也可以在批量上传时自动为每个文件生成一行数据；用户还可以借助 Datasette Lite，通过锁定版本（datasette-files@37b8563）在浏览器中零安装试用该插件。S3 后端 datasette-files-s3 目前仍处于 0.1a0 早期 alpha 阶段，支持 bucket、region（默认 us-east-1）以及可选的键前缀等配置项。

rss · Simon Willison · 12月21日 20:27

**背景**: Datasette 是 Simon Willison 开发的开源工具，基于 SQLite 构建，可将各种形态的数据探索、分析并发布为交互式网站和 API，并通过庞大的插件生态进行扩展。Datasette Lite 是它的一个变体，借助 WebAssembly 和 Pyodide 在浏览器内运行完整的 Python 版 Datasette，因此新插件只需一个链接就能演示，无需任何服务器。将二进制文件存入 SQLite 的 BLOB 适合小文件和自包含数据库，而 S3 这类对象存储后端更适合体量较大的文件集合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>
<li><a href="https://lite.datasette.io/">Datasette</a></li>
<li><a href="https://github.com/datasette/datasette-files-s3">GitHub - datasette/ datasette - files - s 3 : datasette - files S 3 backend</a></li>

</ul>
</details>

**标签**: `#datasette`, `#sqlite`, `#plugins`, `#file-storage`, `#simon-willison`

---