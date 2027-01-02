# 播客清单 Podcast Reading List（按播客配额 + 频道内播放量排序）

BigCat 人工策划（2026-10-12 重排：BigCat 在选片面板逐期勾定；砍掉大部分历史/地缘，物理/宇宙学只留 6 期，补 Acquired 的 Google 全三集，新增 The Peterman Pod）。选法：**每个播客分配名额，名额内按该频道自己的 YouTube 播放量取前 N**。
不跨频道拉通排序——各频道订阅盘子差 5–10 倍，全局排序只会让最大的频道吃掉整张清单。

已排除：AMA / Q&A / 年度回顾 / 预告（没有可追的单一论证）；同一嘉宾或同一系列超过 3 期的部分
（多样性上限，不是质量判断；Acquired 的 Google 三部曲例外，按 I→II→III 连写）。**单人深讲保留**——一个人讲透一个想法，比访谈更好精读。
Making Sense 另加主题过滤：它的意识与哲学存货大半在付费墙后，只按播放量排会选出时事政治。

> **选题 / 编号规则**
> - **严格从上往下取第一个未做的 slug**。顺序已按频道轮转排好，别跳序。
> - 文件名 `{slug}-pod{N}.html`，**N = 现有最大 N + 1**（写作顺序，与清单顺序解耦）。
> - 本清单**人工策划、routine 只读不改**（`publish.sh` 硬卡改动）。全做完 → PushNotification
>   请 BigCat 续单、本次不发布。
> - `transcript` 指向私有仓 `cissy0802/podcast-transcripts` 里的文件。**读不到就不发布**——
>   云端抓不了 YouTube 字幕，没有退路，绝不能凭记忆或二手摘要写。
> - **本清单不写内容钩子**：钩子只能从标题猜，而猜出来的钩子会变成引擎的先入之见。
>   引擎读到什么写什么。

共 228 期。播放量为抓取当日数值（原清单 2026-09-19，Peterman Pod 与 Google I/II 2026-10-12，The Joe Rogan Experience 2026-11-08）。

The Peterman Pod 不按播放量取，按嘉宾级别人工挑：图灵奖得主、编程语言与基础系统的创造者、业界最高职级（VP / Distinguished / IC9 / CTO / 总监）；
职业发展类以高职级的人为主，另有 BigCat 逐期勾回的几期（IC7/IC8、M2 等）。

Ethan Evans 的三期 Peterman 访谈（2026-10-15 起）归入「Ethan Evans 专题」，不在本清单里；专题的选题与写法见 `ETHAN.md`。

2026-10-16 加入 The Pragmatic Engineer 8 期、In Depth（First Round）6 期、A Life Engineered 7 期，BigCat 直接确认；未写的部分按频道比例重新穿插。

2026-11-01 加入 The Diary of a CEO 39 期：先按主题筛掉健康恐慌、战争、UFO、阴谋论、两性和名人八卦，同一嘉宾只留一期，再按播放量排；BigCat 在选片面板里决定全部收下。未写的部分按频道比例重新穿插。

2026-11-08 加入 The Joe Rogan Experience 25 期，BigCat 在选片清单里确认（原定 15 个名额，看过候选后放开）：沿用 Diary of a CEO 的筛法，去掉 UFO / 外星人、阴谋论、健康恐慌、战争、两性话题、名人八卦，以及 MMA / 喜剧圈闲聊和打猎；同一嘉宾只留一期；再去掉已写过人物专题的嘉宾（Musk、黄仁勋、Naval）、本站已有专门节目的嘉宾（Sean Carroll、Huberman、Lex、Sam Harris）、本站已写过的嘉宾（Roger Penrose、Roman Yampolskiy）。剩下的按读者兴趣挑（意识、神经科学、心理、演化、物理、AI / 计算机，旁支商业），优先说法核查价值高的，兴趣相近时按播放量排。全部来自 PowerfulJRE 频道（@joerogan），频道 1815 期长节目全部查过播放量；Matthew Walker #1109、Paul Stamets #1035 已不在 YouTube 上。未写的部分按频道比例重新穿插。

2026-12-14 加入 16 期 2026 年下半年重磅新访谈（BigCat 确认）：马斯克 5 期（Tim Pool、God Coded、NYT DealBook Summit、Baron Investment Conference、The Economist，灰行归入「Elon Musk 专题」）；其他人 11 期（Sam Altman × a16z 归入「Sam Altman 专题」、Demis Hassabis × MIT 归入「Demis Hassabis 专题」、Obama × Ezra Klein、Dwarkesh 3 期 [Paul Christiano / Kokotajlo & Erdil 辩论 / Robert Caro]、Lex #503 AI Crisis in Math、The Peterman Pod 3 期 [Venki Ramakrishnan / Thomas Dimson / Charlie O'Neill]、Acquired LEGO）。新期穿插排入未写队列前段。

2026-12-14 卫生清理：删去 4 期违背 L31 筛选红线或跨节目重复嘉宾的未写条目（DOAC × Andrew Huberman、DOAC × Donald Hoffman、JRE #965 × Robert Sapolsky、JRE #1349 × David Sinclair，226 → 222 期），并修正 8 处未写条目的明显分类错标。

2026-12-27 人工加更 1 期：Lex Fridman Podcast #507 × Boris Cherny & Katelyn Lesse（222 → 223 期），插队写于 pod84。

2027-01-02 加入 5 期（BigCat 要求）：Robert Greene 4 期（Diary of a CEO、How I Write、Modern Wisdom、Johnathan Bi；加上清单里原有的 Huberman 一期，超出同一嘉宾 3 期的上限，BigCat 点名要加）、The Diary of a CEO × Tina Seelig 1 期。插在未写队列最前。

---

- **Huberman Lab** — How to Build Immense Inner Strength | David Goggins
  - 2024 · 157 分钟 · 22,785,766 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=nDLb8_wgX50>
  - transcript: `transcripts/build-immense-inner-strength-david-goggins.txt`
  - slug: `build-immense-inner-strength-david-goggins`

- **Mindscape (Sean Carroll)** — The Biggest Ideas in the Universe | 16. Gravity
  - 2020 · 109 分钟 · 875,494 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=353lEB63iyg>
  - transcript: `transcripts/biggest-ideas-universe-gravity.txt`
  - slug: `biggest-ideas-universe-gravity`

- **Acquired** — Porsche (with Doug DeMuro)
  - 2023 · 202 分钟 · 939,212 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=V_fYfdXpkx4>
  - transcript: `transcripts/porsche.txt`
  - slug: `porsche`

- **Lex Fridman Podcast** — Andrew Bustamante: CIA Spy | Lex Fridman Podcast #310
  - 2022 · 233 分钟 · 19,962,249 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=T3FC7qIAGZk>
  - transcript: `transcripts/andrew-bustamante-cia-spy.txt`
  - slug: `andrew-bustamante-cia-spy`

- **The Peterman Pod** — Turing Award Winner: Disagreeing with Google, Postgres, Future Problems | Mike Stonebraker
  - 2026 · 56 分钟 · 511,993 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=YPObBOwIrHk>
  - transcript: `transcripts/turing-award-winner-disagreeing-google-postgres.txt`
  - slug: `turing-award-winner-disagreeing-google-postgres`

- **Huberman Lab** — A Process for Finding & Achieving Your Unique Purpose | Robert Greene
  - 2023 · 191 分钟 · 15,727,530 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=50BZQRT1dAg>
  - transcript: `transcripts/process-finding-achieving-unique-purpose-robert.txt`
  - slug: `process-finding-achieving-unique-purpose-robert`

- **The Peterman Pod** — OpenAI & Meta Distinguished Engineer (IC9): Working With Zuck, Carmack & Career Growth | Philip Su
  - 2025 · 80 分钟 · 384,337 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=v2JxdjTi_1I>
  - transcript: `transcripts/openai-meta-distinguished-engineer-working-zuck.txt`
  - slug: `openai-meta-distinguished-engineer-working-zuck`

- **Mindscape (Sean Carroll)** — The Biggest Ideas in the Universe | 7. Quantum Mechanics
  - 2020 · 65 分钟 · 463,889 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=BJlkkOIFjx4>
  - transcript: `transcripts/biggest-ideas-universe-quantum-mechanics.txt`
  - slug: `biggest-ideas-universe-quantum-mechanics`

- **Acquired** — Starbucks (with Howard Schultz)
  - 2024 · 195 分钟 · 612,024 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=A0fvX-wV70Y>
  - transcript: `transcripts/starbucks.txt`
  - slug: `starbucks`

- **Dwarkesh Podcast** — Elon Musk – "In 36 months, the cheapest place to put AI will be space”
  - 2026 · 169 分钟 · 2,349,472 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=BYXbuik3dgA>
  - transcript: `transcripts/elon-musk-months-cheapest-place-put.txt`
  - slug: `elon-musk-months-cheapest-place-put`

- **Lex Fridman Podcast** — Tucker Carlson: Putin, Navalny, Trump, CIA, NSA, War, Politics & Freedom | Lex Fridman Podcast #414
  - 2024 · 184 分钟 · 16,977,955 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=f_lRdkH_QoY>
  - transcript: `transcripts/tucker-carlson-putin-navalny-trump-cia.txt`
  - slug: `tucker-carlson-putin-navalny-trump-cia`

- **The Peterman Pod** — Boris Cherny (Creator of Claude Code) On What Grew His Career And Building at Anthropic
  - 2025 · 84 分钟 · 273,156 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=AmdLVWMdjOk>
  - transcript: `transcripts/boris-cherny-grew-his-career-building.txt`
  - slug: `boris-cherny-grew-his-career-building`

- **Conversations with Tyler** — @any_austin  on the Hermeneutics of Video Games
  - 2025 · 66 分钟 · 59,841 播放 · 经济 / 跨学科
  - source: <https://www.youtube.com/watch?v=rOYjgXY-Ts4>
  - transcript: `transcripts/any_austin-hermeneutics-video-games.txt`
  - slug: `any_austin-hermeneutics-video-games`

- **The Pragmatic Engineer** — Designing Data-intensive Applications with Martin Kleppmann
  - 2026 · 85 分钟 · 431,159 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=SVOrURyOu_U>
  - transcript: `transcripts/designing-data-intensive-applications-martin-kleppmann.txt`
  - slug: `designing-data-intensive-applications-martin-kleppmann`

- **The Ezra Klein Show** — Kara Swisher on the Radicalization of Elon Musk | The Ezra Klein Show
  - 2025 · 67 分钟 · 1,615,303 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=2xXLycFv5Gc>
  - transcript: `transcripts/kara-swisher-radicalization-elon-musk.txt`
  - slug: `kara-swisher-radicalization-elon-musk`

- **A Life Engineered** — Gergely Orosz on Tech's Entry-Level Crisis and What Comes Next
  - 2025 · 44 分钟 · 107,060 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=o7Asyo9s2_M>
  - transcript: `transcripts/gergely-orosz-tech-s-entry-level-crisis.txt`
  - slug: `gergely-orosz-tech-s-entry-level-crisis`

