---
title: "AI Can Run the Entire Analysis for You—Why Are We Still Saving 'Dead Figures'?"
date: 2026-12-12
author: 夏永和
description: "What kind of scientific figure do we actually need in the AI era? We are building gloss and gloss-tools: sealing computational hard facts in a read-only .gloss core while plugging deterministic silent-error gates, zero-distortion styling translation, and offline sign-off living research units into any mainstream AI workbench."
tags:
  - gloss
  - Agent
  - 数据可视化
  - 可重复性
lang: en
translated_from: cbbb692b4822e170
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

It is still the statistical graphic you know, but it is no longer a mute image. To explain why we rebuilt the figure layer at this exact spot, we first need to look at two tempting traps around "AI + scientific plotting"—and the quiet new threat keeping empirical auditors awake.

---

## 1. Avoiding Two Traps: Manual Restyling Breaks Lineage, Blind Automation Invites Silent Errors

When teams bring large models into scientific figures, two obvious product paths appear immediately. We thought through and tested both. Neither holds up.

**Trap 1 is building merely a "figure beautification or ggplot tweaking plugin."**

Restyling figures has always been painful. If you go back to edit R or Python plotting scripts, layout engines cannot see exact rendered glyph widths or multi-panel collisions ahead of time; nudging two overlapping labels means rerunning the entire script, and if that script includes random jitter or dynamic clustering, rerunning shifts point positions and column orders too. If instead you export an SVG into Illustrator (or feed raw SVG markup to an LLM), software and models see only meaningless `<circle>` and `<path>` nodes; accidentally dragging two real data observations while moving a text label, or corrupting an axis tick number, leaves no trace to the naked eye.

Even so, writing routine `ggplot2` or `matplotlib` boilerplate has already been commoditized by frontier LLMs. If a tool is positioned merely as a "natural-language wrapper for plotting scripts" or a cosmetic filter, its ceiling is tiny and disposable.

**Trap 2 is building yet another "all-in-one monolithic AI research workbench."**

The workbench entry points are already spoken for. Between Anthropic's Claude Science, OpenAI's Rosalind and Orchestra Bio ecosystem, Phylo's Biomni Lab, and daily coding Agents such as Claude Code, Codex, and Google Antigravity, researchers have already chosen where they talk to models and orchestrate tasks. Competing with frontier ecosystems over chat windows or forcing scientists to abandon their existing workbenches makes no sense.

What none of those general workbenches guards for front-line teams sits right at the moment a figure is rendered: **silent errors with exit code `0`**.

Anyone auditing bioinformatics pipelines over the past two years has felt the shift. The scariest failure is no longer a script crashing with a traceback; it is a script finishing cleanly with exit code `0` and producing a crisp figure while hiding process flaws underneath. ToolUniverse audits have documented widespread exit-code-`0` silent row drops and statistical mismatches; empirical studies went further, showing that iterative hidden filtering and cherry-picking during exploratory plotting can inflate false-positive rates to **54%–98%**, while leaving zero visible trace in the final manuscript or slide deck (PNAS 2026 empirical analysis).

These traps happen every day in routine plotting:
* Adding `scale_y_continuous(limits = c(0, 50))` to tighten whitespace causes `ggplot2` to drop out-of-bounds extreme patients silently; a fleeting `Removed 4 rows containing missing values` warning scrolls past the console, the Agent sees exit code `0` from `Rscript`, and the four most informative clinical outliers vanish from memory;
* Upstream enrichment yields `482` significant pathways while the plotting call keeps `top 20`; wet-lab assays clearly show intestinal barrier collapse in mice, yet `ZO-1` (`TJP1`) and `Claudin-1` (`CLDN1`) are nowhere to be found on the plot;
* Calling `ggtree::viewClade()` zooms into a mammalian clade and clips basal outgroup strains out of the viewport without disclosing how many tips the full tree actually contained;
* A manuscript caption states `n = 36, mean ± SD`, whereas the plotted layer drew `n = 24` after `NA` omission and called `mean_se` for error bars.

