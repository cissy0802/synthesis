# FRESHNESS — hub-coverage-audit

体检日期：2026-12-01 · 覆盖式文件，只保留最新一次。
生成者：`hub-coverage-audit`（本地只读体检）。本次**没有改任何稿子或登记表**，只写了这一个文件。

---

## 1. 登记缺口

脚本报了 3 个 ❌。查下来 **2 处是真缺口（都只缺 caps 守卫）**，1 处是误报。hub 卡片、搜索索引、sitemap 三处，所有已上线内容站都齐了。

| 仓 | 脚本报缺 | 实际状态 | 修法 |
|---|---|---|---|
| `podcast-deepread` | verify-routine-caps | **真缺**。10-13 首发，Pages `built`，写作 routine `trig_014scDare6f1Dwgtep9Z4SiA`（每天 13:00 UTC，enabled）。上个月提醒过的那五处 hub 登记都补上了，只有守卫没补 | 在 `~/.claude/scheduled-tasks/verify-routine-caps/SKILL.md` 的「特例：slug 封顶型」表里加一行 `- podcast-deepread \| pod \| trig_014scDare6f1Dwgtep9Z4SiA`，并把这一行加进下面那段 Python 的仓列表。⚠️ **加之前必须先处理反向越界**，见下面的说明 |
| `ai-dev-daily` | verify-routine-caps | **真缺，但该补的是豁免，不是守卫行**。11-12 开站，Pages `built`，routine `trig_01Xuvoj4uEDauUmSiPMm8kvh`（每天 05:00 UTC）。它是「按类别持续修订的知识库」（见该仓 CLAUDE.md），没有 TOPICS 封顶，caps 守卫没有东西可以判 | 在 verify-routine-caps/SKILL.md 正文写一句书面豁免（理由：持续修订型，没有计划封顶），或者加进 `audit.py` 的 `KNOWN_EXEMPT`。这样脚本下个月就不会再报 |
| `career-radar` | hub 卡片、搜索索引、sitemap、caps 守卫 | **误报**。README 写明「私有，仅本地，没有 remote，永远不要 push，也不要接进 hub」。目录里只有 README.md / THREADS.md，由本地任务 `ai-governance-radar` 每月写一份 | 把它加进 `audit.py` 的 `INFRA` 集合（第 19 行）。**千万别给它补任何 hub 登记** |

**podcast-deepread 加守卫之前要先处理的事。** 我按守卫里那段 Python 的口径试算了一次（`slug: \`…\`` 正则，中缀 `pod`），结果是 pub 29 / plan 209 / remaining 184，**但 reverse = 4**：

- `amazon-vp-corporate-politics-work-win`、`amazon-vp-questions-corporate-politics-but`、`amazon-vp-stack-ranking-pips-working`：这三页已经发布，但在仓里任何 `.md` 都查不到它们的 slug。看名字应该是 Ethan Evans 专题那条线（routine `trig_011DpqseQzV9fecZTuVcgvqj`，已停用）写出来的，不在 TOPICS 清单里。
- `any_austin-hermeneutics-video-games`：TOPICS.md 第 111 行**有**这个 slug，只是含下划线，守卫的 `[a-z0-9-]+` 正则匹配不到。

守卫的规程是「出现反向越界就停 routine」。如果直接加那一行，**第二天它就会把一个正常运行、还剩 184 期的 routine 停掉**。所以要先做两件事：(a) 守卫正则改成 `[a-z0-9_-]+`；(b) 那三页 Amazon VP 要么在 TOPICS.md 里补登记，要么在守卫里写明「Ethan 专题页不算」。做完这两件再加那一行。

- 磁盘 49 个仓：脚本算出内容站 42 个，非内容站 7 个。去掉误报 career-radar，内容站 41 个，hub 三处登记全齐，Pages 全部 `built`。
- caps 守卫的书面豁免仍是 7 个：cross-ref-sync、deep-reading、deep-research、mental-models、monthly-frontier、synthesis、weekly-digest。

---

## 2. 可增补的合成文

脚本报了 7 篇（syn-1 到 syn-7），共 31 个候选页。我按命中数排序后，读了可能写进去的那些源页的相关段落，也读了合成文里对应的那一节。结论是 **7 篇里有 6 篇值得增补**，syn-5 不值得。