- **In Depth (First Round)** — A masterclass in engineering leadership from Carta, Stripe, and Uber | Will Larson (CTO at Carta)
  - 2023 · 78 分钟 · 16,120 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=La2_IaV0icE>
  - transcript: `transcripts/masterclass-engineering-leadership-from-carta-stripe.txt`
  - slug: `masterclass-engineering-leadership-from-carta-stripe`

- **The Peterman Pod** — Creator of C++: Bell Labs, Negative Overhead Abstraction, Mistakes | Bjarne Stroustrup
  - 2026 · 119 分钟 · 252,276 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=U46fJ2bJ-co>
  - transcript: `transcripts/creator-c-bell-labs-negative-overhead.txt`
  - slug: `creator-c-bell-labs-negative-overhead`

- **The Diary of a CEO** — The AI Safety Expert: These Are The Only 5 Jobs That Will Remain In 2030! - Dr. Roman Yampolskiy
  - 2025 · 88 分钟 · 24,392,141 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=UclrVWafRAI>
  - transcript: `transcripts/ai-safety-expert-these-only-jobs.txt`
  - slug: `ai-safety-expert-these-only-jobs`

- **The Peterman Pod** — Retired Netflix Eng Director: Leetcode, Regrets, Hiring Stories
  - 2026 · 79 分钟 · 235,836 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=ApG9vjbHDCk>
  - transcript: `transcripts/retired-netflix-eng-director-leetcode-regrets.txt`
  - slug: `retired-netflix-eng-director-leetcode-regrets`

- **Huberman Lab** — Dr. Paul Conti: How to Understand & Assess Your Mental Health | Huberman Lab Guest Series
  - 2023 · 222 分钟 · 15,011,220 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=tLRCS48Ens4>
  - transcript: `transcripts/paul-conti-understand-assess-mental-health.txt`
  - slug: `paul-conti-understand-assess-mental-health`

- **The Diary of a CEO** — Leading Neuroscientist: Stress Leaks Through Skin, Is Contagious, Gives You Belly Fat! Dr Tara Swart
  - 2023 · 125 分钟 · 18,141,654 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=hCW2NHbWNwA>
  - transcript: `transcripts/leading-neuroscientist-stress-leaks-through-skin.txt`
  - slug: `leading-neuroscientist-stress-leaks-through-skin`

- **Mindscape (Sean Carroll)** — Episode 28: Roger Penrose on Spacetime, Consciousness, and the Universe
  - 2019 · 95 分钟 · 375,976 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=DJADe-_dRB0>
  - transcript: `transcripts/roger-penrose-spacetime-consciousness-universe.txt`
  - slug: `roger-penrose-spacetime-consciousness-universe`

- **The Peterman Pod** — Turing Award Winner: Thinking Clearly, Paxos vs Raft, Working With Dijkstra | Leslie Lamport
  - 2026 · 70 分钟 · 201,642 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=U719vQz-WFs>
  - transcript: `transcripts/turing-award-winner-thinking-clearly-paxos.txt`
  - slug: `turing-award-winner-thinking-clearly-paxos`

- **Acquired** — NVIDIA CEO Jensen Huang
  - 2023 · 90 分钟 · 509,646 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=y6NfxiemvHg>
  - transcript: `transcripts/nvidia-ceo-jensen-huang.txt`
  - slug: `nvidia-ceo-jensen-huang`

- **Dwarkesh Podcast** — David Reich — How one small tribe conquered the world 70,000 years ago
  - 2024 · 117 分钟 · 2,055,900 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=Uj6skZIxPuI>
  - transcript: `transcripts/david-reich-one-small-tribe-conquered.txt`
  - slug: `david-reich-one-small-tribe-conquered`

- **The Diary of a CEO** — Vitamin D Expert: The Fastest Way To Dementia & The Big Lie About Sunlight!
  - 2025 · 125 分钟 · 16,626,701 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=wQJlGHVmdrA>
  - transcript: `transcripts/vitamin-d-expert-fastest-way-dementia.txt`
  - slug: `vitamin-d-expert-fastest-way-dementia`

- **The Peterman Pod** — Creator of TypeScript: 10x Faster Typescript, Why AI Won't Replace SWEs | Anders Hejlsberg
  - 2026 · 65 分钟 · 178,077 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=cywK3XYYJ2o>
  - transcript: `transcripts/creator-typescript-10x-faster-typescript-ai.txt`
  - slug: `creator-typescript-10x-faster-typescript-ai`

- **The Joe Rogan Experience** — Joe Rogan Experience #1368 - Edward Snowden
  - 2019 · 169 分钟 · 40,194,856 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=efs3QRr8LWw>
  - transcript: `transcripts/jre-1368-edward-snowden.txt`
  - slug: `jre-1368-edward-snowden`

- **Huberman Lab** — Controlling Your Dopamine For Motivation, Focus & Satisfaction
  - 2021 · 136 分钟 · 12,458,499 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=QmOF0crdyRU>
  - transcript: `transcripts/controlling-dopamine-motivation-focus-satisfaction.txt`
  - slug: `controlling-dopamine-motivation-focus-satisfaction`

- **The Diary of a CEO** — Harvard Professor: REVEALING The 7 Big LIES About Exercise, Sleep, Running, Cancer & Sugar!!!
  - 2023 · 89 分钟 · 15,028,811 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=ujRwf1HdNjk>
  - transcript: `transcripts/harvard-professor-revealing-big-lies-about.txt`
  - slug: `harvard-professor-revealing-big-lies-about`

- **The Peterman Pod** — Instagram Principal Engineer (IC8): Promotions, Breaking Prod, Tech Leading | Jake Bolam
  - 2025 · 50 分钟 · 148,719 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=QUhC5BDZt-E>
  - transcript: `transcripts/instagram-principal-engineer-promotions-breaking-prod.txt`
  - slug: `instagram-principal-engineer-promotions-breaking-prod`

- **Mindscape (Sean Carroll)** — Episode 9: Solo -- Why Is There Something Rather than Nothing?
  - 2018 · 81 分钟 · 186,355 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=FLfvvMjuk6U>
  - transcript: `transcripts/there-something-rather-than-nothing.txt`
  - slug: `there-something-rather-than-nothing`

- **Lex Fridman Podcast** — Jordan Peterson: Life, Death, Power, Fame, and Meaning | Lex Fridman Podcast #313
  - 2022 · 183 分钟 · 16,799,240 播放 · 哲学 / 宗教
  - source: <https://www.youtube.com/watch?v=sY8aFSY2zv4>
  - transcript: `transcripts/jordan-peterson-life-death-power-fame.txt`
  - slug: `jordan-peterson-life-death-power-fame`

- **Acquired** — TSMC founder Morris Chang
  - 2025 · 174 分钟 · 251,334 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=FZItbr4ZJnc>
  - transcript: `transcripts/tsmc-founder-morris-chang.txt`
  - slug: `tsmc-founder-morris-chang`

- **Dwarkesh Podcast** — Ilya Sutskever – We're moving from the age of scaling to the age of research
  - 2025 · 96 分钟 · 1,534,551 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=aR20FWCCjAs>
  - transcript: `transcripts/ilya-sutskever-re-moving-from-age.txt`
  - slug: `ilya-sutskever-re-moving-from-age`

- **The Joe Rogan Experience** — Joe Rogan Experience #1428 - Brian Greene
  - 2020 · 146 分钟 · 10,941,473 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=r4wQsmAtZoc>
  - transcript: `transcripts/jre-1428-brian-greene.txt`
  - slug: `jre-1428-brian-greene`

- **The Diary of a CEO** — Godfather of AI: They Keep Silencing Me But I’m Trying to Warn Them!
  - 2025 · 90 分钟 · 14,296,529 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=giT0ytynSqg>
  - transcript: `transcripts/godfather-ai-they-keep-silencing-me.txt`
  - slug: `godfather-ai-they-keep-silencing-me`

- **Conversations with Tyler** — Sam Altman on Trust, Persuasion, and the Future of Intelligence - Live at the Progress Conference
  - 2025 · 54 分钟 · 45,625 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=cuSDy0Rmdks>
  - transcript: `transcripts/sam-altman-trust-persuasion-future-intelligence.txt`
  - slug: `sam-altman-trust-persuasion-future-intelligence`

- **The Pragmatic Engineer** — How AWS S3 is built
  - 2026 · 78 分钟 · 236,871 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=5vL6aCvgQXU>
  - transcript: `transcripts/aws-s3-built.txt`
  - slug: `aws-s3-built`

- **The Peterman Pod** — Meta Senior Manager (M2): Manager Career Growth, PIPs, Amazon vs Meta | Stefan Mai
  - 2025 · 91 分钟 · 143,795 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=wUrvXN-yiyo>
  - transcript: `transcripts/meta-senior-manager-manager-career-growth.txt`
  - slug: `meta-senior-manager-manager-career-growth`

- **The Ezra Klein Show** — Tim Walz Is Kamala Harris’ V.P. Pick. Watch Our Interview With Him.
  - 2024 · 59 分钟 · 1,322,495 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=3fuS9PmV9hg>
  - transcript: `transcripts/tim-walz-kamala-harris-v-p.txt`
  - slug: `tim-walz-kamala-harris-v-p`

- **A Life Engineered** — The 2% of Engineers Winning the AI Era (Ex-Meta L8)
  - 2026 · 97 分钟 · 65,209 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=q3ca41YIZjc>
  - transcript: `transcripts/engineers-winning-ai-era.txt`
  - slug: `engineers-winning-ai-era`

- **The Diary of a CEO** — The Exercise Neuroscientist: NEW RESEARCH, The Shocking Link Between Exercise And Dementia!
  - 2024 · 91 分钟 · 12,488,853 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=5o-tRub-0pQ>
  - transcript: `transcripts/exercise-neuroscientist-new-research-shocking-link.txt`
  - slug: `exercise-neuroscientist-new-research-shocking-link`

- **In Depth (First Round)** — How to build a company when you’re not an optimist | Jay Kreps (Co-founder and CEO, Confluent)
  - 2026 · 74 分钟 · 7,072 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=KU-gdDfQtHc>
  - transcript: `transcripts/build-company-when-re-not-optimist.txt`
  - slug: `build-company-when-re-not-optimist`

- **The Joe Rogan Experience** — Joe Rogan Experience #1558 - Tristan Harris
  - 2020 · 141 分钟 · 9,870,003 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=OaTKaHKCAFg>
  - transcript: `transcripts/jre-1558-tristan-harris.txt`
  - slug: `jre-1558-tristan-harris`

- **The Peterman Pod** — AWS Distinguished Eng: Learning From 3000 Incidents And How Engineering Is Changing | Marc Brooker
  - 2026 · 71 分钟 · 141,221 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=u3GjIXP9N0s>
  - transcript: `transcripts/aws-distinguished-eng-learning-from-incidents.txt`
  - slug: `aws-distinguished-eng-learning-from-incidents`