Look at how stark that gap is across the industry value chain:

![Three-layer value chain and the last-mile lineage gap](/assets/gloss-for-ai-era/01-value-chain.jpg)

*Figure 2: The "last-mile" break between raw data and scientific reporting. Upstream systems like LaminDB preserve raw table lineage, but saving a flat PNG/PDF at the end of a script severs provenance and hides silent row drops; `gloss` seals a `.gloss` source core with a single `gloss(p)` call at draw time, powering gated error checks, zero-distortion restyling, and cross-figure living reports downstream.*

LaminDB guards data lineage before analysis enters a script, and mainstream AI workbenches own natural-language orchestration. **`gloss` stakes out the scarce high-leverage layer right between them: the deterministic gatekeeper and lineage substrate for the last mile where analyses become figures, manuscripts, and decisions.**

---

## 2. Eliminating Step-0 Friction: Keep the Core Narrow and Hard, Make the Outlets Wide and Alive

Once the positioning is clear, the first engineering discipline is **never dying at Step-0 setup friction**.

Lab automation offers a sobering lesson: roughly **70%** of expensive automation hardware ends up sitting idle—not because the machines fail, but because Step-0 configuration costs too much effort. Any tool that asks bioinformaticians to spend half an hour learning config files or rewriting ten years of `ggplot2` and `ComplexHeatmap` habits loses 90% of users before they start.

In the upstream R package `gloss`, we pushed user friction down to the floor: **keep plotting the exact way you already plot, without rewriting a single line of plotting code.**

Whether your figure comes from `ggplot2`, multi-subplot `patchwork`, dual-dendrogram `ComplexHeatmap`, `ggtree` phylogenies, `enrichplot` networks, or R `base` / `grid` graphics, once you have the plot object `p`, you wrap one line:

```r
cap <- gloss(p, sources = list(code = "plot_mucosa.R"), upstream = raw_enrichment_482)
gl_asset_bundle(cap, "ibd1_mucosa_enrichment.gloss")
```

In a single draw pass (never redrawing twice and scrambling random seeds), `gloss(p)` freezes everything that would otherwise evaporate into `<fig>.gloss/`: the untouched device reference `original.svg`, an addressable `scene.svg` with deterministic `<g id="L...">` leaf IDs (automatically slicing dense layers above `10,000` points into aligned rasters), `raw` and engine-`built` data frames, reversible scale dictionaries, the pre-plot and draw-time sample funnel (`data_funnel` and `row_accounting`), `omitted.json` recording excluded columns or rows with neutral reasons, source snapshots, and `manifest.json` locking every file with SHA-256 digests.

With that immutable source crystal in place, the architectural maxim of downstream `gloss-tools` fits into one sentence: **Keep the Core Narrow, Hard, Read-Only, and Zero-Guesswork; Make the Outlets Wide, Alive, Connected, and Evolvable.**

![Read-only narrow core and four-part decoupled object space](/assets/gloss-for-ai-era/02-object-space.jpg)

*Figure 3: Four-part physical separation in the Gloss Object Space. The left `.gloss/` read-only source core is locked by SHA-256 digests and never mutated in place; presentation variants live in `.gloss.view/`, epistemic ledgers and bespoke interactive widgets live in `.gloss.work/`, and everything packages cleanly into a single offline `.gloss.html` file.*

On disk, four distinct accounts stay strictly separated:
* **`<fig>.gloss/` (Read-Only Source Core)**: compiler-locked computational generation facts; mutating even one byte trips SHA-256 verification;
* **`<fig>.gloss.view/` (Fidelity View Layer)**: declarative styling specs, zero-distortion re-rendered journal SVGs, and independent affine verification receipts;
* **`<fig>.gloss.work/` (Cognitive & Growth Space)**: a four-tier epistemic ledger (focus probes, provenance-tagged external evidence, data-reverified hypotheses, human decisions) alongside an open `artifacts/` layer storing bespoke interactive widgets, lenses, layouts, and notes co-created with Agents;
* **`<fig>.gloss.html` (Offline Living Research Unit)**: a self-contained single-file static webpage bundling core, container, views, ledger, and persisted artifacts for collaborators, PIs, or journal supplements.

