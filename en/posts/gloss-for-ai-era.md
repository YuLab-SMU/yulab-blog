---
title: "AI Can Run the Entire Analysis for You—Why Are We Still Saving 'Dead Figures'?"
date: 2026-12-12
author: 夏永和
description: "What kind of scientific figure do we actually need in the AI era? We are building gloss and gloss-tools: sealing computational hard facts in a read-only .gloss core, stress-tested across six real public omics datasets, to plug deterministic silent-error gates, zero-distortion styling translation, and offline sign-off living research units into any mainstream AI workbench."
tags:
  - gloss
  - Agent
  - 数据可视化
  - 可重复性
lang: en
translated_from: af31a6b3da08e4b6
---

> What kind of scientific figure do we need in the AI era so that restyling feels effortless and every claim stays auditable?

![Cover illustration: above an open lab ledger floats a crystal sealing a figure, while outlier dots circled on the left page connect directly through the crystal to matching table rows, a code card, and an inspection lens on the right](/assets/gloss-for-ai-era/00-cover.jpg)

At the end of an R or Python analysis script, you type `ggsave("fig1.pdf")` or `savefig("fig1.png")`, watch the terminal exit with code `0`, and feel as if the life of a scientific figure has officially begun. In reality, that exact second is when its memory is wiped clean.

One moment before hitting save, the live session knew everything: which 36 patients entered the cohort, which 462 enriched pathways were cut off by significance ranking before plotting, which outlier points were quietly clipped by axis limits, which statistical estimator produced the curve, and which exact patient ID sat behind that anomalous red dot in the upper-right corner. The instant the figure lands on disk as a PDF, SVG, or PNG, that entire computational context evaporates, leaving behind data-blind Bézier curves, circles, and pixel grids.

For more than a decade, we treated that rupture as normal. Computing belonged to RStudio and Jupyter; layout polishing belonged to Adobe Illustrator; reporting belonged to PowerPoint and Word. Researchers bridged the severed lineage by memory and handwritten notes.

By late 2026, however, as large models and scientific Agents moved into daily research pipelines, that hairline crack turned into the single largest leak in the evidence chain.

Look upstream: data substrates like **LaminDB** now track the lineage of raw omics matrices and ingested tables rigorously. Look downstream: **89%** of bioinformatics and biopharma teams already use AI as their primary entry point for querying data, drafting manuscripts, and preparing reports (Benchling 2026 industry report). Yet right in the "last mile"—where analysis results become figures entering papers, lab meetings, and go/no-go decisions—data lineage snaps clean off, dropping every deliverable back into an unaddressable black hole of dead images.

Watching figures repeatedly lose their provenance between generation and delivery convinced me that this last mile needed to be rebuilt from scratch. In the AI era, what kind of scientific figure do we actually need?

My answer is direct: it should be **gloss** (the R core package that seals source figures at draw time, paired with the cross-language **gloss-tools** engine and interactive container).

Here is the difference at first glance. Take a standard intestinal mucosal pathway enrichment dotplot produced by `clusterProfiler`, seal it with `gloss`, and open it directly in a browser:

![First-glance real capture of the Gloss static container opening a real enrichment figure object](/assets/gloss-for-ai-era/gloss-canvas-overview.png)

*Figure 1: Real capture (default workbench of the Gloss main container). Shown on a 36-patient ulcerative colitis (UC) mucosal and mouse fecal microbiota transplantation pathway enrichment plot (`ibd1_mucosa_enrichment.gloss`): the top bar automatically raises an amber `Filter notice · 482→20` badge; the central dotplot switches cleanly between `Original / Colorblind-safe` and a `⇆ Compare original` pull-curtain; clicking the top-left `Oncostatin M receptor signaling` bubble immediately unfolds its exact raw table row (`p.adjust = 1.40e-12`, `hit count = 18`, and hit gene IDs), the compile-time data funnel (`482 → 20`), and within-cohort quantile positioning on the right.*

It is still the statistical graphic you know, but it is no longer a mute image. Nor is it limited to dotplots and heatmaps: phylogenetic trees, single-cell perturbation UMAPs, and high-resolution spatial transcriptomics cell polygons all sit on the exact same substrate. To explain why we rebuilt the figure layer at this exact spot, we first need to look at two tempting traps around "AI + scientific plotting"—and the quiet new threat keeping empirical auditors awake.

---

## 1. Avoiding Two Traps: Manual Restyling Breaks Lineage, Blind Automation Invites Silent Errors

When teams bring large models into scientific figures, two obvious product paths appear immediately. We thought through and tested both. Neither holds up.

Trap 1 is building merely a "figure beautification or ggplot tweaking plugin."

Restyling figures has always been painful. If you go back to edit R or Python plotting scripts, layout engines cannot see exact rendered glyph widths or multi-panel collisions ahead of time; nudging two overlapping labels means rerunning the entire script, and if that script includes random jitter or dynamic clustering, rerunning shifts point positions and column orders too. If instead you export an SVG into Illustrator (or feed raw SVG markup to an LLM), software and models see only meaningless `<circle>` and `<path>` nodes; accidentally dragging two real data observations while moving a text label, or corrupting an axis tick number, leaves no trace to the naked eye.

Even so, writing routine `ggplot2` or `matplotlib` boilerplate has already been commoditized by frontier LLMs. If a tool is positioned merely as a "natural-language wrapper for plotting scripts" or a cosmetic filter, its ceiling is tiny and disposable.

Trap 2 is building yet another "all-in-one monolithic AI research workbench."

The workbench entry points are already spoken for. Between Anthropic's Claude Science, OpenAI's Rosalind and Orchestra Bio ecosystem, Phylo's Biomni Lab, and daily coding Agents such as Claude Code, Codex, and Google Antigravity, researchers have already chosen where they talk to models and orchestrate tasks. Competing with frontier ecosystems over chat windows or forcing scientists to abandon their existing workbenches makes no sense.

What none of those general workbenches guards for front-line teams sits right at the moment a figure is rendered: **silent errors with exit code `0`**.

Anyone auditing bioinformatics pipelines over the past two years has felt the shift. The scariest failure is no longer a script crashing with a traceback; it is a script finishing cleanly with exit code `0` and producing a crisp figure while hiding process flaws underneath. ToolUniverse audits have documented widespread exit-code-`0` silent row drops and statistical mismatches; empirical studies went further, showing that iterative hidden filtering and cherry-picking during exploratory plotting can inflate false-positive rates to **54%–98%**, while leaving zero visible trace in the final manuscript or slide deck (PNAS 2026 empirical analysis).

