# KARPATHY.md — Andrej Karpathy 专题

这是「Andrej Karpathy 专题」的执行说明，一次写一篇。**结构、流程、版式照抄 `NAVAL.md`**（六节：他的主张 / 这些主张怎么咬合 / 边界 / 越界 / 十条要点 / 出处；篇幅、引语、index、发布的规矩都一样），下面只写不一样的地方。`CLAUDE.md` 第 3、5（尤其 5.1）、6 节同样适用；冲突时听本文件的。

## 这个专题要做什么

Andrej Karpathy 是斯坦福 CS231n 创立者、OpenAI 创始成员之一、前 Tesla AI 总监（主导 Autopilot 视觉与数据引擎重构）、后回归 OpenAI 又创立 AI 教育公司 Eureka Labs。和本专栏列表里的几位大厂 CEO 不同，他没有百亿美元算力融资或地缘游说的包袱，而是过去十年深度学习与大模型领域**最具影响力的技术阐释者与概念造词者**：从「Software 2.0」到「Software 3.0」，从「LLM OS」到「vibe coding」，从「summoning ghosts, not building animals」到「AutoResearch」。

BigCat 想**系统地读他**：梳理他十年间对神经网络、软件工程范式、大模型机制与 AI 教育的完整思考脉络。读完一篇，读者应该能说清：他提出这个概念时看到了什么真实的工程痛点、这套心智模型在底层怎么运作、它在什么地方最管用、又在什么地方失效。

**这不是技术教程搬运，也不是「Karpathy 金句整理」。** 读者本身是资深 AI / 分布式系统工程师：**不需要科普什么是反向传播、Transformer 或 RLHF**，直接写他的思想史、架构判断、工程品味和概念演进。

## 和 NAVAL.md 不一样的地方

- **素材**（私有仓 `../podcast-transcripts/`）：
  - **文字（十年博客与随笔）**：`karpathy/*.md`，共 19 篇（2026-12-14 抓取）：
    - 早期经典（`karpathy.github.io` & Medium 存档）：`2015-05-21-unreasonable-effectiveness-of-rnns.md`、`2016-09-07-survival-guide-to-a-phd.md`、`2017-11-11-software-2-0.md`、`2019-04-25-recipe-for-training-neural-networks.md`、`2020-06-11-biohacking-lite.md`、`2022-03-14-deep-neural-nets-33-years-ago.md`
    - 近期随笔（`karpathy.bearblog.dev`）：`bearblog-animals-vs-ghosts.md`、`bearblog-the-space-of-minds.md`、`bearblog-verifiability.md`、`bearblog-vibe-coding-menugen.md`、`bearblog-power-to-the-people.md`、`bearblog-year-in-review-2025.md`、`bearblog-sequoia-ascent-2026.md`、`bearblog-auto-grade-hn.md`、`bearblog-the-append-and-review-note.md`、`bearblog-digital-hygiene.md`、`bearblog-chemical-hygiene.md`、`bearblog-finding-the-best-sleep-tracker.md`、`bearblog-hacker-tube.md`、`bearblog-i-love-calculator.md`
  - **访谈与长演讲转写**（YouTube ASR，轮次不带名字）：`transcripts/karpathy-*.txt`，共 6 份：
    - `karpathy-lex-333.txt`（Lex Fridman #333，2022-10，3.5 小时深谈 Tesla AI、Autopilot 与科研）
    - `karpathy-intro-llms-2023.txt`（1 小时演讲 *Intro to Large Language Models*，2023-11）
    - `karpathy-deep-dive-llms-2025.txt`（3.5 小时系统深讲 *Deep Dive into LLMs like ChatGPT*，2025-02）
    - `karpathy-how-i-use-llms-2025.txt`（2 小时实战深讲 *How I use LLMs*，2025-02）
    - `karpathy-yc-software-3-2025.txt`（YC AI Startup School 演讲 *Software Is Changing (Again)*，2025-06）
    - `karpathy-no-priors.txt`（No Priors 访谈 *Skill Issue: Code Agents, AutoResearch, and the Loopy Era of AI*，2026-03）
  - 外加 `TOPICS.md` 里本来就有的 Dwarkesh 2025-10 长访谈：`transcripts/andrej-karpathy-re-summoning-ghosts-not.txt`（已写成 `andrej-karpathy-re-summoning-ghosts-not-pod61.html`，在正文里链接过去，不复述成单期摘要）。
- **引语**：博客文章挂公开 URL；视频演讲/访谈挂 YouTube 时间戳链接。他的单人长视频（*Intro to LLMs* / *Deep Dive* / YC Keynote）没有插话，最好引。
- **「边界」一节**：他擅长给出极有传播力的隐喻（「Software 2.0」「LLM OS」「vibe coding」「ghosts vs animals」），但好隐喻常被社区误用或说宽。核查重点放在：**这套隐喻在实际工程里成立到哪一步，在哪些边界条件下会误导团队**（比如 vibe coding 的维护债务、Software 2.0 对确定性系统与安全关键场景的局限）。
- 页面 kicker 写「Andrej Karpathy 专题 · 第 N 篇」，英文「Andrej Karpathy Series · No. N」。文件名 `{slug}-topic{N}.html`，N 是全站 topic 序号。
- index 分区 `data-show="Andrej Karpathy 专题"`，在 Demis Hassabis 专题之后。