To get here, we had to perform major surgery on our own codebase. Early on in `packages/canvas`, we fell into classic software habits and grew nearly `7,770` lines of hardcoded chart modes, layout templates, and plot-type heuristics. Real research projects exposed the flaw immediately: scientific visualization is inherently long-tailed and heterogeneous, and fifty hardcoded templates still fail on the fifty-first experimental design.

During our Milestone 2 refactor, we deleted 54% of the frontend codebase, distilling the main container down to **five universal UX/UI primitives** (spatial stage with four artifact slots, mark addressing and cross-board selection bus, constrained direct-manipulation engine, `window.gloss` sandboxed runtime SDK, and a minimal trust/source inspector)—while keeping the entire Python engine and MCP server at **zero third-party Python dependencies and zero mandatory live R dependency**.

Stepping back with a minimal container gave Agents room to shine. When a specific biological figure needs a custom interactive lens, the Agent inspects `.gloss` tables and scene semantics, writes a tailored widget on the spot, and persists it into `.gloss.work/artifacts/` for reuse across sessions.

For instance, when examining a *Nature Medicine* brain-tumor myeloid multi-omics figure (`nm2_comparecluster_gobp.gloss`), embryonic microglia (`Fetal_Hypoxia`) and glioblastoma macrophages (`GBM_Hypoxic_TAM`) both light up a prominent bubble labeled `response to hypoxia` (`GO:0001666`). At first glance, it looks as if tumor macrophages are recapitulating a fetal hypoxia program. After querying the underlying table and seeing almost disjoint gene hits, the Agent generated and mounted a custom "Homonymous Hypoxia Pathway Gene Dissector" widget straight into the right-hand `Tools` slot:

![Real capture of the minimal main container mounting an Agent-authored hypoxia pathway gene dissector widget](/assets/gloss-for-ai-era/gloss-bespoke-widget.png)

*Figure 4: Real capture (minimal main container + Agent-authored bespoke widget). Addressing the apparent overlap of `GO:0001666 (response to hypoxia)` across two clusters in `nm2_comparecluster_gobp.gloss`, the container itself ships zero hardcoded enrichment dissectors; the Agent reads the raw table, generates the dissector widget into `artifacts/`, and lays out 10 fetal-specific glycolysis genes versus 6 GBM pathologically co-opted targets—sharing only `SLC2A1` (`Jaccard = 5.9%`), with clickable gene pills linked across figures.*

No brittle UI templates, and zero compromise on locked underlying data. On top of this substrate sit three capabilities ranked directly by front-line research pain.

---

## 3. Three Trump Cards Guarding the Last Mile

Ordered by what research teams and regulated pipelines feel most acutely every day, `gloss`'s capabilities interlock with a clear hierarchy: **gated silent-error auditing is the defensible moat, constraint-safe restyling is the instant adoption hook, and cross-figure entity grounding is the long-term wall against AI hallucination.**

### 1. Fail Loudly: Installing a Deterministic Audit Brake Pad on AI

In **OmicsBench**, an empirical benchmark of LLM bioinformatics workflows, one finding stands out: without switching to a larger model, simply inserting a **deterministic gated feedback check** into an Agent's loop lifts every frontier model's score by **9 to 13 percentage points**—a jump comparable to a full model generation upgrade.

That result aligns directly with regulatory red lines in biopharma (the FDA-EMA 10 guiding principles for AI and EU GMP Annex 22): **AI may explore freely inside a sandbox, but any artifact crossing into formal reporting or regulatory evidence pipelines must pass deterministic verification plus substantive human sign-off.**

