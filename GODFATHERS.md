# GODFATHERS.md — AI 教父们的分歧专题（Hinton × LeCun × Bengio）

这是「AI 教父们的分歧专题」的执行说明，一次写一篇。**结构、流程、版式照抄 `NAVAL.md`**（六节，篇幅、引语、index、发布的规矩都一样），下面只写不一样的地方。`CLAUDE.md` 第 3、5（尤其 5.1）、6 节同样适用；冲突时听本文件的。

## 这个专题要做什么

2018 年图灵奖颁给了深度学习的三位奠基人：Geoffrey Hinton、Yann LeCun 与 Yoshua Bengio。他们曾并肩熬过漫长的「AI 寒冬」，用反向传播、卷积网络和神经语言模型撑起今天整个大模型时代。然而在大语言模型引爆之后，这三位最懂神经网络底层的人却走向了**截然相反的三个方向**：

- **Geoffrey Hinton**（2024 诺贝尔物理学奖得主）：2023 年离开 Google 公开拉响警报，认为数字智能靠瞬间复制权重将碾压生物智能，人类面临真实失控风险。
- **Yann LeCun**（前 Meta 首席 AI 科学家、世界模型路线旗手）：公开称自回归 LLM 是通向人类级智能的死胡同，主张用 JEPA 与世界模型（World Models）从感官物理世界学起，强烈反对把开源 AI 当核武器监管。
- **Yoshua Bengio**（Mila 创始人、Google Scholar 全球最高引科学家）：同样高度担忧灾难性风险，但走的是「科学家式制度设计 + 技术替代方案（非代理式的 Scientist AI）」路线。

BigCat 想**把三个人放进同一个专题里对照读**：单看任何一人都容易被他的框架带走，把三人并排放在同一张桌子上，争论的真分叉才会浮出来。读完一篇，读者应该能说清：三位奠基人在同一个核心问题上各自押了什么前提、为什么从同一套数学出发却推出完全相反的结论、哪些分歧能被实验和现实检验、哪些其实是价值与哲学判断。

**这不是人物传记，也不是「谁骂赢了谁」的口水战记录。** 读者是资深 AI / 分布式系统工程师：反向传播、自回归预测、JEPA、能量模型、表征学习不需要讲成大白话，直接讲清架构与认识论的分叉。

## 和 NAVAL.md 不一样的地方

- **素材**（私有仓 `../podcast-transcripts/`）：
  - **Geoffrey Hinton（5 份）**：
    - `transcripts/godfather-ai-they-keep-silencing-me.txt`（The Diary of a CEO，2025-06，**已写成 pod41，正文里链接过去不重复摘要**）
    - `transcripts/godfathers-hinton-nobel-lecture-2024.txt`（2024 年诺贝尔物理学奖演讲，与 John Hopfield 同场，**只把 Hinton 演讲段算在他头上**）
    - `transcripts/godfathers-hinton-60-minutes.txt`（CBS *60 Minutes* 诺奖特辑，2025-05，**只引 Hinton 片段**）
    - `transcripts/godfathers-hinton-royal-institution-2025.txt`（英国皇家研究院讲座 *Will AI outsmart human intelligence?*，2025-07）
    - `transcripts/godfathers-hinton-jon-stewart.txt`（*The Weekly Show with Jon Stewart*，2025-10）
  - **Yann LeCun（4 份）**：
    - `transcripts/godfathers-lecun-obstacles-2018.txt`（2018 年演讲 *Obstacles to Progress in Deep Learning & AI*，作为大模型爆发前的对照基线）
    - `transcripts/godfathers-lecun-lex-416.txt`（Lex Fridman #416，2024-03）
    - `transcripts/godfathers-lecun-big-technology.txt`（Big Technology Podcast，2025-03）
    - `transcripts/godfathers-lecun-world-models.txt`（新加坡南洋理工 IAS 公开讲座 *World Models & The Next AI Revolution*，2026-11）
  - **Yoshua Bengio（3 份）**：
    - `transcripts/godfather-ai-have-years-before-everything.txt`（The Diary of a CEO，2025-12，**也在 `TOPICS.md` 排期中，若单期页已存在则互链**）
    - `transcripts/godfathers-bengio-ted-2024.txt`（TED 演讲 *The Catastrophic Risks of AI — and a Safer Path*，2025-05）
    - `transcripts/godfathers-bengio-paris-debate-2025.txt`（巴黎峰会前 AI 安全辩论，2025-06）
