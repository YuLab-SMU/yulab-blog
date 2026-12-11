---
title: 有了 AI Agent，为啥还是忍不住打开 RStudio？
date: 2026-12-11
author: 夏永和
description: AI 时代，我们需要一个怎样的 RStudio？我们正在做 Rho——既是研究者熟悉的四窗格工作台，也是 AI Agent 驱动活会话、交互图表、原位便利贴与分层证据图谱的共享画板。
tags:
  - Rho
  - Agent
  - RStudio
  - 数据分析
---

> AI 时代，我们需要一个怎样的 RStudio 用起来才爽

![封面图：在同一张敞开的页面上，图表里的点、数据表的对应行与一旁的终端连成一体](../assets/rstudio-for-ai-era/00-cover.jpg)

2011 年，RStudio 发布了第一个桌面版。此后十几年里，大多数做生物信息学、统计学、生态学分析的人，每天的工作现场就是那四个窗格：左上写脚本，左下跑控制台，右上看内存里的对象，右下翻看刚画出来的图。

![RStudio 经典的四窗格工作台](../assets/rstudio-for-ai-era/rstudio-panes.png)

*图 1：RStudio 经典的四窗格工作台（Source、Console、Environments、Output），把代码、会话、内存对象和图表放进了同一个视线平面。*

RStudio 当年能成为一代人的默认工作台，原因很具体。VS Code 或 JetBrains 这类软件工程 IDE 围绕静态源码文件转，核心循环是改代码、编译、跑测试，内存状态用完即弃。

数据分析不一样。分析人员事先并不知道第 50 行代码该怎么写，必须先按下 `Cmd + Enter`，看清前 20 行生成的 `data.frame`、`DESeqDataSet` 或 `Seurat` 对象长什么样，有没有批次偏移和离群样本，才能决定下一步怎么做。RStudio 把人放进了活着的 R 会话里，代码、内存变量、表格和统计图形处在同一个平面上。

但过去两三年，当我们把 Claude Code、Codex 这些 Agent 真正拉进日常科研和开发任务时，这套用了十几年的工作流裂成了两半：一边离不开 AI 写代码、查报错的速度，另一边真到看数据、调图、理思路的时候，手还是会忍不住去点开 RStudio。

看着现有工具在真实分析任务里反复撞墙，我觉得是时候认真想一想：AI 时代，我们到底需要一个怎样的 RStudio？

我的答案很直接，它应该是我们正在做的 **Rho**。

兼容并包，承前启后。如果只看第一眼，Rho 当然可以和 RStudio 看起来几乎一个样：

![Rho 中的四窗格布局](../assets/rstudio-for-ai-era/rho-panes.png)

*图 2：Rho 中的四窗格布局（实拍）。以真实的 `airway` RNA-seq 差异表达分析为例：左上 `airway_volcano.R` 脚本，左下活着的 R 4.5.2 Notebook（标出 `Read volcano_plot from R 3`，存盘的 `results/airway_volcano.png` 已把 16,596 个基因点绑回原表行），右上内存里的 `airway`、`DESeqDataSet`（`dds`）、`res` 与 `volcano_plot` 对象，右下交互式火山图——保留 RStudio 的熟悉手感，但图和表已经活了。*

但我们想解决的，远远不只是换一层皮。要说清楚 Rho 为什么要这样设计，得先看看今天把 AI 接进数据分析的两条主流路子，各自到底卡在了哪里。

---

## 一、现有的两条路：管死太累，放手不敢

把大模型接进数据分析，目前市面上大体有两条路，我都深度用过，也都踩过绕不开的坑。

**第一条路，是直接用 Cursor、Claude Code、Codex 这类软件工程 Agent 写 R 和 Python。**

它们读写文本脚本的能力确实强，但骨子里还是软件工程那套习惯：改完 `.R` 或 `.py` 文件，切到终端里跑一遍 `Rscript` 或 `python3`。

这套动作一旦碰上真实的组学或统计分析，很快就会水土不服。一个装了十万个单细胞的 `Seurat` 对象，或者一个正在拟合的复杂模型，常驻在内存里本来就是为了随时交互探索，每次改两行代码都从命令行重跑一遍脚本根本耗不起；反过来，如果你在交互会话里调了一半，Agent 在外面直接改了磁盘上的脚本，内存状态和代码文件立刻就分叉了。

更要命的是，图和表全死了。脚本在命令行跑完，在文件夹里吐出一张 `volcano.png` 和一份 `deg.csv`，图上的点、表里的行、以及生成它们的代码之间，原本活生生的联系瞬间断掉。我在火山图或 PCA 图上看到几个异常样本点，哪怕把图截给 Agent 问「这几个点是谁」，Agent 也只能对着坐标轴猜、再去翻表格筛 ID，折腾半天再贴回聊天框。我们在早期实测里就抓过这种现场：Agent 明明已经在交互式会话里画好了带数据绑定的图，最后为了验证脚本能独立运行，顺手在 shell 里补跑了一遍 `python analysis.py`，把刚存好的活图直接覆盖成了一张死位图。往后想问点什么或者微调一下，费时、费力、费 token。

**第二条路，是在数据科学 IDE 里加一个懂会话的 AI 侧边栏。**

Posit 显然看清了第一条路的盲区。这两年他们基于 Code OSS 推出了同时支持 R 和 Python 的新一代 IDE **Positron**，内置了 **Posit Assistant**（以及早期探索数据分析的实验扩展 **Databot**）；同时在 R 生态发布了 `ellmer`、`btw` 和 `mcptools`，通过 MCP 协议让大模型直接读取当前 R 会话里的变量结构、数据框摘要和帮助文档。

