# MUSK.md — Elon Musk 专题

这是「Elon Musk 专题」的执行说明，一次写一篇。**结构、流程、版式照抄 `NAVAL.md`**（六节：他的主张 / 这些主张怎么咬合 / 边界 / 越界 / 十条要点 / 出处；篇幅、引语、index、发布的规矩都一样），下面只写不一样的地方。`CLAUDE.md` 第 3、5（尤其 5.1）、6 节同样适用；冲突时听本文件的。

## 这个专题要做什么

Musk 同时经营 SpaceX、Tesla、xAI/X、Neuralink、The Boring Company，是被报道最多的在世企业家。关于他的材料多得是，但大半是转述、二手评论和截图；他自己的想法散在几十场长访谈、工厂巡游、TED 对谈和几份 Tesla 宏图计划里。

BigCat 想**系统地读他**：按主题把他亲口说过的东西理成体系。读完一篇，读者应该能说清：他在这个主题上的核心主张是什么、他用什么经历和数字撑、这些主张彼此怎么咬合、哪些已经被兑现、哪些一再延期、哪些只是一个首富的世界观。

**这不是传记，不是粉丝向的「马斯克语录」，也不是批判稿。** 他身上争议极大（政治、管理方式、对外承诺），**不站队**：可以被数据检验的就拿数据对，观点就标为观点，不加缓冲垫也不拆台。

## 和 NAVAL.md 不一样的地方

- **素材**（私有仓 `../podcast-transcripts/`）：
  - **访谈转写**（YouTube ASR，轮次不带名字）：`transcripts/elon-*.txt`，即 Joe Rogan #1470（2020）/ #2223（2024）/ #2404（2025）、TED 2017、TED 超级工厂对谈（2022）、Starbase 巡游上下两集（Everyday Astronaut，2021）、Starfactory 巡游（Everyday Astronaut）、Nikhil Kamath（People by WTF，2025）、All-In Summit 2024、Peter Diamandis #220（2026-01）、Ron Baron 投资大会（2022）；外加 `TOPICS.md` 里收录的单期：`elon-musk-spacex-mars-tesla-autopilot`（Lex #252，2021）、`elon-musk-war-ai-aliens-politics`（Lex #400，2023）、`elon-musk-months-cheapest-place-put`（Dwarkesh，2026-02），以及 **2026-12-14 新增的五场 2026 下半年新访谈**：`elon-economist-2026`（The Economist，2026-07）、`elon-ron-baron-2026`（Baron Investment Conference，2026-11）、`elon-dealbook-2026`（NYT DealBook Summit，2026-11）、`elon-god-coded-2026`（God Coded / Tablet，2026-12）、`elon-tim-pool-2026`（Tim Pool Show，2026-12）。头部有 upload_date，年份以它为准。
  - **文字**：`elon/*.md`，Tesla 宏图计划第一部（2006，Musk 署名博客）、第二部（2016，同上）、第三部（2023，Tesla 公司白皮书，**不是他本人署名**，引用时写「Tesla 的白皮书」）、第四部（`2025-09-01-master-plan-4.md`，Tesla 发布）。
  - Lex / Dwarkesh 那三期将来会有单期精读页（由主引擎按 `TOPICS.md` 写）。本专题可以用它们的转写，但**不复述成单期摘要**；那三页若已存在（`ls elon-musk-*-pod*.html`），在正文里链接过去。
- **说话人**：Rogan、Lex、Dwarkesh 都会长篇插话；All-In、Diamandis 是多人。**只把 Musk 本人说的算在他头上**，拿不准就转述。
- **数字和时间表是他的核心体裁。** 他几乎每场访谈都给数字（成本、产量、年份）。引用时写明**说的日期**，「边界」优先拿他的数字和时间表去对后来的公开数据（财报、FAA/SpaceX 发布记录、交付量）。预测不判「对错」，判「到期了没有、兑现了多少」。
- **巡游视频**（Starbase / Starfactory）是现场讲解，ASR 噪音大、指代多（「这个」「那边」），引语要格外小心，宁可转述。
- 页面 kicker 写「Elon Musk 专题 · 第 N 篇」，英文「Elon Musk Series · No. N」。文件名 `{slug}-topic{N}.html`，N 是全站 topic 序号（和其他专题共用）。
- index 分区 `data-show="Elon Musk 专题"`，在 Naval 专题之后。

