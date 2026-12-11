---
title: "With AI Agents Everywhere, Why Do We Still Reach for RStudio?"
date: 2026-12-11
author: 夏永和
description: "What kind of RStudio do we actually need in the AI era? We are building Rho: a familiar four-pane workbench for researchers and a shared canvas where AI Agents drive live sessions, interactive figures, spatial sticky notes, and layered evidence graphs."
tags:
  - Rho
  - Agent
  - RStudio
  - 数据分析
lang: en
translated_from: eedb5c63fa1bd9aa
---

> What kind of RStudio actually feels right in the AI era?

![Cover illustration: on a single open page, points on a chart, matching rows in a data table, and a terminal beside them connect into one](/assets/rstudio-for-ai-era/00-cover.jpg)

In 2011, RStudio released its first desktop version. For more than a decade afterward, most people working in bioinformatics, statistics, and ecology spent their working days inside those four panes: scripts in the top left, console in the bottom left, live objects in memory in the top right, and freshly rendered plots in the bottom right.

![RStudio classic four-pane workbench](/assets/rstudio-for-ai-era/rstudio-panes.png)

*Figure 1: RStudio's classic four-pane workbench (Source, Console, Environments, Output), placing code, live session, in-memory objects, and plots on a single visual plane.*

There is a concrete reason RStudio became a generation's default workbench. Software engineering IDEs such as VS Code or JetBrains revolve around static source files: edit code, compile, run tests, and discard in-memory state once a run ends.

Data analysis is different. An analyst does not know ahead of time what line 50 should be; you press `Cmd + Enter` first, inspect what the first 20 rows of a `data.frame`, `DESeqDataSet`, or `Seurat` object actually look like, check for batch shifts or outlier samples, and only then decide the next step. RStudio placed the analyst inside a live R session where code, in-memory variables, tables, and statistical graphics shared one plane.

Over the past two or three years, however, bringing Agents like Claude Code and Codex into daily research and development split that decade-old workflow in two. On one side, we rely on AI for the speed of writing code and debugging errors; on the other, the moment we need to inspect data, tune a figure, or think through an analysis, our hand still reaches for RStudio.

After watching existing tools hit the same walls on real analyses, I think it is time to ask seriously: in the AI era, what kind of RStudio do we actually need?

My answer is direct: it should be **Rho**, the workspace we are building.

Inclusive and built for continuity—at first glance, Rho can look almost identical to RStudio:

![Four-pane layout in Rho](/assets/rstudio-for-ai-era/rho-panes.png)

*Figure 2: Four-pane layout in Rho (real capture). Using a real `airway` RNA-seq differential expression analysis: `airway_volcano.R` in the top left, a live R 4.5.2 Notebook in the bottom left (showing `Read volcano_plot from R 3` and that the saved `results/airway_volcano.png` binds all 16,596 gene marks back to their source rows), in-memory `airway`, `DESeqDataSet` (`dds`), `res`, and `volcano_plot` objects in the top right, and an interactive volcano plot in the bottom right—keeping RStudio's familiar feel while making figures and tables live.*

Yet what we are trying to solve goes far beyond reskinning an IDE. To explain why Rho is designed this way, we have to look at the two mainstream ways people connect AI to data analysis today—and exactly where each one gets stuck.

---

## 1. The Two Existing Paths: Micromanaging Is Exhausting, Letting Go Feels Unsafe

Broadly speaking, there are two ways people plug LLMs into data analysis today. I have used both extensively, and both run into unavoidable bottlenecks.

**The first path is using software-engineering Agents such as Cursor, Claude Code, or Codex directly to write R and Python.**

They are strong at reading and editing text scripts, but at heart they still follow software-engineering habits: edit an `.R` or `.py` file, then drop to the shell and run `Rscript` or `python3`.

Once this loop meets real omics or statistical analysis, it breaks down fast. A `Seurat` object holding 100,000 single cells, or a complex model mid-fit, lives in memory specifically for interactive exploration; re-running the entire script from the command line after every two-line tweak is unaffordable. Conversely, if you have tuned half an analysis in an interactive session while an Agent edits the script directly on disk, in-memory state and source files immediately diverge.

Worse still, figures and tables go dead. The script finishes in the terminal and writes a `volcano.png` and a `deg.csv` into a folder, instantly severing the live link between marks on the plot, rows in the table, and the code that generated them. Spot a cluster of outlier samples on a volcano plot or PCA—even if you paste a screenshot into chat and ask "which points are these?", the Agent can only guess from the axes, dig through the CSV for IDs, and paste text back into the chat box. In our early evaluations we caught this exact failure live: an Agent had already produced a data-bound figure inside an interactive session, then ran `python analysis.py` from the shell "just to verify standalone execution," silently overwriting the live figure with a dead bitmap. Every follow-up question or tweak costs time, effort, and tokens.

**The second path is adding a session-aware AI sidebar to a data science IDE.**

