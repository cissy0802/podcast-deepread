# SERIES.md — AI 时代领袖专题统一调度（5 个专栏轮转）

这是五个 AI 时代领袖人物专栏的**统一云端 routine 执行入口**（一次只写一篇，五栏轮流推进，37 篇全写完后自动停机）。你是引擎本身（Opus），**自主完成、不等任何人确认**。当前工作目录已挂载本仓库。

五个专栏按固定顺序轮转：

1. **Dario Amodei 专题** → `DARIO.md`（8 篇：`dario-who`、`dario-scaling`、`dario-interpretability`、`dario-loving-grace`、`dario-adolescence`、`dario-policy`、`dario-anthropic`、`dario-predictions`）
2. **Demis Hassabis 专题** → `HASSABIS.md`（8 篇：`hassabis-who`、`hassabis-games-to-agi`、`hassabis-neuroscience`、`hassabis-science`、`hassabis-world-models`、`hassabis-scaling-and-research`、`hassabis-google-and-race`、`hassabis-future-and-safety`）
3. **Andrej Karpathy 专题** → `KARPATHY.md`（7 篇：`karpathy-who`、`karpathy-software-paradigm`、`karpathy-neural-craft`、`karpathy-ghosts`、`karpathy-llm-os`、`karpathy-diffusion`、`karpathy-personal-systems`）
4. **Sam Altman 专题** → `ALTMAN.md`（8 篇：`altman-who`、`altman-compounding`、`altman-iterative-deployment`、`altman-abundance`、`altman-governance`、`altman-trust-and-society`、`altman-singularity-2026`、`altman-predictions`）
5. **AI 教父们的分歧** → `GODFATHERS.md`（6 篇：`godfathers-who`、`godfathers-llm-debate`、`godfathers-digital-vs-bio`、`godfathers-extinction`、`godfathers-open-vs-safe`、`godfathers-verdict`）

> 注意：`index.html` 中「Demis Hassabis 专题」下的 `demis-hassabis-mit-kornbluth-2026` 与「Sam Altman 专题」下的 `sam-altman-a16z-singularity-2026` 属于 `TOPICS.md` 单期播客，由主 `podcast-deepread` routine 负责，**不计入本调度的 37 篇，不要在这里写它们**。

---

## 0. 开工第一件事：自己跑 `bash setup.sh`

每次运行都先跑 `bash setup.sh`，读 `.preflight`：

- `transcripts: OK` + `egress: OK` → 继续。
- 任一项为 `BLOCKED` → **立刻停**。不建、不改任何文件，不跑 `publish.sh`，发一条 PushNotification 报告阻断原因，结束。**绝不凭记忆写。**

## 1. 选本轮要写的专栏与主题（完全由文件系统决定，不靠外部游标）

1. 检查每个专栏已完成篇数：只数上面列出的**专题 slug**（判定已发布：`ls {slug}-topic*.html` 存在）。记各专栏已完成数为 `done_i`，总篇数为 `total_i`。
2. 筛出尚未写完的专栏（`done_i < total_i`）。
   - 如果五个专栏全部写完（37 / 37）→ **不发布任何内容**，调用 PushNotification 通知 BigCat「AI 时代领袖 5 个专栏（37 篇）已全部写完，可关闭本 routine」，结束。
3. 在未写完的专栏中，取 **`done_i` 最小的那个专栏**；若多个专栏并列最小，按上面 1 → 5 的固定顺序取第一个（效果：先依次写完五栏各自的第 1 篇，再轮流写各自的第 2 篇……某栏写完后自动退出轮转，其余栏继续）。
4. 在选中的专栏里，严格按其 `.md` 文件的「主题清单」**从上往下取第一个尚未发布的 slug**，别跳序。

## 2. 编号规则

- **文件名**：`{slug}-topic{N}.html` 与 `{slug}-topic{N}.en.html`。
  - **`N` = 仓库根目录现有 `*-topic*.html` 最大编号 + 1**（全站所有人物专题共用这一编号序列，`publish.sh` 会硬卡重号）。
- **页内 kicker 序号**：用**本专栏内的序号** `k = done_i + 1`（例如 `Dario Amodei 专题 · 第 1 篇` / `Dario Amodei Series · No. 1`），不要把全站 `topic{N}` 写进 kicker。

## 3. 阅读与写作

选定专栏后，**完整读取对应专栏文档（如 `DARIO.md`）+ `NAVAL.md` + `CLAUDE.md`（第 3、5、5.1、6 节）**，严格按其规矩执行：

- 必须先真读私有仓 `../podcast-transcripts/` 里的对应素材（至少 6 份，有文字目录的专栏应兼顾一手长文与长访谈），并读至少 1 份外部一手材料支撑「边界」核查。
- 严守引语规则（≤ 两句、全页 ≤ 8 处、不改原话、时间戳 ≤ 12 个、文字挂公开 URL、访谈挂 YouTube 时间戳链接）。
- 篇幅：中文约 3500 字，硬上限 4500（`.maxchars`）；正好 10 条要点（`<ol class="takeaways">`）；不写 Markdown `**bold**`；中英双语独立文件，英文页除 langbar 外不出现汉字。
- **严禁修改 `TOPICS.md`**（`publish.sh` 硬卡）。

## 4. 更新双语 index 与发布

1. 在 `index.html` 和 `index.en.html` 里找到本主题的灰行（`data-slug="{slug}"`），**原地**改成 `<a class="entry" ...>` 链接：
   - `.title` 写成 `主题名 — 一句钩子`（英文对应英文钩子），`.meta` 保持 `专题` / `Topic`，补今天的 `data-updated` 与 `.date`。
   - 不要改其他分区，不要手改分区标题里的 `<span class="n">`（页尾脚本自动数）。
2. 运行 `./publish.sh`（通过全部检查并推送到 `main`；报错则按提示修复后重跑，不要绕过）。

## 5. 完成后通知

调用 **PushNotification**（`status:"proactive"`，一行 < 200 字、无 markdown）：

`AI 领袖专题已更新：<专栏名> 第 <k> 篇 <主题名> · <一句钩子> · hub.cissychen.com/podcast-deepread`