These failure modes take distinct shapes across omics modalities and plot geometries:
* **Routine statistical and enrichment plots**: Adding `scale_y_continuous(limits = c(0, 50))` to tighten whitespace causes `ggplot2` to drop out-of-bounds extreme patients silently; or upstream enrichment yields `482` significant pathways while the plotting call keeps `top 20`, leaving `ZO-1` (`TJP1`) and `Claudin-1` (`CLDN1`) completely missing even though wet-lab assays confirmed intestinal barrier collapse;
* **Pathogen phylogenies and phylogeography**: Fitting a molecular clock to an unrooted tree, or running ancestral state reconstruction under severe regional oversampling (exceeding half the cohort), still yields colorful published trees—and naive outlier filters can quietly delete a decades-old "frozen-evolution" re-emerged viral lineage;
* **Single-cell CRISPRa perturbation screens (Perturb-seq)**: In real K562 combinatorial perturbation datasets, more than a quarter of guide-bearing cells can be unactivated "escaper cells" compounded by strong cell-cycle confounding—yet uncleaned UMAPs still exit with code `0` and look deceptively crisp;
* **High-resolution spatial transcriptomics (Visium HD)**: Square 8 μm bins straddling tumor–stroma boundaries mix transcripts from adjacent cells into a single bin, mimicking a "novel hybrid boundary cell state," while spatial autocorrelation drives naive independence p-values artificially tiny.

Look at how stark that gap is across the industry value chain:

![Three-layer value chain and the last-mile lineage gap](/assets/gloss-for-ai-era/01-value-chain.jpg)

*Figure 2: The "last-mile" break between raw data and scientific reporting. Upstream systems like LaminDB preserve raw table lineage, but saving a flat PNG/PDF at the end of a script severs provenance and hides silent row drops; `gloss` seals a `.gloss` source core with a single `gloss(p)` call at draw time, powering gated error checks, zero-distortion restyling, and cross-figure living reports downstream.*

LaminDB guards data lineage before analysis enters a script, and mainstream AI workbenches own natural-language orchestration. **`gloss` stakes out the scarce layer right between them: the deterministic gatekeeper and lineage substrate for the last mile where analyses become figures, manuscripts, and decisions.**

---

## 2. Eliminating Step-0 Friction: Keep the Core Narrow and Hard, Make the Outlets Wide and Alive

Once the positioning is clear, the first engineering discipline is **never dying at Step-0 setup friction**.

Lab automation offers a sobering lesson: roughly **70%** of expensive automation hardware ends up sitting idle—not because the machines fail, but because Step-0 configuration costs too much effort. Any tool that asks bioinformaticians to spend half an hour learning config files or rewriting ten years of `ggplot2`, `ggtree`, or `ComplexHeatmap` habits loses 90% of users before they start.

In the upstream R package `gloss`, we pushed user friction down to the floor: **keep plotting the exact way you already plot, without rewriting a single line of plotting code.**

Whether your figure comes from `ggplot2`, multi-subplot `patchwork`, dual-dendrogram `ComplexHeatmap`, `ggtree` multi-ring phylogenies, `sf` spatial cell polygons, or R `base` / `grid` graphics, once you have the plot object `p`, you wrap one line:

```r
cap <- gloss(p, sources = list(code = "plot_mucosa.R"), upstream = raw_enrichment_482)
gl_asset_bundle(cap, "ibd1_mucosa_enrichment.gloss")
```

In a single draw pass (never redrawing twice and scrambling random seeds), `gloss(p)` freezes everything that would otherwise evaporate into `<fig>.gloss/`: the untouched device reference `original.svg`, an addressable `scene.svg` with deterministic `<g id="L...">` leaf IDs (with dense scatter layers accelerated automatically via Canvas2D spatial grids inside the interactive container), `raw` and engine-`built` data frames, reversible scale dictionaries, the pre-plot and draw-time sample funnel (`data_funnel` and `row_accounting`), `omitted.json` recording excluded columns or rows with neutral reasons, source snapshots, and `manifest.json` locking every file with SHA-256 digests.

With that immutable source crystal in place, the architectural maxim of downstream `gloss-tools` fits into one sentence: **Keep the Core Narrow, Hard, Read-Only, and Zero-Guesswork; Make the Outlets Wide, Alive, Connected, and Evolvable.**

![Read-only narrow core and four-part decoupled object space](/assets/gloss-for-ai-era/02-object-space.jpg)

*Figure 3: Four-part physical separation in the Gloss Object Space. The left `.gloss/` read-only source core is locked by SHA-256 digests and never mutated in place; presentation variants live in `.gloss.view/`, epistemic ledgers and bespoke interactive widgets live in `.gloss.work/`, and everything packages cleanly into a single offline `.gloss.html` file.*

On disk, four distinct accounts stay strictly separated:
* `<fig>.gloss/` (Read-Only Source Core): compiler-locked computational generation facts; mutating even one byte trips SHA-256 verification;
* `<fig>.gloss.view/` (Fidelity View Layer): declarative styling specs, zero-distortion re-rendered journal SVGs, and independent affine verification receipts;
* `<fig>.gloss.work/` (Cognitive & Growth Space): a four-tier epistemic ledger (focus probes, provenance-tagged external evidence, data-reverified hypotheses, human decisions) alongside an open `artifacts/` layer storing bespoke interactive widgets, lenses, layouts, and notes co-created with Agents;
* `<fig>.gloss.html` (Offline Living Research Unit): a self-contained single-file static webpage bundling core, container, views, ledger, and persisted artifacts for collaborators, PIs, or journal supplements.

To get here, we had to perform major surgery on our own codebase. Early on in `packages/canvas`, we fell into classic software habits and grew nearly `7,770` lines of hardcoded chart modes, layout templates, and plot-type heuristics. Real research projects exposed the flaw immediately: scientific visualization is inherently long-tailed and heterogeneous, and fifty hardcoded templates still fail on the fifty-first experimental design.

During our refactor, we cut more than half of those rigid hardcoded panels, distilling the main container down to **five universal UX/UI primitives** (composable Split+Tabs spatial stage, mark addressing and cross-board selection bus, constrained direct-manipulation engine, `window.gloss` sandboxed runtime SDK, and a minimal trust/source inspector)—while keeping the entire Python engine and MCP server at **zero third-party Python dependencies and zero mandatory live R dependency**.