Posit clearly saw the blind spots of the first path. Over the past two years they shipped **Positron**, a Code OSS–based IDE for both R and Python with **Posit Assistant** (as well as the earlier exploratory **Databot** extension), alongside R packages `ellmer`, `btw`, and `mcptools` that expose live R session structures, data frame summaries, and help docs over MCP.

That solves "AI cannot see `.GlobalEnv`," yet the software's skeleton remains a single-pilot cockpit with a chat pane bolted onto the side. Let an Agent run 20 or 30 exploratory steps and the old problems pile up: human and Agent write into the same mutable global environment until ten minutes later nobody knows whether `dds` reflects your manual adjustment or the Agent's 14th rerun; dozens of trial-and-error turns bury themselves inside a multi-thousand-line linear chat log, so checking whether the final heatmap's p-values were actually multiple-testing corrected takes longer than rewriting the code yourself.

Earlier, we selected 5 papers from a pool of 97 fully open-data publications (spanning bulk RNA-seq, a 92,000-nucleus snRNA-seq study, GeoMx DSP spatial transcriptomics, transcriptomics + metabolomics, and a 120-sample multi-omics cohort) and had Claude Code run end-to-end reproductions. Running them in earnest exposed the shared deadlock of both paths:

In **manual approval mode**, every step waits for a click—on a single spatial transcriptomics paper we clicked approve at least 24 times, pinning the researcher to the screen. Switch to **auto mode** and step away, and the Agent quietly makes dozens of implicit choices behind the scenes—which filtering cutoff to apply, which missing samples to drop, which normalization method to swap in—that may not match your intent, leaving you hesitant to trust the output when you come back.

Micromanaging is exhausting; letting go feels unsafe. That is the real reason we still catch ourselves opening RStudio even with today's strong AI Agents.

---

## 2. The Information Flow Has Shifted: Rho Is Your Workbench and the Agent's Canvas

Breaking out of the "exhausting vs. unsafe" deadlock takes more than patching an old IDE. It requires a shift in information flow and a new track.

Traditionally, data analysis was driven by code written by a human: organize the inputs, decide the desired output, write code, watch errors and plots, and iterate. Code was the opening move, and every intermediate state moved at the speed of human keystrokes.

Today that has changed. Code is no longer the opening move; it is one information carrier among several. A person states a goal, and the Agent thinks, generates, runs tasks, inspects results, and iterates until the work converges. Throughout that emergent process, reasoning notes, data files, in-memory computations, figures, and conclusions stand alongside code itself as peer carriers.

Once the information flow changes, the role of the workbench has to change with it.

On one hand, Rho respects human habits. An Agent can call Rho directly to render everything that emerged back into the familiar RStudio four-pane layout: script top left, console bottom left, live objects top right, statistical plot bottom right. When you want to tweak two parameters or draw a quick diagnostic plot yourself, the ergonomics feel right at home.

On the other hand, Rho does not have to look like RStudio at all. Because Agents are driven by generative models, Rho serves as a flexible container for what they produce. Put simply, **Rho is both a workbench prepared for you like RStudio and a canvas for the Agent.** Depending on the task, an Agent can compose table diffs, literature notes, execution timelines, or domain-specific interactive views directly into your workspace—laying out whatever screen the analysis calls for.

![Information flow shift: from hand-written code loops to Agent emergence inside the Rho container](/assets/rstudio-for-ai-era/01-workflow.jpg)

*Figure 3: The shift in information flow. Traditionally, hand-written code drove the loop; in the AI era, code, tables, notes, and figures enter an Agent's iterative emergence, rendered on demand inside Rho as either a familiar four-pane layout or a freeform canvas.*

Put onto an actual everyday desktop, the spatial relationship becomes obvious at a glance. Most analysts today no longer start by typing R code from scratch; they open whichever Agent chat window they prefer (Claude Code or Codex in a terminal, or a desktop workbench like Google Antigravity) and direct the work in plain language. You keep talking to your Agent on the left while **Rho sits right beside it in your browser**: every time the Agent runs a live R cell, rearranges views, or hangs a planned-column preview, the Rho workbench on the right updates in real time. And if you prefer not to switch windows, you can open Rho's built-in `Agent` drawer in the top right and keep conversation and canvas inside one page.

![Split-screen animated flow: human directing Claude Code on the left while live Rho updates from four panes to free canvas and sticky notes on the right](/assets/rstudio-for-ai-era/rho-chat-to-studio.gif)

*Figure 4 (animated illustration + real capture): How the human, the Agent chat window, and Rho fit together. Left shows a natural-language chat window directing Claude Code (zero hand-written code); right shows a real running Rho workbench. Turn 1 asks for `airway` DESeq2 and the empty stage expands into the familiar RStudio four-pane layout → Turn 2 asks to inspect the full DEG table and Rho switches to a five-view canvas → Turn 3 asks to preview `apeglm` shrinkage without modifying the CSV yet, surfacing the `+ lfc_apeglm` planned column, `padj ✦ < 0.01` filter locus, and in-place sticky notes.*