- **Huberman Lab** — Dr. Andy Galpin: How to Build Strength, Muscle Size & Endurance
  - 2022 · 211 分钟 · 10,412,678 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=IAnhFUUCq6c>
  - transcript: `transcripts/andy-galpin-build-strength-muscle-size.txt`
  - slug: `andy-galpin-build-strength-muscle-size`

- **The Diary of a CEO** — Ex-Google Officer Speaks Out On The Dangers Of AI! - Mo Gawdat | E252
  - 2023 · 117 分钟 · 11,677,398 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=bk-nQ7HF6k4>
  - transcript: `transcripts/ex-google-officer-speaks-out-dangers-ai.txt`
  - slug: `ex-google-officer-speaks-out-dangers-ai`

- **Making Sense (Sam Harris)** — Psychedelics Don't Distort Reality — They Reveal How Your Brain Constructs It
  - 2026 · 60 分钟 · 1,789,550 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=r5KRnstXYUg>
  - transcript: `transcripts/psychedelics-don-t-distort-reality-they.txt`
  - slug: `psychedelics-don-t-distort-reality-they`

- **The Peterman Pod** — Google DeepMind Distinguished Eng (L9): How To Land a Job at a Frontier Lab | Vlad Feinberg
  - 2026 · 64 分钟 · 122,103 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=cDyi91onoJ8>
  - transcript: `transcripts/google-deepmind-distinguished-eng-land-job.txt`
  - slug: `google-deepmind-distinguished-eng-land-job`

- **Mindscape (Sean Carroll)** — Episode 45: Leonard Susskind on Quantum Information, Quantum Gravity, and Holography
  - 2019 · 73 分钟 · 176,468 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=XTSdPSOcdjI>
  - transcript: `transcripts/leonard-susskind-quantum-information-quantum-gravity.txt`
  - slug: `leonard-susskind-quantum-information-quantum-gravity`

- **The Joe Rogan Experience** — Joe Rogan Experience #2255 - Mark Zuckerberg
  - 2025 · 170 分钟 · 9,794,031 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=7k1ehaE0bdU>
  - transcript: `transcripts/jre-2255-mark-zuckerberg.txt`
  - slug: `jre-2255-mark-zuckerberg`

- **The Diary of a CEO** — Jordan Peterson: How To Become The Person You’ve Always Wanted To Be | E113
  - 2022 · 64 分钟 · 11,096,272 播放 · 哲学 / 意识
  - source: <https://www.youtube.com/watch?v=3uLDin9A9pc>
  - transcript: `transcripts/jordan-peterson-become-person-ve-always.txt`
  - slug: `jordan-peterson-become-person-ve-always`

- **Lex Fridman Podcast** — Elon Musk: War, AI, Aliens, Politics, Physics, Video Games, and Humanity | Lex Fridman Podcast #400
  - 2023 · 136 分钟 · 14,289,006 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=JN3KPFbWCy8>
  - transcript: `transcripts/elon-musk-war-ai-aliens-politics.txt`
  - slug: `elon-musk-war-ai-aliens-politics`

- **Acquired** — The Jamie Dimon Interview: How JP Morgan Became an $800 Billion Bank
  - 2025 · 66 分钟 · 247,422 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=AR_1IPhzAtU>
  - transcript: `transcripts/jamie-dimon-interview-jp-morgan-became.txt`
  - slug: `jamie-dimon-interview-jp-morgan-became`

- **The Peterman Pod** — Shopify Distinguished Eng (L10): Principal+ Engineering, Career Story, Regrets | Ilya Grigorik
  - 2025 · 50 分钟 · 102,764 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=rY44ViY45q8>
  - transcript: `transcripts/shopify-distinguished-eng-principal-engineering-career.txt`
  - slug: `shopify-distinguished-eng-principal-engineering-career`

- **Dwarkesh Podcast** — Andrej Karpathy — “We’re summoning ghosts, not building animals”
  - 2025 · 146 分钟 · 1,406,203 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=lXUZvyajciY>
  - transcript: `transcripts/andrej-karpathy-re-summoning-ghosts-not.txt`
  - slug: `andrej-karpathy-re-summoning-ghosts-not`

- **The Diary of a CEO** — Glucose Goddess: The 10 Glucose Hacks!
  - 2024 · 100 分钟 · 10,844,319 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=3esF-pNAM9c>
  - transcript: `transcripts/glucose-goddess-glucose-hacks.txt`
  - slug: `glucose-goddess-glucose-hacks`

- **The Joe Rogan Experience** — Joe Rogan Experience #2136 - Graham Hancock & Flint Dibble
  - 2024 · 266 分钟 · 7,708,695 播放 · 历史 / 考古
  - source: <https://www.youtube.com/watch?v=-DL1_EMIw6w>
  - transcript: `transcripts/jre-2136-graham-hancock-flint-dibble.txt`
  - slug: `jre-2136-graham-hancock-flint-dibble`

- **The Peterman Pod** — Co-Creator of Haskell: Useless vs Useful Languages, Rust vs C, Functional Programming | Simon Jones
  - 2026 · 87 分钟 · 97,476 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=xcB_LF3cdqw>
  - transcript: `transcripts/co-creator-haskell-useless-vs-useful-languages.txt`
  - slug: `co-creator-haskell-useless-vs-useful-languages`

- **Huberman Lab** — The Science of Eating for Health, Fat Loss & Lean Muscle | Dr. Layne Norton
  - 2022 · 229 分钟 · 8,874,360 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=K4Ze-Sp6aUE>
  - transcript: `transcripts/science-eating-health-fat-loss-lean.txt`
  - slug: `science-eating-health-fat-loss-lean`

- **Tim Pool Show** — The Singularity is Here with Elon Musk
  - 2026 · 94 分钟 · 3,870,030 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=JtqP8AufO64>
  - transcript: `transcripts/elon-tim-pool-2026.txt`
  - slug: `elon-tim-pool-2026`

- **The Diary of a CEO** — The Man Who Calls BS On AI: They’re LYING About AI, 2027 Is When It All Breaks! | Ed Zitron
  - 2026 · 148 分钟 · 9,727,489 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=Lf5oqGOCRCM>
  - transcript: `transcripts/man-who-calls-bs-ai-they.txt`
  - slug: `man-who-calls-bs-ai-they`

- **Conversations with Tyler** — Daron Acemoglu on Liberalism, Automation, and the Educated Elite
  - 2026 · 62 分钟 · 28,790 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=e5O1Y-5phEU>
  - transcript: `transcripts/daron-acemoglu-liberalism-automation-educated-elite.txt`
  - slug: `daron-acemoglu-liberalism-automation-educated-elite`

- **The a16z Show** — OpenAI CEO on Where AI Takes Us Next
  - 2026 · 46 分钟 · 885,750 播放 · AI / 科技
  - source: <https://www.youtube.com/watch?v=oXqDllZfe5g>
  - transcript: `transcripts/sam-altman-a16z-singularity-2026.txt`
  - slug: `sam-altman-a16z-singularity-2026`

- **The Pragmatic Engineer** — Distributed databases with Peter Mattis
  - 2026 · 102 分钟 · 186,743 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=0GzwuYGvKA4>
  - transcript: `transcripts/distributed-databases-peter-mattis.txt`
  - slug: `distributed-databases-peter-mattis`

- **The Joe Rogan Experience** — Joe Rogan Experience #2234 - Marc Andreessen
  - 2024 · 188 分钟 · 3,031,201 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=ye8MOfxD5nU>
  - transcript: `transcripts/jre-2234-marc-andreessen.txt`
  - slug: `jre-2234-marc-andreessen`

- **The Ezra Klein Show** — Obama on A.I., the Filibuster and the Feeling That No One’s in Control | The Ezra Klein Show
  - 2026 · 99 分钟 · 887,125 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=yIUOejRifIQ>
  - transcript: `transcripts/barack-obama-ezra-klein-ai-2026.txt`
  - slug: `barack-obama-ezra-klein-ai-2026`

- **The Peterman Pod** — Ex-Stripe CTO: Hiring Without Leetcode, Career Growth, Coding as a Leader (Career Story)
  - 2025 · 126 分钟 · 94,488 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=hl6Ryc_NUm8>
  - transcript: `transcripts/ex-stripe-cto-hiring-without-leetcode-career.txt`
  - slug: `ex-stripe-cto-hiring-without-leetcode-career`

- **Mindscape (Sean Carroll)** — Mindscape 134 | Robert Sapolsky on Why We Behave the Way We Do
  - 2021 · 88 分钟 · 172,157 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=pcPZ0Z0bO1o>
  - transcript: `transcripts/robert-sapolsky-behave-way-do.txt`
  - slug: `robert-sapolsky-behave-way-do`

- **Lex Fridman Podcast** — Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507
  - 2026 · 153 分钟 · 官方逐字稿 · AI / 计算机
  - source: <https://www.youtube.com/watch?v=Ghu6Od2nCuA>
  - transcript: <https://lexfridman.com/boris-cherny-katelyn-lesse-transcript>
  - slug: `lex-507-boris-cherny-katelyn-lesse-2026`

- **God Coded (Tablet)** — Elon Musk on God, AI and the Future of Humanity
  - 2026 · 59 分钟 · 2,433,705 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=-c2zvob2TN0>
  - transcript: `transcripts/elon-god-coded-2026.txt`
  - slug: `elon-god-coded-2026`

- **The Diary of a CEO** — How To Make Money..."Do Not Buy A House!" 10 Ways To Make REAL Money: Ramit Sethi
  - 2023 · 98 分钟 · 9,112,396 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=ORqd9QAC8OY>
  - transcript: `transcripts/make-money-do-not-buy-house.txt`
  - slug: `make-money-do-not-buy-house`

- **Lex Fridman Podcast** — Paul Rosolie: Amazon Jungle, Uncontacted Tribes, Anacondas, and Ayahuasca | Lex Fridman Podcast #369
  - 2023 · 214 分钟 · 13,020,290 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=gPfriiHBBek>
  - transcript: `transcripts/paul-rosolie-amazon-jungle-uncontacted-tribes.txt`
  - slug: `paul-rosolie-amazon-jungle-uncontacted-tribes`

- **MIT / McGovern Institute** — Demis Hassabis in Conversation with MIT President Sally Kornbluth (December, 2026)
  - 2026 · 48 分钟 · 324,867 播放 · AI / 科技
  - source: <https://www.youtube.com/watch?v=G7MF3xXwti8>
  - transcript: `transcripts/demis-hassabis-mit-kornbluth-2026.txt`
  - slug: `demis-hassabis-mit-kornbluth-2026`