Stepping back with a minimal container gave Agents room to shine. When a specific biological figure needs a custom interactive lens, the Agent inspects `.gloss` tables and scene semantics, writes a tailored widget on the spot, and persists it into `.gloss.work/artifacts/` for reuse across sessions.

For instance, when examining a *Nature Medicine* brain-tumor myeloid multi-omics figure (`nm2_comparecluster_gobp.gloss`), embryonic microglia (`Fetal_Hypoxia`) and glioblastoma macrophages (`GBM_Hypoxia_TAM`) both light up a prominent bubble labeled `response to hypoxia` (`GO:0001666`). At first glance, it looks as if tumor macrophages are recapitulating a fetal hypoxia program. After querying the underlying table and seeing almost disjoint gene hits, the Agent generated and mounted a custom "Homonymous Hypoxia Pathway Gene Dissector" widget straight into the right-hand `Tools` slot:

![Real capture of the minimal main container mounting an Agent-authored hypoxia pathway gene dissector widget](/assets/gloss-for-ai-era/gloss-bespoke-widget.png)

*Figure 4: Real capture (minimal main container + Agent-authored bespoke widget). Addressing the apparent overlap of `GO:0001666 (response to hypoxia)` across two clusters in `nm2_comparecluster_gobp.gloss`, the container itself ships zero hardcoded enrichment dissectors; the Agent reads the raw table, generates the dissector widget into `artifacts/`, and lays out 10 fetal-specific glycolysis genes versus 6 GBM pathologically co-opted targets—sharing only `SLC2A1` (`Jaccard = 5.9%`), with clickable gene pills linked across figures.*

No brittle UI templates, and zero compromise on locked underlying data. On top of this substrate sit three capabilities ranked directly by front-line research pain.

---

## 3. Three Trump Cards Guarding the Last Mile

Ordered by what research teams and regulated pipelines feel most acutely every day, `gloss`'s capabilities interlock with a clear hierarchy: gated silent-error auditing is the defensible moat, constraint-safe restyling is the instant adoption hook, and cross-figure entity grounding is the long-term wall against AI hallucination.

### 1. Fail Loudly: Installing a Deterministic Audit Brake Pad on AI

In **OmicsBench**, an empirical benchmark of LLM bioinformatics workflows, one finding stands out: without switching to a larger model, simply inserting a **deterministic gated feedback check** into an Agent's loop lifts every frontier model's score by **9 to 13 percentage points**—a jump comparable to a full model generation upgrade.

That result aligns directly with regulatory red lines in biopharma (the FDA-EMA 10 guiding principles for AI and EU GMP Annex 22): AI may explore freely inside a sandbox, but any artifact crossing into formal reporting or regulatory evidence pipelines must pass deterministic verification plus substantive human sign-off.

When we designed `gloss-mcp` (18 annotated gated tools), we enforced one strict rule: **never expose mere "dump raw giant files" endpoints to the LLM.** Flooding context windows with multi-megabyte SVGs and fifty-thousand-row CSVs burns tokens and breeds hallucination. Instead, an Agent starts with `gloss_inspect` (`< 4 KB` semantic health X-ray), queries rows via bounded `gloss_query`, and hits deterministic `PASS` / `WARN` / `FAIL` gates via `gloss_audit` and `gloss_diff` before delivery.

![Fail Loudly deterministic audit gate diagram](/assets/gloss-for-ai-era/03-fail-loudly.jpg)

*Figure 5: Forcing silent errors hidden behind "exit code 0" into plain sight. `gloss` audit gates emit structured `PASS / WARN / FAIL` diagnostics across pre-plot funnel cuts, out-of-bounds scale clipping, caption statistic mismatches, and cross-version diffs.*

On a researcher's desktop, plugging this gate into an existing AI workbench feels completely natural—natural-language prompts in Claude Code on the left, live SSE-synced `glt open` canvas on the right:

![Real capture of Claude Code on the left collaborating with the live Gloss canvas on the right via gloss-mcp](/assets/gloss-for-ai-era/gloss-agent-and-canvas.png)

*Figure 6: Real capture (mainstream AI workbench connected via `gloss-mcp`). In the left Claude Code window, the researcher asks why wet-lab assays show gut barrier leakage while `ZO-1` and `Claudin-1` are missing from the enrichment plot; calling `gloss_inspect`, `gloss_audit`, and `gloss_query`, the Agent flags the `482 → 20` pre-plot truncation funnel, verifies in the raw table that `ZO-1/TJP1`, `CLDN1`, and 36 other tight-junction genes are moderately downregulated across the board (cut off by the hard threshold), and recommends a full-ranking GSEA rescue (`NES = -2.86`).*

Beyond catching silent row drops, two routine manuscript headaches during submission and revision become deterministic checks. First is **Quantitative Caption Reconciliation**: if manuscript prose claims "promotion group `n = 24`, mean increased by `18.5%`, error bars show `SD`," `gloss_audit` reconciles group-scoped plotted counts (`resolve_count_scope`) and statistical layer slots directly against the bundle—if a claim contradicts the figure, export status and audit failure stay strictly separated rather than stamping a misleading green badge. Second is **Sentence-Level Manuscript Figure Diff (`glt diff` / `gloss_diff`)**: when reviewers ask for 10 additional patients and you rerun a figure, running `glt diff old.gloss new.gloss --manuscript paper.md` performs row-order-independent entity and value alignment, classifying every citing sentence into `MUST_UPDATE`, `PREEXISTING_ISSUE`, `STILL_HOLDS`, or `NEEDS_REVIEW`.

Here we owe an honest confession from our own red-team testing. Early builds displayed a prominent green shield reading "Fidelity Certified" whenever geometry checks passed. During an adversarial red-team session, a skeptical senior PI who writes zero code looked at the screen from a reviewer's seat and asked coldly: **"By what authority does a plotting tool endorse scientific conclusions on behalf of peer review?"**

That question cured our engineering hubris on the spot. We stripped every overreaching certification slogan, renamed the badge to a modest `Plot Unmodified`, and printed an explicit scope boundary inside the verification pane: **This check verifies only that plotted coordinates match the input table without silent out-of-bounds point loss; upstream experimental design, grouping validity, and choice of statistical test remain the independent responsibility of researchers and peer reviewers.** Staying honest about what deterministic code can and cannot prove is exactly what earns a scientist's trust.

### 2. A Semantic Styling Translation Layer with Physical Red Lines: Restyle Freely, Move Data Zero Points

If gated auditing lets PIs and compliance leads sleep at night, **restyling figures under a physical data-lock red line** is what hooks PhD students and bioinformaticians within three seconds and brings `.gloss` into daily workflows.