![Desktop split-screen still: Claude Code chat window on the left paired with real airway-deseq2 Rho Studio on the right](/assets/rstudio-for-ai-era/rho-chat-and-studio.png)

*Figure 5: Side-by-side desktop collaboration (left: Claude Code chat window illustration; right: real `airway-deseq2` Rho workbench). The person only issues natural-language instructions on the left; the Agent calls `kernel.run` and `composition.apply` over MCP to drive the canvas on the right, where the researcher can immediately inspect data flow, brush the live volcano plot, filter all 16,596 rows, or edit notes without pulling files out of a terminal one by one.*

Zooming directly into the Rho window on the right, you can also step in at any moment to reshape the layout yourself:

![Switching dynamically from classic four panes into a freeform multi-view canvas](/assets/rstudio-for-ai-era/rho-canvas-layout.gif)

*Figure 6 (real capture GIF): Moving from the classic four-pane view into a freeform Agent canvas. Opening static `Data flow` inside `airway_volcano.R` reveals `dds → res` lineage, rearranging adds the filterable 16,596-row `deg_results.csv` table, and sliding out structured `Project notes` completes the view—one container adapting to each phase of analysis.*

![Multi-view freeform canvas layout in Rho Studio](/assets/rstudio-for-ai-era/studio-five-views.png)

*Figure 7: Real capture (freeform multi-view canvas). The same `airway-deseq2` workspace steps beyond four panes: static data flow extracted directly from `# means:` comments beneath the script (no rerun needed), interactive volcano plot stacked above the R Notebook in the center, and the 16,596-row `deg_results.csv` AG Grid beside structured `Project notes` on the right.*

Still, no matter how capable generative models become, redrawing UIs and rewriting tools from scratch on every turn is slow, wasteful, and disappears into chat history once the thread ends.

That is why Rho is not a disposable whiteboard, but a **container + plugins** architecture.

The container ships with foundational plugins covering documents, files, tables, Notebook sessions, interactive figures, terminals, and review annotations. At the same time, the ecosystem is open: beyond installing community plugins, **Agents themselves can author new plugins and save them for reuse.** Once created, a plugin can work alongside existing plugins or compose new capabilities on top of them.

This stays lightweight because each plugin assembles only the capability slots it needs: a command-line interface (CLI), frontend UI, LLM guidance (`Skills`), or MCP operations. Equip all four when needed, or ship just one or two.

![Rho Plugins page: 13 built-in plugins and capability slots for Tables](/assets/rstudio-for-ai-era/rho-plugin-tables.png)

*Figure 8: Real capture (Plugins page). The left rail lists all 13 built-in plugins; the right panel inspects `Tables`, clearly exposing its `UI 1`, `MCP tools 3`, and `Skills 1` slots alongside a live view preview and its bundled Skill.*

We tested this directly with a local DeepSeek model: with a single sentence asking it to build a live task-panel plugin for the current project—showing task progress, Agent states, and recent activity—and to handle implementation, verification, and mounting itself, it scaffolded the package with `rho plugin create`, implemented the backend calls, frontend view, and companion Skill, passed `rho plugin check`, and mounted the plugin straight into Studio. If a later edit breaks the code, the system retains the last verified build so a broken plugin never takes down the workbench.

![Self-built task-panel plugin mounted inside Studio](/assets/rstudio-for-ai-era/task-panel.png)

*Figure 9: Real capture (self-built plugin mounted in Studio). Built with `rho plugin create` and verified by `rho plugin check`, `task-panel` mounts into `clusterprofiler-lin-xiaoman` by its content `Package digest`, calling `task.map.read` and `graph.read` over the sandboxed bridge to summarize task progress (3/5), stale-claim alerts (2 stale claims), and active Claude Code / Codex work lines in real time.*

Splitting the workbench into "container + plugins" brings two practical payoffs.

**First, generated artifacts accumulate in order.** One-off scripts or mini web apps used to sink out of sight in chat logs; in Rho, useful analysis views and tools crystallize into clean plugins that carry across projects.

**Second, context stays naturally bounded per plugin.** Anyone who works with Agents knows that stuffing documentation for a hundred tools into the context window burns tokens and degrades reasoning. In Rho, an Agent enters by reading a compact capability index (`rho_index`), loading figure Skills only when plotting and table guidance only when inspecting tables. Unused capabilities take zero room in working memory, stopping context bloat at the root.

![Plugin capability slots and on-demand context loading diagram](/assets/rstudio-for-ai-era/02-plugins.jpg)

*Figure 10: Plugins plug in CLI, UI, Skills, and MCP slots on demand. An Agent reads the compact `rho_index` first and resolves `figures` or `tables` guidance only when needed, avoiding full-catalog context bloat.*

Opening `Rho Skills` from `Settings & tools` in the bottom left shows the exact on-demand retrieval rule Agents read on entry:

![Rho Skills catalog showing built-in operation Skills and rho_index retrieval instructions](/assets/rstudio-for-ai-era/rho-skills-index.png)

*Figure 11: Real capture (Rho Skills catalog). Ten system and extension Skills grouped by source (including the mounted `Extension` Skill). Under `What Agents read`, `rho-workspace` instructs Agents to start with `rho_index` and follow with `rho_resolve` and `rho_call` on demand rather than loading every document up front.*

---

## 3. Skip Hand-Coding—Without Ever Losing the Live Analysis State

With the container-and-plugin backbone in place, let us return to the deadlock from Section 1: how do you avoid clicking approve 24 times while still feeling safe letting an Agent run long tasks?

Not by hoping models stop making mistakes, but by protecting the most valuable live parts of data analysis at the system layer.

### 1. Sessions Stay Alive, Drafts Never Collide

Start with the execution environment. In Rho, interactive R and Python sessions (whether running locally or over SSH on a lab server) are cleanly decoupled from browser tabs. Closing the page, refreshing, or closing your laptop lid only pauses observation; a long single-cell clustering job or statistical fit keeps running uninterrupted in the background.

When you enable optional `Rho-core` managed execution, every long-running job gets a unique request identity before launch. If the network drops and an acknowledgement is missed, reconnecting observes the original identity—honestly reporting "running" or "unknown outcome" instead of inventing a new ID and re-running a two-hour job from scratch.

Even more common is concurrent human-Agent editing. You have edited half an `.R` script in Studio without saving yet, and the Agent needs to edit the same file. Instead of overwriting each other on disk, Rho's `Documents` plugin maintains a single shared unsaved buffer: Agent edits land cleanly in the same buffer with full undo and disk-conflict detection, so you inspect the diff and decide what to keep.

![Session decoupling and shared unsaved buffer diagram](/assets/rstudio-for-ai-era/03-session.jpg)

*Figure 12: The browser frontend can disconnect and reconnect at any time; human and Agent share one unsaved buffer managed by the local service while underlying R/Python sessions persist across page lifecycles.*

As for `.GlobalEnv` confusion in R, each Notebook cell explicitly records which earlier cell's variables it read and which later cells consume its outputs (as visible in the bottom left of Figure 2: `Read volcano_plot from R 3`). Beneath the script editor, the static `Data flow` view extracts value lineage straight from code and `# means:` comments (as in the left pane of Figure 7), letting you trace where every object comes from without re-running anything.

Day-to-day interactive tools—live console completion, memory checkpoints, and in-memory object inspection—sit in the same workspace:

![Live R session in Rho Studio with Console completion, Variables checkpoints, and live ggplot object inspection](/assets/rstudio-for-ai-era/rho-console-live.png)

*Figure 13: Real capture (live session and interactive inspection). Typing `res$` in the center R Console triggers live column completions (`baseMean`, `gene_id`, `log2FoldChange`, `padj`, etc.) from R 4.5.2; `Variables` in the top right lists 4 objects in memory (155.8 MB, including `DESeqDataSet` and `ggplot2::ggplot`) with `Save checkpoint`; bottom right inspects the live `volcano_plot` object directly; bottom left opens `selected_genes.csv` with column controls, filtering, and one-click `R / Python` exploration.*

Going one step further, even upgrading or restarting the Rho service itself does not terminate active computation. Opening `Local processes` under `Settings & tools` (or running `rho ps` in a terminal) verifies running Rho services, supervised R and Python kernels, and optional Core Hosts against the OS process table in read-only mode—never waking an idle session. When an older build is detected, clicking `Restart to update` (or running `rho restart --if-stale`) hot-restarts the service while live R and Python kernels remain intact in memory, and any orphaned runners or stale sockets can be pruned cleanly.

![Rho Local processes lifecycle management page](/assets/rstudio-for-ai-era/rho-processes.png)

*Figure 14: Real capture (Processes local lifecycle view). Verified read-only against the OS process table, showing the healthy local Rho service, the live R 4.5.2 kernel for `airway-deseq2`, and the Python kernel for `clusterprofiler-lin-xiaoman`, alongside the bottom-left 3-Agent card and equivalent `rho ps`, `rho ps --prune --apply`, and `rho restart --if-stale` commands.*

### 2. Figures and Tables Stay Alive: Point to Ask, and the Agent Points Back

This is the capability we feel most strongly in real research.

Figures drawn inside a Rho session—whether R's `ggplot2` family (including `ggtree` phylogenetic trees, `enrichplot` enrichment networks, or patched Seurat `DimPlot + FeaturePlot` panels), base R `DESeq2::plotMA`, `ComplexHeatmap`, or Python's `matplotlib` and `seaborn`, and even files saved to disk via `ggsave()`, `png()`, `pdf()`, `svg()`, or `savefig()` (such as `results/airway_volcano.png` in Figure 2)—keep every point, heatmap tile, and bar bound to its underlying table row as long as the file bytes are not overwritten outside the session. A single plot scales up to 50,000 marks and automatically inverts axis transforms such as `log2` and `-log10` back to raw values.