这确实解决了「AI 看不见 `.GlobalEnv`」的问题，但软件的骨架依然是「单人驾驶舱外挂一个聊天窗」。只要让 Agent 连续跑上二三十步探索分析，老毛病就会集中冒出来：人和 Agent 同时往同一个可变全局环境里写变量，过十分钟没人分得清当前的 `dds` 究竟是自己手改过的版本，还是 Agent 第 14 轮重跑覆盖的；几十轮试错全堆在右侧几千行的线性对话流里，回头想核对一句「最终这张热图的 p 值到底做没做多重检验校正」，翻聊天记录比自己重写一遍还累。

之前我们从 97 篇完全公开数据的论文里挑了 5 篇做实战测试（涵盖 bulk RNA-seq、9.2 万核的 snRNA-seq、GeoMx DSP 空间转录组、转录组加代谢组，以及 120 例样本的多组学队列），让 Claude Code 跑完整复现。真实跑下来的体感，把这两条路共同的死结暴露得很彻底：

开**手动权限模式**，每一步都要人点确认，在一篇空间转录组分析上光确认按钮就点了至少 24 次，人被死死拴在屏幕前根本走不开；可一旦切到**自动模式**放手不管，它又会在背后替你做一大堆隐性决策，选了哪个过滤阈值、丢掉了哪些缺失样本、换了哪种标准化方法，未必和你的想法同步，等你回头看结果时，反而更不敢直接信。

管死太累，放手不敢。这才是我们有了这么强的 AI Agent，却还是忍不住打开 RStudio 的真正原因。

---

## 二、信息流转向了：Rho 是你的工作台，也是 Agent 的画板

想跳出「管死太累、放手不敢」的死结，不能只在老 IDE 上打补丁。我们需要的是一次信息流的转向，和一条新的轨道。

以前做数据分析，整条链路是由人手里的代码驱动的：人先梳理输入数据，想清楚要得到什么结果，然后动手写代码，再盯着报错和图表不断迭代。代码是起手式，所有中间状态都跟着人敲键盘的节奏走。

现在不一样了。代码已经不再是起手式，它只是信息载体的一环。人提出目标，Agent 不断思考、生成、运行任务、查看结果，再反复迭代，直到逼近你想要的结果。在这个智能涌现的过程里，思考记录、数据文件、内存运算、图表结论，连同代码本身，全都是并列的载体。

既然信息流已经变了，工作台的角色也得跟着变。

一方面，Rho 懂得照顾人的习惯。Agent 可以直接调用 Rho，把涌现出来的一切还原成你最熟悉的 RStudio 四窗格：左上脚本，左下控制台，右上内存对象，右下统计图表。你想插手改两行参数、顺手画张排查图，还是原来的手感。

另一方面，它完全可以长得不像 RStudio。因为 Agent 是由生成式模型驱动的，Rho 本质上给这些生成产物提供了一个灵活的容器。换句话说，**Rho 除了可以是 RStudio 这样为你准备的工作台，也是 Agent 的画板。** 面对不同的任务，Agent 可以把表格对比、文献笔记、运行时间轴、特定领域的交互视图直接拼到你的工作区里，需要看什么就摆出什么画面。

![信息流转向：从手写代码驱动到 Agent 迭代涌现进入 Rho 容器](../assets/rstudio-for-ai-era/01-workflow.jpg)

*图 3：信息流的转向。传统模式由人手写代码驱动循环；在 AI 时代，代码、表格、笔记和图表共同进入 Agent 的迭代涌现，由 Rho 容器按需呈现为熟悉的四窗格或自由画板。*

放到真实的日常桌面里，这个位置关系其实一眼就能看明白。今天做分析，大多数时候人已经不从头手敲代码了，而是开着自己顺手的 Agent 对话窗口（终端里的 Claude Code、Codex，或者 Google Antigravity 这类桌面工作台），用自然语言一条条下指令。你照旧在左边跟 Agent 说话，**Rho 就在你手边的浏览器窗口里**：Agent 每跑完一格活的 R 代码、重排一次视图、挂出一个计划列预览，右侧的 Rho 工作台就实时跟着变化；如果你想省去切窗口，也可以直接点开 Rho 右上角自带的 `Agent` 抽屉，把对话和画板合进同一个页面里。

![人在左侧对话窗指挥 Agent 干活，右侧 Rho 实时承接四窗格、自由画板与便利贴的完整动图](../assets/rstudio-for-ai-era/rho-chat-to-studio.gif)

*图 4（动图示意 + 实拍）：人、Agent 对话窗与 Rho 的位置关系。左侧为自然语言指挥 Claude Code 的对话窗口（全程不写一行代码），右侧为真实运行中的 Rho 工作台：第 1 轮下指令跑 `airway` DESeq2，右侧从空画板瞬间长出熟悉的 RStudio 四窗格 → 第 2 轮要求对照完整结果表，右侧切进五视图自由画板 → 第 3 轮要求先不改原 CSV 而预览 `apeglm` 收缩列，右侧表头实时亮出 `+ lfc_apeglm` 计划列、`padj ✦ < 0.01` 焦点与原位便利贴。*

![左侧 Agent 对话窗与右侧真实 Rho 工作台桌面并排定格](../assets/rstudio-for-ai-era/rho-chat-and-studio.png)

*图 5：桌面协同定格（左侧为 Claude Code 对话窗示意，右侧为 `airway-deseq2` 真实 Rho 工作台）。人只在左窗发自然语言指令，Agent 通过 MCP 调用 `kernel.run` 与 `composition.apply` 驱动右侧画板，人随时可以在右窗看数据流、点活图、筛 16,596 行表或改笔记，不需要再从命令行把图和表一张张捞出来。*