Scientists express styling intent in plain language every day: "Format to *Nature* double-column width, switch to an Okabe-Ito colorblind-safe palette, pull overlapping gene labels apart with leader lines, and standardize text to 7 pt." What has always been missing is a **Semantic Translation Layer** that turns those instructions into executable scene operations while guaranteeing zero displacement of true data coordinates.

`gloss-tools` grounds this guarantee on `SemanticSceneGraph` and **three-tier `role_contracts`**:

![Safe semantic styling translation layer and three-tier edit contract diagram](/assets/gloss-for-ai-era/04-safe-translation.jpg)

*Figure 7: The semantic styling translation layer with physical data red lines. Natural-language prompts and direct canvas dragging split into two tracks: typography, semantic palettes, and leader-line labels evolve freely in the visual styling lane, while scatter coordinates, heatmap cells, survival censoring `+` ticks, and axis tick values stay physically padlocked in the data truth lane under $\Delta = 0.000\text{ pt}$ affine verification.*

* `locked` (Physically Immutable): scatter point centers, boxplot quantiles, heatmap matrix cells, Kaplan-Meier censoring `+` marks, phylogenetic branch lengths, and axis tick values. Neither solver passes, Agent `gloss_compile_view` calls, nor human mouse dragging can budge them;
* `editable` (Fluid Expression): font families and sizes, stroke widths, bijectively bound semantic color tokens (updating a group color updates marks and legend keys in lockstep, eliminating plot-legend desync), and anchored leader-line label avoidance;
* `gated` (Explicit Human Authorization): scale breaks (such as `ggbreak`) or range changes default to blocked unless backed by an explicit human `authorized_gates` grant, which cannot be silently carried over across data versions.

Every compiled `.gloss.view` variant must pass an independent mathematical affine invariance check (`fidelity_gate`). Across our empirical evaluation suite, all 8 journal publication profiles compiled at `8/8` pass rate with geometric data drift equal to **$\Delta = 0.0000\text{ pt}$**; all `5/5` simulated adversarial LLM SVG coordinate tamperings were caught immediately; and across classic *Nature Methods* (Points of View) perceptual flaw cases, color-vision-deficiency distinguishability $\Delta E_{\text{CVD}}$ rose from `5.95` to `49.99` with `0.0000 pt` data drift.

You never have to take a numeric receipt on blind faith, either. Clicking `⇆ Compare original` pulls a live full-color curtain right across the figure:

![Real capture of a 36-patient multi-omics heatmap with the full-color comparison curtain and 0.000 pt fidelity receipt](/assets/gloss-for-ai-era/gloss-curtain-fidelity.png)

*Figure 8: Real capture (full-color comparison curtain and mathematical fidelity receipt). After compiling a double-column Okabe-Ito colorblind-safe view of a 36-patient anti-TNF multi-omics `ComplexHeatmap` (`ibd4`), dragging the `◀ Original | Double-column CB ▶` curtain confirms cell-for-cell alignment between the red-green original on the left and the blue-orange restyled view on the right; the right-hand "Versions & Verification" tab lists the `sha256:82df7f0d...` digest, `0.000 pt` geometric deviation, and the explicit scope disclaimer.*

The real lifesaver arrives 48 hours before a submission deadline. When a collaborating hospital sends 10 external validation patients (expanding the cohort from `36` to `46`) and hierarchical clustering reshuffles every sample column, manual Illustrator edits would have to be redone from scratch.

Because `gloss` stores declarative styling bound to semantic keys rather than flat pixels, calling `gloss_replay_view` (`glt view replay`) replays the entire double-column colorblind spec onto the 46-patient reshuffled heatmap in **under 2 seconds**. Beside it, 18 multi-layer white-halo cloned labels (`geom_text_repel`, which leave white ghost trails if dragged in ordinary vector editors) de-overlap in lockstep with zero ghosting while keeping underlying network nodes locked:

![Real capture of 36-to-46 patient cross-version view replay and zero-ghost white-halo label de-overlapping](/assets/gloss-for-ai-era/gloss-edit-and-replay.png)

*Figure 9: Real capture (cohort-expansion cross-version replay + white-halo label avoidance and lineage alert). On the left, `ibd4_v2` adds 10 external validation patients (`n = 46`) with completely reshuffled column clustering, inheriting the double-column colorblind view in 1.8 seconds via `view replay` (`0.000 pt` drift) and styling the new `Batch_ExtVal` track automatically; in the center, 18 white-halo gene labels in `ibd3` separate cleanly with locked data nodes; in the bottom right, dual-hash lineage tracking flags 3 hypotheses bound to the earlier cohort for re-verification on v2.*

### 3. Cross-Figure Entity Evidence Graphs and Mandatory Data Reverification: No Storytelling from Pixels

Once single-figure errors and restyling are solved, we hit the deep water where AI-adopting research teams struggle most: **the moment an LLM enters real project context, it starts inventing plausible stories from plot appearances.**

Models are not failing for lack of general knowledge. Scientific causality never lives inside a single isolated table; it floats in a "supersaturated solution" outside the figure frame—a lab notebook line noting that Batch 2 thawed thirty minutes late in winter, clinical antibiotic logs, or a preprint posted yesterday. Give an Agent only a flat PNG, and it sees "four non-responder dots breaking away in the upper right" without knowing which patients they are, retreating into generic textbook clichés. Give it only a hundred-thousand-row CSV, and the numbers lack the visual tension that tells a human eye what is anomalous and worth investigating.

**Visual pattern tension paired with `.gloss` hard context forms the exact seed crystal that precipitates verifiable truth out of that supersaturated solution.**

Across a project directory, `.gloss-project.json` automatically indexes shared patient IDs, gene symbols, strain IDs, and `parent_capture_id` lineage across every `.gloss` figure. Selecting outlier non-responder `UC_019` on a heatmap or survival curve penetrates across all 7 multimodal figures—pulling up exact records across mucosal dotplots, GSEA, and a 28-strain *Clostridiales* `ggtree` phylogeny (`C_scindens_UC019` inside a monophyletic `baiCD`-deleted clade).

Crucially, `.gloss.work/` enforces **four-tier epistemic hygiene**:
1. Canonical Bundle Facts (`.gloss/`): what was computed and drawn, with zero speculation;
2. Provenance-Tagged External Evidence (`evidence.json`): lab logs (`local_field`) and literature (`public_world`) must carry explicit `source_uri` and entity anchors;
3. Data-Reverified Hypotheses (`hypotheses.json`): any causal explanation proposed by an Agent must run deterministic checks back against bundle/project data, recording `supports`, `refutes`, or `unmeasured` while preserving ruled-out negative branches;
4. Human Scientific Commitments (`decisions.json`): the researcher signs off on accepted mechanisms, ruled-out confounders, or the next stratified verification plot to spawn.

