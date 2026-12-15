# HASSABIS.md — Demis Hassabis 专题

这是「Demis Hassabis 专题」的执行说明，一次写一篇。**结构、流程、版式照抄 `NAVAL.md`**（六节：他的主张 / 这些主张怎么咬合 / 边界 / 越界 / 十条要点 / 出处；篇幅、引语、index、发布的规矩都一样），下面只写不一样的地方。`CLAUDE.md` 第 3、5（尤其 5.1）、6 节同样适用；冲突时听本文件的。

## 这个专题要做什么

Demis Hassabis 是国际象棋神童、游戏设计师（Bullfrog / Elixir Studios）、认知神经科学博士、DeepMind 联合创始人兼 CEO、2024 年诺贝尔化学奖得主。与主打第一性原理硬件的 Elon Musk、卖算力基建的黄仁勋、深耕 LLM 缩放与治理的 Dario Amodei 不同，Hassabis 代表 AI 时代最独特的一条路线：**把人工智能当成「解决科学问题的终极通用工具」**——从游戏、搜索与强化学习（AlphaGo / AlphaZero），到结构生物学（AlphaFold），再到数学与算法发现（AlphaEvolve）和世界模型。

BigCat 想**系统地读他**：理清他二十年一以贯之的「先解决智能，再用智能解决其他一切」纲领。读完一篇，读者应该能说清：他在这个主题上的核心主张是什么、他如何把神经科学/物理/博弈的思路转成工程系统、这些主张彼此怎么咬合、哪些已被 AlphaFold 级别的成果证实、哪些仍是 Google DeepMind CEO 面对竞争压力时的愿景叙事。

**这不是诺奖得主赞歌，也不是 DeepMind 编年史。** 读者是资深 AI / 分布式系统工程师，同时深度关注神经科学、物理、生物进化与意识：技术部分（MCTS、自博弈、扩散/注意力结构、世界模型）直接讲关键一步，不写浅科普；神经科学与生物学概念随名即释。

## 和 NAVAL.md 不一样的地方

- **素材**（私有仓 `../podcast-transcripts/`）：
  - **访谈与演讲转写**（YouTube ASR，轮次不带名字）：`transcripts/hassabis-*.txt`，共 9 份：
    - `hassabis-lex-299.txt`（Lex Fridman #299，2022-07）
    - `hassabis-dwarkesh-2024.txt`（Dwarkesh Podcast，2024-02）
    - `hassabis-ted-2024.txt`（TED 演讲 *How AI Is Unlocking the Secrets of Nature and the Universe*，2024-04）
    - `hassabis-nobel-lecture-2024.txt`（2024 年诺贝尔化学奖演讲，与 David Baker、John Jumper 同场，**只把 Hassabis 本人演讲段算在他头上**）
    - `hassabis-hard-fork.txt`（Hard Fork #137，2025-05）
    - `hassabis-lex-475.txt`（Lex Fridman #475，2025-07）
    - `hassabis-all-in.txt`（All-In 访谈，2025-09）
    - `hassabis-60-minutes-2025.txt`（CBS *60 Minutes*，2025-12，合集节目，**只引 Hassabis 片段**）
    - `hassabis-hannah-fry.txt`（Google DeepMind: The Podcast w/ Hannah Fry，2025-12）
  - 外加 `TOPICS.md` 里收录的单期：`transcripts/demis-hassabis-mit-kornbluth-2026.txt`（MIT 校长 Sally Kornbluth 对谈，2026-12）。若该单期精读页已存在（`ls demis-hassabis-*-pod*.html`），在正文里链接过去，不复述成单期摘要。
- **注意他的双重身份**：他既是科学家（诺奖得主、Isomorphic Labs 创始人），又是 Google 旗下核心 AI 业务（Gemini）的掌门人。讲科学发现时他的严谨度极高；讲 Gemini 竞争、商业化与搜索业务时，他站在万亿美元巨头的战略位置上——两个视角要分清。
- **「边界」一节**：他谈 AlphaFold / 药物研发时，拿 Isomorphic Labs 实际临床进展与传统药企转化率对；他谈「游戏 + 搜索就能通向通用智能」时，拿过去几年纯自回归 LLM 缩放胜出的历史与他的路线调整对。
- 页面 kicker 写「Demis Hassabis 专题 · 第 N 篇」，英文「Demis Hassabis Series · No. N」。文件名 `{slug}-topic{N}.html`，N 是全站 topic 序号。
- index 分区 `data-show="Demis Hassabis 专题"`，在 Dario Amodei 专题之后。