把镜头拉近到右侧的 Rho 窗口本身，你随时也可以亲自插手按需伸缩布局：

![从经典四窗格动态切进 Agent 自由画板](../assets/rstudio-for-ai-era/rho-canvas-layout.gif)

*图 6（动图实拍）：从经典四窗格切进 Agent 自由画板。先在 `airway_volcano.R` 里打开静态 `Data flow` 看清 `dds → res` 数值流向，再重排加入 16,596 行可筛选的 `deg_results.csv` 数据表，最后滑出右侧结构化 `Project notes` 研究笔记，同一个容器随分析阶段自由伸缩。*

![Rho Studio 的多视图画板布局](../assets/rstudio-for-ai-era/studio-five-views.png)

*图 7：实拍（自由多视图画板定格）。同一个 `airway-deseq2` 工作区跳出四窗格：左侧脚本下方直接由 `# means:` 注释抽出静态数据流图（不用重跑代码），中间叠放活火山图与 R Notebook，右侧并排 16,596 行 `deg_results.csv` 交互表格与结构化 `Project notes`。*

不过，生成式模型再强，如果每次干活都要从零画界面、从零写工具，既慢又不划算，聊完一轮产物也就散了。

所以 Rho 做的不是一张一次性白板，而是**「容器 + 插件」**。

容器本身自带了一批基础插件，涵盖文档编辑、文件管理、表格查看、Notebook 会话、交互图形、终端和审阅批注；同时，这个体系是对外敞开的，除了装社区的已有插件，**Agent 自己也能直接生成新插件，存下来以后直接复用**。一个插件造出来之后，还可以联合其他插件一起工作，或者在某个已有插件的能力之上组合出新的插件。

这套机制之所以能跑得轻快，是因为单个插件的能力是按需拼装的。它可以自带自己的命令行工具（CLI）、前端界面（UI）、给大模型读的操作指南（Skills），或者 MCP 接口。用得到就配齐，用不到也可以只带其中一两项能力。

![Rho 插件页实拍：13 个内置插件与 Tables 插件的能力槽详情](../assets/rstudio-for-ai-era/rho-plugin-tables.png)

*图 8：实拍（Plugins 插件页）。左侧列出 13 个内置插件，右侧以 `Tables` 为例直接标出它提供的 `UI 1`、`MCP tools 3` 与 `Skills 1` 三类能力槽、视图实景预览及对应 Skill，按需拼装，清清楚楚。*

我们之前专门拿本地的 DeepSeek 模型试过一次：只给它发了一句话，让它在当前项目里创建一个实时任务面板插件，方便随时看任务、Agent 工作状态和最近进展，并要求它自己完成开发、验证和接入。它自己用 `rho plugin create` 搭出框架，写完后端操作、前端视图和配套的 Skill，跑完 `rho plugin check` 自检通过，直接装进了 Studio 工作区里就能点开用。万一后面改坏了代码，系统还会自动保留上一个通过校验的版本，不会把整个工作台搞崩。

![自建并挂载进 Studio 的 task-panel 实时任务面板插件](../assets/rstudio-for-ai-era/task-panel.png)

*图 9：实拍（自建插件挂载进 Studio）。通过 `rho plugin create` 生成、`rho plugin check` 校验通过的 `task-panel` 插件，按内容摘要（`Package digest`）挂进 `clusterprofiler-lin-xiaoman` 工作区，经沙箱桥接调用 `task.map.read` 与 `graph.read`，实时汇总任务进度（3/5）、过期结论告警（2 条 stale claims）以及 Claude Code 与 Codex 的多条工作线状态。*

把工作台拆成「容器 + 插件」，会带来两个非常实在的好处。

**第一，生成的内容能以特定秩序积累下来。** 过去让 AI 写个临时脚本或小网页，用完就沉在聊天记录里找不到了；在 Rho 里，好用的分析视图和工具会沉淀成一个个规整的插件，跨项目复用，越用越顺手。

**第二，上下文以插件为单位，天然好控制。** 用过 Agent 的人都知道，如果一股脑把上百个工具文档全塞进上下文，模型不但 token 烧得飞快，还会越聊越糊涂。在 Rho 里，Agent 进门先看的是一份极简的能力索引（`rho_index`），真正用到画图时才去读图形插件的 Skills 和上下文，用到表格对比时才加载表格模块。用不到的能力不占脑容量，从根上挡住了上下文的无序膨胀。

![插件能力槽与按需加载上下文示意图](../assets/rstudio-for-ai-era/02-plugins.jpg)

*图 10：插件按需插拔 CLI、UI、Skills 与 MCP 四个能力槽；Agent 先读精简的 `rho_index`，用到 `figures` 或 `tables` 时再加载对应上下文，避免全量塞爆窗口。*

从左下角 `Settings & tools` 打开 `Rho Skills`，能直接看到 Agent 进门读到的就是这套按需检索规则：

![Rho Skills 视图实拍：内置操作规范清单与 rho_index 按需检索说明](../assets/rstudio-for-ai-era/rho-skills-index.png)

*图 11：实拍（Rho Skills 视图）。10 份系统与扩展规范按来源分类展示（含刚挂载的 `Extension` 扩展规范），右侧 `rho-workspace` 的 `What Agents read` 第一句就约定 Agent 先调用 `rho_index`，再按需 `rho_resolve` 和 `rho_call`，不一次性把所有文档塞爆上下文。*

---