- **The Peterman Pod** — Meta Distinguished Eng (IC9): Influencing Engs, Failures, and Learnings | Adam Ernst
  - 2026 · 40 分钟 · 92,028 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=YA_OYJF3Mmw>
  - transcript: `transcripts/meta-distinguished-eng-influencing-engs-failures.txt`
  - slug: `meta-distinguished-eng-influencing-engs-failures`

- **The Ezra Klein Show** — Pete Buttigieg on 2024 and the ‘Crank Realignment’
  - 2024 · 57 分钟 · 1,211,787 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=8JDMKyTpXWc>
  - transcript: `transcripts/pete-buttigieg-crank-realignment.txt`
  - slug: `pete-buttigieg-crank-realignment`

- **The Diary of a CEO** — The Manipulation Expert: You're Being Manipulated! Use Jealousy To Manipulate People! Robert Greene
  - 2024 · 121 分钟 · 10,021,980 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=yrwSOMFZvHY>
  - transcript: `transcripts/manipulation-expert-being-manipulated-robert-greene.txt`
  - slug: `manipulation-expert-being-manipulated-robert-greene`

- **How I Write (David Perell)** — Robert Greene Teaches the Art of Writing
  - 2026 · 97 分钟 · 308,834 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=nBPUOiv7M0U>
  - transcript: `transcripts/robert-greene-teaches-art-of-writing.txt`
  - slug: `robert-greene-teaches-art-of-writing`

- **The Diary of a CEO** — Neuroscientist Who Studies Luck: These Small Habits Are Deciding Your Future! | Dr Tina Seelig
  - 2026 · 109 分钟 · 4,068,200 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=9UfsMYCzwuQ>
  - transcript: `transcripts/neuroscientist-who-studies-luck-tina-seelig.txt`
  - slug: `neuroscientist-who-studies-luck-tina-seelig`

- **Modern Wisdom (Chris Williamson)** — The Rare Feeling of Being Truly Alive - Robert Greene
  - 2026 · 141 分钟 · 630,179 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=TQHgk-qft-8>
  - transcript: `transcripts/rare-feeling-being-truly-alive-robert-greene.txt`
  - slug: `rare-feeling-being-truly-alive-robert-greene`

- **Johnathan Bi** — Robert Greene: Why I am No Longer a Machiavellian
  - 2026 · 94 分钟 · 120,845 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=isKv6tRv-BY>
  - transcript: `transcripts/why-no-longer-machiavellian-robert-greene.txt`
  - slug: `why-no-longer-machiavellian-robert-greene`

- **Dwarkesh Podcast** — AIs might overthrow the government within a year – Paul Christiano
  - 2026 · 99 分钟 · 694,395 播放 · AI / 科技
  - source: <https://www.youtube.com/watch?v=SyHM5hNPAEo>
  - transcript: `transcripts/paul-christiano-dwarkesh-2026.txt`
  - slug: `paul-christiano-dwarkesh-2026`

- **A Life Engineered** — Why This Amazon Director Walked Away From Everything at 42 | Dave Anderson
  - 2025 · 48 分钟 · 69,956 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=AJq-bo9tSCs>
  - transcript: `transcripts/amazon-director-walked-away-from-everything.txt`
  - slug: `amazon-director-walked-away-from-everything`

- **Acquired** — The Mark Zuckerberg Interview
  - 2024 · 87 分钟 · 218,441 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=QciJ9ubeLQk>
  - transcript: `transcripts/mark-zuckerberg-interview.txt`
  - slug: `mark-zuckerberg-interview`

- **NYT DealBook Summit** — Elon Musk Says He’s ‘Not MAGA’
  - 2026 · 47 分钟 · 829,249 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=zWeT91uH7LI>
  - transcript: `transcripts/elon-dealbook-2026.txt`
  - slug: `elon-dealbook-2026`

- **The Diary of a CEO** — The ADHD Doctor: “I’ve Scanned 250,000 Brains” You (Steven Bartlett) Have ADHD!!! Dr Daniel Amen
  - 2023 · 109 分钟 · 8,994,084 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=ycTZ_t-aiuU>
  - transcript: `transcripts/adhd-doctor-i-ve-scanned-brains.txt`
  - slug: `adhd-doctor-i-ve-scanned-brains`

- **The Joe Rogan Experience** — Joe Rogan Experience #1385 - Paul Stamets
  - 2019 · 132 分钟 · 2,754,073 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=xJ6Ym719urg>
  - transcript: `transcripts/jre-1385-paul-stamets.txt`
  - slug: `jre-1385-paul-stamets`

- **The Peterman Pod** — Ex-OpenAI Eng Lead: Building Sora, IG’s Algorithm, Career Growth & Promos
  - 2026 · 135 分钟 · 57,740 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=zpWpkD8PCSs>
  - transcript: `transcripts/peterman-thomas-dimson-sora-2026.txt`
  - slug: `peterman-thomas-dimson-sora-2026`

- **Huberman Lab** — What Alcohol Does to Your Body, Brain & Health
  - 2022 · 121 分钟 · 7,993,023 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=DkS1pkKpILY>
  - transcript: `transcripts/alcohol-does-body-brain-health.txt`
  - slug: `alcohol-does-body-brain-health`

- **Dwarkesh Podcast** — Ajeya Cotra – "This might be the clearest warning shot we ever get"
  - 2026 · 140 分钟 · 1,310,347 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=X50zezLFWWI>
  - transcript: `transcripts/ajeya-cotra-might-be-clearest-warning.txt`
  - slug: `ajeya-cotra-might-be-clearest-warning`

- **Dwarkesh Podcast** — An honest conversation about what's happening in AI
  - 2026 · 96 分钟 · 971,712 播放 · AI / 科技
  - source: <https://www.youtube.com/watch?v=TbKkN1cesTo>
  - transcript: `transcripts/kokotajlo-erdil-debate-dwarkesh-2026.txt`
  - slug: `kokotajlo-erdil-debate-dwarkesh-2026`

- **The Peterman Pod** — Turing Award Winner: Data Abstraction, Dijkstra, Distributed Systems | Barbara Liskov
  - 2026 · 34 分钟 · 91,974 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=T9CGjbPZeaM>
  - transcript: `transcripts/turing-award-winner-data-abstraction-dijkstra.txt`
  - slug: `turing-award-winner-data-abstraction-dijkstra`

- **The Diary of a CEO** — Dopamine Expert: Doing This Once A Day Fixes Your Dopamine! What Alcohol Is Doing To Your Brain!
  - 2025 · 132 分钟 · 8,988,999 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=R6xbXOp7wDA>
  - transcript: `transcripts/dopamine-expert-doing-once-fixes-dopamine.txt`
  - slug: `dopamine-expert-doing-once-fixes-dopamine`

- **Baron Investment Conference** — Elon Musk & Ron Baron: Terafab, Starship & Data Centers in Space | Baron Investment Conference 2026
  - 2026 · 62 分钟 · 281,916 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=ir-DFO_5yPw>
  - transcript: `transcripts/elon-ron-baron-2026.txt`
  - slug: `elon-ron-baron-2026`

- **In Depth (First Round)** — Twitter's former CEO on rebuilding the web for AI | Parag Agrawal (Co-founder and CEO of Parallel)
  - 2025 · 65 分钟 · 74,821 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=fORbmCMX5GA>
  - transcript: `transcripts/twitter-s-former-ceo-rebuilding-web.txt`
  - slug: `twitter-s-former-ceo-rebuilding-web`

- **The Joe Rogan Experience** — Joe Rogan Experience #1506 - James Nestor
  - 2020 · 106 分钟 · 2,747,954 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=U5o9b2RVC2E>
  - transcript: `transcripts/jre-1506-james-nestor.txt`
  - slug: `jre-1506-james-nestor`

- **Lex Fridman Podcast** — AI Crisis in Math: Navier-Stokes, Riemann Hypothesis & Complexity Theory | Lex Fridman Podcast #503
  - 2026 · 214 分钟 · 1,978,788 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=ZAzWPE9CItg>
  - transcript: `transcripts/lex-503-ai-crisis-in-math-2026.txt`
  - slug: `lex-503-ai-crisis-in-math-2026`

- **The Peterman Pod** — Creator of Scala: Comparing Languages And How AI Will Impact Them | Martin Odersky
  - 2026 · 57 分钟 · 87,980 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=LdN4sPWM-WY>
  - transcript: `transcripts/creator-scala-comparing-languages-ai-will.txt`
  - slug: `creator-scala-comparing-languages-ai-will`

- **The Peterman Pod** — Nobel Prize Winner: AI’s Impact On Drug Discovery And Biology | Venki Ramakrishnan
  - 2026 · 43 分钟 · 57,821 播放 · 科学 / 生物
  - source: <https://www.youtube.com/watch?v=-1q0zA21AkY>
  - transcript: `transcripts/peterman-venki-ramakrishnan-2026.txt`
  - slug: `peterman-venki-ramakrishnan-2026`

- **Mindscape (Sean Carroll)** — Mindscape 245 | Solo: The Crisis in Physics
  - 2023 · 262 分钟 · 169,642 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=MTM-8memDHs>
  - transcript: `transcripts/crisis-physics.txt`
  - slug: `crisis-physics`

- **Acquired** — LEGO: The Greatest Toy of All Time (Audio)
  - 2026 · 241 分钟 · 31,002 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=1F9aMrQKhA0>
  - transcript: `transcripts/acquired-lego-2026.txt`
  - slug: `acquired-lego-2026`

- **The Peterman Pod** — Intern to Microsoft Distinguished Engineer in 11 Promotions (Career Story)
  - 2025 · 92 分钟 · 77,461 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=d8tRM8RJ52M>
  - transcript: `transcripts/intern-microsoft-distinguished-engineer-promotions.txt`
  - slug: `intern-microsoft-distinguished-engineer-promotions`

- **The Joe Rogan Experience** — Joe Rogan Experience #1366 - Richard Dawkins
  - 2019 · 61 分钟 · 2,670,344 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=_bN4spt3744>
  - transcript: `transcripts/jre-1366-richard-dawkins.txt`
  - slug: `jre-1366-richard-dawkins`

- **The Economist** — The full-length interview with Elon Musk | The Economist
  - 2026 · 85 分钟 · 8,616,742 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=XuoqKYxDHVc>
  - transcript: `transcripts/elon-economist-2026.txt`
  - slug: `elon-economist-2026`

- **Huberman Lab** — Effects of Fasting & Time Restricted Eating on Fat Loss & Health | Huberman Lab Podcast #41
  - 2021 · 146 分钟 · 7,497,290 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=9tRohh0gErM>
  - transcript: `transcripts/effects-fasting-time-restricted-eating-fat.txt`
  - slug: `effects-fasting-time-restricted-eating-fat`

- **Lex Fridman Podcast** — David Kipping: Alien Civilizations and Habitable Worlds | Lex Fridman Podcast #355
  - 2023 · 227 分钟 · 12,476,809 播放 · 宇宙 / 地外
  - source: <https://www.youtube.com/watch?v=uZN5xjoS6TU>
  - transcript: `transcripts/david-kipping-alien-civilizations-habitable-worlds.txt`
  - slug: `david-kipping-alien-civilizations-habitable-worlds`

