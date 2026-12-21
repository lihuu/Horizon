---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 16 items, 10 important content pieces were selected

---

1. [Researcher found a live feed of strangers&\#x27; Gemini chat titles; Google fixed it in 70 days](#item-1) ⭐️ 8.0/10
2. [TypeScript 7.1&\#x27;s Content Mapper API could bring type-safe SQL and GraphQL](#item-2) ⭐️ 8.0/10
3. [GitHub tool for blocking Anthropic&\#x27;s crawler ignites HN debate](#item-3) ⭐️ 8.0/10
4. [HN community forecasts 2027: AI job displacement, splinternet, AI-fed courts](#item-4) ⭐️ 7.0/10
5. [A 17-year-old macOS bug makes compressed files appear empty](#item-5) ⭐️ 7.0/10
6. [Show HN: macOS browser replaces tabs with an infinite canvas of webpages](#item-6) ⭐️ 7.0/10
7. [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Renewed Hacker News Scrutiny](#item-7) ⭐️ 7.0/10
8. [Cloudflare challenges reportedly lock out Firefox, VPN and Tor privacy users](#item-8) ⭐️ 7.0/10
9. [40C3 Chaos Communication Congress Publishes Its 2026 Talk Schedule](#item-9) ⭐️ 6.0/10
10. [Simon Willison ships datasette-lite npm Web Component with embed configurator](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Researcher found a live feed of strangers&\#x27; Gemini chat titles; Google fixed it in 70 days](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

A security researcher published a writeup describing how he discovered a live, continuously updating feed that exposed other Gemini users&\#x27; chat conversation titles, with Google taking about 70 days to fully remediate the issue before paying a $31,337 bug bounty. Chat titles are metadata that often reveal highly sensitive topics such as health, legal or workplace matters, so a leak at scale on a consumer AI product used by hundreds of millions of people is a serious privacy problem. The case also puts a spotlight on how quickly large vendors respond to privacy-class bugs in AI assistants, not just classic remote-code-execution flaws. The exposure appears to have covered conversation titles rather than the full contents of the chats, and the writeup does not confirm whether Workspace or enterprise Gemini tenants hosted in customers&\#x27; own Cloud organizations were also affected. The roughly 70-day remediation window sits inside the traditional 90-day coordinated disclosure norm, but commenters argued that a live privacy leak should have been cut off far sooner.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**Background**: Gemini Apps lets users share a conversation by generating a public link, similar to sharing in a messaging app, and administrators can turn that sharing capability on or off for an organization. Anything built around that sharing feature handles conversation metadata such as titles and links, which is the kind of surface where a scope bug can leak data across accounts. Google has run its Vulnerability Reward Program since November 2010 and pays out escalating bounties for reported flaws, while coordinated disclosure policies across the industry commonly assume a 90-day window before a bug is made public.

<details><summary>References</summary>
<ul>
<li><a href="https://bughunters.google.com/about/rules/google-friends/google-and-alphabet-vulnerability-reward-program-vrp-rules">Google and Alphabet Vulnerability Reward Program ( VRP ) Rules...</a></li>
<li><a href="https://support.google.com/gemini/answer/13743730?hl=en&amp;co=GENIE.Platform=Desktop">Share your chats from Gemini Apps</a></li>
<li><a href="https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines">Updating our coordinated vulnerability disclosure policy timelines</a></li>

</ul>
</details>

**Discussion**: Commenters were stunned that a privacy leak took 70 days to fix, with several asking how Google&\#x27;s own review processes and internal AI tooling failed to catch such a broad data exposure. One reader worried the stream may have included corporate accounts running in customers&\#x27; own VPCs and Cloud organizations and said they would raise it with their Google account reps, while another argued the $31,337 payout is too small relative to the potential PR damage and should be scaled up while keeping the playful number.

**Tags**: `#security`, `#privacy`, `#Google Gemini`, `#vulnerability disclosure`, `#bug bounty`

---

<a id="item-2"></a>
## [TypeScript 7.1&\#x27;s Content Mapper API could bring type-safe SQL and GraphQL](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 8.0/10

Colin McDonnell, creator of Zod, published an essay arguing that the Content Mapper API shipping in TypeScript 7.1 is a major development because it gives tsc a first-party plugin system for typing non-TypeScript files such as SQL, GraphQL, CSS Modules, and Vue single-file components. Instead of relying on third-party language-service plugins, the compiler itself now understands these embedded languages and can produce a virtual TypeScript file from them. If content mappers catch on, inline SQL and GraphQL queries could be type-checked by tsc at build time, which would reduce the need for heavy ORMs and query builders whose types are only a promise about what the database actually accepts. It also strengthens TypeScript&\#x27;s position as a hub language that can absorb other DSLs, a point commenters linked to TypeScript&\#x27;s advantages as a verification loop in the AI-assisted coding era. The mechanism works by generating a virtual TypeScript file that tsc treats like any other source file, so diagnostics, hover, go-to-definition, and rename all function on the mapped content. To use one, the content mapper must be installed as a package and activated, and the documentation notes that a companion editor extension can customize language-server features beyond what the Content Mapper API itself allows; support for inferred projects and options schemas are part of the implementation surface.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**Background**: TypeScript has historically only understood .ts and .js files, so tooling for other languages embedded in a project — Vue components, CSS Modules, GraphQL documents — had to be bolted on through editor plugins that replicated type-checking outside the compiler. The Content Mapper API moves that capability into tsc itself, giving third-party authors a sanctioned way to describe how a non-TS file maps to TypeScript types. Separately, TypeScript ORMs such as Prisma and Drizzle generate types from a schema, but the compiler cannot verify that those types match the real database, which is the gap inline typed SQL aims to close.

<details><summary>References</summary>
<ul>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html">TypeScript: Documentation - Implementing content mappers</a></li>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>

</ul>
</details>

**Discussion**: Commenters compared the proposal to Manifold, a Java tool that already offers native type-safe inline SQL, GraphQL, JSON and XML, and predicted that typed SQL could make many ORMs unnecessary or at least far simpler. Several readers were enthusiastic about TypeScript becoming a likely &quot;winning language&quot; of the AI era thanks to its ecosystem and strict types as a verification loop, though others pushed back with skepticism about AI writing their code and with the argument, citing a Rich Hickey talk, that globally shared types are an anti-pattern when different contexts need different shapes.

**Tags**: `#TypeScript`, `#Type Safety`, `#SQL`, `#Developer Tools`, `#Programming Languages`

---

<a id="item-3"></a>
## [GitHub tool for blocking Anthropic&\#x27;s crawler ignites HN debate](https://github.com/LEXUGE/robotic) ⭐️ 8.0/10

A GitHub repository \(LEXUGE/robotic\) offering a way to block Anthropic&\#x27;s crawler traffic from websites hit the front page of Hacker News, drawing roughly 1,356 points and 575 comments. The repo was subsequently taken down after reaching the front page, a removal that commenters flagged as unexplained and intriguing. The thread crystallizes the growing tension between site owners who want to control whether their content trains AI models and businesses that fear being invisible to AI systems that increasingly mediate discovery. It also shows how ad-hoc defensive tooling — honeypots, fail2ban rules, robots.txt entries — is becoming a de facto layer of the web&\#x27;s relationship with AI crawlers. Anthropic actually operates multiple crawlers with distinct robots.txt user-agent tokens, so blocking only ClaudeBot may leave other Anthropic bots unaddressed; the documented approach is a robots.txt entry of \`User-agent: ClaudeBot\` plus \`Disallow: /\`. Commenters noted that robots.txt is advisory only, which is why some supplement it with honeypot links that are invisible to humans and fail2ban rules that ban clients hammering 404s.

hackernews · ashbreaker · Dec 20, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50976255)

**Background**: Web crawlers are automated programs that fetch pages at scale; search engines like Googlebot use them to build indexes that send visitors back to sites. AI crawlers such as Anthropic&\#x27;s ClaudeBot perform a murkier exchange, collecting text that may be used to train or ground models rather than to drive referral traffic. Because crawler operators are expected to honor robots.txt voluntarily but aren&\#x27;t forced to, site owners have turned to technical countermeasures: honeypot links that only a bot will follow, rate-limiting, and IP or user-agent blocking at the firewall or CDN level.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler">Does Anthropic crawl data from the web, and how can site owners...</a></li>
<li><a href="https://sitemapfixer.com/learn/claudebot-guide">ClaudeBot : Anthropic &#x27;s Three- Bot Crawling Framework Explained</a></li>
<li><a href="https://quanticdata.io/blog/honeypot-traps-web-scraping/">Honeypot Traps in Web Scraping, Tested | QuanticData</a></li>

</ul>
</details>

**Discussion**: Sentiment was sharply divided. Some developers shared practical defenses, such as invisible broken links paired with fail2ban rules that ban clients hitting too many 404s and permanently block repeat offenders, while the author of a related GPL tool called AI-drop pitched it as a way to block all misbehaving crawlers. Others pushed back on business grounds, arguing that only a tiny fraction of sites can afford to lose AI-referred traffic, and that companies cannot afford to be ignored by AI; several commenters also wondered why the original repo vanished right after hitting the front page.

**Tags**: `#AI crawlers`, `#web scraping`, `#robots.txt`, `#privacy`, `#HN discussion`

---

<a id="item-4"></a>
## [HN community forecasts 2027: AI job displacement, splinternet, AI-fed courts](https://news.ycombinator.com/item?id=50977627) ⭐️ 7.0/10

A new Ask HN thread titled &quot;What are your predictions for 2027?&quot; has drawn 331 points and roughly 778 comments, with users posting one falsifiable prediction per list item. Recurring themes include Big Tech software engineers being reassigned into model-training work, the internet fragmenting along national borders alongside real-identity verification, AI-driven court overload, and a shift from &quot;prevent breaches&quot; to &quot;assume breach&quot; security. Although this is a discussion thread rather than a news event, it aggregates the forward-looking consensus of a technically sophisticated practitioner community, making it a useful leading indicator for hiring trends, AI policy debates, and security spending. Because the same thread has been run annually, its predictions are checkable after the fact, which gives it more analytical weight than typical speculation. Predictions are deliberately concrete and one-per-item — for example, claims that P vs. NP will be solved \(with a hope that P \!= NP\), that AI becomes superhuman at mathematics and explains it well to humans, or that cryptographic primitives get proven secure. The post also links the equivalent thread for each prior year back to 2010, with 2013 and 2017 marked as missing, so readers can audit the community&\#x27;s track record.

hackernews · csomar · Dec 20, 15:06

**Background**: Ask HN is Hacker News&\#x27; format for open-ended community questions, and the year-ahead prediction thread has become an annual ritual there. A few recurring concepts need context: the &quot;splinternet&quot; describes the open global internet splintering into nationally or regionally bounded networks driven by politics, nationalism, commerce and regulation. RLHF \(reinforcement learning from human feedback\) is the practice of training models on human-labeled preference data, which is the kind of work commenters say engineers are being reassigned to, and &quot;assume breach&quot; is a security posture that presumes attackers are already inside the network instead of relying only on prevention.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Splinternet">Splinternet - Wikipedia</a></li>
<li><a href="https://www.internetsociety.org/blog/2022/03/what-is-the-splinternet-and-why-you-should-be-paying-attention/">What Is a Splinternet? - Internet Society</a></li>
<li><a href="https://www.ibm.com/think/news/entry-level-roles-get-reset-ai">The bottom rung returns as AI reshapes entry-level jobs - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agree that AI will compress entry-level and Big Tech engineering roles, with one \(burger\_mown\) describing engineers converted into an &quot;industrialized assembly line&quot; of thousands producing example apps as RLHF training data. Others foresee deeper internet balkanization paired with real-identity verification as people try to avoid AI fakes, AI giving everyone a &quot;somewhat competent lawyer&quot; and thereby overloading the courts, and a faster pace of solved maths and physics problems — with the caveat that solutions to the resulting legal and hiring problems will not arrive in 2027.

**Tags**: `#predictions`, `#AI/ML trends`, `#tech industry`, `#employment`, `#internet policy`

---

<a id="item-5"></a>
## [A 17-year-old macOS bug makes compressed files appear empty](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A post on blog.yossarian.net documents a 17-year-old bug in which macOS&\#x27;s install\(1\) command, run with the -C \(copy-only-if-changed\) flag, can leave pre-existing HFS-compressed files looking empty even though their data is intact. More generally, the write-up shows that copying or clearing file flags through chflags\(2\) and fchflags\(2\) can silently strip the transparent-compression flag from a file without decompressing it. The bug affects anyone whose build scripts, packaging tools, or installers use install -C or manipulate BSD file flags on files that may be HFS-compressed, potentially producing mysteriously zero-length binaries or data files. It also illustrates how resource-fork-era design decisions from HFS+ survived Apple&\#x27;s move to APFS, so legacy semantics can still leak through modern POSIX APIs. The failure mode hinges on the filesystem&\#x27;s handling of the compressed flag: when the flag is cleared without an actual decompression pass, the file&\#x27;s payload remains stored in compressed form but is no longer read back, so stat reports a normal-looking size while reads return nothing. The report notes that this is not confined to install\(1\) but is reachable through any code path that sets or copies file flags, and that it dates back roughly 17 years, predating the APFS transition.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**Background**: HFS+ gained transparent, file-system-level compression in the Snow Leopard era: files are compressed in place and marked with a flag, and the filesystem decompresses them on read so applications never notice. Because HFS+ stored such extra data in resource forks \(a classic Mac OS concept for auxiliary data alongside a file&\#x27;s data fork\), compression metadata is entangled with that legacy mechanism, and APFS still supports resource forks for compatibility. install\(1\) is a standard BSD utility for copying files into place with specific ownership and permissions, and its -C option skips the copy when the destination already matches the source.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug - blog.yossarian.net</a></li>
<li><a href="https://en.wikipedia.org/wiki/Resource_fork">Resource fork - Wikipedia</a></li>
<li><a href="https://developer.apple.com/documentation/system/fileflags/compressed">compressed | Apple Developer Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters largely argue the fault lies not with install\(1\) but with the filesystem, which permits clearing the compressed flag without decompressing the file or refusing the operation outright. Others lament that Apple carried the resource-fork-style HFS compression scheme intact into APFS instead of making it fully transparent, one reader recalls reporting similar HFS compression bugs years ago only to be told by Apple that it was working as intended, and another expresses surprise that data and resource forks still exist at all.

**Tags**: `#macOS`, `#filesystems`, `#HFS/APFS`, `#compression`, `#software bugs`

---

<a id="item-6"></a>
## [Show HN: macOS browser replaces tabs with an infinite canvas of webpages](https://news.ycombinator.com/item?id=50975131) ⭐️ 7.0/10

A solo developer named John released Canvas Browser, an experimental free macOS app where webpages are opened as movable, resizable nodes on an infinite canvas instead of as tabs; Option+clicking a link spawns a new page next to its source, and pressing SPACE switches to a normal &quot;Focus mode&quot;. The project is still very early and currently runs only on macOS 15+ with Apple silicon, with multi-platform support named as the top priority. It is a concrete attempt to solve a problem flat tab strips handle badly: remembering why a page was opened during long research sessions, which is why the creator says the goal is not fewer tabs but preserved context. The strong 178-comment Show HN discussion shows real appetite for rethinking tab management, even if the leading alternatives proposed were browser extensions and nested tabs rather than a full canvas browser. The macOS app is written in Swift, the canvas engine is implemented in Rust, and Chromium handles web rendering, so it inherits Chrome&\#x27;s rendering behavior while the spatial layout is custom-built. The developer is candid that this UX may not suit everyone and positions it mainly for deep research rather than everyday browsing.

hackernews · johndamaia · Dec 20, 09:50

**Background**: An &quot;infinite canvas&quot; is a UI pattern, popularized by whiteboard tools like Miro and figma-style design apps, where content lives on an unbounded pannable and zoomable surface rather than inside a fixed window layout. Mainstream browsers organize pages as a flat, linear list of tabs, which is simple but loses the relationships between pages when a session grows large. Canvas Browser borrows the canvas metaphor and combines it with an embedded Chromium renderer to make each webpage a node on that surface; alternative approaches to the same problem include hierarchical tab trees and nested tabs that show which page spawned which.

<details><summary>References</summary>
<ul>
<li><a href="https://miro.com/online-canvas-for-design/">FREE Infinite Canvas Online | Miro</a></li>
<li><a href="https://blink.new/p/tab-canvas-browser-8l19ots3">TabCanvas Browser — Visual Browser Built with AI | Blink</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but questioned the core premise: one noted that Tree Style Tabs already satisfies this need inside Firefox while still supporting ordinary browsing, and another argued you rarely realize you are in a rabbit hole until you are already in one, so a toggle or automatic nested-tab trail would be better than a separate mode. Others pointed to prior art such as Archive.org&\#x27;s decentralized, open-source Tapestries by Bob Stein, shared a similar open-sourced infinite-canvas UI for forking LLM chats, and suggested shipping it as a local server so any existing browser could use it.

**Tags**: `#browser-ux`, `#infinite-canvas`, `#tab-management`, `#show-hn`, `#productivity-tools`

---

<a id="item-7"></a>
## [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Renewed Hacker News Scrutiny](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek&\#x27;s open-source Fire-Flyer File System \(3FS\), a high-performance distributed filesystem built for AI training and inference workloads, resurfaced on Hacker News with 233 points and 48 comments. Commenters noted that the project was discussed roughly two years earlier and questioned why the repository&\#x27;s commit history appears to have been cleared. 3FS shows how a leading AI lab designs storage around the specific bottlenecks of model training, and its DeepSeek provenance keeps drawing attention to open-source infrastructure from Chinese AI companies. For teams building or buying distributed storage for GPU clusters, it offers a concrete reference architecture built on commodity SSDs and RDMA rather than proprietary parallel filesystems. DeepSeek reports 6.6 TiB/s of aggregated read throughput and relies on FoundationDB extensively for distributed metadata storage, pairing it with SSD-backed storage nodes and an RDMA network. Critics in the thread argue that raw numbers look modest relative to the theoretical aggregate bandwidth of the underlying hardware, and that emulating legacy single-server filesystem APIs at this scale may cap throughput compared with blob-style APIs.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**Background**: A distributed filesystem lets many machines read and write a shared pool of storage as if it were local, which is essential when thousands of GPUs need to load training data and write checkpoints simultaneously. Traditional parallel filesystems such as IBM&\#x27;s GPFS are powerful but complex and expensive to operate, which is why hyperscalers and AI labs increasingly build their own. FoundationDB is an open-source distributed transactional key-value store known for strong consistency; it is commonly used as a metadata layer in large storage systems, including at Snowflake. 3FS \(&quot;Fire-Flyer&quot;\) is DeepSeek&\#x27;s take on this problem, built to exploit modern NVMe SSDs and RDMA networking for AI workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/ 3 FS : A high-performance distributed file ...</a></li>
<li><a href="https://www.foundationdb.org/files/fdb-paper.pdf">FoundationDB: A Distributed Unbundled Transactional Key Value ...</a></li>
<li><a href="https://blog.wegenz.in/posts/deepseek-3fs-fire-flyer-file-system-rdma-storage">DeepSeek Open-Sources 3 FS Distributed File ... — Wegenz Blog</a></li>

</ul>
</details>

**Discussion**: Sentiment is interested but skeptical: one commenter pointed out the project was published about two years ago and linked the earlier discussion while wondering why the commit history was reset, another doubted the throughput relative to the theoretical limits of the underlying storage, and one argued that legacy single-server filesystem semantics are the wrong abstraction at this scale. Others appreciated the architecture, with one commenter highlighting the extensive use of FoundationDB, though at least one reply read largely as promotion for the author&\#x27;s own S3-based filesystem.

**Tags**: `#distributed systems`, `#filesystem`, `#DeepSeek`, `#FoundationDB`, `#open source`

---

<a id="item-8"></a>
## [Cloudflare challenges reportedly lock out Firefox, VPN and Tor privacy users](https://lemmy.ml/pictrs/image/62b066e7-d3b4-43c0-b8a2-b4b4f6d5fe2f.jpeg) ⭐️ 7.0/10

A Hacker News thread \(roughly 644 points and 328 comments\) has drawn attention to reports that Cloudflare&\#x27;s anti-bot challenges are blocking privacy-conscious users, including people running a stock Firefox with private browsing and uBlock Origin enabled, as well as VPN and Tor users. Commenters describe being completely locked out of sites behind Cloudflare, with several noting the same setup works fine on Chromium-based browsers. Because Cloudflare fronts a very large share of the public web, false positives in its bot detection do not just inconvenience a few users — they can effectively cut privacy-conscious people off from a substantial portion of the internet. The episode also fuels broader concerns about how much gatekeeping power a single infrastructure provider holds over who gets to read the web. The reports are largely anecdotal and no official Cloudflare statement or fix is noted, and commenters point out that aggressive anti-fingerprinting tweaks can make a browser look more bot-like rather than less identifiable. Cloudflare&\#x27;s managed challenges combine JavaScript interrogation, TLS fingerprinting \(such as JA3/JA4\) and Turnstile or CAPTCHA checks, so browser settings that normalize or spoof client characteristics are exactly the signals such systems flag.

hackernews · ferfumarma · Dec 20, 11:13 · [Discussion](https://news.ycombinator.com/item?id=50975635)

**Background**: Browser fingerprinting is a technique that identifies a visitor from a combination of device and configuration details — screen size, installed fonts, canvas rendering, TLS handshake characteristics — rather than cookies, so clearing cookies does not help. Cloudflare operates a global CDN and reverse proxy that also offers bot management, meaning a huge number of sites delegate the decision of &quot;human or bot?&quot; to it. Tor Browser deliberately makes every user look identical to resist fingerprinting, and VPNs route many users through shared IP addresses; both patterns resemble automated traffic to detection systems. Privacy-focused browsers such as Firefox ship their own anti-fingerprinting protections, but as commenters note, defenses generally have to come from the browser vendor rather than from user-side hardening.

<details><summary>References</summary>
<ul>
<li><a href="https://forum.torproject.org/t/cloudflare-seems-to-start-blocking-tor-anti-fingerprinting-violently/21572">Cloudflare seems to start blocking Tor anti-fingerprinting ...</a></li>
<li><a href="https://www.firefox.com/en-US/features/block-fingerprinting/">Browser Fingerprinting Protection | Firefox — Firefox.com</a></li>
<li><a href="https://orthogonal.info/browser-fingerprinting-defenses-2026/">Browser Fingerprinting Defenses in 2026: Options and Limits</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly negative toward Cloudflare, though not unanimous: one commenter says Tor Browser has worked fine with Cloudflare for years and blames non-default configurations for looking like a bot, arguing only the browser maker can deliver effective anti-fingerprinting. Others counter that a plain Firefox with private browsing and uBlock Origin is enough to get blocked while the same setup on Chromium passes, and one user says they are cancelling a family Kagi subscription over repeated challenges; a separate thread of discussion muses about building a new internet protocol to escape such gatekeepers.

**Tags**: `#Cloudflare`, `#browser fingerprinting`, `#web privacy`, `#VPN/Tor`, `#anti-bot systems`

---

<a id="item-9"></a>
## [40C3 Chaos Communication Congress Publishes Its 2026 Talk Schedule](https://fahrplan.events.ccc.de/congress/2026/fahrplan/) ⭐️ 6.0/10

The Fahrplan \(schedule\) for the 40th Chaos Communication Congress \(40C3\) is now online, listing the lectures, workshops and assemblies planned across the four-day event. Community members are already singling out talks such as Filip Pizlo&\#x27;s &quot;How Fil-C Makes C Memory Safe&quot; on Day 1 and Krzysztof Zając&\#x27;s session on semi-automatic malicious domain detection on Day 2. As Europe&\#x27;s largest hacker conference, the Congress schedule works as a rough map of what the security and digital-rights community considers urgent for the coming year, and it gives projects like Fil-C a stage in front of a highly technical audience. For anyone outside Europe or without a ticket, the published schedule is also the index to the recordings and slides that circulate afterwards. The item itself is only an event schedule, not a technical release, and it publishes no abstracts or papers — the value lies in the talk list and in the formats the Fahrplan is offered in \(per-day PDFs, iCalendar/xCal, XML and JSON, as in previous years\). Attendance is separate from the schedule: commenters report that tickets sold out within seconds across all three presale rounds, so most readers will experience 40C3 through streams and recordings.

hackernews · qwertox · Dec 20, 10:20 · [Discussion](https://news.ycombinator.com/item?id=50975293)

**Background**: The Chaos Computer Club \(CCC\) is Europe&\#x27;s largest association of hackers, founded in 1981 and counting roughly 7,700 registered members; it campaigns for transparency, freedom of information and universal access to computing infrastructure. Its annual Chaos Communication Congress is a four-day conference held between Christmas and New Year, covering security, cryptography, privacy and online freedom of speech. The Fahrplan is the conference&\#x27;s public schedule system, and 40C3 is the 40th edition of the congress. Fil-C, one of the highlighted talks, is Filip Pizlo&\#x27;s project for making C and C++ memory-safe by tracking pointer capabilities in a custom compiler and runtime.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club_%28CCC%29">Chaos Computer Club (CCC)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://www.ccc.de/">CCC | Startseite | Chaos Computer Club</a></li>

</ul>
</details>

**Discussion**: Sentiment is overwhelmingly positive and practical: one commenter calls it &quot;best computing event of the year&quot; and another says they look forward to it every year, while the main complaint is ticketing — a long-time attendee says they were ready for all three presales and still never got close to a ticket. The rest of the thread is recommendation-oriented, with readers trading picks for must-see talks and pointing to the official events.ccc.de page for further details.

**Tags**: `#CCC`, `#conference`, `#security`, `#hacker culture`, `#schedule`

---

<a id="item-10"></a>
## [Simon Willison ships datasette-lite npm Web Component with embed configurator](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/) ⭐️ 6.0/10

Simon Willison released a new \`datasette-lite\` npm package that packages Datasette Lite — Datasette running entirely in the browser via Pyodide and WebAssembly — as a reusable Web Component installable via npm or loadable from a CDN. He also published a configuration tool at lite.datasette.io/npm/ that provides a UI for setting up the component and generates copy-paste HTML for embedding it from UNPKG with your own data. Until now, self-hosting Datasette Lite on your own site was an undocumented and convoluted process, so this packaging removes the main friction for anyone wanting to embed interactive data exploration. It lets developers drop serverless, client-side SQLite browsing into static sites, documentation, or blog posts with a single HTML snippet, extending Datasette&\#x27;s publishing story to zero-infrastructure embeds. The component can be installed through npm or loaded directly from a CDN such as UNPKG, and the configurator outputs the embed markup for you. Because everything runs client-side, the page must first download the Pyodide/Python WebAssembly runtime, so initial load is heavier and slower to start than a hosted Datasette instance, though it retains Datasette functionality such as table browsing, facets, custom SQL queries, and CSV/JSON export.

rss · Simon Willison · Dec 20, 22:50

**Background**: Datasette is an open source Python tool for exploring and publishing data stored in SQLite databases, and it normally runs as a server-side application. Datasette Lite is a variant built on Pyodide, a port of CPython to WebAssembly that lets Python code and packages run inside the browser, so Datasette itself can execute entirely on the visitor&\#x27;s machine with no backend at all. Web Components are a set of browser standards for defining reusable custom HTML elements whose functionality is encapsulated away from the rest of the page, which makes them usable in any framework or plain HTML site. This release combines the two: Datasette Lite wrapped as a standard custom element that any page can drop in.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2022/May/4/datasette-lite/">Datasette Lite : a server-side Python web application running in...</a></li>
<li><a href="https://pyodide.org/en/stable/index.html">Pyodide — Version 314.0.8</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_components">Web Components - Web APIs | MDN</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#web-components`, `#webassembly`, `#pyodide`, `#sqlite`

---