## 主题清单（按顺序写）

1. **elon-who · 读他之前：四个折扣**
   不是传记。按四个折扣组织，经历只当证据：
   - **时代**：PayPal 之后正赶上零利率、电动车补贴、NASA 商业轨道服务合同；2020 年代又赶上 AI 资本潮。哪些成功依赖那个窗口？
   - **位置**：首富、五家公司的 CEO，说一句话就是市场信号，也就是融资手段。从那把椅子说出的话，哪些是判断、哪些是动员？
   - **体裁**：即兴长访谈和推文，时间表一贯偏乐观（他自己也开过「Elon time」的玩笑，要在素材里找到原话才能引）。
   - **动机**：股价、融资、监管、政治立场。读他时要分清工程判断和利益表态。
2. **elon-first-principles · 第一性原理与「五步算法」**
   起点：Starbase 巡游里的五步（质疑需求 → 删 → 简化 → 加速 → 自动化，以素材原话为准）、电池成本从原材料算起、「最好的零件是没有零件」。看这套方法在他那里是怎么用的，也看它的代价（删多了要加回来）。
3. **elon-manufacturing · 工厂才是产品：制造、成本与迭代速度**
   起点：「造机器的机器」、Starfactory 巡游、Gigafactory、Model 3 的「生产地狱」、一体压铸、Starship 的不锈钢。看他为什么认为原型容易、量产难一百倍。
4. **elon-mars · 多行星物种：SpaceX、Starship 与火星**
   起点：为什么是火星、完全可复用、每吨入轨成本、Starlink 作为现金牛、火星城市的时间表。这一篇的「边界」最适合拿他历年给过的火星时间表对照实际进度。
5. **elon-tesla-plans · 四份宏图计划：从跑车到能源到机器人**
   起点：`elon/` 里的三份宏图计划原文 + 访谈里讲 FSD、Robotaxi、Optimus 的段落。按时间排开，看计划怎么一份接一份地重写「Tesla 是什么公司」，哪些步骤兑现了、哪些悄悄改了。
6. **elon-ai · AI：从「召唤恶魔」到 xAI 与太空算力**
   起点：他和 OpenAI 的来历（只写他自己的说法，并说明那是一方之词）、对 AI 风险的说法、Grok/xAI、Dwarkesh 那期「太空才是最便宜的算力地点」。看他对 AI 的担忧和他自己全速造 AI 之间怎么自洽。
7. **elon-work · 工作、风险与痛苦：他怎么讲自己**
   起点：每周工作时长、2008 年 Tesla 与 SpaceX 同时濒临破产、「把公司当孩子」、他谈童年和阿斯伯格（他在 SNL 上自己说过，只引素材里的原话）、「扩展意识之光」作为人生意义。这一篇最容易写成鸡汤或八卦，两头都避开，只讲他自己的叙事和这套叙事的边界。
8. **elon-x-politics · X、言论与政治：2022 年之后的他**
   起点：收购 Twitter 的理由、「言论自由绝对主义」、DOGE、他对美国政治的说法（Rogan #2223 / #2404、Nikhil Kamath、Lex #400）。**最严格地不站队**：只陈述他说了什么、他给的理由、能被数据检验的部分（X 的用户和收入数据、DOGE 公布的数字与独立核算）。`TOPICS.md` 里 Ezra Klein × Kara Swisher 那期是外部视角，可以在边界里当一个对照，写明是批评者的看法。
9. **elon-predictions · 预测记录：说过的时间表与后来**
   把前八篇里散落的预测集中起来：全自动驾驶、火星、Optimus、AGI 时间表、Hyperloop。每条写**说的日期、原话（短引）、到今天（写明日期）的进展**。不嘲讽也不辩护：讨论他自己怎么解释延期，以及「过度承诺」在他那里是不是一种有意的管理工具。这一篇可以配一张时间线 SVG。