### syn-3《合作》—— 🔴 最优先：这是一次纠错，不只是增补

**`/deep-research/axelrod-tournament-deep.html`（10-31 新增）→ §3「第二本账：记在重复的名下」开头那段锦标赛叙述**

现在这一段写的是：以牙还牙「连赢两届，靠的是四条原则」，然后讲了噪声和「一场单挑都没赢过」。Deep Research 那一页用一手材料把这个故事拆开核对了。和本段直接冲突、必须写进去的有四点：

1. **差距在哪一侧。** 第一届 TFT 只比第二名高 0.82%。真正大的差距在「善良规则」（471.8–504.5）和「不善良规则」（最高 401）之间。所以这场比赛最硬的结论是「不先背叛」这一类规则赢了，不是 TFT 这一条赢了。这正好支撑本节「拿的是总收成」那个论点，而且比现在的写法更硬。
2. **TFT 赢得很依赖环境。** 互相背叛的收益从 1 改成 2，它就掉到第四。主办方寄出去的示例程序 TF2T 没人提交，可放进那个环境里能拿 532 分。2025 年用原始 Fortran 重跑 25,000 次，TFT 只在约 63% 的种子下夺冠。
3. **「占领种群」是外推出来的。** Axelrod 本人 1988 年已经改口。生态模拟是 63 条固定规则的封闭复制动态，从它推不出 ESS。
4. **噪声下赢的是更宽容的变体。** 本节已经提到「慷慨的以牙还牙」，可以补上这个深链作出处。

易读版 `axelrod-tournament-plain.html` 和深入版内容重合，**只深链深入版，易读版写进 `evaluated_rejected`**（理由：重复）。

**可选：`/deep-reading/federalist-papers-read125.html`（11-05）→ §4「第三本账：可信承诺」**。麦迪逊「野心必须用来对抗野心」，是把可信承诺做成制度结构的样板。还有一句「连承诺都兑现不了的弱政府同样侵害自由」，可以和承诺那一节呼应。不加也不缺。

### syn-2《进化博弈》—— 🔴 同一页，同一处纠错

**`/deep-research/axelrod-tournament-deep.html` → §1「底牌」里讲以牙还牙的那一句**

现在原文是「Axelrod 的计算机锦标赛反复证明……这四条原则在重复博弈中赢过了一切复杂策略」。按上面那一页，「反复证明」「赢过一切」都说过头了。建议改成「善良、可报复的那一类规则整体胜出，TFT 是其中最简单的代表」，并补深链。只改一两句，不用新增内容。

### syn-1《熵》—— 🔴 两页互相印证，补的是一个现在完全空着的问题

**`/talk-deepread/sean-carroll-arrow-of-time-talk46.html`（11-01）→ §2「物理：熵是一个能数出来的数」末尾**

§2 现在讲了熵为什么增加，却没讲**熵一开始为什么那么低**（全文「引力」0 处，「过去假说」0 处）。Carroll 这一页的主线就是这个问题。他引了费曼「出于某种原因，宇宙曾经熵非常低」，还有一组很硬的数字：可观测宇宙普通物质的熵约 10⁸⁸，超大质量黑洞合起来约 10¹⁰¹，理论上限约 10¹²¹，今天比上限低 10²² 倍。这页还交代了「宇宙母鸡」后来的结局：2013 年被 Vilenkin 证明仍需要低熵边界，2014 年 Carroll 自己拆了涨落机制。**问题站住了，答案悬着**，正好可以接 §8「推理在哪里停下」。

**`/podcast-deepread/roger-penrose-spacetime-consciousness-universe-pod26.html`（11-05）→ §5「生命：有序是借来的」那段太阳光子的熵差**

Penrose 补的是关键的一环：**对引力来说，均匀恰恰是低熵**。CMB 在物质这一侧已经接近最大熵，引力自由度几乎没被动用过。太阳是「冷天空上的一个热点」，地球上一切局部有序，花的都是宇宙开端留下的这笔低熵存款。§5 现在讲到「地球从太阳接收低熵光子」就停了，这一页能把账一直追溯到大爆炸。

⚠️ 注意：`/physics/big-bang-day28.html` 之前被写进过 syn-1 的 `evaluated_rejected`。如果当时放弃它，是因为「本文不进宇宙学」，那这两页也该一起放弃。我判断它们值得写，是因为讲的是熵本身的起点问题，不是宇宙学史。这个由 BigCat 决定。