Click `Open data in Table` beneath a plot, and a live bidirectionally linked table (`airway_volcano · Data`) splits open beside it: brush a cluster of points on the figure and the table filters and checks the matching gene rows within milliseconds; check specific rows in the table and the corresponding points highlight on the figure.

![Bidirectional interactive loop between live figures, linked tables, and Agents](/assets/rstudio-for-ai-era/04-live-figure.jpg)

*Figure 15: Bidirectional loop turning dead bitmaps into live figures. Brushing marks maps back to source data rows via `figure.read` and syncs with the linked table; after computing, the Agent calls `figure.select` to highlight key marks directly back onto the original figure.*

What does this look like in practice?

We tested it on Bioconductor's classic `airway` dataset: fit DESeq2 and plot all 16,596 tested genes as a volcano plot. Hovering any point (such as `DUSP1`) pops up its Ensembl ID, gene symbol, fold change, and adjusted p-value. I brushed a cluster of 42 strongly upregulated genes directly on the plot and asked: *"What do these 42 genes have in common, and are there even stronger dexamethasone responses on the plot that I missed?"*

![Animated interaction: hovering DUSP1, opening linked table, brushing 42 genes, asking Claude Code, and receiving 11 amber marks](/assets/rstudio-for-ai-era/rho-live-figure-link.gif)

*Figure 16 (real capture GIF): Complete live figure–table interaction loop. Hover `DUSP1` to inspect values → click `Open data in Table` to split open the 16,596-row linked table → drag-brush 42 strongly upregulated genes as the table filters and checks those exact rows → click `Ask the Agent` to attach the selection to Claude Code → Claude Code highlights 11 missed strong-response genes back onto the plot in amber.*

![Brushing 42 genes on airway_volcano.png, synced with linked table and attached to Claude Code](/assets/rstudio-for-ai-era/airway-selection.png)

*Figure 17: Real capture (brushed selection and figure–table linking). Brushing 42 genes on `airway_volcano.png` surfaces `In Table`, `+ Pin note`, and `Ask the Agent` in the bottom bar, filters the center `airway_volcano · Data` table to `Selected 42 / All 16,596`, and attaches the `42 points · airway_volcano.png` context chip into Claude Code's composer.*

What the Agent receives is not a blurry screenshot, but the exact underlying rows for those 42 marks. Calling `figure.read`, Claude Code characterized the glucocorticoid-induced gene cluster in two minutes, then called `figure.select` to circle 11 additional strong-response targets I had left out—including strongly downregulated genes and extreme fold changes (`VCAM1`, `KCTD12`, `FKBP5`, `TSC22D3/GILZ`, `ALOX15B`, and others)—directly onto my original volcano plot in amber while syncing the linked table to `Marked 11`.

![Claude Code marking 11 genes in amber back onto the volcano plot and syncing the linked table](/assets/rstudio-for-ai-era/airway-agent-marks.png)

*Figure 18: Real capture (Agent amber mark-back). After ranking all 16,596 genes, Claude Code calls `figure.select` to ring 11 missed strong-response genes in amber on the original plot, switches the linked table to `Marked 11` with its summary note, and preserves the full biological explanation in the right drawer.*

Humans point at the figure to speak; Agents follow the data to point back. No eyeballing coordinates, no copying gene names out of CSVs—saving time, effort, and tokens.

### 3. Sticky Notes Right on the Artifacts: Zero Drawer Clutter, Preview Before Mutation

Relying purely on chat threads gets noisy once several files are open in parallel. Many tools bolt on a permanent right-hand comment drawer, squeezing code, tables, and plots into cramped strips on a 14-inch laptop screen.

Rho replaces docked comment drawers with **floating spatial Sticky Notes** anchored directly onto the work. At rest, only a tiny folded paper pin sits on a code line (such as line 23 of `airway_volcano.R`), a table column header or left-pinned row gutter (`VCAM1`), selected marks on a live figure, or a dragged 2D box on any static image. Click to unfold: warm yellow paper for human notes, soft slate-lavender for Agent explanations explicitly labeled `Note · not computed` so model commentary stays visibly separate from computed results. Notes can be dragged and pinned anywhere on screen, edited inline by clicking the text, resolved and archived, or torn off (`annotation.delete`, with Agents blocked from deleting human notes).

Crucially, these are not passive annotations for humans only—they are wired into the Agent's normal read loop. Whenever Claude Code or any external Agent calls `document.read`, `data.page`, or `figure.read`, Rho piggybacks all open sticky notes on that resource (`openAnnotations`) and elevates them into Priority 0 `OPEN NOTES` inside the work-state digest. The instant an Agent inspects a note via `annotation.read`, the yellow Post-it lights up with a `Read by Claude Code` receipt, and its reply lands inside the same card (`Replied`). Even if later script edits shift line numbers or a rerun updates a keyless CSV, Rho automatically relocates the note via text anchors and row signatures and displays cell-level value diffs.