## 主题清单（按顺序写）

1. **karpathy-who · 读他之前：四个折扣**
   不是传记。按四个折扣组织：
   - **时代**：从 ImageNet、CS231n 到 Tesla Autopilot 再到 GPT 浪潮，他几乎踩中了深度学习十年里的每一轮范式转换。
   - **位置**：手写底层代码的一线研究者与教育者，而非握着千亿美元算力预算的 CEO。他看得到模型训练与工具链的毛细血管，较少从宏大商业/地缘棋盘出发。
   - **体裁**：极度清晰的工程博客、长教学视频与 X 平台造词。压缩出的概念传播极广，但脱离上下文后常被庸俗化。
   - **动机**：独立研究者 + Eureka Labs 创始人，倾向于推崇「个人赋能（Power to the people）」与小而精的开源工具链。
2. **karpathy-software-paradigm · 软件的三次换代：Software 1.0 → 2.0 → 3.0**
   起点：`2017-11-11-software-2-0.md`、`karpathy-yc-software-3-2025.txt`、`karpathy-lex-333.txt` 里在 Tesla 把 C++ 启发式规则替换成神经网络数据引擎的经历。理清三次范式转移：人类写代码（1.0）→ 梯度下降优化权重（2.0）→ 自然语言编程大模型（3.0），以及三者为什么是共存分层而不是互相消灭。
3. **karpathy-neural-craft · 训练神经网络的手艺：从 RNN 到 LeCun 1989 到「数据引擎」**
   起点：`2015-05-21-unreasonable-effectiveness-of-rnns.md`、`2019-04-25-recipe-for-training-neural-networks.md`、`2022-03-14-deep-neural-nets-33-years-ago.md`、`karpathy-lex-333.txt`。为什么说深度学习表面上「开箱即用」、实则极度「静默失败（leaky abstraction）」？看他的工程品味：先过拟合单批次、死盯数据分布、把数据闭环当核心产品。
4. **karpathy-ghosts · 召唤幽灵，而非驯化动物：大模型到底是什么心智**
   起点：`bearblog-animals-vs-ghosts.md`、`bearblog-the-space-of-minds.md`、`bearblog-verifiability.md`、`andrej-karpathy-re-summoning-ghosts-not.txt`、`karpathy-deep-dive-llms-2025.txt`。这是他最具哲学深度的一条线：为什么通过预训练 + RL 造出来的不是沿着进化树长出来的动物，而是带有「锯齿状智能（jagged intelligence）」的统计幽灵？以及「可验证性（verifiability）」为什么决定了 RL 能攻克哪些领域、卡在哪些领域。
5. **karpathy-llm-os · LLM OS、Vibe Coding 与智能体时代的编程**
   起点：`karpathy-intro-llms-2023.txt`、`karpathy-how-i-use-llms-2025.txt`、`bearblog-vibe-coding-menugen.md`、`karpathy-no-priors.txt`（Code Agents & AutoResearch）、`bearblog-year-in-review-2025.md`。看他如何把大模型类比为新型操作系统的 CPU、把上下文窗口看作内存，以及他在 2025–2026 年对「部分自治滑块（autonomy slider）」、vibe coding 边界和「Loopy Era」循环式智能体开发的实测反思。
6. **karpathy-diffusion · 权力归于个人：AI 为什么反着扩散，以及他在做什么教育**
   起点：`bearblog-power-to-the-people.md`、`2016-09-07-survival-guide-to-a-phd.md`、`karpathy-yc-software-3-2025.txt`、`bearblog-sequoia-ascent-2026.md`。历史上电力、计算机、互联网都是先武装政府和大公司再下放个人，他为什么认为 LLM 颠倒了这个顺序？再看他离开 OpenAI 创办 Eureka Labs、把 AI 当成「铁人战衣」做教育的逻辑与现实挑战。
7. **karpathy-personal-systems · 极客的自我实验：数字卫生、睡眠与独立研究者的工作流**
   起点：`2020-06-11-biohacking-lite.md`、`bearblog-digital-hygiene.md`、`bearblog-chemical-hygiene.md`、`bearblog-finding-the-best-sleep-tracker.md`、`bearblog-the-append-and-review-note.md`、`bearblog-auto-grade-hn.md`。把这一组常被忽略的随笔合成一篇：看一位顶尖系统研究者怎么把「测量、去噪、最小干预、复盘」这套工程方法论用到自己的注意力、睡眠与知识管理上，以及「工程师式自我优化」的边界。