## 三、不用手敲代码，但「活着的现场」一步都不能丢

有了容器和插件这套骨架之后，再回头看第一部分留下的死结：怎么才能既不用自己盯着屏幕点 24 次确认，又敢放心把长任务交给 Agent 跑？

靠的不是祈祷模型别犯错，而是把数据分析里最宝贵的几样「活东西」从底层守住。

### 1. 会话不掉线，草稿不打架

先说运行现场。在 Rho 里，R 和 Python 的交互式会话（无论跑在本机，还是连在实验室的远程 SSH 服务器上）和浏览器页面是彻底拆开的。关掉网页、刷新标签页、甚至合上电脑断了网，都只是暂停查看，后台正在跑的单细胞聚类或统计模型绝不会跟着挂掉。

如果你开启了可选的 `Rho-core` 托管执行，每次长任务在发出去之前就有唯一请求身份。万一网络闪断没收到回执，重连之后系统只会拿原身份去查进展，该显示「运行中」或「结果未知」就老实显示，绝不会自作聪明换个新 ID 把两小时的计算重跑一遍。

更日常的场景是「人机同时改代码」。你在 Studio 编辑器里改了一半 `.R` 脚本还没来得及按保存，那边 Agent 顺手也要改这个文件。过去两边一写就互相覆盖，在 Rho 里，`Documents` 插件维护着同一份共享未保存缓冲区，Agent 的改动直接汇进这份缓冲区，看清差异再决定留还是撤，人和 Agent 不再各改各的。

![会话解耦与共享草稿示意图](../assets/rstudio-for-ai-era/03-session.jpg)

*图 12：浏览器前端可随时关闭重连，人和 Agent 共同读写本地服务维护的同一份共享草稿，底层的 R/Python 常驻会话不随页面开关中断。*

至于 R 语言老生常谈的 `.GlobalEnv` 混乱，Notebook 的每一格下面都会清楚标出它读了前面哪一格的变量、生成的对象又被后面哪几格消费（前面图 2 的左下角就能直接看到 `Read volcano_plot from R 3` 这样的来源标记）；编辑器下方的 Data flow 视图直接从代码文本和 `# means:` 注释里抽出一条从原始模型到结果图表的数值流向图（如图 7 左侧所示），不用重跑代码，也能一眼看清内存里的对象到底从哪儿来。

回到日常交互本身，常驻会话里的控制台补全、内存快照和对象查看也都在同一个工作区里直接可用：

![Rho Studio 实拍：常驻 R 会话中的 Console 自动补全、Variables 内存快照与实时图形对象](../assets/rstudio-for-ai-era/rho-console-live.png)

*图 13：实拍（常驻会话与交互现场）。中间 R Console 输入 `res$` 直接从活着的 R 4.5.2 会话弹出列名补全（`baseMean`、`gene_id`、`log2FoldChange`、`padj` 等）；右上 `Variables` 列出内存中的 4 个对象（共 155.8 MB，含 `DESeqDataSet` 与 `ggplot2::ggplot`）并支持 `Save checkpoint`；右下直接查看内存里的 `volcano_plot` 实时对象，左下 `selected_genes.csv` 表格支持列管理、筛选和一键切进 R 或 Python 继续分析。*

更进一步，连升级或重启 Rho 服务本身，都不用掐断正在跑的计算。从左下角 `Settings & tools` 点进 `Local processes`（或者在终端里敲 `rho ps`），本机正在跑的 Rho 服务、受管 R 和 Python 内核、以及可选的 Core Host 会以只读方式核对操作系统进程表并全部列出来，不会唤醒任何休眠会话。检测到旧构建时，点一下 `Restart to update`（或运行 `rho restart --if-stale`），服务原地热更新，活着的 R 和 Python 内核照样稳稳留在内存里；碰上异常残留下来的孤儿进程或旧套接字，也能一键清理干净。

![Rho Local processes 本地进程生命周期管理页实拍](../assets/rstudio-for-ai-era/rho-processes.png)

*图 14：实拍（Processes 本地进程管理）。只读核对操作系统进程表，同时列出本机健康运行的 Rho 服务、`airway-deseq2` 的常驻 R 4.5.2 内核与 `clusterprofiler-lin-xiaoman` 的 Python 内核，左下角同步显示 3 个外部 Agent 在线卡片，底部给出等价的 `rho ps`、`rho ps --prune --apply` 与 `rho restart --if-stale` 命令入口。*

### 2. 图和表是活的：你指哪问哪，Agent 还能指回来

这一块是我们在真实科研里体感最强的功能。

在 Rho 的交互会话里画出来的图，不管是 R 的 `ggplot2` 家族（包括 `ggtree` 进化树、`enrichplot` 富集网络、Seurat 拼出来的 `DimPlot + FeaturePlot`）、基础绘图的 `DESeq2::plotMA`、`ComplexHeatmap`，还是 Python 的 `matplotlib` 和 `seaborn`，甚至是你用 `ggsave()`、`png()`、`pdf()`、`svg()` 或 `savefig()` 存到硬盘上的图文件（就像图 2 里存盘的 `results/airway_volcano.png`），只要文件字节没在会话外被覆盖，图上的每一个点、每一格热图、每一条柱子都和底层数据表的对应行绑在一起，单图能撑到五万个图元，连 `log2`、`-log10` 这种坐标轴变换都能自动反解回原始数值。

不仅如此，点一下图底部的 `Open data in Table`，旁边会直接裂出一张与原图实时双向联动的数据表视图（`airway_volcano · Data`）：图上框选一片点，右侧表格毫秒级过滤并勾选出对应的基因行；反过来在表里勾选具体行，图上对应的点位也会跟着高亮。