Equally reassuring are **Studio Intent Previews**. Instead of worrying that an Agent will overwrite a table or clutter your tabs unannounced, an Agent can declare TTL-bounded previews via `workspace.preview.set` before touching disk: a collapsed `+ lfc_apeglm` planned-column chip beside `log2FoldChange` that expands to show the planned `DESeq2::lfcShrink(..., type="apeglm")` formula; row disposition badges such as `Down-reg` in the gutter without striking through numbers; dashed upcoming ghost tabs (`GO Enrichment · Opening next`) in the tab strip; and quiet sub-resource locus pills (`✦ < 0.01`, `Claude Code · Reading`) showing exactly which filter or script the Agent is currently inspecting.

![Animated interaction: zero-drawer floating sticky notes, read receipts, Agent notes, and planned-column intent preview](/assets/rstudio-for-ai-era/rho-sticky-collab.gif)

*Figure 19 (real capture GIF): Zero-drawer floating sticky notes and intent previews. At rest only folded pins appear → clicking the `VCAM1` row pin unfolds the warm-yellow note with its automatic `Read by Claude Code` receipt → clicking the `padj` column pin unfolds Claude Code's lavender `Note · not computed` explanation → clicking `+ lfc_apeglm` previews the planned `apeglm` shrinkage column → clicking the inline pin on line 23 of `airway_volcano.R` opens Claude Code's reply inside the same sticky note, with multiple notes pinnable side by side.*

![Rho Studio showing tactile floating sticky notes and intent previews across code, table, and volcano plot](/assets/rstudio-for-ai-era/rho-sticky-notes.png)

*Figure 20: Real capture (sticky notes and intent previews). Left: `airway_volcano.R` line 23 yellow sticky note unfolded with Claude Code's reply (`Replied · now`) and an upcoming ghost tab (`GO Enrichment · Opening next`). Right: 16,596-row `deg_results.csv` showing Claude Code's live filter locus (`padj ✦ < 0.01`), planned-column chip (`+ lfc_apeglm`), `Down-reg` row markers, `VCAM1` row pin, and bottom-right lavender Agent note (`Note · not computed`)—with zero docked comment drawers consuming screen width.*

### 4. Let It Run Autonomously, and Audit Everything in Three Minutes

Once live state, figures, and in-place collaboration are protected, the final hurdle is whether you dare turn on auto mode.

Previously, letting go felt reckless because dozens of Agent turns vanished into a linear transcript, and LLMs are skilled at turning statistical flaws into polished scientific prose. Exit code `0` and a pretty heatmap do not mean the analysis is right.

Rho refuses to treat a linear chat box as a review interface, folding the entire work history into clear ledgers instead:

- **The `Overview` Answer Board** surfaces the question, core conclusions, key figures, and exact modified file versions up front. Click `Ask` on any result or highlight a passage to anchor follow-up questions to that exact version so context never drifts.
- **The Layered Work Graph (`Graph`) and Shared Notes** fold sprawling trails cleanly. Hundreds or thousands of commands, file reads/writes, and multi-Agent sessions collapse in a server-owned graph into *Work Line → Talk → Activity → Step*. Every conclusion written in `project-notes.md` links straight back to the exact file version and run step that produced it. If a later run overwrites a table referenced by an earlier note, Rho automatically flags the outdated conclusions as amber `stale claims`. Both humans and Agents (via `rho_graph_read` and `+ Agent view`) inspect the exact same read-only graph without waking any kernel.
- **Four Separate Ledgers, Never Collapsed Into One Green Checkmark.** Across the graph and records, Rho separates what the Agent reported, what commands or script ASTs named statically, what runtime I/O hooks or disk signatures actually observed, and what was recorded in project notes—keeping execution completion, artifact integrity, domain checks, and model interpretation distinct. In our five-paper reproduction benchmark, one single-cell run returned over 4,000 DEGs dominated by unnamed/non-coding features with zero `enrichKEGG` pathways, and a clinical cohort yielded 0 DEGs at FDR 0.05; Rho kept those negative results and technical signals intact rather than hiding them behind a smooth narrative.

![Diagram transforming linear chat transcripts into a layered evidence graph with four separate ledgers](/assets/rstudio-for-ai-era/05-evidence.jpg)

*Figure 21: Folding endless linear chat logs into a layered "Conclusion → Work Line → Steps & Versions" evidence graph while tracking execution completion, file integrity, domain checks, and model interpretation separately.*

In a real research project, both review surfaces are immediately legible. Take our `clusterprofiler-lin-xiaoman` study tracking 30,483 full-text `clusterProfiler` applications, 429 strict core papers, and the 97 verified open-data papers mentioned earlier. Opening `Overview` presents the round-by-round answer board first:

![Rho Overview answer board highlighting the question, key chart, and tables](/assets/rstudio-for-ai-era/rho-overview-board.png)