When we designed `gloss-mcp` (18 annotated gated tools), we enforced one strict rule: **never expose mere "dump raw giant files" endpoints to the LLM.** Flooding context windows with multi-megabyte SVGs and fifty-thousand-row CSVs burns tokens and breeds hallucination. Instead, an Agent starts with `gloss_inspect` (`< 4 KB` semantic health X-ray), queries rows via bounded `gloss_query`, and hits deterministic `PASS` / `WARN` / `FAIL` gates via `gloss_audit` and `gloss_diff` before delivery.

![Fail Loudly deterministic audit gate diagram](/assets/gloss-for-ai-era/03-fail-loudly.jpg)

*Figure 5: Forcing silent errors hidden behind "exit code 0" into plain sight. `gloss` audit gates emit structured `PASS / WARN / FAIL` diagnostics across pre-plot funnel cuts, out-of-bounds scale clipping, caption statistic mismatches, and cross-version diffs.*

On a researcher's desktop, plugging this gate into an existing AI workbench feels completely natural—natural-language prompts in Claude Code on the left, live SSE-synced `glt open` canvas on the right:

![Real capture of Claude Code on the left collaborating with the live Gloss canvas on the right via gloss-mcp](/assets/gloss-for-ai-era/gloss-agent-and-canvas.png)

*Figure 6: Real capture (mainstream AI workbench connected via `gloss-mcp`). In the left Claude Code window, the researcher asks why wet-lab assays show gut barrier leakage while `ZO-1` and `Claudin-1` are missing from the enrichment plot; calling `gloss_inspect`, `gloss_audit`, and `gloss_query`, the Agent flags the `482 → 20` pre-plot truncation funnel, verifies in the raw table that `ZO-1/TJP1`, `CLDN1`, and 36 other tight-junction genes are moderately downregulated across the board (cut off by the hard threshold), and recommends a full-ranking GSEA rescue (`NES = -2.86`).*

Beyond catching silent row drops, two routine manuscript headaches during submission and revision become deterministic checks:
* **Quantitative Caption Reconciliation**: If manuscript prose claims "promotion group `n = 24`, mean increased by `18.5%`, error bars show `SD`," `gloss_audit` reconciles group-scoped plotted counts (`resolve_count_scope`) and statistical layer slots directly against the bundle. If a claim contradicts the figure, even a forced export separates `written` status from audit failure rather than stamping a misleading green badge.
* **Sentence-Level Manuscript Figure Diff (`glt diff` / `gloss_diff`)**: When reviewers ask for 10 additional patients and you rerun a figure, nothing is easier than updating the image while forgetting a stale number on page 7. Running `glt diff old.gloss new.gloss --manuscript paper.md` performs row-order-independent entity and value alignment, classifying every citing sentence into `MUST_UPDATE`, `PREEXISTING_ISSUE`, `STILL_HOLDS`, or `NEEDS_REVIEW`.

Here we owe an honest confession from our own red-team testing. Early builds displayed a prominent green shield reading "Fidelity Certified" whenever geometry checks passed. During an adversarial red-team session, a skeptical senior PI who writes zero code looked at the screen from a reviewer's seat and asked coldly: **"By what authority does a plotting tool endorse scientific conclusions on behalf of peer review?"**

That question cured our engineering hubris on the spot. We stripped every overreaching certification slogan, renamed the badge to a modest `Plot Unmodified`, and printed an explicit scope boundary inside the verification pane: **This check verifies only that plotted coordinates match the input table without silent out-of-bounds point loss; upstream experimental design, grouping validity, and choice of statistical test remain the independent responsibility of researchers and peer reviewers.** Staying honest about what deterministic code can and cannot prove is exactly what earns a scientist's trust.

### 2. A Semantic Styling Translation Layer with Physical Red Lines: Restyle Freely, Move Data Zero Points

If gated auditing lets PIs and compliance leads sleep at night, **restyling figures under a physical data-lock red line** is what hooks PhD students and bioinformaticians within three seconds and brings `.gloss` into daily workflows.