![Rho 让图表与数据可交互的双向回路](../assets/rstudio-for-ai-era/04-live-figure.jpg)

*图 15：从死图片到活图表的双向回路。图上框选直接通过 `figure.read` 映射回底层数据行并与联动表格实时同步，Agent 算完后再通过 `figure.select` 把关键点位高亮标回原图。*

这在实际分析里意味着什么？

我们拿 Bioconductor 经典的 `airway` 数据集跑过一次实测：用 DESeq2 拟合完差异分析，把 16,596 个基因画成一张火山图。鼠标划过图上的任意一个点（比如 `DUSP1`），直接浮出它对应的 Ensembl ID、基因名、倍数变化和校正 p 值；我在图上用鼠标直接框选了一团 42 个显著上调基因发问：「这 42 个基因有什么共同点，图里还有没有地塞米松响应更强但我漏选的基因？」

![火山图悬停、联动数据表双向刷选与 Agent 琥珀色回标完整交互动图](../assets/rstudio-for-ai-era/rho-live-figure-link.gif)

*图 16（动图实拍）：活图表与联动数据表的完整交互回路。悬停 `DUSP1` 浮出基因信息 → 点 `Open data in Table` 并排展开 16,596 行实时联动表 → 拖框刷选右上角 42 个显著上调基因，右侧表格瞬间过滤并勾选对应行 → 点 `Ask the Agent` 将精确选区挂进 Claude Code 追问 → Claude Code 算完后用琥珀色回标 11 个漏掉的强响应基因。*

![在 airway 火山图上框选 42 个基因、联动数据表同步筛选并挂进 Claude Code 追问](../assets/rstudio-for-ai-era/airway-selection.png)

*图 17：实拍（框选提问与图-表联动）。在 `airway_volcano.png` 上直接框选 42 个基因，底栏同时提供 `In Table`、`+ Pin note` 与 `Ask the Agent` 三个入口，中间联动表格 `airway_volcano · Data` 同步筛出 `Selected 42 / All 16,596` 行精确数值，选区卡片（`42 points · airway_volcano.png`）一键挂进右侧 Claude Code 输入框。*

Agent 收到消息时，拿到的不是一张糊掉的截图，而是这 42 个图元对应的精确数据行。它调 `figure.read` 读完数据，两分钟就梳理出这批糖皮质激素诱导基因，紧接着调用 `figure.select`，把另外 11 个我没框进去的强下调靶基因和大幅变化基因（包括 `VCAM1`、`KCTD12`、`FKBP5`、`TSC22D3/GILZ`、`ALOX15B` 等），用琥珀色直接圈回了我原来的那张火山图上，中间的联动表格同步切到这 11 个基因的完整数值与说明。

![Claude Code 用琥珀色将 11 个基因标回原火山图并同步联动数据表](../assets/rstudio-for-ai-era/airway-agent-marks.png)

*图 18：实拍（Agent 琥珀色回标）。Claude Code 读取选区并完成全基因排序后，通过 `figure.select` 在原图上用琥珀色圈出 11 个漏掉的强响应基因，中间联动表格同步切换为 `Marked 11` 并附带说明，右侧抽屉完整保留分析依据。*

人指着图说话，Agent 顺着数据指回图上。不用肉眼对坐标，不用自己翻 CSV 抄基因名，省时间、省力气、也省 token。

### 3. 便利贴贴在现场：不挤占画布，改动先预览

光靠聊天框来回追问，碰到多文件并行分析还是容易失焦。不少软件习惯在右侧再劈出一个固定的评论抽屉，结果在 14 寸笔记本屏幕上，代码、表格和图全被挤成窄条。

Rho 把协作批注改成了直接贴在数据现场的**悬浮便利贴（Sticky Notes）**。没有常驻评论抽屉，平时只留一枚折叠的小贴纸钉，直接钉在代码某一行（例如 `airway_volcano.R` 第 23 行）、数据表的某一列或某一行（左侧固定槽位里的 `VCAM1`），或者活图选中的点位与静态图的 2D 框选区域上。点开后，人贴的便利贴是暖黄纸面，Agent 留的说明是淡紫纸面，底栏明确标着 `Note · not computed`，把模型解释和实际算出来的结果划清边界。便利贴可以随手拖到空白处钉住，点文字就能原地编辑，处理完打勾归档，不想要了直接撕掉（`annotation.delete`，且 Agent 无权删掉人贴的便利贴）。

这套便利贴不是只给人看的静态批注，而是接进了 Agent 的常规读链路。只要 Claude Code 或其他外部 Agent 调用 `document.read`、`data.page` 或 `figure.read` 读取这个文件，系统就会顺带把当前文件上的未结便利贴（`openAnnotations`）一并送过去，同时放进工作状态摘要最高优先级的 `OPEN NOTES` 里；Agent 一旦通过 `annotation.read` 读过，暖黄便利贴右下角立刻亮出 `Read by Claude Code` 已读回执，回复完直接写回同一张贴纸（`Replied`）。哪怕后面改了脚本导致行号下移，或者重跑了没有主键的 CSV，系统也会按文本锚点和行签名把便利贴自动重定位到新位置，并标出前后数值的变化。