*Figure 22: Real capture (`Overview` answer board). The active task map sits at the top, while the latest answer card surfaces the 429-core / 97-open-data audit question, summary findings, freshly generated `open_data_breakdown.png`, and result tables (`journal_summary.csv`, `open_data_audit.csv`), each equipped with `Ask` and `R / Python` buttons.*

To trace exactly which tables backed a claim, how Claude Code and Codex handed off scripts across rounds, and which earlier conclusions went stale when `journal_summary.csv` was updated, switching to `Graph` lays out the entire lineage:

![Animated Graph v2.0 audit: cross-line file flows, stale-claim alerts, four-column expansion, symmetric Agent view, and timeline](/assets/rstudio-for-ai-era/rho-work-graph.gif)

*Figure 23 (real capture GIF): Auditing with the Layered Work Graph (`Graph`). The overview connects three work lines via shared files (`utils.py`, `journal_summary.csv`, `universe_reporting_by_depth.csv`) and flags `2 stale claims · file updated` → clicking `2 stale` pinpoints the exact run step that modified the source table → expanding the work line reveals `Used → Work → Made → Concluded` columns and the five-edge provenance legend → clicking `+ Agent view` shows the symmetric topology read by Agents, followed by the multi-Agent timeline.*

![Expanded Layered Work Graph showing four-column provenance, stale claims, and edge legend](/assets/rstudio-for-ai-era/rho-work-graph.png)

*Figure 24: Real capture (expanded `Graph` view). Expanding the journal-trend work line chains `Used` (2 source CSVs) → `Work` (collapsible Claude Code 7-step and Codex 4-step `Talk` nodes) → `Made` (scripts, tables, and trend chart) → `Concluded` (2 amber stale claims invalidated when `journal_summary.csv` changed + 1 valid claim), with the bottom-left legend separating cross-line flow, Agent reports, command/script AST mentions, observed runtime/disk changes, and project-note claims.*

Once you have verified a round of work, you can package your review decisions, exact artifact snapshots, and provenance trail into an offline evidence bundle—or use `Export capture` under `Settings & tools` (or `rho capture` from the CLI) to export high-resolution snapshots and read-only replay GIF/MP4 files alongside a redacted `capture-manifest.json`, without waking any kernel. Even with Rho shut down, a collaborator or reviewer can open the read-only verifier offline and check where every result came from and whether anything was altered.

At that point, you no longer have to choose between hovering over every click and flying blind.

---

## 4. Wherever You Come From: Being on the Same Page Comes First

Finally, there is one thing Rho **deliberately refuses to care about**: which Agent client you start from.

Models and Agent clients rotate every couple of months. You might run Claude Code or Codex in a terminal in the morning, inspect a pipeline in Google Antigravity in the afternoon, switch to DeepSeek Harness, OpenCode, Hermes Agent, or WorkBuddy at night, and occasionally open ChatGPT, Claude Desktop, or Doubao. If a data workbench forces you to abandon your preferred Agent or buy into a closed subscription, people will be back to copy-pasting within six months.

Rho stays agnostic to your entry point. We even inverted installation itself: instead of manually hunting through setup guides and shell commands, paste one sentence into your favorite Agent pointing it to `https://yulab-smu.top/Rho/doc/setup.md`, and the Agent checks the environment, installs `@rho-workspace/rho`, starts the local service, installs the shipped Skills, and connects itself to your project folder. Native sessions started in a terminal or external IDE—now including native discovery for Claude Code, Codex, and Google Antigravity—appear directly in Rho for inspection and continuation; if another window holds the write lock, Rho tells you where it is open and offers a branch copy instead of clobbering state.

Once the door is open like this, a deeper relationship emerges: **in Rho, Agents and humans are both users—and both developers.**

Humans browse figures, edit scripts, audit evidence, and write notes in the browser while Agents read and mutate the same project state through CLI, MCP, and Skills. Whenever a handy view or tool is missing, either a person or an Agent can author a plugin and install it for the next run—and for whoever picks up the project next.

![Multiple entry points converging onto one shared Rho Page](/assets/rstudio-for-ai-era/06-one-page.jpg)

*Figure 25: Whether entering from a browser, a terminal Agent, a desktop workbench like Google Antigravity, a chat app, or a local model, humans and Agents read and write code, live sessions, figures, plugins, and evidence on the same open Rho Page.*

When two or three Agents connect to the same project simultaneously—say Claude Code auditing the master table in your terminal, Google Antigravity cross-checking the script in its window, and Codex inspecting the open-data audit CSV in the background—the obvious worry is losing track of who is online, who is reading which script, and who just touched which table.

![Desktop split-screen with multiple external Agent chat windows on the left converging onto one shared Rho Page on the right](/assets/rstudio-for-ai-era/rho-external-agents-desktop.png)