## 主题清单（按顺序写）

1. **hassabis-who · 读他之前：四个折扣**
   不是传记。按四个折扣组织：
   - **路径**：国际象棋 → 游戏设计 → 神经科学博士 → DeepMind → 并入 Google → 诺奖。这条跨越游戏、脑科学与科研的履历，给了他怎样的直觉，又带来哪些盲区（比如对消费级产品节奏的早期误判）？
   - **位置**：Google 内部的「独立王国」掌门人。既背靠 TPU、搜索分发与无限算力，又要服从大公司战略与公开市场压力。
   - **体裁**：英式克制、高度结构化的公开发言。他极少失言，但也常常把尖锐分歧包在温和的措辞里——读他要看他**不说**什么。
   - **动机**：为「科学导向 + 搜索/规划 + 世界模型」路线辩护，同时在 Gemini 商业战中守住 Google 的叙事高地。
2. **hassabis-games-to-agi · 从国际象棋到 AlphaZero：游戏为什么是他的思想实验室**
   起点：Lex #299 & #475、Dwarkesh 2024。看他为什么把游戏当成现实世界的微缩模拟器，AlphaGo 第 37 手对他意味着什么，以及「树搜索 + 价值网络 + 自博弈」这套方法在 LLM 时代怎样重新回归（推理时计算、AlphaZero atop LLMs）。
3. **hassabis-neuroscience · 向大脑借图纸：神经科学与「虚拟细胞」**
   起点：他关于海马体情景记忆与想象力的博士背景、Lex #299/#475、Hannah Fry 对谈。他强调「神经科学不是用来一比一抄作业的，而是用来做存在性证明和架构灵感的」。看这条思路从经验回放（experience replay）一路走到今天的大模型与意识讨论。
4. **hassabis-science · 解开自然的密码：AlphaFold、Isomorphic Labs 与「AI for Science」**
   起点：诺奖演讲 2024、TED 2024、MIT 2026、*60 Minutes*。讲清「树搜索找到自然界的复杂规律（如蛋白质折叠）」的条件——哪些科学问题有清晰的目标函数和验证器、适合 DeepMind 打法，哪些（如湿实验临床阶段）还没有被攻破。
5. **hassabis-world-models · 模拟现实：物理、世界模型与「通用机器人」**
   起点：Lex #475（Simulating Reality, Physics and Video Games）、All-In 2025、Hannah Fry 2025。他常说「任何在自然界能被生成或找到的模式，都可以被经典学习算法高效建模」——从量子力学到物理模拟，再到视频生成与具身世界模型。对照学界对这一强命题的讨论（计算复杂性、可模拟性的边界）。
6. **hassabis-scaling-and-research · 缩放不是全部：为什么他认为还需要一两次关键突破**
   起点：Dwarkesh 2024、Lex #475、MIT 2026。对比 Dario 与 OpenAI 的「缩放即可接近终点」，看 Hassabis 为什么始终坚持「缩放是艺术，但通向真正 AGI 还需要持续学习、规划、世界模型与创造新科学假说的能力」。看他从 2022 到 2026 的时间表有没有悄悄拉近。
7. **hassabis-google-and-race · 科研理想撞上商业竞速：从独立实验室到 Gemini 战争**
   起点：Hard Fork 2025、All-In 2025、MIT 2026。DeepMind 2014 年卖给 Google、2023 年与 Google Brain 合并、从发表论文为主转向闭源商业竞速。看一家以「科学方法」自居的实验室，在必须打赢消费级和企业级产品战时付出了什么代价、守住了什么底线。
8. **hassabis-future-and-safety · 加速的工业革命：他的 AI 治理观与「根治所有疾病」**
   起点：MIT 2026、Hannah Fry 2025、Hard Fork 2025、Lex #475。把「十年内 AI 助力攻克绝大多数疾病」「比工业革命快十倍、大十倍」「后稀缺与意义危机」拆开看，并在「边界」里检验国际 AI 治理协议（类似 CERN）在现实地缘竞争中的可行性。