同样省心的还有 **Studio 意图预览（Intent Previews）**。以前最怕 Agent 二话不说覆盖数据表或硬塞新标签页，现在 Agent 动手前可以先通过 `workspace.preview.set` 挂出带过期时间的轻量预览：比如在 `deg_results.csv` 的 `log2FoldChange` 表头旁折叠挂出一枚 `+ lfc_apeglm` 计划列胶囊，点开就能先核对即将运行的 `DESeq2::lfcShrink(..., type="apeglm")` 口径；对满足条件的行在槽位里挂出 `Down-reg` 等提示标而不划花原始数字；在标签栏里用虚线幽灵标签（`GO Enrichment · Opening next`）预告下一步要打开的视图；连 Agent 此刻正在筛 `padj < 0.01`、正在读哪份脚本，也会以子资源焦点胶囊（`✦ < 0.01`、`Claude Code · Reading`）安静地贴在表头和编辑器上方。

![Rho 悬浮便利贴与意图预览完整交互动图](../assets/rstudio-for-ai-era/rho-sticky-collab.gif)

*图 19（动图实拍）：零抽屉悬浮便利贴与意图预览交互回路。平时界面只保留折叠小贴纸钉 → 点开 `VCAM1` 行暖黄便利贴可见自动已读回执 `Read by Claude Code` → 点开 `padj` 列淡紫 Agent 便利贴（`Note · not computed`）→ 点开表头 `+ lfc_apeglm` 计划列胶囊预览即将计算的 `apeglm` 收缩口径 → 点开 `airway_volcano.R` 第 23 行内联钉查看 Claude Code 在同一张贴纸里的回复，并可同时钉住多张便利贴对照查看。*

![Rho Studio 实拍：代码、数据表与活图上的悬浮便利贴及意图预览](../assets/rstudio-for-ai-era/rho-sticky-notes.png)

*图 20：实拍（悬浮便利贴与意图预览定格）。左侧 `airway_volcano.R` 第 23 行内联暖黄贴纸已展开并收到 Claude Code 回复（`Replied · now`），标签栏预告下一步视图 `GO Enrichment · Opening next`；右侧 16,596 行 `deg_results.csv` 同时呈现 Claude Code 实时筛选焦点（`padj ✦ < 0.01`）、表头计划列胶囊（`+ lfc_apeglm`）、行级 `Down-reg` 标记与 `VCAM1` 行贴纸钉，右下淡紫贴纸（`Note · not computed`）保留 Agent 说明，全程没有额外评论抽屉挤占画布。*

### 4. 放手让它跑，回头三分钟也能查清账

解决完现场和图表，最后剩下的心病就是「敢不敢开自动模式」。

以前不敢放手，是因为 Agent 跑完几十轮，所有中间决策全淹死在几千行聊天记录里，而且大模型特别擅长把统计漏洞讲成一个听起来很圆融的科学故事。代码退出码是 `0`、热图画得漂漂亮亮，完全不等于分析做对了。

Rho 的办法，是别拿线性聊天框当审查界面，而是把工作过程折成清楚的账本：

* **Overview 答案板**把问题、核心结论、关键图表和改动的版本直接拎到最前面。对某个数字或某张图有疑问，点一下就锚定在这个精确版本上追问，上下文不会跑偏。
* **分层工作图谱（Graph）和共享笔记**把零碎过程折叠起来。几百步甚至几千步的命令、文件读写和多 Agent 对话，在服务端维护的同一份图谱里按「工作线 → 对话（Talk）→ 活动 → 具体步骤」一层层收拢；共享笔记 `project-notes.md` 里记下的每一条结论，都能一键跳回生成它的确切文件版本和运行步骤。如果后面的分析改写了前面结论所引用的结果表，系统会自动把过期结论标成琥珀色 `stale claims` 提醒复核；人和 Agent（通过 `rho_graph_read` 与 `+ Agent view`）看到的也是同一份不唤醒任何内核的只读图谱。
* **四本账分开记，绝不混成一个绿勾。** 在 Rho 的图谱和记录里，「Agent 自己嘴上汇报的」「命令与脚本 AST 里提到的」「运行时或磁盘上真观测到变动的」「写进项目笔记的」标得清清楚楚；代码跑完没有、文件字节完不完整、领域规则过没过、模型给出什么解释，各算各的账。前面复现那五篇论文时，有一篇单细胞分析筛出四千多个差异基因，但排在最前面的全是未命名和非编码特征、`enrichKEGG` 返回零通路，另一篇临床队列在 FDR 0.05 下筛出 0 个差异基因，系统把这些负结果和技术信号原样留档，不掩盖，也不硬凑故事。

![从线性聊天记录到分层证据图谱与四本独立账](../assets/rstudio-for-ai-era/05-evidence.jpg)

*图 21：把滚不到头的线性聊天记录，折成「结论 → 工作线 → 步骤与版本」的分层证据结构，并将执行完成、文件完整、领域检查与模型解释四本账分开记录。*

落在真实科研项目里，这两套审查界面非常直观。以我们真实追踪 30,483 篇 `clusterProfiler` 全文应用、429 篇核心严格队列与前面提到的 97 篇开放数据的分析项目（`clusterprofiler-lin-xiaoman`）为例，切到 `Overview`，先看到的是按轮次整理好的答案板：

![Rho Overview 答案板实拍：以问题与关键图表为核心的结果总览](../assets/rstudio-for-ai-era/rho-overview-board.png)

*图 22：实拍（Overview 答案板）。顶部显示当前任务主线，卡片直接把这一轮关于 429 篇核心严格队列与 97 篇开放数据的复核提问、核心结论、磁盘新生成的 `open_data_breakdown.png` 与结果表（`journal_summary.csv`、`open_data_audit.csv`）拎到最前，每张图和表都带 `Ask` 与 `R / Python` 入口，不用先去翻长聊天记录。*