![Real capture of dual-figure cross-entity spotlighting and the anti-cherry-picking three-state epistemic ledger](/assets/gloss-for-ai-era/gloss-epistemic-graph.png)

*Figure 10: Real capture (dual-figure cross-entity linking and three-state hypothesis ledger). `ibd3` network and `ibd4` 36-patient heatmap sit side by side with synchronized cross-figure spotlighting on `UC_019 / OSM / NR1H4`; the right-hand "Evidence & Hypothesis Verification" panel displays all three branches side by side to prevent cherry-picking: suspected winter sequencing batch bias (`HYP-WINTER-BATCH-BIAS`) is marked `Excluded / Refuted` in red after three-batch stratification (Fisher `p = 0.74`); the microbial `baiCD`-loss–secondary bile acid–FXR–OSM axis (`HYP-BAICD-FXR-OSM-AXIS`) is marked `Data Supported` in green; and unmeasured crypt-base stem-cell FXR nuclear IHC (`HYP-CRYPT-FXR-PROTEIN-IHC`) stays honestly marked `Unmeasured` in amber.*

Keeping refuted confounders and unmeasured boundaries right beside the figure eliminates retroactive storytelling. Months later during peer-review revision or biomarker handoff, anyone opening the figure sees immediately why batch bias was ruled out and which wet-lab stain remains open.

---

## 4. Beyond Demo Figures: Stress-Testing Six Real Public Datasets Across Three Geometry Classes

If everything above lived only inside our own IBD showcase cohort, working bioinformaticians would be right to stay skeptical. Real-world omics figures are wildly heterogeneous: phylogenetic branch topologies, thousands of combinatorial CRISPRa single-cell points paired with epistasis matrices, and subcellular spatial transcriptomics cell polygons break in completely different ways.

To avoid living inside our own demo bubble, we built an independent multi-domain benchmark and blind-test sandbox (`gloss-case-tests`): **6 raw public datasets** (every single one SHA-256 locked in `DATA_PROVENANCE.json`, with zero fabricated counts) spanning three orthogonal domain plugins—**phylogeny (`phylogeny`)**, **combinatorial perturbation (`perturbation`)**, and **high-resolution spatial omics (`spatial`)**—all running through the exact same microkernel loop (**compute → `.gloss` seal → domain plugin diagnostics + human canvas override → recompute → cross-round convergence verification**) and cross-checked on both an Apple Silicon MacBook (macOS ARM64) and our lab's CentOS 7 Slurm compute node (`cnode01` x86_64).

### 1. Pathogen Phylogeny and Molecular Clocks: One Human Pin Stops AI From Deleting the 1977 Frozen Lineage

For phylogenetics, we loaded four classic real pathogen cohorts specifically to test when to stop an Agent from over-pruning, when to overturn a naive visual hunch, and when to admit uncertainty honestly.

The sharpest drama comes from TempEst's famous **1918–2000 H1N1 influenza dataset** (`ice_viruses.fasta`, 52 real isolates including the 1977 USSR re-emergence whose sequences stayed genetically frozen at 1950s levels). On Round 1's raw maximum-likelihood tree, `PhylogenyPlugin` immediately fires four genuine alerts: `UNROOTED_OR_OUTGROUP_MISPLACED`, `CLOCK_OUTLIER`, `CLADE_CLOCK_SHIFT`, and `TRAIT_NON_MONOPHYLETIC`.

An ordinary automated QC script seeing clock outliers would happily wipe out the 1977 USSR clade alongside genuine lab contaminants—deleting the single most important biological discovery in the dataset. Inside the `gloss` loop, the researcher pins an instruction directly onto the `A.USSR.90.1977` clade on the canvas: keep the 1977 frozen re-emerged clade and do not drop it as an ordinary outlier. `compile_feedback_packet` elevates that human canvas directive (`human_priority_override = true`), so Round 2 removes only the 7 verified laboratory contaminants (disclosed transparently in `data_funnel`: `52 → 45`), and Round 3 fits a parallel-slope piecewise molecular clock whose $R^2$ jumps from `0.8524` to **`0.9612`**, pinpointing **27.72 years** of evolutionary stasis (`HYP-1977-FROZEN-STASIS = Data Supported`):

![Side-by-side live capture of the H1N1 1977 frozen-clade phylogeny and dual-slope root-to-tip clock regression](/assets/gloss-for-ai-era/gloss-case-ice-viruses.png)

*Figure 11: Real capture (`01a-ice-viruses`, final closed-loop round on 52 real TempEst H1N1 isolates). Left board shows the rooted `ggtree` phylogeny switched to the collision-free Okabe-Ito colorblind-safe view with zero piercing leader lines; center board displays the parallel-slope root-to-tip regression (`Dual-Slope RTT`, 1918–1957 baseline vs. 1977+ frozen clade shifted by `27.7 yrs`, $R^2 = 0.961$); right dock discloses the `52 → 45` contaminant funnel and records `HYP-1977-FROZEN-STASIS` as Data Supported.*

Switching the exact same `PhylogenyPlugin` onto a real **ICU carbapenem-resistant *Klebsiella pneumoniae* hospital outbreak cohort** (REACT `Kpneumo_tree.nwk` + `MAGs_amr.csv` + `rooms.csv`, 47 ICU isolates) shifts the geometry to a three-ring `ggtree + gheatmap + ggnewscale` resistance and room-overlap atlas. Round 1 catches 7 weakly supported nodes and non-monophyletic resistance phenotypes (20 CRE and 26 ESBL strains interleaved). After comparing equal-rates vs. all-rates-different ancestral state models via `ape::ace()` (ER `AIC = 55.46` outperforms ARD) and overlaying hospital room trajectories (Room 520 shared across 4 patients), the ledger marks the "single clonal outbreak" hypothesis in red as **`Excluded / Refuted`** (`HYP-CRE-SINGLE-CLONAL-ORIGIN = refutes`), while verifying zero-drift cross-version view replay anchored by content-based MRCA hashes (`clade_sha256`, never hardcoded internal node indices):

![Live capture of the ICU Klebsiella pneumoniae multi-ring AMR phylogeny with refuted clonal-origin hypothesis](/assets/gloss-for-ai-era/gloss-case-kpneumo-multiring.png)