Scientists express styling intent in plain language every day: "Format to *Nature* double-column width, switch to an Okabe-Ito colorblind-safe palette, pull overlapping gene labels apart with leader lines, and standardize text to 7 pt." What has always been missing is a **Semantic Translation Layer** that turns those instructions into executable scene operations while guaranteeing zero displacement of true data coordinates.

`gloss-tools` grounds this guarantee on `SemanticSceneGraph` and **three-tier `role_contracts`**:

![Safe semantic styling translation layer and three-tier edit contract diagram](/assets/gloss-for-ai-era/04-safe-translation.jpg)

*Figure 7: The semantic styling translation layer with physical data red lines. Natural-language prompts and direct canvas dragging split into two tracks: typography, semantic palettes, and leader-line labels evolve freely in the visual styling lane, while scatter coordinates, heatmap cells, survival censoring `+` ticks, and axis tick values stay physically padlocked in the data truth lane under $\Delta = 0.000\text{ pt}$ affine verification.*

* **`locked` (Physically Immutable)**: scatter point centers, boxplot quantiles, heatmap matrix cells, Kaplan-Meier censoring `+` marks, phylogenetic branch lengths, and axis tick values. Neither solver passes, Agent `gloss_compile_view` calls, nor human mouse dragging can budge them;
* **`editable` (Fluid Expression)**: font families and sizes, stroke widths, bijectively bound semantic color tokens (updating a group color updates marks and legend keys in lockstep, eliminating plot-legend desync), and anchored leader-line label avoidance;
* **`gated` (Explicit Human Authorization)**: scale breaks (such as `ggbreak`) or range changes default to blocked unless backed by an explicit human `authorized_gates` grant, which cannot be silently carried over across data versions.

Every compiled `.gloss.view` variant must pass an independent mathematical affine invariance check (`fidelity_gate`). Across our empirical evaluation suite, all 8 journal publication profiles compiled at `8/8` pass rate with geometric data drift equal to **$\Delta = 0.0000\text{ pt}$**; all `5/5` simulated adversarial LLM SVG coordinate tamperings were caught immediately; and across classic *Nature Methods* (Points of View) perceptual flaw cases, color-vision-deficiency distinguishability $\Delta E_{\text{CVD}}$ rose from `5.95` to `49.99` with `0.0000 pt` data drift.

You never have to take a numeric receipt on blind faith, either. Clicking `⇆ Compare original` pulls a live full-color curtain right across the figure:

![Real capture of a 36-patient multi-omics heatmap with the full-color comparison curtain and 0.000 pt fidelity receipt](/assets/gloss-for-ai-era/gloss-curtain-fidelity.png)

*Figure 8: Real capture (full-color comparison curtain and mathematical fidelity receipt). After compiling a double-column Okabe-Ito colorblind-safe view of a 36-patient anti-TNF multi-omics `ComplexHeatmap` (`ibd4`), dragging the `◀ Original | Double-column CB ▶` curtain confirms cell-for-cell alignment between the red-green original on the left and the blue-orange restyled view on the right; the right-hand "Versions & Verification" tab lists the `sha256:82df7f0d...` digest, `0.000 pt` geometric deviation, and the explicit scope disclaimer.*

The real lifesaver arrives 48 hours before a submission deadline. When a collaborating hospital sends 10 external validation patients (expanding the cohort from `36` to `46`) and hierarchical clustering reshuffles every sample column, manual Illustrator edits would have to be redone from scratch.

Because `gloss` stores declarative styling bound to semantic keys rather than flat pixels, calling `gloss_replay_view` (`glt view replay`) replays the entire double-column colorblind spec onto the 46-patient reshuffled heatmap in **1.8 seconds**. Beside it, 18 multi-layer white-halo cloned labels (`geom_text_repel`, which leave white ghost trails if dragged in ordinary vector editors) de-overlap in lockstep with zero ghosting while keeping underlying network nodes locked:

![Real capture of 36-to-46 patient cross-version view replay and zero-ghost white-halo label de-overlapping](/assets/gloss-for-ai-era/gloss-edit-and-replay.png)