如果想顺藤摸瓜核对这条结论背后到底读了什么表、哪几轮 Claude Code 和 Codex 接力跑了什么脚本、以及这次更新 `journal_summary.csv` 到底让前面哪几条笔记结论过期了，切进 `Graph` 就能一眼看全：

![Rho 分层工作图谱交互查账动图：跨线文件流、过期结论告警、四列展开、对称 Agent 视角与时间轴](../assets/rstudio-for-ai-era/rho-work-graph.gif)

*图 23（动图实拍）：新版分层工作图谱（Graph）查账全过程。全景先按跨线文件流（`utils.py`、`journal_summary.csv`、`universe_reporting_by_depth.csv`）串联起 3 条工作线，第一条自动亮出 `2 stale claims · file updated` → 点顶栏 `2 stale` 立即定位修改源表的具体运行步骤 → 展开工作线查看 `Used → Work → Made → Concluded` 四列溯源与左下角边线分账图例 → 点 `+ Agent view` 查看 Agent 侧对称读到的同一份图谱拓扑，最后展开底部多 Agent 时间轴。*

![Rho 分层工作图谱（Graph）实拍：展开工作线后的四列溯源流、过期结论告警与边线分账图例](../assets/rstudio-for-ai-era/rho-work-graph.png)

*图 24：实拍（Graph 分层工作图谱展开态）。展开工作线 `高影响力期刊与年度趋势摸底`，从左到右把 `Used`（2 份期刊表）→ `Work`（Claude Code 7 步与 Codex 4 步两个可折叠对话节点）→ `Made`（脚本、数据表与年度趋势图）→ `Concluded`（2 条因后续步骤更新 `journal_summary.csv` 而自动标黄的过期结论 + 1 条有效结论）串成一条链；左下角图例把跨线流转、Agent 汇报、命令/脚本 AST 提及、运行时或磁盘实测变动与项目笔记结论分开记账。*

等你确认完这一轮分析，可以把审查决定、精确文件快照和过程记录打成一个离线证据包，也可以直接从左下角 `Settings & tools` 里的 `Export capture`（或终端 `rho capture`）导出带脱敏清单（`capture-manifest.json`）的高清快照与只读回放 GIF/MP4，导出过程同样不唤醒任何内核。哪怕关掉 Rho、把文件夹发给合作者或审稿人，对方离线打开只读校验器，照样能核对这批结果从哪儿来、中间有没有被篡改。

做到这一步，你终于不用在「步步紧盯」和「蒙眼放手」之间二选一了。

---

## 四、不管你从哪儿来：伯牙子期，先得在同一个 Page 上

聊到最后，有一件事 Rho 是**刻意不去关心**的，那就是你的 Agent 会话入口。

今天的大模型和 Agent 客户端几乎隔两个月就换一轮风向。你可能白天在终端里用 Claude Code 或 Codex，下午在 Google Antigravity 里查流程，晚上切到 DeepSeek Harness、OpenCode、Hermes Agent 或 WorkBuddy，有时顺手打开 ChatGPT、Claude Desktop 或者豆包。如果一个数据工作台逼你抛弃顺手的 Agent，或者让你为了它再买一套封闭的模型订阅，用不了半年大家就会重新回到复制粘贴的老路。

Rho 不关心你从哪个入口进来。甚至连装 Rho 这件事，我们都把老软件的顺序倒了过来：你不用自己去翻安装手册敲命令行，只要在顺手的 Agent 里发一句话，让它去读 `https://yulab-smu.top/Rho/doc/setup.md`，Agent 就会自己检查环境、安装 `@rho-workspace/rho`、拉起本地服务、把随包 Skill 装好，再把自己接到你的项目文件夹里。你在终端或外部 IDE 里聊到一半的会话（现在已经原生发现 Claude Code、Codex 与 Google Antigravity 的本机会话记录），都能直接在 Rho 里看到并接着查证；如果另一边窗口正占着写入锁，Rho 会明确告诉你它在哪儿开着，顺手给你开一份分支拷贝，不互相踩踏。

把入口彻底打开之后，一个更有意思的关系就浮出来了：**在 Rho 里，Agent 和人一样，都是 Rho 的用户，也都是 Rho 的开发者。**

人在浏览器里看图、改脚本、查证据、写笔记，Agent 通过 CLI、MCP 和 Skills 读写同一份项目状态；缺了一个顺手的工具或交互视图，人可以写个插件装进去，Agent 同样可以现写一个插件装进去，给下一次任务、也给下一个接手的人和 Agent 复用。

![多入口汇聚到同一个 Rho Page](../assets/rstudio-for-ai-era/06-one-page.jpg)

*图 25：无论从浏览器、终端 Agent、Google Antigravity 这类桌面工作台，还是聊天客户端与本地模型进来，人和各类 Agent 都在 Rho 这张敞开的同一页（Same Page）上读写代码、会话、活图表、插件与证据。*

当两三个不同的 Agent 同时接入同一个项目（比如你在终端里指挥 Claude Code 核对主表、在 Google Antigravity 里让它交叉复核脚本、同时 Codex 在后台查开放数据表），最容易让人心里发虚的问题是：此刻谁在线、谁在读哪份代码、谁刚动了哪张表？

![左侧多个外部 Agent 对话窗与右侧同一个 Rho Page 并排桌面视图](../assets/rstudio-for-ai-era/rho-external-agents-desktop.png)

*图 26：多入口桌面协同定格（左侧为 Claude Code 终端与 Google Antigravity 对话窗示意，右侧为真实运行中的 Rho 工作台）。人照旧在各自顺手的窗口里下指令，两个外部 Agent 与后台的 Codex 自动汇聚到右侧同一张 `clusterprofiler-lin-xiaoman` Page 里，谁在读哪份脚本、排哪张表、有没有过期结论全在眼前。*