- **Dwarkesh Podcast** — What Robert Caro learned about power after studying it for 50 years
  - 2026 · 61 分钟 · 403,694 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=f0J_EeW42Lo>
  - transcript: `transcripts/robert-caro-dwarkesh-2026.txt`
  - slug: `robert-caro-dwarkesh-2026`

- **Acquired** — Lockheed Martin (Audio)
  - 2023 · 218 分钟 · 215,681 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=atMrnp_EVcI>
  - transcript: `transcripts/lockheed-martin.txt`
  - slug: `lockheed-martin`

- **Conversations with Tyler** — Paul Gillingham on Why Mexico Stays Together
  - 2026 · 69 分钟 · 23,185 播放 · 经济 / 跨学科
  - source: <https://www.youtube.com/watch?v=AaeXt_ocDKY>
  - transcript: `transcripts/paul-gillingham-mexico-stays-together.txt`
  - slug: `paul-gillingham-mexico-stays-together`

- **The Peterman Pod** — Head of Model Training: A Primer On Key Concepts In AI Research | Charlie O’Neill
  - 2026 · 70 分钟 · 118,839 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=dyeea15BcH8>
  - transcript: `transcripts/peterman-charlie-oneill-ai-2026.txt`
  - slug: `peterman-charlie-oneill-ai-2026`

- **The Pragmatic Engineer** — Scaling Uber with Thuan Pham (Uber’s first CTO)
  - 2026 · 99 分钟 · 270,506 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=3jjRNVfm3V4>
  - transcript: `transcripts/scaling-uber-thuan-pham.txt`
  - slug: `scaling-uber-thuan-pham`

- **The Diary of a CEO** — The Savings Expert: “Do Not Buy A House!” Do THIS Instead! - Morgan Housel
  - 2023 · 117 分钟 · 8,378,310 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=vOvLFT4v4LQ>
  - transcript: `transcripts/savings-expert-do-not-buy-house.txt`
  - slug: `savings-expert-do-not-buy-house`

- **The Peterman Pod** — Distinguished Eng: Stack Ranking, Competing with Bezos, Regrets | Bryan Cantrill
  - 2026 · 81 分钟 · 77,259 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=qhSL-5GtmQM>
  - transcript: `transcripts/distinguished-eng-stack-ranking-competing-bezos.txt`
  - slug: `distinguished-eng-stack-ranking-competing-bezos`

- **Making Sense (Sam Harris)** — Waking Up with Sam Harris - Looking for the Self (26 Minute Meditation)
  - 2015 · 26 分钟 · 1,098,518 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=CN-_zzHpcdM>
  - transcript: `transcripts/waking-up-sam-harris-looking.txt`
  - slug: `waking-up-sam-harris-looking`

- **The Joe Rogan Experience** — Joe Rogan Experience #1342 - John Carmack
  - 2019 · 156 分钟 · 2,626,308 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=udlMSe5-zP8>
  - transcript: `transcripts/jre-1342-john-carmack.txt`
  - slug: `jre-1342-john-carmack`

- **Dwarkesh Podcast** — Dario Amodei — “We are near the end of the exponential”
  - 2026 · 142 分钟 · 1,230,846 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=n1E9IZfvGMA>
  - transcript: `transcripts/dario-amodei-near-end-exponential.txt`
  - slug: `dario-amodei-near-end-exponential`

- **The Diary of a CEO** — Invest in This – It’ll Be Worth $1.5 Million by 2030 | World Leading Investing Expert - Cathie Wood
  - 2025 · 101 分钟 · 8,133,471 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=ZznpMh0DegE>
  - transcript: `transcripts/invest-ll-be-worth-million-by.txt`
  - slug: `invest-ll-be-worth-million-by`

- **The Peterman Pod** — OpenAI & Meta Distinguished Eng (IC9): The Psychology Behind Tech Career Peaks | Philip Su
  - 2026 · 44 分钟 · 76,927 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=RMo04pSSiao>
  - transcript: `transcripts/openai-meta-distinguished-eng-psychology-behind.txt`
  - slug: `openai-meta-distinguished-eng-psychology-behind`

- **Mindscape (Sean Carroll)** — Mindscape 149 | Lee Smolin on Time, Philosophy, and the Nature of Reality
  - 2021 · 89 分钟 · 133,680 播放 · 哲学 / 宗教
  - source: <https://www.youtube.com/watch?v=3-GRc-ld8-M>
  - transcript: `transcripts/lee-smolin-time-philosophy-nature-reality.txt`
  - slug: `lee-smolin-time-philosophy-nature-reality`

- **The Ezra Klein Show** — The Dark Heart of Trump's Foreign Policy | The Ezra Klein Show
  - 2025 · 80 分钟 · 1,176,688 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=305ZAppMlN8>
  - transcript: `transcripts/dark-heart-trump-s-foreign-policy.txt`
  - slug: `dark-heart-trump-s-foreign-policy`

- **A Life Engineered** — EC2 Founding Engineer: The Career Decisions That Quietly Limit Your Future
  - 2026 · 61 分钟 · 25,869 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=frqiUkjxAOE>
  - transcript: `transcripts/ec2-founding-engineer-career-decisions-quietly.txt`
  - slug: `ec2-founding-engineer-career-decisions-quietly`

- **The Diary of a CEO** — Anti-Aging Expert: Missing This Vitamin Is Like Smoking! The Truth About Creatine! - Rhonda Patrick
  - 2025 · 179 分钟 · 7,821,157 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=JCTb3QSrGMQ>
  - transcript: `transcripts/anti-aging-expert-missing-vitamin-like-smoking.txt`
  - slug: `anti-aging-expert-missing-vitamin-like-smoking`

- **The Joe Rogan Experience** — Joe Rogan Experience #1383 - Malcolm Gladwell
  - 2019 · 158 分钟 · 2,420,786 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=Okg2LH6XKzY>
  - transcript: `transcripts/jre-1383-malcolm-gladwell.txt`
  - slug: `jre-1383-malcolm-gladwell`

- **Huberman Lab** — ADHD & How Anyone Can Improve Their Focus
  - 2021 · 138 分钟 · 7,329,554 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=hFL6qRIJZ_Y>
  - transcript: `transcripts/adhd-anyone-can-improve-their-focus.txt`
  - slug: `adhd-anyone-can-improve-their-focus`

- **The Peterman Pod** — Creator of Lua: What People Get Wrong About Scripting Languages | Roberto Ierusalimschy
  - 2026 · 65 分钟 · 62,400 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=jCZnFKk6M9A>
  - transcript: `transcripts/creator-lua-people-get-wrong-about.txt`
  - slug: `creator-lua-people-get-wrong-about`

- **The Diary of a CEO** — The World’s No.1 Sleep Expert: The 6 Sleep Hacks You NEED! Matthew Walker
  - 2023 · 126 分钟 · 7,485,315 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=Us8n8VBQn_c>
  - transcript: `transcripts/world-s-no-sleep-expert-sleep.txt`
  - slug: `world-s-no-sleep-expert-sleep`

- **Lex Fridman Podcast** — Ben Shapiro vs Destiny Debate: Politics, Jan 6, Israel, Ukraine & Wokeism | Lex Fridman Podcast #410
  - 2024 · 140 分钟 · 12,450,317 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=tYrdMjVXyNg>
  - transcript: `transcripts/ben-shapiro-vs-destiny-debate-politics.txt`
  - slug: `ben-shapiro-vs-destiny-debate-politics`

- **Acquired** — Charlie Munger (Audio)
  - 2023 · 66 分钟 · 194,199 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=w6qRb171cog>
  - transcript: `transcripts/charlie-munger.txt`
  - slug: `charlie-munger`

- **The Peterman Pod** — Sergey Levine: Humanoid Robotics Results, Chinese Labs & Future Timelines
  - 2026 · 57 分钟 · 61,416 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=9OSbaPjv0Rc>
  - transcript: `transcripts/sergey-levine-humanoid-robotics-results-chinese.txt`
  - slug: `sergey-levine-humanoid-robotics-results-chinese`

- **The Joe Rogan Experience** — Joe Rogan Experience #2551 - Daniel Kokotajlo
  - 2026 · 138 分钟 · 2,336,725 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=hSQ1iVqEZO4>
  - transcript: `transcripts/jre-2551-daniel-kokotajlo.txt`
  - slug: `jre-2551-daniel-kokotajlo`

- **The Diary of a CEO** — The Muscle Building Expert: They’re Lying To You About Workout Hours! Dr Michael Israetel
  - 2024 · 119 分钟 · 7,389,592 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=OTrTqs9FLq0>
  - transcript: `transcripts/muscle-building-expert-they-re-lying.txt`
  - slug: `muscle-building-expert-they-re-lying`

- **The Peterman Pod** — Meta Senior Staff Eng (IC7): Zuck Stories, Rapid Career Growth, Code Machine Archetype
  - 2025 · 86 分钟 · 56,994 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=OzlK68kcuHc>
  - transcript: `transcripts/meta-senior-staff-eng-zuck-stories.txt`
  - slug: `meta-senior-staff-eng-zuck-stories`

- **The Diary of a CEO** — The Weight Loss Scientist: You've Been LIED To About Calories, Dieting & Losing Weight: Giles Yeo
  - 2023 · 113 分钟 · 7,217,462 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=Gy_vcL1cpP8>
  - transcript: `transcripts/weight-loss-scientist-ve-been-lied.txt`
  - slug: `weight-loss-scientist-ve-been-lied`

- **Conversations with Tyler** — Dan Wang on What China and America Can Learn from Each Other
  - 2025 · 97 分钟 · 15,601 播放 · 经济 / 跨学科
  - source: <https://www.youtube.com/watch?v=qCGG3s4Luyw>
  - transcript: `transcripts/dan-wang-china-america-can-learn.txt`
  - slug: `dan-wang-china-america-can-learn`

- **The Pragmatic Engineer** — The Philosophy of Software Design – with John Ousterhout
  - 2025 · 81 分钟 · 304,749 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=lz451zUlF-k>
  - transcript: `transcripts/philosophy-software-design-john-ousterhout.txt`
  - slug: `philosophy-software-design-john-ousterhout`

- **In Depth (First Round)** — The most expensive mistake in outsourcing your tech stack | Jay Parikh (EVP CoreAI, Microsoft)
  - 2026 · 64 分钟 · 8,561 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=TgLIxlKiQvs>
  - transcript: `transcripts/most-expensive-mistake-outsourcing-tech-stack.txt`
  - slug: `most-expensive-mistake-outsourcing-tech-stack`

- **Huberman Lab** — How Meditation Works & Science-Based Effective Meditations
  - 2022 · 146 分钟 · 7,191,349 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=wTBSGgbIvsY>
  - transcript: `transcripts/meditation-works-science-based-effective-meditations.txt`
  - slug: `meditation-works-science-based-effective-meditations`