*Figure 9: Real capture (cohort-expansion cross-version replay + white-halo label avoidance and lineage alert). On the left, `ibd4_v2` adds 10 external validation patients (`n = 46`) with completely reshuffled column clustering, inheriting the double-column colorblind view in 1.8 seconds via `view replay` (`0.000 pt` drift) and styling the new `Batch_ExtVal` track automatically; in the center, 18 white-halo gene labels in `ibd3` separate cleanly with locked data nodes; in the bottom right, dual-hash lineage tracking flags 3 hypotheses bound to the earlier cohort for re-verification on v2.*

### 3. Cross-Figure Entity Evidence Graphs and Mandatory Data Reverification: No Storytelling from Pixels

Once single-figure errors and restyling are solved, we hit the deep water where **89%** of AI-adopting research teams struggle: **the moment an LLM enters real project context, it starts inventing plausible stories from plot appearances.**

Models are not failing for lack of general knowledge. Scientific causality never lives inside a single isolated table; it floats in a "supersaturated solution" outside the figure frame—a lab notebook line noting that Batch 2 thawed thirty minutes late in winter, clinical antibiotic logs, or a preprint posted yesterday.

Give an Agent only a flat PNG, and it sees "four non-responder dots breaking away in the upper right" without knowing which patients they are, retreating into generic textbook clichés. Give it only a hundred-thousand-row CSV, and the numbers lack the visual tension that tells a human eye what is anomalous and worth investigating.

**Visual pattern tension paired with `.gloss` hard context forms the exact seed crystal that precipitates verifiable truth out of that supersaturated solution.**

Across a project directory, `.gloss-project.json` automatically indexes shared patient IDs, gene symbols, strain IDs, and `parent_capture_id` lineage across every `.gloss` figure. Selecting outlier non-responder `UC_019` on a heatmap or survival curve penetrates across all 7 multimodal figures—pulling up exact records across mucosal dotplots, GSEA, and a 28-strain *Clostridiales* `ggtree` phylogeny (`C_scindens_UC019` inside a monophyletic `baiCD`-deleted clade).

Crucially, `.gloss.work/` enforces **four-tier epistemic hygiene**:

1. **Canonical Bundle Facts (`.gloss/`)**: what was computed and drawn, with zero speculation;
2. **Provenance-Tagged External Evidence (`evidence.json`)**: lab logs (`local_field`) and literature (`public_world`) must carry explicit `source_uri` and entity anchors;
3. **Data-Reverified Hypotheses (`hypotheses.json`)**: any causal explanation proposed by an Agent **must run deterministic checks back against bundle/project data**, recording `supports`, `refutes`, or `unmeasured` while preserving ruled-out negative branches;
4. **Human Scientific Commitments (`decisions.json`)**: the researcher signs off on accepted mechanisms, ruled-out confounders, or the next stratified verification plot to spawn.

![Real capture of dual-figure cross-entity spotlighting and the anti-cherry-picking three-state epistemic ledger](/assets/gloss-for-ai-era/gloss-epistemic-graph.png)

*Figure 10: Real capture (dual-figure cross-entity linking and three-state hypothesis ledger). `ibd3` network and `ibd4` 36-patient heatmap sit side by side with synchronized cross-figure spotlighting on `UC_019 / OSM / NR1H4`; the right-hand "Evidence & Hypothesis Verification" panel displays all three branches side by side to prevent cherry-picking: suspected winter sequencing batch bias (`HYP-WINTER-BATCH-BIAS`) is marked `Excluded / Refuted` in red after three-batch stratification (Fisher `p = 0.74`); the microbial `baiCD`-loss–secondary bile acid–FXR–OSM axis (`HYP-BAICD-FXR-OSM-AXIS`) is marked `Data Supported` in green; and unmeasured crypt-base stem-cell FXR nuclear IHC (`HYP-CRYPT-FXR-PROTEIN-IHC`) stays honestly marked `Unmeasured` in amber.*