在新版 Rho 里，多 Agent 协作不再是黑盒。只要多个外部 Agent 同时活跃，Studio 顶部会自动浮出一条实时在场条（`3 operating`），按各自品牌图标列出每个 Agent 正在做的动作，点开任意胶囊就能直接看它刚碰过的文件列表和最近调用的 Rho 接口；单个视图标签页上直接亮出正在操作它的 Agent 徽标，两个 Agent 同时打开 `recheck_open_data.py` 时图标会自动叠成 `2`；左下角的状态行也会从安静的 `Connected` 升级成多 Agent 图标条卡片，点开右侧 `Connection & access` 抽屉，所有外部 Agent 的在线状态、一键复制的接入提示词（`Copy connect prompt`）以及按时间倒序排列的真实操作流（`Recent operations`）一目了然，点文件名就能直接跳进对应视图。

![多 Agent 实时在场感知交互动图：Antigravity、Claude Code 与 Codex 同屏协作](../assets/rstudio-for-ai-era/rho-multi-agent-presence.gif)

*图 27（动图实拍）：多 Agent 实时在场感知。Google Antigravity、Claude Code 与 Codex 同时在 `clusterprofiler-lin-xiaoman` 活跃：顶部在场条实时列出 3 个 Agent 的当前动作，`recheck_open_data.py` 标签自动叠出双 Agent 徽标 → 依次点开 Antigravity 与 Claude Code 胶囊查看各自触碰的文件与最近 Rho 调用 → 点击左下角多 Agent 连接卡片滑出右侧 `Connection & access` 抽屉，集中核对所有外部 Agent 状态与实时操作流。*

![Rho 多 Agent 实时在场与 Connection & access 抽屉实拍](../assets/rstudio-for-ai-era/rho-multi-agent-presence.png)

*图 28：实拍（多 Agent 在场与连接抽屉）。左侧对话栏原生发现并列出 Antigravity、Claude Code 与 Codex 会话，左下角卡片汇总 `3 operating · 3 Agents`；中间顶部在场条、`recheck_open_data.py` 双 Agent 叠标与编辑器内 `Reading` 焦点、`journal_summary.csv` 的排序焦点（`tier1_papers ✦ ↓`）实时联动；右侧 `Connection & access` 抽屉逐条展示 3 个外部 Agent 的最新状态与可点击跳转的 `Recent operations` 流。*

如果你更习惯单窗一体、不想在几个窗口之间来回切，直接点开 Rho 右侧内置的 `Agent` 抽屉也一样顺手。说到底，Rho 真正关心的只有一件事：提供一张人和任何 Agent 都能随时坐下来、看得清来路、指得动图表、查得实证据的共同工作台。

![Rho Conversation 视图与右侧 Agent 抽屉实拍：人和多 Agent 共享同一张工作台](../assets/rstudio-for-ai-era/rho-same-page.png)

*图 29：实拍（单窗一体 · 同一个 Page）。左侧同时列出原生发现的 Antigravity（绿点运行中）、Claude Code（橙标）与 Codex（蓝标）的多条分析线程及左下角 `3 operating · 3 Agents` 连接卡片；顶部在场条实时显示 3 个 Agent 的并行动作，中间 `Conversation` 视图并排展示这一轮产出的 `open_data_breakdown.png`（支持右上角 `Stick note` 框选贴便签）与 `recheck_open_data.py`（双 Agent 叠标），右侧内置 `Agent` 抽屉直接承接中文对话、`Worked` 工具轨迹与 `claude-opus-4-6` 回复，随时可以接着往下聊。*

这其实是一件挺浪漫的事情。Agent 和人能不能成为伯牙子期，Rho 就是那一座桥梁。

《列子·汤问》里讲高山流水：伯牙鼓琴，心里想着高山，钟子期就赞叹「峨峨兮若泰山」；心里想着流水，钟子期就说「洋洋兮若江河」。

文学里讲究的是**含蓄**，真要确认彼此对齐，往往靠「对暗号」或者「察言观色」；但现代科研讲究**效率**，所以老板才会直接把那句 **"Are we on the same page?"** 挂在嘴边，省得大家互相猜。

Rho 就是这个 page。不管你是 Agent 的老板，还是某个 Agent 是另一个 Agent 的老板，都无所谓，至少大家先有了同一张 page。

---

写到这里也得说句实在话，Rho 现在还在快速往前跑（目前以开源 npm 包的形式支持 macOS、Linux 和 Windows）。它远不是成品终态：脱离 Notebook 直接在外部终端跑 `Rscript` 吐出来的图片目前还是静态图，原生桌面客户端和多窗口拆分还在后面，大规模的独立研究者对照验证也正在推进中。我们不想拿还没走完的路吹牛，踩出来的每个坑、改掉的每个问题，都一条条记在开源仓库的文档里。

回到开头的那个问题：有了 AI Agent，为啥我们还是忍不住打开 RStudio？

因为我们真正舍不得的，从来不是那个十几年前的老外壳，而是那种人和数据面对面、活在分析现场里的踏实感。进入 AI 时代，RStudio 没必要消失，它只是该长成新的样子。

如果你也在 R、Python 和各种 Agent 之间反复横跳，不用自己折腾安装命令，把下面这句话发给你的 Agent 就能试一试：

```text
请阅读 https://yulab-smu.top/Rho/doc/setup.md 文档，按照步骤为我安装并配置 Rho。
```

我们在同一个 Page 里见。