*Figure 12: Real capture (`01b-react-kpneumo`, 47 real ICU Klebsiella pneumoniae isolates in a multi-ring phylogeny). Three `ggnewscale` rings map sample site, AMR phenotype, ICU ward, and Room 520 links; the top pill confirms MRCA-anchored cross-version view replay (`Colorblind-safe (replayed)`); the right dock discloses the `47 → 46` outgroup pruning funnel and marks `HYP-CRE-SINGLE-CLONAL-ORIGIN` as Excluded / Refuted.*

Two additional real pathogen cohorts round out the "anti-overconfidence" and "anti-false-alarm" controls. On the **Connecticut raccoon rabies virus phylogeography dataset** (PMC11711587, 71 CT + 304 NA BEAST annotated trees plus empirical `tipswap` trees), Round 1 catches severe West Corridor oversampling (`56.3%`); stratified downsampling in Round 2 (`71 → 49`, reducing the dominant region to `46.9%`) uncovers 3 high-entropy deep internal nodes—which the convergence gate accurately classifies as `PROGRESSED_NEW_TENSION` instead of green-lighting prematurely. After Round 3 runs 200 tip-label permutations (Fitch score `11` vs. null mean `20.97`, $p = 0.005$), compares against empirical BEAST tipswap controls (root posterior `0.526` vs. `0.141`), and maps 11 $\text{BF} \ge 10$ diffusion links, the ledger marks spatial structure above chance as `Data Supported` while honestly leaving single-county deep root origin as **`Unmeasured`** (`unmeasured`). Meanwhile, the **BactDating *Staphylococcus aureus* clock baseline** (`staph.rda`, 58 isolates, 1982–2007) reaches `CONVERGED` cleanly in 2 rounds right after `ape::rtt()` rooting ($R^2: 0.7024 \to 0.7378$, max robust $|z| = 1.994$), confirming the plugin stays quiet on clean data.

### 2. Combinatorial CRISPRa Single-Cell Perturbations: Separating Real Epistasis From 899 Escaper Cells

The second track runs on **100% real Norman et al. 2019 K562 combinatorial CRISPRa Perturb-seq expression data** (`3,764` cells × `618` highly variable genes sliced from `perturb_processed.h5ad`, joined 1-to-1 with real `GSE133344` `guide_identity` barcodes, zero synthetic counts).

Right on Round 1's raw `Seurat` UMAP, `PerturbationPlugin` flags two real confounders that silently wreck genetic interaction scores: among 3,364 guide-assigned cells, **899 (26.7%)** are genuine unactivated escaper cells (`ESCAPER_CELLS_DETECTED`), and PC1 is strongly confounded by cell-cycle phase ($|\rho| = 0.4659$, `CELL_CYCLE_CONFOUNDING`). Removing escapers and regressing out `S.Score / G2M.Score` in Round 2 drops cell-cycle correlation to $|\rho| = 0.0884$—immediately exposing two genuinely underpowered perturbations (`MAP2K6` with only `11` cells and `C3orf72+FOXL2` with `28` cells, `LOW_CELL_COUNT_PERTURB`). Rounds 3 and 4 build the `ComplexHeatmap` epistasis atlas, verify dual-sgRNA concordance on real independent guides (`IGDCC3+TGFBR2` `_1` vs. `_2` cosine similarity **`0.8945`**, `Data Supported`, while refuting non-additive synergy for `CEBPE+RUNX1T1` as buffering interaction), and converge after enforcing `min_cells >= 30` with 200× bootstrap confidence intervals.

![Side-by-side live capture of real Norman 2019 Perturb-seq UMAP and validated genetic interaction atlas](/assets/gloss-for-ai-era/gloss-case-norman-perturbseq.png)

*Figure 13: Real capture (`02a-norman2019-perturbseq`, 100% real Norman 2019 expression matrix). Right board renders Round 1's 3,764 real K562 cells on UMAP (automatically engaging the Canvas2D dense-scatter accelerator for lag-free interaction); left board shows Round 4's validated epistasis atlas across 2,826 clean cells after removing 899 escapers and 2 underpowered perturbations; the right dock tracks the `3,764 → 2,826` funnel alongside the supported `IGDCC3+TGFBR2` and refuted `CEBPE+RUNX1T1` hypotheses.*

### 3. Subcellular Spatial Transcriptomics: Switching From 8 μm Bins to `sf` Cell Polygons to Debunk "Hybrid Boundary Cells"

The third track tests the trickiest geometry of all: a real **human colorectal cancer Visium HD 400×400 μm tumor–stroma–immune interface ROI** (2,500 real 8 μm bins + RCTD deconvolution + H&E tissue backdrop).