Keeping refuted confounders and unmeasured boundaries right beside the figure eliminates retroactive storytelling. Months later during peer-review revision or biomarker handoff, anyone opening the figure sees immediately why batch bias was ruled out and which wet-lab stain remains open.

---

## 4. Parasitic by Design, Unbroken Offline: Plug into Any Workbench, Deliver a Living Figure

That brings us to our sharpest product-form decision: **what `gloss` ships first to users and AI Agents is not a heavy standalone SaaS platform, but a lightweight, parasitic, zero-friction three-piece kit.**

Over the past year, **Boltz PBC** demonstrated a powerful blueprint for scientific tooling: instead of walling users inside another proprietary portal, hone the open engine and protocol to perfection and plug seamlessly into every workbench scientists already use.

`gloss-tools` follows that exact discipline:

![Parasitic integration into mainstream AI workbenches and the offline human sign-off loop](/assets/gloss-for-ai-era/05-parasitic-loop.jpg)

*Figure 11: Parasitic workbench integration and the offline sign-off loop. On the left, standard `gloss-mcp` and portable `SKILL.md` packs plug into Claude Code / Claude Science, Codex / Cursor, Antigravity, and other workbenches; in the center sits a single-file self-contained `.gloss.html` Living Research Unit; on the right, a collaborator or PI double-clicks the file offline—without internet, R, or an AI chat window—to inspect numbers, pin spatial comments, and return a lightweight sign-off receipt.*

**Building Block 1 is a standardized AI gatekeeper plug (`gloss-mcp` + 9 portable `SKILL.md` protocols + unified `glt` CLI).**  
Whether you work in Claude Code or Codex in a terminal, Claude Science, Cursor, or Google Antigravity on desktop, or an internal enterprise Agent platform, attaching `gloss-mcp` (supporting both binary-safe `stdio` and zero-dependency Streamable HTTP) plus 9 portable `SKILL.md` workflow packs (covering silent-error auditing and manuscript diffing, anomaly investigation, publication restyling, and closed-loop single-cell perturbation / spatial omics / phylogeny recomputation) immediately equips your Agent with every deterministic gate above. Even installation takes one natural-language sentence handed to your Agent, verified via `glt doctor`.

**Building Block 2 is the self-contained `.gloss.html` offline living figure for human inspection and substantive sign-off.**  
No matter how smoothly you and an Agent collaborate inside a coding workbench, the figure eventually has to travel to a clinical collaborator, peer reviewer, or traveling PI who writes zero code, has neither Python nor R installed, and has no desire to open an AI chat box.

Running a single export command (supporting full `archive`, internal `review`, and human-double-confirmed `public` modes tested against private-table canary leaks) uses browser-native Gzip streaming (`DecompressionStream`) to pack vector crystals, raw tables, plotting code, journal views, the three-state epistemic ledger, and the five-primitive container shell into **one `.gloss.html` file**. Our full **7-figure multi-omics anti-TNF cohort unit** compresses down to **`1.26 MB`** (and a single multi-track heatmap review card is just **`713 KB`**)—light enough to drop straight into WeChat or email.

On a high-speed train through a tunnel with zero internet connectivity, a PI double-clicks the local file (`file://`) in any browser: the top bar switches instantaneously among `Workbench`, publication `Manuscript Plate` (`(A | B) / (C | D)` layout with clickable living legend pills), step-by-step lab-meeting `Scrolly Story`, and project `Entity Graph`. Spotting a clade of interest by eye, the reviewer pins a spatial sign-off note directly onto the mark coordinates; browser `localStorage` protects drafts automatically, and one click exports a **`1.6 KB`** `.gloss-comments.json` sign-off receipt:

![Real capture of opening a 1.26 MB single-file .gloss.html Manuscript Plate over offline file:// and exporting a 1.6 KB sign-off receipt](/assets/gloss-for-ai-era/gloss-offline-signoff.png)

*Figure 12: Real capture (zero-network, zero-R, zero-AI-window offline review and sign-off over local `file://`). Opening the `1.26 MB` `IBD_AntiTNF_MultiOmics_Living_Unit.gloss.html` directly in a browser and switching to the `Manuscript Plate` view (4-panel vector living plate A–D, with panel C toggled to double-column colorblind-safe), the reviewer pins a final review note onto a strain mark in panel D's phylogeny, surfacing the top offline receipt bar to export a `1.6 KB` `.gloss-comments.json` receipt for `glt comment import` back into `.gloss.work/`—leaving the read-only `.gloss/` core completely untouched.*

Back in the lab, dropping that `1.6 KB` receipt to the Agent via `glt comment import` anchors every comment back onto its semantic target inside `.gloss.work/` (automatically migrating unique semantic anchors across v2 figure reruns while queuing ambiguous anchors for human confirmation). AI accelerates exploration; human experts hold final sign-off; not a single link in the evidence chain breaks.

---

## Epilogue: Honest Progress Check, Ready to Try Today

Before closing, it is worth stating plainly what is already running in production code versus what is actively being built—no vaporware dressed up as finished features.

Today, the upstream R package [`gloss`](https://github.com/YuLab-SMU/gloss) natively captures `ggplot2`, `patchwork`, `ComplexHeatmap`, `ggtree`, and R `base`/`grid` figures in a single draw pass; downstream [`gloss-tools`](https://github.com/YuLab-SMU/gloss-tools) ships the zero-dependency Python engine, 18-tool `gloss-mcp` server, 9 portable `SKILL.md` packs, the five-primitive static container, and the `.gloss.html` offline sign-off loop, with all `12/12` deterministic evaluation suites, `71/71` Python regression tests, and `32/32` frontend tests passing.

Four concrete next steps are actively underway:
1. **Public Five-Arm Empirical Ablation Benchmark**: `evals/benchmark_ablation.py` already implements leak-free A–E blind evaluation bundles and randomized isolated session schedules comparing frontier LLMs "reading plain PNGs" against "operating with `gloss` deterministic gates" across silent-drop recall, false-claim interception, and revision time; we are now freezing external model versions and human revision pilot timings for open release;
2. **Zero-Touch Pipeline Companion Capture**: pushing beyond "add one `gloss(p)` line" into one-switch automatic companion capture inside Quarto, R Markdown, Nextflow, and RStudio / Positron rendering pipelines;
3. **Native Python Plotting Compilers**: bringing `matplotlib`, `seaborn`, `plotnine`, and single-cell `scanpy` compilers onto the same `.gloss/` Schema `1.2+` contract so Python figures reuse the entire engine, MCP plug, and canvas unmodified;
4. **End-to-End Regulated Lineage Bridging**: connecting upstream object hashes with **LaminDB** and `AnnData`, while extending downstream compliance packages from exploratory discovery into preclinical and clinical biomarker review deliverables.

Back to the question we started with: when AI can already run the analysis for you, why are we still saving dead figures?

Because for decades we treated a figure as the flat obituary of a computation—something to paste into a slide once the real work was over. In human-AI collaborative science, every figure entering a lab meeting, manuscript, or clinical decision deserves to be a **living evidence crystal: rigid on computational truth, loud against silent errors, fluid in publication styling, and open to follow-up questioning anywhere**.

If you want to feel what clicking marks, pulling comparison curtains, and inspecting epistemic ledgers inside an offline `.gloss.html` figure feels like right in your browser, open the live portal:
* Live interactive demos & documentation portal: <https://yulab-smu.top/gloss-tools/>

And if you want to plug `gloss-tools` straight into Claude Code, Codex, Cursor, or Antigravity without manually configuring anything, paste this single line to your Agent:

```text
Please read https://cdn.jsdelivr.net/gh/YuLab-SMU/gloss-tools@main/docs/agent-setup.md and follow the steps to install and configure gloss-tools (glt CLI, gloss-mcp server, and Skills) for my current environment, then verify with `glt doctor`.
```

Keep the facts hard inside the core, and let the figure stay alive long after delivery.
