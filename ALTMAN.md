# ALTMAN.md — Sam Altman 专题

这是「Sam Altman 专题」的执行说明，一次写一篇。**结构、流程、版式照抄 `NAVAL.md`**（六节：他的主张 / 这些主张怎么咬合 / 边界 / 越界 / 十条要点 / 出处；篇幅、引语、index、发布的规矩都一样），下面只写不一样的地方。`CLAUDE.md` 第 3、5（尤其 5.1）、6 节同样适用；冲突时听本文件的。

## 这个专题要做什么

Sam Altman 曾是 Y Combinator 总裁、硅谷最具影响力的创业导师之一，2019 年起担任 OpenAI CEO，一手把原本的非营利研究实验室推成生成式 AI 时代的中心（ChatGPT、GPT-4/5、Sora、千亿美元级算力基建）。他与 Dario Amodei 构成 AI 时代最鲜明的镜像对照：一边是安全限速与企业纵深，一边是产品闪电战、资本杠杆与「迭代部署（iterative deployment）」。

BigCat 想**系统地读他**：把他 YC 时代以来的十年博客、多场长访谈和 OpenAI 的关键历史节点（2023 董事会风波、非营利转制、与 Musk / Anthropic 的路线分裂、2026 年转向呼吁共享安全红线）并排对照。读完一篇，读者应该能说清：他在这个主题上的核心主张是什么、这些主张十年间怎么演变、哪些是硅谷复利逻辑的延续、哪些是面对资本与公众时的策略性表态。

**这不是硅谷造神文，也不是八卦起底。** 他身上争议极大（治理风波、前后表态漂移、资本叙事），**严格不站队**：把不同年份他说过的原话并排摆出来，能用公开财报/治理文件/时间线核查的就拿证据对，观点就标为观点。

## 和 NAVAL.md 不一样的地方

- **素材**（私有仓 `../podcast-transcripts/`）：
  - **文字（十年博客与公开信）**：`altman/*.md`，共 15 篇（2026-12-14 抓取）：
    - YC 与创业时代：`2015-04-29-days-are-long-decades-short.md`、`2019-01-24-how-to-be-successful.md`、`blog-what-i-wish-someone-had-told-me.md`
    - AI 宏观与社会契约：`2021-03-16-moores-law-for-everything.md`、`2023-02-24-planning-for-agi-and-beyond.md`、`2024-09-23-the-intelligence-age.md`、`2025-01-05-reflections.md`、`2025-02-09-three-observations.md`、`2025-06-10-the-gentle-singularity.md`、`blog-abundant-intelligence.md`
    - 组织、产品与个人事件：`blog-gpt-4o.md`、`blog-sora-update-number-1.md`、`blog-sora-2.md`、`blog-jakub-and-szymon.md`、`blog-2279512.md`
  - **访谈转写**（YouTube ASR，轮次不带名字）：`transcripts/altman-*.txt`，共 7 份：
    - `altman-lex-367.txt`（Lex Fridman #367，2023-03，GPT-4 发布之际）
    - `altman-hard-fork.txt`（Hard Fork #58，2023-11，**被董事会解雇前两天录制的访谈**）
    - `altman-lex-419.txt`（Lex Fridman #419，2024-03，董事会风波后谈 Sora、Musk、Ilya 与权力）
    - `altman-theo-von-2025.txt`（This Past Weekend #599，2025-07）
    - `altman-cleo-abram.txt`（Cleo Abram 专访，2025-08，GPT-5 发布之际）
    - `altman-yc-garry-tan.txt`（Y Combinator 对谈，2026-07）
    - `altman-dealbook.txt`（NYT DealBook Summit，2026-11，与 Greg Brockman 同场，**分清两人发言**）
  - 外加 `TOPICS.md` 里收录的两期单期：`transcripts/sam-altman-trust-persuasion-future-intelligence.txt`（Conversations with Tyler，2025-11，已写成 pod42，正文里链接过去）和 `transcripts/sam-altman-a16z-singularity-2026.txt`（The a16z Show，2026-12）。
- **引语**：博客挂公开 URL；访谈挂 YouTube 时间戳链接。
- **公关感与立场漂移是必写维度**：Altman 极擅长用温和、低防御性的语言推销极度激进的目标。读他必须**跨年份比对**：2015 年、2021 年、2023 年和 2026 年对同一件事（开源、非营利、安全监管、奇点速度）的说法差异本身就是最好的素材。
- 页面 kicker 写「Sam Altman 专题 · 第 N 篇」，英文「Sam Altman Series · No. N」。文件名 `{slug}-topic{N}.html`，N 是全站 topic 序号。
- index 分区 `data-show="Sam Altman 专题"`，在 Andrej Karpathy 专题之后。