### syn-6《记忆》—— 🔴 一处纠错，加一处补强

**`/talk-deepread/loftus-false-memory-talk25.html`（10-07）→「人这边：仓库里根本没有那份录像」里「约四分之一的成年被试记起商场走丢」那句**

这个数字现在有争议，正文却把它当成定论在用。页面里写清楚了：原研究只有 24 人，作者自己说这只是「存在性证明」；2023 年预注册复制得到 35%；2024 年 Andrews & Brewin 逐字重读访谈稿，推算真正的假记忆只有约 4%；2025 年 Loftus 等人回应说「会发生才是重点」。建议把那句改成「会发生、但比例在吵」，并补深链。这也是「推理在哪里停下」的现成例子。

**`/nobel-prizes/physics-2024-neural-networks-prize1.html`（10-12）→「机器这边：三样东西都被叫做记忆」**

本文现在只在 Topic 4 的源页卡片里提到 Hopfield 网络，正文没有展开。诺奖页给了两件正文用得上的东西：(1) 内容寻址，也就是「记忆是地形里的洼地，残缺输入顺着坡流回去」；(2) 2020 年的现代 Hopfield 网络证明，Transformer 注意力的那一步更新和「拉进最近的记忆洼地」是同一个更新。第 2 点能把「机器这边」和「同一件事」两节连起来。

**可选（加一处即可）：**
- `/talk-deepread/oakley-procrastination-memory-talk42.html`（10-28）→「中间那条线：费力想起来的才算数」。间隔重复有一项汇总 317 个实验的元分析支撑；但「睡觉洗脑子」2024 年被另一项小鼠实验正面顶回去了。正文提到睡眠的四处，可以借这页校准一下。
- `/neuroscience/story-memory-topic49.html`（10-09）→「人这边」。讲事件边界（海马的「存档峰」），还有「记得牢的代价是大意留下、细节被改写」。和重构论同向。

**建议写进 `evaluated_rejected`**（读过，只是顺带提到记忆这个词）：`oakley-chunking-talk41`（提取练习已经由 learning-science-day24 覆盖）、`beloved-read108`、`beloved-novel88`、`ficciones-read114`、`solaris-novel116`、`literature-2022-ernaux-prize24`（这五页是文学里的记忆母题）、`boroditsky-language-thought-talk62`、`tech-blog-blog51`、`waldinger-good-life-talk55`（只有「女性记忆」那一条结果）、`medicine-2026-optogenetics-prize2`（「记忆可以被种进去」已经由 Topic 4 覆盖）、`knowing-doing-gap-read973`、`evolutionary-theory-economic-change-read964`（组织记忆）、`book-of-life-read1011`。

### syn-7《因果》—— 🔴 两页

**`/nobel-prizes/economics-2021-natural-experiments-prize30.html`（11-11）→「推理在哪里停下」**

「五种填法」已经讲了自然实验、工具变量和双重差分，这一页不必重复。它补的是本文还没有的一刀：**LATE**。效果因人而异时，自然实验只能告诉你「被推力推动的那群人」的平均效果；对怎样都会读完书、怎样都会早退的人，数据保持沉默。页面开头那句「一个因果结论最诚实的样子，是先说清它只对哪些人成立」，正好放进「推理在哪里停下」。另外还有两个可以顺手带上的点：A/B 测试里「随机邀请」就是一个工具变量；2020 年有研究发现，用 DID/IV 的论文比随机实验更常有 p-hacking 的痕迹。

**`/talk-deepread/waldinger-good-life-talk55.html`（11-10）→「两次反转」或「怎么用它」**

这是一个完整的相关被说成因果的案例。哈佛 75 年追踪，TED 播放五千万次。可同一项研究 1998 年就发现，控制住 50 岁时的酗酒、吸烟和抑郁以后，社会支持和健康的关联被大幅削弱。2024 年用英国生物银行做的遗传学分析，26 种疾病里有 20 种不像因果。这页把混杂和「斜坡上更高一档的证据」都演示了一遍。如果开篇「两次反转」想再加一个家喻户晓的例子，这页最合适。否则就放进「怎么用它」当练习题。