On Round 1 at 8 μm bin resolution, `SpatialPlugin` raises three red-and-amber flags simultaneously: tissue-edge UMI drop-off (`EDGE_UMI_ARTIFACT`, 384 edge bins), severely fragmented non-spatial clustering (neighborhood purity `0.6385`, `SPATIAL_FRAGMENTATION`), and strong spatial autocorrelation (Moran's $I = 0.7179$, `SPATIAL_AUTOCORRELATION_BIAS`). Round 2 runs edge QC and spatially aware clustering to lift purity to `0.8794`—only to surface a striking **21.0%** double-positive signal rate right along the interface (versus `0.4%` in tissue cores, `BOUNDARY_MIXED_SIGNAL`).

Reading that plot casually, it is tempting to announce a "novel epithelial–stromal hybrid cell state along the tumor front." Inside the closed loop, Round 3 switches plot geometry from square 8 μm bins to **`529` segmented `sf` cell polygons**, attaching the polygon sidecar (`scene/polygons/`) and a `bin_8um ↔ cell_polygon` cross-resolution bridge (brushing `529` cell polygons traces cleanly back to the `2,116` underlying 8 μm bins). That cross-resolution check proves the double-positive signal is purely bin-level spillover across cell membranes, marking `HYP-BOUNDARY-HYBRID-CELLTYPE` as **`Excluded / Refuted`**; Round 4 then runs 200× spatial torus block permutations ($p = 0.00498$) to reach convergence:

![Live capture of human CRC Visium HD 529 sf cell polygons with stroke highlight and localized inspector](/assets/gloss-for-ai-era/gloss-case-visium-hd.png)

*Figure 14: Real capture (`03a-visium-hd-roi`, Round 4 final view of the Visium HD CRC 400×400 μm ROI). Clicking `cell_12_16` among 529 `ggplot2::geom_sf` cell hexagons highlights its polygon outline while dimming the background; the right dock displays clean humanized cell measurements (`Spatial Niche: Desmoplastic CAF Stroma`, `Total UMI: 4435`, `EpCAM Marker: 0.213`, `Spatial Perm p-value: 0.005`, suppressing verbose WKT strings) together with the `2,500 → 529` cross-resolution funnel.*

### 4. Dual-Platform Benchmark Ledger—and Three Real Bugs Flushed Out by Real Data

Running all six public datasets end-to-end on both an **Apple Silicon MacBook (`50.1s`)** and our lab's **CentOS 7 Slurm compute node `cnode01` (`200.4s`, peak RAM `1.0 GiB`)** produced **100% identical** per-round diagnostic codes, loop actions, and hypothesis verdicts across platforms:

| Case ID | Domain Plugin | Real Public Dataset | Key Closed-Loop Turning Point | MacBook / Slurm `cnode01` Result |
| :--- | :--- | :--- | :--- | :---: |
| `01a-ice-viruses` | `phylogeny` | TempEst 52 H1N1 strains | Human canvas override saved the 1977 frozen clade; dual-slope clock $R^2: 0.8524 \to 0.9612$ (`27.72` yr stasis) | `CONVERGED` (`6.5s` / `33.4s`) |
| `01b-react-kpneumo` | `phylogeny` | REACT 47 ICU *K. pneumoniae* | Multi-ring `ggnewscale` + ER/ARD + Room 520 refuted clonal origin; MRCA `clade_sha256` zero-drift replay | `CONVERGED` (`4.8s` / `21.2s`) |
| `01c-rrv-rabies` | `phylogeny` | PMC11711587 71 CT + 304 NA rabies | Stratified downsampling exposed deep high-entropy nodes; 200× tipswap ($p=0.005$) left deep root `unmeasured` | `CONVERGED` (`4.1s` / `18.0s`) |
| `01d-bactdating-staph` | `phylogeny` | BactDating 58 *S. aureus* | Clean control: `ape::rtt()` rooting converged in 2 rounds ($R^2: 0.7024 \to 0.7378$), zero false alarms | `CONVERGED` (`3.0s` / `14.6s`) |
| `02a-norman2019-perturbseq` | `perturbation` | Norman 2019 real 3,764 cells | Flagged 899 real escapers + cell cycle ($\lvert\rho\rvert: 0.466 \to 0.088$); dual-guide $\cos=0.8945$ verified | `CONVERGED` (`20.3s` / `76.0s`) |
| `03a-visium-hd-roi` | `spatial` | CRC Visium HD 2,500 8 μm bins | Switched to `529` `sf` cell polygons + cross-resolution bridge refuting hybrid cells; 200× perm $p=0.00498$ | `CONVERGED` (`11.4s` / `37.1s`) |

Even more valuable than the passing checkmarks were **three genuine engineering bugs that synthetic unit tests missed and real public data exposed immediately**:

First, on the tightly packed 45-tip rectangular H1N1 tree (`01a`), toggling the top-right colorblind-safe button suddenly sent 29 neatly aligned tip labels colliding into one another with dashed leader lines slicing straight through text centers. Digging in revealed that `view_compiler.py` coupled label collision avoidance to pure palette presets, checked collisions only against already-placed neighbors while ignoring unplaced rows, and anchored leader lines to text horizontal midpoints. Decoupling the presets, adding full-neighbor collision awareness, and anchoring leaders to the nearest bounding-box edge dropped false label moves from `29` to zero.

Second, on the Visium HD cell polygon atlas (`03a`), 484 out of 529 hexagons refused to click in the browser. Tracing into the R `gloss` extractor showed that `ggplot2::StatSf` populates intermediate `xmin / xmax / ymin / ymax` columns with the panel-wide tissue extent rather than individual cell bounds, causing `ggplot_built_row_centers()` to skip per-polygon centroid parsing and misbind all but 45 central cells. Fixing per-`sfg` centroid extraction in R plus adding Canvas `scene/polygons/` hit-testing and `<path>` stroke highlighting raised exact row binding from `45/529` to **`529/529 (row_exact)`**.

Third, right after our M3 audit upgrade (`057dfa9`) wired general audit checks into the feedback packet, these six real datasets immediately caught a semantic friction: on all 5 cases that properly removed contaminants or escapers and disclosed every dropped observation in `data_funnel`, cross-round convergence already reported `CONVERGED`, yet single-bundle `compile_feedback_packet` kept returning `RECOMPUTE_REQUIRED` solely because of the informational `PRE_PLOT_FUNNEL_EXCLUSION` notice. You never uncover edges like that with toy scatterplots; throwing real public cohorts into the loop is how the engine builds real muscle.

---

## 5. Parasitic by Design, Unbroken Offline: Plug into Any Workbench, Deliver a Living Figure

That brings us to our sharpest product-form decision: **what `gloss` ships first to users and AI Agents is not a heavy standalone SaaS platform, but a lightweight, parasitic, zero-friction kit.**

Over the past year, **Boltz PBC** demonstrated a powerful blueprint for scientific tooling: instead of walling users inside another proprietary portal, hone the open engine and protocol to perfection and plug seamlessly into every workbench scientists already use.

`gloss-tools` follows that exact discipline:

![Parasitic integration into mainstream AI workbenches and the offline human sign-off loop](/assets/gloss-for-ai-era/05-parasitic-loop.jpg)

*Figure 15: Parasitic workbench integration and the offline sign-off loop. On the left, standard `gloss-mcp` and portable `SKILL.md` packs plug into Claude Code / Claude Science, Codex / Cursor, Antigravity, and other workbenches; in the center sits a single-file self-contained `.gloss.html` Living Research Unit; on the right, a collaborator or PI double-clicks the file offline—without internet, R, or an AI chat window—to inspect numbers, pin spatial comments, and return a lightweight sign-off receipt.*

Building Block 1 is a standardized AI gatekeeper plug (`gloss-mcp` + 9 portable `SKILL.md` protocols + unified `glt` CLI). Whether you work in Claude Code or Codex in a terminal, Claude Science, Cursor, or Google Antigravity on desktop, or an internal enterprise Agent platform, attaching `gloss-mcp` (supporting both binary-safe `stdio` and zero-dependency Streamable HTTP) plus 9 portable `SKILL.md` workflow packs (covering silent-error auditing and manuscript diffing, anomaly investigation, publication restyling, and the three closed-loop recomputation protocols tested above for phylogeny, single-cell perturbation, and spatial omics) immediately equips your Agent with every deterministic gate. Even installation takes one natural-language sentence handed to your Agent, verified via `glt doctor`.

Building Block 2 is the self-contained `.gloss.html` offline living figure for human inspection and substantive sign-off. No matter how smoothly you and an Agent collaborate inside a coding workbench, the figure eventually has to travel to a clinical collaborator, peer reviewer, or traveling PI who writes zero code, has neither Python nor R installed, and has no desire to open an AI chat box.

Running a single export command (supporting full `archive`, internal `review`, and human-double-confirmed `public` modes tested against private-table canary leaks) uses browser-native Gzip streaming (`DecompressionStream`) to pack vector crystals, raw tables, plotting code, journal views, the three-state epistemic ledger, and the static container shell into **one `.gloss.html` file**. Our full 7-figure multi-omics anti-TNF cohort unit compresses down to `1.26 MB`, and even a 4-round living bundle carrying 3,764 real Norman Perturb-seq cells or Visium HD cell polygons stays around `4–6 MB`—light enough to drop straight into WeChat or email.

On a high-speed train through a tunnel with zero internet connectivity, a PI double-clicks the local file (`file://`) in any browser: the top bar switches instantaneously among `Workbench`, publication `Manuscript Plate` (`(A | B) / (C | D)` layout with clickable living legend pills), step-by-step lab-meeting `Scrolly Story`, and project `Entity Graph`. Spotting a clade of interest by eye, the reviewer pins a spatial sign-off note directly onto the mark coordinates; browser `localStorage` protects drafts automatically, and one click exports a **`1.6 KB`** `.gloss-comments.json` sign-off receipt:

![Real capture of opening a 1.26 MB single-file .gloss.html Manuscript Plate over offline file:// and exporting a 1.6 KB sign-off receipt](/assets/gloss-for-ai-era/gloss-offline-signoff.png)

*Figure 16: Real capture (zero-network, zero-R, zero-AI-window offline review and sign-off over local `file://`). Opening the `1.26 MB` `IBD_AntiTNF_MultiOmics_Living_Unit.gloss.html` directly in a browser and switching to the `Manuscript Plate` view (4-panel vector living plate A–D, with panel C toggled to double-column colorblind-safe), the reviewer pins a final review note onto a strain mark in panel D's phylogeny, surfacing the top offline receipt bar to export a `1.6 KB` `.gloss-comments.json` receipt for `glt comment import` back into `.gloss.work/`—leaving the read-only `.gloss/` core completely untouched.*

Back in the lab, dropping that `1.6 KB` receipt to the Agent via `glt comment import` anchors every comment back onto its semantic target inside `.gloss.work/` (automatically migrating unique semantic anchors across v2 figure reruns while queuing ambiguous anchors for human confirmation). AI accelerates exploration; human experts hold final sign-off; not a single link in the evidence chain breaks.

---

## Epilogue: Honest Progress Check, Ready to Try Today

Before closing, it is worth stating plainly what is already running in real code versus what is still underway—no vaporware dressed up as finished features.

Today, the upstream R package [`gloss`](https://github.com/YuLab-SMU/gloss) natively captures `ggplot2` (including per-cell centroid binding for `geom_sf` polygons), `patchwork`, `ComplexHeatmap`, `ggtree`, and R `base`/`grid` figures in a single draw pass; downstream [`gloss-tools`](https://github.com/YuLab-SMU/gloss-tools) ships the zero-dependency Python engine, 18-tool `gloss-mcp` server, 9 portable `SKILL.md` packs, the composable Split+Tabs static container, and the `.gloss.html` offline sign-off loop—with `71/71` Python regression tests and `32/32` frontend tests passing, plus dual-platform MacBook and Slurm verification across **6 real public datasets** spanning phylogeny, Norman 2019 Perturb-seq, and Visium HD spatial polygons.

Four concrete gaps remain actively in progress:
1. **Public Five-Arm Empirical Ablation Benchmark**: `evals/benchmark_ablation.py` already implements leak-free A–E blind evaluation bundles and randomized isolated session schedules comparing frontier LLMs "reading plain PNGs" against "operating with `gloss` deterministic gates" across silent-drop recall, false-claim interception, and revision time; we are now freezing external model versions and human revision pilot timings for open release;
2. **Tightening Closed-Loop Feedback and Audit Boundaries**: resolving the exact edge cases flushed out by the six real cohorts above—including `PRE_PLOT_FUNNEL_EXCLUSION` disclosures blocking `CONVERGED_READY`, and multi-ring `ggtree + gheatmap` tiles also activating `SpatialPlugin`;
3. **Zero-Touch Pipeline Companion Capture and Native Python Plotting Compilers**: pushing beyond "add one `gloss(p)` line" into automatic companion capture inside Quarto, R Markdown, Nextflow, and RStudio / Positron, while bringing `matplotlib`, `seaborn`, `plotnine`, and `scanpy` onto the same `.gloss/` Schema `1.2+` contract to reuse the entire engine, MCP plug, and canvas unmodified;
4. **End-to-End Regulated Lineage Bridging**: connecting upstream object hashes with **LaminDB** and `AnnData`, while extending downstream compliance packages from exploratory discovery into preclinical and clinical biomarker review deliverables.

Back to the question we started with: when AI can already run the analysis for you, why are we still saving dead figures?

Because for decades we treated a figure as the flat obituary of a computation—something to paste into a slide once the real work was over. In human-AI collaborative science, every figure entering a lab meeting, manuscript, or clinical decision deserves to be a living evidence crystal: rigid on computational truth, loud against silent errors, fluid in publication styling, and open to follow-up questioning anywhere.

If you want to feel what clicking marks, pulling comparison curtains, and inspecting epistemic ledgers inside an offline `.gloss.html` figure feels like right in your browser, open the live portal:
* Live interactive demos & documentation portal: <https://yulab-smu.top/gloss-tools/>

And if you want to plug `gloss-tools` straight into Claude Code, Codex, Cursor, or Antigravity without manually configuring anything, paste this single line to your Agent:

```text
Please read https://cdn.jsdelivr.net/gh/YuLab-SMU/gloss-tools@main/docs/agent-setup.md and follow the steps to install and configure gloss-tools (glt CLI, gloss-mcp server, and Skills) for my current environment, then verify with `glt doctor`.
```

Next, I will finish polishing the blind-test tasks across these six real public datasets, tighten the `feedback.py` edge cases caught above, and wire more real-world omics geometries onto the same core.