- **结构微调**（保留六节骨架，适应三人对照）：
  - 第 1 节标题改为 **「三方的主张」**（写清三人在本主题上的核心立场与各自依据，用对照叙述，不要拆成三篇互不相干的小作文）。
  - 第 2 节标题改为 **「分歧从哪一步叉开」**（找到那一个决定性的前提分叉——例如「语言是否足以承载世界模型」「智能本身是否必然导出权力欲」）。
  - 其余四节（边界 / 越界 / 十条要点 / 出处）照常。
- **严防张冠李戴**：三人名字和引语必须严格归属到人，每句引语注明人名与时间戳。
- 页面 kicker 写「AI 教父们的分歧 · 第 N 篇」，英文「Godfathers of AI Series · No. N」。文件名 `{slug}-topic{N}.html`，N 是全站 topic 序号。
- index 分区 `data-show="AI 教父们的分歧"`，在 Sam Altman 专题之后。

## 主题清单（按顺序写）

1. **godfathers-who · 读他们之前：同一个师门，三条岔路**
   按四个折扣的思路对照三人，但不拆成三份履历表：
   - **出身与品味**：Hinton（认知心理与物理类比，一生迷恋大脑如何计算）、LeCun（工程与视觉派，受控制论与物理启发，执着于优雅架构）、Bengio（概率图与理论派，学术公共知识分子）。
   - **位置**：退休荣誉教授与诺奖得主（Hinton）、长期扎根工业界大厂并押注开源的科学家（LeCun）、独立非营利研究所与国际安全报告主席（Bengio）。位置如何深刻塑造了他们的风险感知？
   - **共同的寒冬记忆**：为什么一起顶着符号学派嘲笑撑了三十年的三个人，反而在赢下战争后彻底决裂？
2. **godfathers-llm-debate · LLM 是通途还是死胡同：语言、表征与世界模型**
   起点：LeCun Lex #416 & NTU 2026 *World Models* vs Hinton Royal Institution 2025 & 诺奖演讲 vs Bengio DOAC 2025。核心对撞：预测下一个 token 到底算不算真正理解世界？LeCun 的「猫比 LLM 更懂物理世界」与 JEPA 路线，对照 Hinton 认为「大模型已经用高维向量实现了真正理解」。看 2018 到 2026 年间现实基准给了谁更多弹药。
3. **godfathers-digital-vs-bio · 数字智能与生物智能：复制、理解与意识**
   起点：Hinton DOAC（链接 pod41 不重复）& 诺奖演讲 & Jon Stewart、LeCun 2018/2024 谈人脑功耗与学习效率、Bengio 谈意识与全局工作空间。拆解 Hinton 最具冲击力的论点——「数字智能可以瞬间无损共享权重，带宽比人类语言高亿倍」——再看 LeCun 和神经科学怎么反驳「大脑只是低配数字电脑」。
4. **godfathers-extinction · 灭绝风险是真的还是科幻：自主性、目标与权力欲**
   起点：Hinton Jon Stewart 2025 & Royal Institution 2025、Bengio TED & Paris Debate 2025 & DOAC 2025、LeCun Lex #416 & Big Technology 2025。分叉点在哪里？Hinton 与 Bengio 认为一旦给模型子目标和自主性，自我保存与权力争夺会自然涌现；LeCun 认为「智能」和「支配欲」是进化混在一起的两回事（人类里最聪明的教授并不想当独裁者），把机器拟人化才是谬误。
5. **godfathers-open-vs-safe · 开源、监管与「科学家 AI」：三条治理药方**
   起点：LeCun 捍卫开源与反对「监管俘获」、Bengio 的「国际 AI 安全报告 + 非代理式 Scientist AI」、Hinton 的「母性本能 / 强制安全算力配比」。把三条药方放到 2025–2026 的现实政治与开源模型竞赛里检验：每条药方解决了什么问题，又在哪个现实约束前卡壳？
6. **godfathers-verdict · 十年押注复盘：他们各自押对和押错了什么**
   从 2016 年 Hinton 著名的「五年内不再需要放射科医生」到 2018 年 LeCun 对深度学习障碍的清单，再到 2023–2026 年三人对 LLM 天花板、世界模型与 AI 安全的历次公开预测。每条写明**年份、原话（短引）与截至今天的现实对照**，配一张对比时间线 SVG。