**建议写进 `evaluated_rejected`**：`dying-for-a-paycheck-read975`（同样是观察性混杂的例子，和 Waldinger 重复，后者证据层级更全）、`story-memory-topic49`（讲的是故事里的因果连接怎么帮记忆，不是因果推断）、`chaoseng-ch13-roi-of-chaos-engineering-book145`。

### syn-4《自我》—— 🔴 一页正中靶心

**`/deep-reading/why-buddhism-is-true-read956.html`（10-12）→「承重的那一处：主宰义，和它的实验版」**

这一节的论点是：《无我相经》的主宰义是一条可以检验的判据，橡皮手是它的实验版。赖特这本书**做的是同一件事**，只是走的另一条实验路线。他也从《无我相经》的「控制」标准出发，接上进化心理学的模块化心智（库兹班说意识里的「我」更像白宫新闻发言人，不是 CEO）。他的结论是「无我」不是说你不存在，而是说**那个掌控一切的 CEO 不存在**。这是主宰义的第二个实证版本，而且是从心智结构这一层，不是身体归属这一层。写的时候守住页面自己标注的那条：启动实验受复现危机冲击，要打折扣。

**可选：`/deep-reading/waking-up-read989.html`（11-04）→「五条判据」第一问（说的是哪一层？）或「同一种静默」**

哈里斯拿裂脑实验和加扎尼加的「解释器」说明叙事自我是事后编出来的，正好是「叙事层」的一个硬例子。他还批评渐修会加固「一个在修行的我」，和「同一种静默，两个相反的结论」有张力。两处挑一处就够了。

### syn-5《注意力》—— 不建议增补

**`/deep-reading/power-of-now-read982.html`（11-04）→ 建议写进 `evaluated_rejected`。** 它能放的位置只有「还有一种注意力，它根本不谈吞吐量」这一站。那一站已经有薇依和《四千周》，托利的「临在」没有论证、也没有证据，加进去只会把那一站拉低。上个月 meditation-plan 和 deep-work 也是因为同类原因放弃的。

---

## 3. 顺带发现的异常

1. **hub 仓本地和 origin 分叉了**（ahead 1 / behind 3），`git pull --ff-only` 失败。本地多出的提交是 `775d0cfc TTS: follow in-page jumps`（只改了 `i18n-tts.js`，**还没 push**）；origin 上多出的是两次 Quiz bank 和一次月度前沿刷新。`generate_hub.py`、`build-search.yml`、`sitemap.xml` 三个文件两边一致，所以本次 Part A 结论不受影响。我没有 rebase 也没有 push，需要 BigCat 决定这个提交怎么处理。
2. **`audit.py` 建议改两处**（没动手）：`INFRA` 加 `career-radar`；`KNOWN_EXEMPT` 加 `ai-dev-daily`，或者在 caps SKILL.md 写书面豁免。
3. 上个月记下的两件事这次**没有核实**：syn-1、syn-5 的 TTS 重烧，以及 syn-3 那 5 个 R2 孤儿。原因是本 session 没有 R2 凭据。syn-1 / syn-5 中文篇幅超过 6000 字那件事也还悬着。如果这次再增补 syn-1，会更长。
4. 登记表里有、磁盘上没有的名字：无。

---

## 小结

- 登记缺口 **2** 处，都只缺 caps 守卫：
  - `podcast-deepread`：加一行守卫，但要先修 slug 正则，再处理 3 页 Amazon VP 的反向越界，否则守卫会误停这个 routine。
  - `ai-dev-daily`：该写书面豁免。
  - 另有误报 1 处，`career-radar` 应加进 `INFRA`。
- 建议增补 **6** 篇：
  - **syn-3、syn-2**：Axelrod 深入版，**纠正**「TFT 赢过一切 / 占领种群」的说法。
  - **syn-1**：Carroll 进 §2，Penrose 进 §5，补上「起点为什么低熵」。
  - **syn-6**：Loftus 纠正「四分之一」，Hopfield 诺奖进「机器这边」。
  - **syn-7**：LATE 进「推理在哪里停下」，Waldinger 进「两次反转」或「怎么用它」。
  - **syn-4**：赖特进「承重的那一处」。
- syn-5 不增补，《当下的力量》建议写进 `evaluated_rejected`。各篇该放弃的候选已经在上面逐条列出。