## 主题清单（按顺序写）

1. **altman-who · 读他之前：四个折扣**
   不是传记。按四个折扣组织：
   - **出身**：YC 总裁出身，不是一线算法研究员，而是全硅谷最懂「筛选创业者、调动资本、构建叙事」的组织者。
   - **位置**：一家从非营利研究机构膨胀成全球最受瞩目消费级/算力巨头的 CEO。他每一句话同时面向用户、投资人、研究员、监管者和竞争对手。
   - **体裁**：极短、极平实的格言体博客（常只有一千词）+ 极具亲和力的长访谈。句子听起来轻描淡写，背后的动作却常是千亿美元级。
   - **动机**：筹集史无前例的算力资本、留住顶级研究员、维持消费级分发优势、在政治与舆论夹缝中保住增长空间。
2. **altman-compounding · 复利机器：YC 时代的成功学与赌注哲学**
   起点：`2015-04-29-days-are-long-decades-short.md`、`2019-01-24-how-to-be-successful.md`、`altman-yc-garry-tan.txt`、`blog-what-i-wish-someone-had-told-me.md`。他总结的「自我复利、极度自信、敢做难事（难事反而更好招人）」这套硅谷创业心法，后来怎样被原封不动地搬去经营 OpenAI。
3. **altman-iterative-deployment · 迭代部署：为什么他赌「边上线边对齐」**
   起点：`2023-02-24-planning-for-agi-and-beyond.md`、`altman-lex-367.txt`、`altman-cleo-abram.txt`、`blog-gpt-4o.md`。对比「闭门造出完美 AGI 再发布」与「让社会提前接触不完美的模型、共同演化」，拆解 OpenAI 最核心的方法论，以及它在真实世界里带来的意外后果（心理依赖、说服力、版权与社会反弹）。
4. **altman-abundance · 一切的摩尔定律：算力、能源与「温和的奇点」**
   起点：`2021-03-16-moores-law-for-everything.md`、`2024-09-23-the-intelligence-age.md`、`2025-02-09-three-observations.md`、`2025-06-10-the-gentle-singularity.md`、`blog-abundant-intelligence.md`。梳理他的宏观经济学：智能成本按年十倍下降 → 能源与芯片成为唯一硬约束 → 对土地与资本征税再分配。并在「边界」里拿现实资本开支、电力瓶颈与分配政治对一对。
5. **altman-governance · 权力、治理与那五天：OpenAI 为什么会裂变**
   起点：`altman-hard-fork.txt`（解雇前两天）、`altman-lex-419.txt`、`2025-01-05-reflections.md`、`blog-jakub-and-szymon.md`。还原他自己对非营利治理结构、2023 年 11 月董事会风波、与 Musk 及核心安全研究员分道扬镳的说法，并用公开声明与结构演变（从非营利到封顶利润再到商业公司）做核查。
6. **altman-trust-and-society · 信任、说服与失控的公众情绪**
   起点：`sam-altman-trust-persuasion-future-intelligence`（链接 pod42 不重复）、`altman-theo-von-2025.txt`、`altman-dealbook.txt`、`blog-2279512.md`。从他在 Tyler Cowen 面前谈「不收排名的钱」与「无恶意的说服」，到 2026 年面对公众敌意、隐私争议与个人安全威胁，看技术掌舵者在社会反弹中的真实处境。
7. **altman-singularity-2026 · 奇点前夜：从「温和奇点」到呼吁共享安全红线**
   起点：`sam-altman-a16z-singularity-2026.txt`（2026-12）、`altman-dealbook.txt`（2026-11）、对照 `2025-06-10-the-gentle-singularity.md`。为什么到了 2026 年底，曾经最乐观的加速派代表也开始说「站在奇点前夜」、谈数学能力对密码学的冲击、谈实验室之间需要共享安全上限？追清这个转向的催化剂。
8. **altman-predictions · 预测与承诺记录：从开源、AGI 到千亿基建**
   把前七篇里散落的承诺和预测集中对照：AGI 时间表、GPT-4/5 能力预期、开源与透明承诺、算力与成本曲线、Sora 与产品路线。每条标明**说的日期、原话（短引）、到今天为止的实际兑现度**，配一张时间线 SVG。