- **Mindscape (Sean Carroll)** — Mindscape 131 | Avi Loeb on Taking Aliens Seriously
  - 2021 · 100 分钟 · 122,043 播放 · 宇宙 / 地外
  - source: <https://www.youtube.com/watch?v=_DQYiyQ7Tkk>
  - transcript: `transcripts/avi-loeb-taking-aliens-seriously.txt`
  - slug: `avi-loeb-taking-aliens-seriously`

- **Dwarkesh Podcast** — Jensen Huang – Will Nvidia’s moat persist?
  - 2026 · 103 分钟 · 967,792 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=Hrbq66XqtCo>
  - transcript: `transcripts/jensen-huang-will-nvidia-s-moat.txt`
  - slug: `jensen-huang-will-nvidia-s-moat`

- **The Peterman Pod** — The Co-Creator of Kubernetes: Engineering-Led Direction and Convincing Management | Brendan Burns
  - 2026 · 67 分钟 · 55,721 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=FKijpCEH9D8>
  - transcript: `transcripts/co-creator-kubernetes-engineering-led-direction-convincing-management.txt`
  - slug: `co-creator-kubernetes-engineering-led-direction-convincing-management`

- **The Diary of a CEO** — Ray Dalio: We’re Heading Into Very, Very Dark Times! America & The UK’s Decline Is Coming!
  - 2025 · 94 分钟 · 7,190,213 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=49RT6SQ8n0Y>
  - transcript: `transcripts/ray-dalio-re-heading-into-very.txt`
  - slug: `ray-dalio-re-heading-into-very`

- **The Joe Rogan Experience** — Joe Rogan Experience #1350 - Nick Bostrom
  - 2019 · 152 分钟 · 1,974,738 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=5c4cv7rVlE8>
  - transcript: `transcripts/jre-1350-nick-bostrom.txt`
  - slug: `jre-1350-nick-bostrom`

- **The Peterman Pod** — Turing Award Winner: P vs NP, Zero-Knowledge Proofs, Quantum Computation | Avi Wigderson
  - 2026 · 135 分钟 · 47,693 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=5GUcvSAJcJw>
  - transcript: `transcripts/turing-award-winner-p-vs-np.txt`
  - slug: `turing-award-winner-p-vs-np`

- **Lex Fridman Podcast** — Michael Saylor: Bitcoin, Inflation, and the Future of Money | Lex Fridman Podcast #276
  - 2022 · 236 分钟 · 11,427,643 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=mC43pZkpTec>
  - transcript: `transcripts/michael-saylor-bitcoin-inflation-future-money.txt`
  - slug: `michael-saylor-bitcoin-inflation-future-money`

- **Acquired** — Renaissance Technologies (Audio)
  - 2024 · 190 分钟 · 184,272 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=2KjW4BqNFy0>
  - transcript: `transcripts/renaissance-technologies.txt`
  - slug: `renaissance-technologies`

- **The Diary of a CEO** — The Money Expert: From $0 to Millions In 2 Years Without Any Hard Work!: Codie Sanchez | E258
  - 2023 · 99 分钟 · 7,079,780 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=XkxZCJ2pYqs>
  - transcript: `transcripts/money-expert-from-millions-years-without.txt`
  - slug: `money-expert-from-millions-years-without`

- **The Peterman Pod** — Dropbox’s Former Most Senior Eng: Building Great Systems and Advice for the AI Era | James Cowling
  - 2026 · 121 分钟 · 43,089 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=3XkmNSuHFmY>
  - transcript: `transcripts/dropbox-s-former-most-senior-eng.txt`
  - slug: `dropbox-s-former-most-senior-eng`

- **Huberman Lab** — Science of Muscle Growth, Increasing Strength & Muscular Recovery
  - 2021 · 124 分钟 · 6,693,987 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=XLr2RKoD-oY>
  - transcript: `transcripts/science-muscle-growth-increasing-strength-muscular.txt`
  - slug: `science-muscle-growth-increasing-strength-muscular`

- **The Joe Rogan Experience** — Joe Rogan Experience #2547 - Daniel Everett
  - 2026 · 157 分钟 · 1,671,403 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=EmgKSK-YMOU>
  - transcript: `transcripts/jre-2547-daniel-everett.txt`
  - slug: `jre-2547-daniel-everett`

- **The Diary of a CEO** — Dr David Sinclair: Can Aging Be Reversed? After 8 Weeks, Cells Appeared 75% Younger In Tests!
  - 2026 · 149 分钟 · 6,984,430 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=DnvWAP99r3Y>
  - transcript: `transcripts/david-sinclair-can-aging-be-reversed.txt`
  - slug: `david-sinclair-can-aging-be-reversed`

- **The Ezra Klein Show** — Is Trump ‘Detoxing’ the Economy or Poisoning It? | The Ezra Klein Show
  - 2025 · 60 分钟 · 1,144,601 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=3PXVrLH4zSU>
  - transcript: `transcripts/trump-detoxing-economy-poisoning.txt`
  - slug: `trump-detoxing-economy-poisoning`

- **A Life Engineered** — Why Promotions Can Quietly Kill Great Engineers
  - 2026 · 47 分钟 · 25,616 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=g8iO2Z-oJDY>
  - transcript: `transcripts/promotions-can-quietly-kill-great-engineers.txt`
  - slug: `promotions-can-quietly-kill-great-engineers`

- **Mindscape (Sean Carroll)** — Mindscape 155 | Stephen Wolfram on Computation, Hypergraphs, and Fundamental Physics
  - 2021 · 160 分钟 · 108,612 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=0bMYtEKjHs0>
  - transcript: `transcripts/stephen-wolfram-computation-hypergraphs-fundamental-physics.txt`
  - slug: `stephen-wolfram-computation-hypergraphs-fundamental-physics`

- **The Peterman Pod** — How Anthropic Builds And How Engineering Will Change Soon | Thariq Shihipar
  - 2026 · 70 分钟 · 42,877 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=2Kch3tWMnw8>
  - transcript: `transcripts/anthropic-builds-engineering-will-change-soon.txt`
  - slug: `anthropic-builds-engineering-will-change-soon`

- **The Diary of a CEO** — Walter Isaacson: Elon Musk’s Father Was A Monster, He Ruined His Life
  - 2023 · 93 分钟 · 6,435,866 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=9BDmC5u_MLE>
  - transcript: `transcripts/walter-isaacson-elon-musk-s-father.txt`
  - slug: `walter-isaacson-elon-musk-s-father`

- **Dwarkesh Podcast** — Mark Zuckerberg — Llama 3, $10B models, Caesar Augustus, & 1 GW datacenters
  - 2024 · 78 分钟 · 866,123 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=bc6uFV9CJGg>
  - transcript: `transcripts/mark-zuckerberg-llama-10b-models-caesar.txt`
  - slug: `mark-zuckerberg-llama-10b-models-caesar`