*Figure 26: Multi-entry desktop collaboration (left: Claude Code terminal and Google Antigravity chat window illustrations; right: real running Rho workbench). You keep directing each Agent in its native window while Claude Code, Antigravity, and Codex converge onto the same `clusterprofiler-lin-xiaoman` Page on the right—showing who is reading which script, sorting which table, and whether any claims went stale.*

In the latest Rho release, multi-Agent collaboration is no longer a black box. Whenever multiple external Agents are active, a live presence bar (`3 operating`) surfaces across the top of Studio with each Agent's brand badge and current action; clicking any pill reveals its `Files touched` and `Recent Rho calls`. Individual Studio view tabs display live Agent badges and automatically stack into a multi-Agent badge (`2`) when two Agents read `recheck_open_data.py` simultaneously. In the bottom-left sidebar, the quiet `Connected` row upgrades into a multi-Agent icon card; clicking it opens the `Connection & access` drawer with every external Agent's live status, a one-click `Copy connect prompt`, and a reverse-chronological `Recent operations` feed where clicking any file jumps straight to its view.

![Animated multi-Agent presence in Studio: Antigravity, Claude Code, and Codex live bar, stacked badges, and Connection drawer](/assets/rstudio-for-ai-era/rho-multi-agent-presence.gif)

*Figure 27 (real capture GIF): Live multi-Agent presence. Google Antigravity, Claude Code, and Codex operate concurrently on `clusterprofiler-lin-xiaoman`: the top presence bar tracks all three Agents while `recheck_open_data.py` stacks a dual-Agent badge → clicking the Antigravity and Claude Code pills inspects each Agent's touched files and recent Rho calls → clicking the bottom-left multi-Agent card slides out the `Connection & access` drawer with all external Agents and live operations.*

![Rho Studio multi-Agent presence bar, stacked view tabs, and expanded Connection & access drawer](/assets/rstudio-for-ai-era/rho-multi-agent-presence.png)

*Figure 28: Real capture (multi-Agent presence and Connection drawer). Left rail lists natively discovered Antigravity, Claude Code, and Codex threads above the `3 operating · 3 Agents` Connect card; center links the live presence bar, stacked dual-Agent tab badge and inline `Reading` loci on `recheck_open_data.py`, and sort locus (`tier1_papers ✦ ↓`) on `journal_summary.csv`; right drawer details all three external Agents and clickable `Recent operations`.*

If you prefer staying inside a single window without juggling external clients, opening Rho's built-in `Agent` drawer works just as smoothly. Ultimately, Rho cares about one thing: providing a shared workbench where a researcher and any Agent can sit down together, see where every result came from, point directly at live figures, and verify the evidence.

![Rho Conversation Studio with built-in right Agent drawer sharing the same page across multiple Agents](/assets/rstudio-for-ai-era/rho-same-page.png)

*Figure 29: Real capture (single-window Same Page). Left rail lists natively discovered Antigravity (active green dot), Claude Code (orange), and Codex (blue) threads with the `3 operating · 3 Agents` Connect card; top bar tracks live multi-Agent activity; center Conversation Studio displays `open_data_breakdown.png` (with `Stick note` in the header) beside `recheck_open_data.py` (dual-Agent tab badge); right built-in `Agent` drawer retains the full dialogue, `Worked` tool trace, and `claude-opus-4-6` reply ready for the next turn.*

There is something quietly romantic about this. Whether human and Agent can achieve the mutual understanding of Boya and Zhong Ziqi—the classical Chinese musicians who understood each other's thoughts through a single chord—Rho is that bridge.

In *Liezi*, when Boya played the guqin thinking of towering mountains, Ziqi exclaimed *"lofty as Mount Tai"*; when he thought of flowing water, Ziqi answered *"vast as the rivers."*

Literature prizes subtlety, confirming alignment through unspoken cues. Modern science prizes clarity and efficiency—which is why a PI simply asks, **"Are we on the same page?"** so nobody has to guess.

Rho is that page. Whether you manage an Agent, or one Agent coordinates another, it does not matter—first, everyone gets to stand on the same page.

---

To be completely candid, Rho is still moving fast (currently distributed as an open-source npm package for macOS, Linux, and Windows) and is far from a finished end state: plots emitted by external shell runs of `Rscript` outside the Notebook remain static images for now, native desktop shells and multi-window detach are still ahead, and large-scale independent researcher usability evaluations are underway. We have no interest in overselling unfinished milestones; every limitation and fix is logged openly in the repository docs.

Returning to the opening question: with AI Agents everywhere, why do we still reach for RStudio?

Because what we never wanted to give up was not a 2011 shell, but the grounded feeling of sitting face-to-face with live data inside the analysis itself. In the AI era, RStudio does not need to disappear—it just needs to grow into its next form.

If you are tired of bouncing between R, Python, and different Agents, you do not even need to run install commands yourself—just send this line to your Agent:

```text
请阅读 https://yulab-smu.top/Rho/doc/setup.md 文档，按照步骤为我安装并配置 Rho。
```

See you on the same Page.