- **Making Sense (Sam Harris)** — Final Thoughts on Free Will (Episode #241)
  - 2021 · 44 分钟 · 372,634 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=u45SP7Xv_oU>
  - transcript: `transcripts/final-thoughts-free-will.txt`
  - slug: `final-thoughts-free-will`

- **The Peterman Pod** — Turing Award Winner: TPU vs GPU vs CPU, Computer Architecture, RISC vs CISC | David Patterson
  - 2026 · 59 分钟 · 41,475 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=Pn4ZwlEh5nw>
  - transcript: `transcripts/turing-award-winner-tpu-vs-gpu.txt`
  - slug: `turing-award-winner-tpu-vs-gpu`

- **The Diary of a CEO** — The Investing & Crypto Expert: "We Only Have 6 Years Until Everything Changes!" - Raoul Pal
  - 2024 · 133 分钟 · 6,101,231 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=XyhhwVJB9Z4>
  - transcript: `transcripts/investing-crypto-expert-only-have-years.txt`
  - slug: `investing-crypto-expert-only-have-years`

- **Conversations with Tyler** — Katja Hoyer on Weimar, the GDR, and the German Character
  - 2026 · 67 分钟 · 15,391 播放 · 经济 / 跨学科
  - source: <https://www.youtube.com/watch?v=pziNQu9Ltxs>
  - transcript: `transcripts/katja-hoyer-weimar-gdr-german-character.txt`
  - slug: `katja-hoyer-weimar-gdr-german-character`

- **The Pragmatic Engineer** — Kubernetes and retiring at the top with Kelsey Hightower
  - 2026 · 172 分钟 · 284,572 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=UlXpOGIpITM>
  - transcript: `transcripts/kubernetes-retiring-at-top-kelsey-hightower.txt`
  - slug: `kubernetes-retiring-at-top-kelsey-hightower`

- **Lex Fridman Podcast** — Elon Musk: SpaceX, Mars, Tesla Autopilot, Self-Driving, Robotics, and AI | Lex Fridman Podcast #252
  - 2021 · 151 分钟 · 11,173,774 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=DxREm3s1scA>
  - transcript: `transcripts/elon-musk-spacex-mars-tesla-autopilot.txt`
  - slug: `elon-musk-spacex-mars-tesla-autopilot`

- **Acquired** — Costco (Audio)
  - 2023 · 181 分钟 · 181,029 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=9PxxtJVWRrg>
  - transcript: `transcripts/costco.txt`
  - slug: `costco`

- **Huberman Lab** — Dr. Andy Galpin: How to Build Physical Endurance & Lose Fat | Huberman Lab Guest Series
  - 2023 · 228 分钟 · 5,665,144 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=oNkDA2F7CjM>
  - transcript: `transcripts/andy-galpin-build-physical-endurance-lose.txt`
  - slug: `andy-galpin-build-physical-endurance-lose`

- **The Joe Rogan Experience** — Joe Rogan Experience #1344 - Joseph LeDoux
  - 2019 · 107 分钟 · 1,579,278 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=Tnr4EyTegcs>
  - transcript: `transcripts/jre-1344-joseph-ledoux.txt`
  - slug: `jre-1344-joseph-ledoux`

- **The Peterman Pod** — Meta Superintelligence Labs (MSL) Eng Director: Promo Hacking, Industry Shifts, Regrets | John White
  - 2026 · 43 分钟 · 40,220 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=aPfnP4iAIH8>
  - transcript: `transcripts/meta-superintelligence-labs-eng-director-promo.txt`
  - slug: `meta-superintelligence-labs-eng-director-promo`

- **The Diary of a CEO** — AI Experts Debate: The AI Labs Are Lying To Everyone, Is There A 99% Chance Of Human Extinction?
  - 2026 · 144 分钟 · 6,016,584 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=OhOmLqR5nN4>
  - transcript: `transcripts/ai-experts-debate-ai-labs-lying.txt`
  - slug: `ai-experts-debate-ai-labs-lying`

- **Mindscape (Sean Carroll)** — Episode 25: David Chalmers on Consciousness, the Hard Problem, and Living in a Simulation
  - 2018 · 82 分钟 · 107,503 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=Myl_gnRxh94>
  - transcript: `transcripts/david-chalmers-consciousness-hard-problem-living.txt`
  - slug: `david-chalmers-consciousness-hard-problem-living`

- **The Diary of a CEO** — AI Expert: Here Is What The World Looks Like In 2 Years! Tristan Harris
  - 2025 · 142 分钟 · 5,739,300 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=BFU1OCkhBwo>
  - transcript: `transcripts/ai-expert-here-world-looks-like.txt`
  - slug: `ai-expert-here-world-looks-like`

- **The Peterman Pod** — Uber Distinguished Eng: Unfair Promos, Influence, Engineering Regrets | Joakim Recht
  - 2025 · 86 分钟 · 39,281 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=feNh_ubBAMI>
  - transcript: `transcripts/uber-distinguished-eng-unfair-promos-influence.txt`
  - slug: `uber-distinguished-eng-unfair-promos-influence`

- **In Depth (First Round)** — How to be effective up and down the org chart | Matt MacInnis (Rippling, Inkling, Apple)
  - 2024 · 75 分钟 · 5,165 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=1vVvk9VwVEw>
  - transcript: `transcripts/be-effective-up-down-org-chart.txt`
  - slug: `be-effective-up-down-org-chart`

- **The Joe Rogan Experience** — Joe Rogan Experience #2549 - Jared Diamond
  - 2026 · 148 分钟 · 1,377,475 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=t6Jrww8kG24>
  - transcript: `transcripts/jre-2549-jared-diamond.txt`
  - slug: `jre-2549-jared-diamond`

- **The Diary of a CEO** — Doctor Tim Spector: The Shocking New Truth About Weight Loss, Calories & Diets | E209
  - 2023 · 96 分钟 · 5,441,861 播放 · 健康 / 体能（证据可查）
  - source: <https://www.youtube.com/watch?v=66hWntvp0_4>
  - transcript: `transcripts/doctor-tim-spector-shocking-new-truth.txt`
  - slug: `doctor-tim-spector-shocking-new-truth`

- **The Peterman Pod** — Creator of Lean: Handwritten Math Will Change Dramatically | Leonardo de Moura
  - 2026 · 68 分钟 · 36,880 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=KzdYKeAqWhY>
  - transcript: `transcripts/creator-lean-handwritten-math-will-change.txt`
  - slug: `creator-lean-handwritten-math-will-change`

- **Dwarkesh Podcast** — Why Leonardo was a saboteur, Gutenberg went broke, and Florence was weird – Ada Palmer
  - 2026 · 122 分钟 · 824,677 播放 · 历史 / 考古
  - source: <https://www.youtube.com/watch?v=PAIhVfGbREA>
  - transcript: `transcripts/leonardo-was-saboteur-gutenberg-went-broke.txt`
  - slug: `leonardo-was-saboteur-gutenberg-went-broke`

- **Huberman Lab** — The Science of Making & Breaking Habits
  - 2022 · 110 分钟 · 5,587,806 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=Wcs2PFz5q6g>
  - transcript: `transcripts/science-making-breaking-habits.txt`
  - slug: `science-making-breaking-habits`

- **The Joe Rogan Experience** — Joe Rogan Experience #2338 - Beth Shapiro
  - 2025 · 179 分钟 · 1,186,041 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=PsMH1-Bbqr0>
  - transcript: `transcripts/jre-2338-beth-shapiro.txt`
  - slug: `jre-2338-beth-shapiro`

- **The Diary of a CEO** — Child Attachment Expert: We're Stressing Newborns & It's Causing ADHD! Hidden Dangers Of Daycare!
  - 2025 · 159 分钟 · 5,148,882 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=cialLfVZqm4>
  - transcript: `transcripts/child-attachment-expert-re-stressing-newborns.txt`
  - slug: `child-attachment-expert-re-stressing-newborns`

- **Lex Fridman Podcast** — Joe Rogan: Comedy, Controversy, Aliens, UFOs, Putin, CIA, and Freedom | Lex Fridman Podcast #300
  - 2022 · 101 分钟 · 10,831,085 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=gk4tEO4jDUM>
  - transcript: `transcripts/joe-rogan-comedy-controversy-aliens-ufos.txt`
  - slug: `joe-rogan-comedy-controversy-aliens-ufos`

- **The Peterman Pod** — Creator of OCaml: Functional Programming, Formal Verification, Programming Languages | Xavier Leroy
  - 2026 · 84 分钟 · 35,613 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=9Cswiqrq6So>
  - transcript: `transcripts/creator-ocaml-functional-programming-formal-verification.txt`
  - slug: `creator-ocaml-functional-programming-formal-verification`

- **The Ezra Klein Show** — Yuval Noah Harari on Donald Trump’s Core Delusion | The Ezra Klein Show
  - 2026 · 115 分钟 · 1,086,798 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=9NCxS__rtAo>
  - transcript: `transcripts/yuval-noah-harari-donald-trump-s.txt`
  - slug: `yuval-noah-harari-donald-trump-s`

- **A Life Engineered** — Should You Leave Big Tech or Ride It Out? | Christophe Bisciglia
  - 2026 · 56 分钟 · 23,295 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=efC1_kSIGhA>
  - transcript: `transcripts/should-leave-big-tech-ride-out.txt`
  - slug: `should-leave-big-tech-ride-out`

- **Acquired** — Google Part I: Origins of Search. How the Best Business in Human History Happened (Audio)
  - 2025 · 219 分钟 · 109,662 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=v1nkN0sM2wc>
  - transcript: `transcripts/google-part-i-origins-search-best.txt`
  - slug: `google-part-i-origins-search-best`

- **The Diary of a CEO** — Dr K: We Are Producing Millions Of Lonely, Addicted, Purposeless Men & Women!
  - 2024 · 158 分钟 · 4,912,166 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=P1ALkQMfkjc>
  - transcript: `transcripts/k-producing-millions-lonely-addicted-purposeless.txt`
  - slug: `k-producing-millions-lonely-addicted-purposeless`

- **Mindscape (Sean Carroll)** — Mindscape 78 | Daniel Dennett on Minds, Patterns, and the Scientific Image
  - 2020 · 121 分钟 · 102,446 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=8yZw4wxvnVQ>
  - transcript: `transcripts/daniel-dennett-minds-patterns-scientific-image.txt`
  - slug: `daniel-dennett-minds-patterns-scientific-image`

- **The Peterman Pod** — OpenAI Codex Tech Lead: How His Career Grew And How He Uses Codex | Michael Bolin
  - 2026 · 80 分钟 · 32,181 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=hN5ZFzWFhhg>
  - transcript: `transcripts/openai-codex-tech-lead-his-career.txt`
  - slug: `openai-codex-tech-lead-his-career`

- **The Joe Rogan Experience** — Joe Rogan Experience #2554 - Carlo Rovelli
  - 2026 · 152 分钟 · 1,159,248 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=0MXllsmXWus>
  - transcript: `transcripts/jre-2554-carlo-rovelli.txt`
  - slug: `jre-2554-carlo-rovelli`

- **Conversations with Tyler** — Bob Spitz: Why the Rolling Stones Outlasted Everyone
  - 2026 · 62 分钟 · 13,961 播放 · 经济 / 跨学科
  - source: <https://www.youtube.com/watch?v=YzcuM5Q7a50>
  - transcript: `transcripts/bob-spitz-rolling-stones-outlasted-everyone.txt`
  - slug: `bob-spitz-rolling-stones-outlasted-everyone`

- **The Pragmatic Engineer** — How AI will change software engineering – with Martin Fowler
  - 2025 · 108 分钟 · 326,437 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=CQmI4XKTa0U>
  - transcript: `transcripts/ai-will-change-software-engineering-martin.txt`
  - slug: `ai-will-change-software-engineering-martin`

- **The Diary of a CEO** — Scott Galloway: We’re Raising The Most Unhappy Generation In History! Hard Work Doesn't Build Wealth
  - 2024 · 110 分钟 · 4,835,616 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=rKOx5qlLyaA>
  - transcript: `transcripts/scott-galloway-re-raising-most-unhappy.txt`
  - slug: `scott-galloway-re-raising-most-unhappy`

- **Huberman Lab** — How to Lose Fat with Science-Based Tools
  - 2021 · 113 分钟 · 5,585,801 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=GqPGXG5TlZw>
  - transcript: `transcripts/lose-fat-science-based-tools.txt`
  - slug: `lose-fat-science-based-tools`

- **The Peterman Pod** — New Grad to Principal Engineer (IC8) at Meta (Career Story) | Adrien Friggeri
  - 2026 · 56 分钟 · 28,180 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=2Sjzd9pt6Ts>
  - transcript: `transcripts/new-grad-principal-engineer-at-meta.txt`
  - slug: `new-grad-principal-engineer-at-meta`

- **The Joe Rogan Experience** — Joe Rogan Experience #2167 - Noland Arbaugh
  - 2024 · 96 分钟 · 1,104,596 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=Bfo2xIeaOAE>
  - transcript: `transcripts/jre-2167-noland-arbaugh.txt`
  - slug: `jre-2167-noland-arbaugh`

- **The Diary of a CEO** — World Leading Psychologist: How To Detach From Overthinking & Anxiety: Dr Julie Smith | E122
  - 2022 · 96 分钟 · 4,717,489 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=iLlrIi9-NfQ>
  - transcript: `transcripts/world-leading-psychologist-detach-from-overthinking.txt`
  - slug: `world-leading-psychologist-detach-from-overthinking`

- **Dwarkesh Podcast** — Richard Sutton – Father of RL thinks LLMs are a dead end
  - 2025 · 67 分钟 · 790,432 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=21EYKqUsPfg>
  - transcript: `transcripts/richard-sutton-father-rl-thinks-llms.txt`
  - slug: `richard-sutton-father-rl-thinks-llms`

- **The Peterman Pod** — Mozilla Firefox CTO: Chrome vs Firefox and Distinguished Eng Promos
  - 2025 · 95 分钟 · 27,582 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=KhJgI9u47kI>
  - transcript: `transcripts/mozilla-firefox-cto-chrome-vs-firefox.txt`
  - slug: `mozilla-firefox-cto-chrome-vs-firefox`

- **Lex Fridman Podcast** — Donald Hoffman: Reality is an Illusion - How Evolution Hid the Truth | Lex Fridman Podcast #293
  - 2022 · 196 分钟 · 10,409,362 播放 · 演化 / 生物
  - source: <https://www.youtube.com/watch?v=reYdQYZ9Rj4>
  - transcript: `transcripts/donald-hoffman-reality-illusion-evolution.txt`
  - slug: `donald-hoffman-reality-illusion-evolution`

- **Acquired** — Google Part II: Alphabet (Audio)
  - 2025 · 251 分钟 · 78,248 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=QhAftC_zFr8>
  - transcript: `transcripts/google-part-ii-alphabet.txt`
  - slug: `google-part-ii-alphabet`

- **The Diary of a CEO** — An AI Expert Warning: 6 People Are (Quietly) Deciding Humanity’s Future!
  - 2025 · 124 分钟 · 4,181,562 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=P7Y-fynYsgE>
  - transcript: `transcripts/ai-expert-warning-people-deciding-humanity.txt`
  - slug: `ai-expert-warning-people-deciding-humanity`

- **The Joe Rogan Experience** — Joe Rogan Experience #2121 - Jonathan Haidt
  - 2024 · 121 分钟 · 944,170 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=jOC-RyoBcbQ>
  - transcript: `transcripts/jre-2121-jonathan-haidt.txt`
  - slug: `jre-2121-jonathan-haidt`

- **Mindscape (Sean Carroll)** — Mindscape 158 | David Wallace on The Arrow of Time
  - 2021 · 108 分钟 · 96,049 播放 · 物理 / 宇宙学
  - source: <https://www.youtube.com/watch?v=ZusCQdM6ovw>
  - transcript: `transcripts/david-wallace-arrow-time.txt`
  - slug: `david-wallace-arrow-time`

- **The Peterman Pod** — Frontline Manager at Meta to Senior Director at Snapchat in 3 Years (Career Story)
  - 2025 · 42 分钟 · 23,366 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=BHlko_Mg-Jk>
  - transcript: `transcripts/frontline-manager-at-meta-senior-director.txt`
  - slug: `frontline-manager-at-meta-senior-director`

- **Making Sense (Sam Harris)** — Is AI Already Conscious? (FULL EPISODE)
  - 2026 · 91 分钟 · 222,886 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=DRbZyuY8EN8>
  - transcript: `transcripts/ai-already-conscious.txt`
  - slug: `ai-already-conscious`

- **The Diary of a CEO** — Secret Buddhist Practice To Stop Self Hate & Overthinking!
  - 2025 · 111 分钟 · 3,592,362 播放 · 哲学 / 意识
  - source: <https://www.youtube.com/watch?v=vIbLQQ1i56Y>
  - transcript: `transcripts/secret-buddhist-practice-stop-self-hate.txt`
  - slug: `secret-buddhist-practice-stop-self-hate`

- **Huberman Lab** — Diet & Nutrition for Mental Health | Dr. Chris Palmer
  - 2022 · 183 分钟 · 5,335,703 播放 · 神经科学 / 心理
  - source: <https://www.youtube.com/watch?v=xjEFo3a1AnI>
  - transcript: `transcripts/diet-nutrition-mental-health-chris-palmer.txt`
  - slug: `diet-nutrition-mental-health-chris-palmer`

- **The Peterman Pod** — GoogleX Chief Scientist: Imposter Syndrome, Career Growth, Project Taste | Carey Nachenberg
  - 2025 · 71 分钟 · 22,403 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=zsoDJXTaahk>
  - transcript: `transcripts/googlex-chief-scientist-imposter-syndrome-career.txt`
  - slug: `googlex-chief-scientist-imposter-syndrome-career`

- **In Depth (First Round)** — Why great leaders make themselves obsolete | Eric Sager (COO, Plaid)
  - 2026 · 70 分钟 · 9,127 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=QVB6LRTeIms>
  - transcript: `transcripts/great-leaders-make-themselves-obsolete-eric.txt`
  - slug: `great-leaders-make-themselves-obsolete-eric`

- **The Joe Rogan Experience** — Joe Rogan Experience #2467 - Michael Pollan
  - 2026 · 143 分钟 · 891,738 播放 · 意识 / 心智
  - source: <https://www.youtube.com/watch?v=5QQun2pDQEs>
  - transcript: `transcripts/jre-2467-michael-pollan.txt`
  - slug: `jre-2467-michael-pollan`

- **The Diary of a CEO** — AI AGENTS DEBATE: These Jobs Won't Exist In 24 Months!
  - 2025 · 152 分钟 · 3,529,366 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=JMYQmGfTltY>
  - transcript: `transcripts/ai-agents-debate-these-jobs-won.txt`
  - slug: `ai-agents-debate-these-jobs-won`

- **The Ezra Klein Show** — What Trump’s Tariffs Will Actually Do | The Ezra Klein Show
  - 2025 · 51 分钟 · 983,981 播放 · 政治 / 社会
  - source: <https://www.youtube.com/watch?v=DhabG-dyQu0>
  - transcript: `transcripts/trump-s-tariffs-will-actually-do.txt`
  - slug: `trump-s-tariffs-will-actually-do`

- **A Life Engineered** — Why The Best Reinvent Themselves Every 2 Years | Carlos Arguelles
  - 2025 · 49 分钟 · 18,152 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=_ToZs0OVAUs>
  - transcript: `transcripts/best-reinvent-themselves-every-years-carlos.txt`
  - slug: `best-reinvent-themselves-every-years-carlos`

- **The Peterman Pod** — Ex-Head of Eng at Instagram: Career Regrets and Learnings | James Everingham
  - 2026 · 58 分钟 · 20,624 播放 · 职业 / 管理
  - source: <https://www.youtube.com/watch?v=VIF5Fm8NdE8>
  - transcript: `transcripts/ex-head-eng-at-instagram-career-regrets.txt`
  - slug: `ex-head-eng-at-instagram-career-regrets`

- **Conversations with Tyler** — David Brooks on Audacity, AI, and the American Psyche (Live at @92ndStreetY)
  - 2025 · 74 分钟 · 13,257 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=I8Z50JuysNg>
  - transcript: `transcripts/david-brooks-audacity-ai-american-psyche.txt`
  - slug: `david-brooks-audacity-ai-american-psyche`

- **The Pragmatic Engineer** — The third golden age of software engineering – thanks to AI, with Grady Booch
  - 2026 · 77 分钟 · 350,439 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=OfMAtaocvJw>
  - transcript: `transcripts/third-golden-age-software-engineering-thanks.txt`
  - slug: `third-golden-age-software-engineering-thanks`

- **The Diary of a CEO** — Brain Experts WARNING: Watch This Before Using ChatGPT Again! (Shocking New Discovery)
  - 2025 · 92 分钟 · 3,492,027 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=5wXlmlIXJOI>
  - transcript: `transcripts/brain-experts-warning-watch-before-using.txt`
  - slug: `brain-experts-warning-watch-before-using`

- **The Joe Rogan Experience** — Joe Rogan Experience #2117 - Ray Kurzweil
  - 2024 · 123 分钟 · 870,562 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=w4vrOUau2iY>
  - transcript: `transcripts/jre-2117-ray-kurzweil.txt`
  - slug: `jre-2117-ray-kurzweil`

- **Dwarkesh Podcast** — Ilya Sutskever (OpenAI Chief Scientist) — Why next-token prediction could surpass human intelligence
  - 2023 · 47 分钟 · 784,549 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=Yf1o0TQzry8>
  - transcript: `transcripts/ilya-sutskever-next-token-prediction-could-surpass.txt`
  - slug: `ilya-sutskever-next-token-prediction-could-surpass`

- **Lex Fridman Podcast** — Brett Johnson: US Most Wanted Cybercriminal | Lex Fridman Podcast #272
  - 2022 · 227 分钟 · 9,806,748 播放 · 思想 / 访谈
  - source: <https://www.youtube.com/watch?v=cC1LFC0KFSw>
  - transcript: `transcripts/brett-johnson-us-most-wanted-cybercriminal.txt`
  - slug: `brett-johnson-us-most-wanted-cybercriminal`

- **Acquired** — Google Part III: The AI Company. Google is amazingly well-positioned... will they win in AI? (Audio)
  - 2025 · 246 分钟 · 127,203 播放 · 商业 / 投资
  - source: <https://www.youtube.com/watch?v=lCEB7xHer5U>
  - transcript: `transcripts/google-part-iii-ai-company-google.txt`
  - slug: `google-part-iii-ai-company-google`

- **Mindscape (Sean Carroll)** — Mindscape 253 | David Deutsch on Science, Complexity, and Explanation
  - 2023 · 102 分钟 · 87,928 播放 · 复杂性 / 系统
  - source: <https://www.youtube.com/watch?v=ldgK7EhEnto>
  - transcript: `transcripts/david-deutsch-science-complexity-explanation.txt`
  - slug: `david-deutsch-science-complexity-explanation`

- **The Peterman Pod** — Turing Award Winner: Early AI, LLM Predictions, Causality | Judea Pearl
  - 2026 · 87 分钟 · 18,434 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=FleTXB1fAcQ>
  - transcript: `transcripts/turing-award-winner-early-ai-llm.txt`
  - slug: `turing-award-winner-early-ai-llm`

- **The Diary of a CEO** — Former Netflix CEO: “Hard Work Does Not Matter!” A $278 Billion Company Wasn’t Built On Hard Work!
  - 2024 · 121 分钟 · 2,847,256 播放 · 商业 / 投资 / 职业
  - source: <https://www.youtube.com/watch?v=HSVbD7RhOHU>
  - transcript: `transcripts/former-netflix-ceo-hard-work-does.txt`
  - slug: `former-netflix-ceo-hard-work-does`

- **Huberman Lab** — Dr. Andy Galpin: Optimal Nutrition & Supplementation for Fitness | Huberman Lab Guest Series
  - 2023 · 185 分钟 · 5,314,785 播放 · 健康 / 体能
  - source: <https://www.youtube.com/watch?v=q37ARYnRDGc>
  - transcript: `transcripts/andy-galpin-optimal-nutrition-supplementation-fitness.txt`
  - slug: `andy-galpin-optimal-nutrition-supplementation-fitness`

- **The Joe Rogan Experience** — Joe Rogan Experience #2184 - Sara Imari Walker
  - 2024 · 165 分钟 · 758,373 播放 · 复杂性 / 系统
  - source: <https://www.youtube.com/watch?v=6o8OFTrSTpk>
  - transcript: `transcripts/jre-2184-sara-imari-walker.txt`
  - slug: `jre-2184-sara-imari-walker`

- **The Peterman Pod** — Turing Award Winner: The Invention of Public Key Cryptography | Martin Hellman
  - 2026 · 61 分钟 · 9,614 播放 · 计算机 / 系统
  - source: <https://www.youtube.com/watch?v=AZLOETBCQM4>
  - transcript: `transcripts/turing-award-winner-invention-public-key.txt`
  - slug: `turing-award-winner-invention-public-key`

- **The Diary of a CEO** — Godfather of AI: We Have 2 Years Before Everything Changes!
  - 2025 · 100 分钟 · 2,521,992 播放 · 人工智能
  - source: <https://www.youtube.com/watch?v=zQ1POHiR8m8>
  - transcript: `transcripts/godfather-ai-have-years-before-everything.txt`
  - slug: `godfather-ai-have-years-before-everything`
