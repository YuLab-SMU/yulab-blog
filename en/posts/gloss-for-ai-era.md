---
title: "AI Can Run the Entire Analysis for You—Why Are We Still Saving 'Dead Figures'?"
date: 2026-12-12
author: 夏永和
description: "Putting Figure Diff at the center to weave deterministic auditing, cross-figure semantic graphs, zero-drift view replay, spatial comment migration, and three-state evidence ledgers into one unbroken revision workflow—stress-tested across cohort expansion and six real public omics datasets."
tags:
  - gloss
  - Agent
  - Figure Diff
  - 数据可视化
  - 可重复性
lang: en
translated_from: 81393ca682f5ce23
---

> Putting Figure Diff at the center to weave auditing, semantic graphs, view replay, spatial comments, and evidence ledgers into a single thread

![Cover illustration: above an open lab ledger floats a crystal sealing a figure, while outlier dots circled on the left page connect directly through the crystal to matching table rows, a code card, and an inspection lens on the right](/assets/gloss-for-ai-era/00-cover.jpg)

At the end of an R or Python analysis script, you type `ggsave("fig1.pdf")` or `savefig("fig1.png")`, watch the terminal exit with code `0`, and feel as if the life of a scientific figure has officially begun. In reality, that exact second is when its memory is wiped clean.

One moment before hitting save, the live session knew everything: which 36 patients entered the cohort, which 462 enriched pathways were cut off by significance ranking before plotting, which outlier points were quietly clipped by axis limits, and which exact patient ID sat behind that anomalous red dot in the upper-right corner. The instant the figure lands on disk as a PDF, SVG, or PNG, that entire computational context evaporates, leaving behind data-blind Bézier curves, circles, and pixel grids.

Yet what truly pushes research teams to the brink is rarely drawing a figure for the first time. It is **the moment 48 hours before a major revision deadline when that figure has to be rerun**.

A collaborating hospital sends 10 external validation patients, or QC flags 7 laboratory contaminant strains to remove. You rerun the script, hierarchical clustering reshuffles every column, and half the counts shift. What follows is a manual nightmare held together by eyesight and copy-paste: which of the three sentences in your manuscript still quotes the old sample count? How do you separate a typo that was already wrong in v1 from a genuine change caused by adding new patients? Do you redraw two hours of Illustrator double-column palettes and label leaders from scratch? Where on the reshuffled plot does the PI's pinned comment from last week belong now? And do the hypotheses you verified or refuted on the old cohort still hold up after expansion?

For more than a decade, scientists split those five tasks across five disconnected tools: RStudio for plotting, Word for eyeballing numbers, Illustrator for hand-tracing layouts, chat screenshots for comments, and human memory for hypotheses. By late 2026, upstream platforms like **LaminDB** track raw omics matrices rigorously, and **89%** of bioinformatics and biopharma teams already use AI workbenches as their primary entry point for querying data and drafting reports (Benchling 2026 industry report). Right in the "last mile"—where analyses turn into figures, undergo revision reruns, and enter manuscripts and decisions—data lineage snaps off, leaving even frontier AI models guessing blindly from flat images.

We wanted to rebuild that last mile from the ground up. The system we are building—**gloss** (the R core package sealing an immutable source crystal at draw time) and **gloss-tools** (the zero-dependency Python engine, MCP plug, and static interactive container)—is not about making prettier charts. It answers one structural question: **how to put `Figure Diff` at the center so deterministic auditing, cross-figure semantic graphs, zero-drift view replay, spatial comment migration, and three-state evidence ledgers operate as one unbroken workflow.**

First, look at the starting point. Take a standard `clusterProfiler` intestinal mucosal pathway enrichment dotplot, seal it with `gloss`, and open it directly in a browser:

![First-glance real capture of the Gloss static container opening a real enrichment figure object](/assets/gloss-for-ai-era/gloss-canvas-overview.png)

*Figure 1: Real capture (default workbench of the Gloss main container). Shown on a 36-patient ulcerative colitis (UC) mucosal and mouse fecal microbiota transplantation pathway enrichment plot (`ibd1_mucosa_enrichment.gloss`): the top bar automatically raises an amber `Filter notice · 482→20` badge; the central dotplot switches cleanly between `Original / Colorblind-safe` and a `⇆ Compare original` pull-curtain; clicking the top-left `Oncostatin M receptor signaling` bubble unfolds its exact raw table row (`p.adjust = 1.40e-12`, `hit count = 18`, and hit gene IDs), the compile-time data funnel (`482 → 20`), and within-cohort quantile positioning on the right.*

It is still the statistical graphic you know, just no longer a mute image. Before walking through how `Figure Diff` pulls all five pillars together, let us establish the two traps we deliberately avoided and the substrate that makes the whole chain possible.

---

## 1. Laying the Substrate: Avoiding Two Traps and Eliminating Step-0 Friction

Bringing LLMs to scientific figures tempts teams down two dead ends. The first is building a cosmetic "ggplot beautifier"—writing routine plotting scripts has already been commoditized by frontier models, so a standalone styling wrapper cannot stand on its own. The second is building yet another monolithic closed AI research workbench; scientists have already chosen Claude Code, Codex, Cursor, Google Antigravity, or Claude Science as their daily chat window, and there is no reason to fight giants over the chat box.

What none of those general workbenches guards for front-line teams is **silent errors behind exit code `0`**. ToolUniverse audits have cataloged widespread exit-code-`0` silent row drops and metric mismatches, while empirical analysis shows that iterative hidden filtering and cherry-picking during exploratory plotting can inflate false-positive rates to **54%–98%** with zero visible trace in the finished manuscript (PNAS 2026 empirical analysis). Every omics geometry carries its own classic blind spot:
* **Routine statistical and enrichment plots**: `scale_y_continuous(limits = ...)` silently clips out-of-bounds outliers, or cutting `482` enriched pathways to `top 20` hides `ZO-1` (`TJP1`) and `Claudin-1` (`CLDN1`) even when wet-lab assays prove gut barrier collapse;
* **Pathogen phylogenies and phylogeography**: fitting a molecular clock on an unrooted tree, reconstructing ancestral geography when one region makes up over half the samples, or letting a naive outlier filter delete a decades-old "frozen-evolution" viral lineage;
* **Single-cell CRISPRa perturbation screens (Perturb-seq)**: over a quarter of guide-bearing K562 cells can be unactivated escaper cells compounded by strong cell-cycle confounding, yet uncleaned UMAPs still exit with code `0` and look crisp;
* **High-resolution spatial transcriptomics (Visium HD)**: 8 μm square bins straddling tumor–stroma boundaries mix transcripts across adjacent cells, mimicking a "novel hybrid boundary cell state," while spatial autocorrelation drives naive independence p-values artificially tiny.

![Three-layer value chain and the last-mile lineage gap](/assets/gloss-for-ai-era/01-value-chain.jpg)

*Figure 2: The "last-mile" break between raw data and scientific reporting. Upstream systems like LaminDB preserve raw table lineage, but saving a flat PNG/PDF severs provenance and hides silent row drops; `gloss` seals a `.gloss` source core with a single `gloss(p)` call at draw time to support the full revision and audit loop downstream.*

Still, a gatekeeper dies instantly if Step-0 setup hurts. Lab automation learned this the hard way: roughly **70%** of expensive automation hardware sits idle because initial configuration costs too much effort. In the upstream R package `gloss`, we pushed friction to the floor: **keep plotting the exact way you already plot, without rewriting a single line of plotting code.**

Whether your figure comes from `ggplot2`, `patchwork`, `ComplexHeatmap`, `ggtree` multi-ring trees, `sf` spatial cell polygons, or R `base` / `grid` graphics, once you have plot object `p`, wrap one line:

```r
cap <- gloss(p, sources = list(code = "plot_mucosa.R"), upstream = raw_enrichment_482)
gl_asset_bundle(cap, "ibd1_mucosa_enrichment.gloss")
```

In a single draw pass (never redrawing twice and scrambling random seeds), `gloss(p)` freezes everything that would otherwise evaporate into `<fig>.gloss/`: the untouched device reference `original.svg`, an addressable `scene.svg` with deterministic `<g id="L...">` IDs (with dense scatter layers automatically accelerated via Canvas2D spatial grids in the container), `raw` and engine-`built` tables, reversible scale dictionaries, the pre-plot and draw-time sample funnel (`data_funnel` and `row_accounting`), `omitted.json` recording excluded fields or rows, source snapshots, and `manifest.json` locking every file with SHA-256 digests.

On top of that immutable crystal, downstream `gloss-tools` enforces **four-part physical separation** on disk while keeping the Python engine and MCP server at **zero third-party Python dependencies and zero mandatory live R dependency**:

![Read-only narrow core and four-part decoupled object space](/assets/gloss-for-ai-era/02-object-space.jpg)

*Figure 3: Four-part physical separation in the Gloss Object Space. The left `.gloss/` read-only source core is locked by SHA-256 digests and never mutated in place; presentation variants live in `.gloss.view/`, revision checklists, evidence, epistemic ledgers, comments, and bespoke widgets live in `.gloss.work/`, and everything bundles under strict sharing boundaries into a single offline `.gloss.html` file.*

At the same time, we cut nearly half of the rigid plot-type templates we had accumulated in early frontend builds, leaving only **five universal container primitives** (composable Split+Tabs spatial stage, mark addressing and cross-board selection bus, constrained direct-manipulation engine, `window.gloss` sandboxed runtime SDK, and a minimal trust/source inspector). Stepping back lets Agents generate tailored interactive widgets on demand and persist them into `.gloss.work/artifacts/`. When inspecting a *Nature Medicine* brain-tumor myeloid figure where two clusters both enriched `GO:0001666 (response to hypoxia)`, the Agent queried the raw table and mounted a bespoke "Homonymous Hypoxia Pathway Gene Dissector" directly in the right slot:

![Real capture of the minimal main container mounting an Agent-authored hypoxia pathway gene dissector widget](/assets/gloss-for-ai-era/gloss-bespoke-widget.png)

*Figure 4: Real capture (minimal main container + Agent-authored bespoke widget). The container ships zero hardcoded enrichment dissectors; after reading `nm2_comparecluster_gobp.gloss`, the Agent generated and persisted the dissector into `artifacts/`, separating 10 fetal-specific glycolysis genes from 6 GBM pathologically co-opted targets sharing only `SLC2A1` (`Jaccard = 5.9%`), with clickable cross-figure gene pills.*

The substrate is now solid. What turns `gloss` from five loosely related features into one tightly interlocked machine is the central spine that takes over the instant a figure is rerun.

---

## 2. The Central Spine: `Figure Diff` as Conductor Across Five Interlocking Evidence Chains

Picture a real 48-hour revision crunch every research group recognizes. Your anti-TNF ulcerative colitis multi-omics heatmap (`ibd4`, `n = 36` patients) is already cited in `paper_draft.md`, formatted in a double-column colorblind-safe layout, annotated with review comments from a clinical collaborator and a peer reviewer, and accompanied by three hypotheses in its epistemic ledger.

Then major revision arrives: the collaborating hospital adds **10 external validation patients** (`UC_037`–`UC_046`, new track `Batch_ExtVal`). You expand the cohort to `46` patients, rerun hierarchical clustering, and seal child crystal `ibd4_v2.gloss` (explicitly linked via `parent_capture_id` to `sha256:82df7f0d...`). Every sample column has been reshuffled.

In traditional workflows, this is the second everything breaks. In `gloss-tools`, **`Figure Diff` (`glt diff` / `gloss_diff` / the Canvas `Version Diff` hub) steps in as conductor, taking the two immutable crystals and driving all five pillars into one unified command center**:

![Architecture diagram showing Figure Diff as the central hub orchestrating semantic graph alignment, audit manuscript checklists, safe view replay, spatial comment migration, and epistemic ledger re-verification](/assets/gloss-for-ai-era/06-figure-diff-hub.jpg)

*Figure 5: Five-pillar architecture orchestrated by `Figure Diff`. When old crystal `v1.gloss` is rerun into child crystal `v2.gloss`, the read-only diff engine leaves both source cores untouched while using lineage and semantic alignment to drive (1) semantic graph entity alignment, (2) sentence-level audit and manuscript revision checklists, (3) zero-drift view replay, (4) semantic spatial comment migration with pending confirmation, and (5) epistemic ledger re-verification.*

Here is that exact five-pillar command center running live on the real `ibd4` (36 patients) → `ibd4_v2` (46 patients) living archive. Opening the right-hand **`Version Diff 7`** tab surfaces the top half—**semantic graph alignment + sentence-level manuscript revision checklist**—while the reshuffled 46-patient heatmap on the left simultaneously displays auto-migrated comment pin `1` and pending pixel-anchor pin `2`:

![Live capture of the top half of the unified Figure Diff Hub showing confirmed parent-child lineage, semantic graph alignment, added entities, and sentence-level manuscript revision checklist](/assets/gloss-for-ai-era/gloss-figure-diff-hub.png)

*Figure 6: Real capture (top half of the `Figure Diff` revision hub on real `ibd4` 36 → `ibd4_v2` 46 cohort expansion). The header confirms parent-child lineage and summarizes all pillars at a glance (`3 audit actions`, `1 replayed view`, `1 attached / 1 pending comment`, `3 stale hypotheses`); semantic alignment tracks `59 → 70` entities, `+Batch_ExtVal`, `+UC_037..+UC_046`, and 604 per-entity value changes despite reshuffled columns; Section 1 lists exact sentences in `paper_draft.md §Fig 4 L5/L6` that must update (`36 → 46`, `14 → 18`).*

Scrolling half a screen down while clicking `⇆ Curtain` directly inside the hub pulls the live comparison curtain over the left heatmap and connects the remaining three downstream chains—**safe view replay, spatial comment migration, and epistemic ledger re-verification**:

![Live capture of the bottom half of the unified Figure Diff Hub paired with the live full-color comparison curtain, showing safe view replay, comment migration pending queue, and stale hypotheses for re-verification](/assets/gloss-for-ai-era/gloss-figure-diff-downstream.png)

*Figure 7: Real capture (bottom half of the `Figure Diff` revision hub paired with the live comparison curtain). At top right, coverage gaps explicitly warn that 1 quantitative manuscript sentence remains unbound and the full text cannot be declared verified; Section 2 lists the replayed double-column colorblind view (`0.000 pt` drift, zero stale gated overrides) with one-click apply and curtain buttons; Section 3 separates the clinical comment auto-migrated onto `UC_019` (green) from the pixel-only comment caught in `Pending Confirmation` (amber); Section 4 flags all three v1 hypotheses as `Needs Re-check on v2` while preserving their prior verdicts.*

These five rings are not pasted together in a UI—they share the exact same underlying semantics, each feeding the next:

### Pillar 1: Row-Order-Invariant Semantic Graph Alignment (`semantic_graph + lineage`)

Before comparing a single value, `Figure Diff` checks two hard gates: verifying SHA-256 manifest integrity on both bundles and checking `new.parent_capture_id == old.capture_id` to confirm explicit lineage (unconfirmed pairs allow side-by-side inspection only and block automatic migration).

Next, rather than matching brittle matrix row indices or pixel coordinates, the engine aligns entities by `(entity_role, name, value)` namespace (and flags homonym collisions across roles). Even after hierarchical clustering scrambles all 46 columns, the hub immediately identifies the 10 added validation patients (`+UC_037`–`+UC_046`), the new `Batch_ExtVal` annotation track, all 604 per-entity value changes, and any outliers that persist out of bounds across versions. Clicking any `+UC_037` pill spotlights that patient directly on the new heatmap.

### Pillar 2: Deterministic Auditing and Sentence-Level Manuscript Revision Checklists (`audit + resolve_count_scope`)

In **OmicsBench**, inserting a deterministic gated feedback check into an Agent's workflow boosts every frontier LLM by **9 to 13 percentage points** without changing the model. The engineering key is making every denominator unambiguous.

Audit checks, `Figure Diff`, and selection probes all share `resolve_count_scope`, separating input table rows (`nrow`), target layer plotted marks (`n_rendered`, excluding out-of-bounds and `NA` drops), and deduplicated entities (`n_distinct`). Running one read-only command (or `gloss_diff` via MCP):

```bash
glt diff ibd4.gloss ibd4_v2.gloss --claims claims.json --manuscript paper_draft.md --save
```

evaluates every bound manuscript sentence under identical scope rules on both figures and emits a structured revision checklist (optionally saved to `.gloss.work/revisions/` for the offline Canvas):

| Manuscript sentence (anchored to file, section, line) | Old → New | `Figure Diff` classification & guidance |
| :--- | :---: | :--- |
| "The cohort enrolled 36 anti-TNF UC patients." (`L5`) | `36 → 46` | **`MUST_UPDATE`** (held on v1; shifted by $\Delta = +10$, update to 46) |
| "14 patients showed primary non-response." (`L6`) | `14 → 18` | **`MUST_UPDATE`** (held on v1; rose to 18 on v2, inspect 4 new non-responders) |
| "Winter sequencing Batch_2 included 13 patients." (`L7`) | `13 → 13` | **`STILL_HOLDS`** (unchanged; keep as written) |
| "Baseline included 12 `baiCD`-deleted patients." (`L8`) | `15 → 19` | **`PREEXISTING_ISSUE`** (v1 already had 15, not 12; flags old error without blaming expansion) |
| "Microbial `baiCD` loss directly causes anti-TNF non-response." (`L9`) | Not decidable from plot | **`NEEDS_REVIEW`** (refuses to infer causality from correlation; links ledger evidence `EV-001, EV-002`) |
| "External validation median follow-up was 12 months." (`L10`) | Unbound sentence | **Coverage Gap** (`4/5` claims checked + 1 unbound sentence; prohibits claiming full-text verification) |

![Fail Loudly deterministic audit gate diagram](/assets/gloss-for-ai-era/03-fail-loudly.jpg)

*Figure 8: Forcing silent errors hidden behind "exit code 0" and manuscript mismatches into plain sight. `gloss` gates emit structured diagnostics across pre-plot funnel cuts, out-of-bounds clipping, caption scopes, and cross-version diffs, keeping file `written` status strictly separated from `FAIL` audit gates.*

On a researcher's desktop, plugging this gate into Claude Code or another mainstream AI workbench works seamlessly—natural-language questions on the left, live SSE-synced canvas on the right:

![Real capture of Claude Code on the left collaborating with the live Gloss canvas on the right via gloss-mcp](/assets/gloss-for-ai-era/gloss-agent-and-canvas.png)

*Figure 9: Real capture (mainstream AI workbench connected via `gloss-mcp`). Asking in Claude Code why gut-barrier proteins `ZO-1` and `Claudin-1` vanished from the enrichment plot despite wet-lab leakage, the Agent calls `gloss_inspect` (`< 4 KB` semantic summary), `gloss_audit`, and `gloss_query`, catches the `482 → 20` pre-plot funnel, verifies 38 tight-junction genes were modestly downregulated below the hard cutoff, and recommends full-ranking GSEA (`NES = -2.86`).*

One red-team lesson reshaped our UX permanently. Early builds displayed a green "Fidelity Certified" shield whenever geometry checks passed. A skeptical non-coding PI testing our screen asked coldly: **"By what authority does a plotting tool endorse scientific conclusions on behalf of peer review?"** We stripped every overreaching badge, renamed it to a restrained `Plot Unmodified`, and printed the exact boundary right inside the verification modal: deterministic code verifies only that plotted coordinates match the input table without silent point loss; upstream experimental design and statistics remain the responsibility of scientists and reviewers.

### Pillar 3: Zero-Drift Safe View Replay Under Physical Red Lines (`view_compiler + replay_view`)

Because `Figure Diff` has already aligned semantic keys across versions, two hours spent formatting the v1 journal layout never go to waste.

`gloss-tools` splits every graphical operation across **three-tier `role_contracts`**: data mark coordinates, heatmap cells, survival censoring `+` ticks, tree branch topology, and axis ticks are `locked` (physically unmovable by solvers, Agents, or mouse dragging); typography, bijectively synced semantic palettes, and anchored leader-line label avoidance are `editable`; axis breaks (`ggbreak`) or subset hiding are `gated` and require explicit human `authorized_gates`.

![Safe semantic styling translation layer and three-tier edit contract diagram](/assets/gloss-for-ai-era/04-safe-translation.jpg)

*Figure 10: The semantic styling translation layer with physical data red lines. Visual styling evolves freely while data truth stays padlocked under independent $\Delta = 0.000\text{ pt}$ affine invariance verification.*

When replaying a saved view (`glt view replay` / `gloss_replay_view`), the compiler enforces two hard guarantees. First, it transfers the double-column Okabe-Ito colorblind spec onto the reshuffled 46-patient heatmap in **1.8 seconds** with **$\Delta = 0.0000\text{ pt}$** drift (across our evaluation suite, `8/8` journal profiles pass at `0.0000 pt`, `5/5` adversarial LLM coordinate tamperings are blocked, and color-vision-deficiency distinguishability $\Delta E_{\text{CVD}}$ climbs from `5.95` to `49.99`). Second, it **strips stale `authorized_gates` automatically** so an axis break approved on v1 can never silently carry over onto v2 without fresh human sign-off.

Clicking `⇆ Curtain` inside Pillar 2 of the `Figure Diff` hub (shown in Figure 7) pulls a live full-color comparison curtain across the replayed figure. Beside it, 18 white-halo cloned `geom_text_repel` gene labels on the `ibd3` network de-overlap cleanly with zero ghost trails while underlying data nodes stay locked:

![Real capture of 36-to-46 patient cross-version view replay and zero-ghost white-halo label de-overlapping](/assets/gloss-for-ai-era/gloss-edit-and-replay.png)

*Figure 11: Real capture (cohort-expansion view replay + zero-ghost white-halo label avoidance and lineage alert). On the left, `ibd4_v2` inherits the double-column colorblind view in 1.8 seconds (`0.000 pt` drift) and styles the new `Batch_ExtVal` track automatically; in the center, 18 white-halo gene labels in `ibd3` de-overlap cleanly with locked nodes; in the bottom right, lineage tracking flags stale hypotheses for re-check.*

### Pillar 4: Version-Aware Spatial Comment Migration and Pending Confirmation (`comments.py`)

When columns reshuffle after adding samples, pixel-only review comments quietly land on the wrong patient. In `gloss-tools`, every offline review receipt (`v1.1.0`) carries `source_capture_id` and a stable `thread_id` (making repeated imports strictly idempotent). On import into v2, the engine resolves anchors by `(entity, panel, semantic_key)`:
* **Auto-attach only on unique semantic resolution**: In Figures 6 and 7, the clinician's comment anchored to `UC_019` on the `baiCD` annotation track (`A3`) tracks `UC_019` to its new column position and attaches cleanly as `ATTACHED` (orange pin `1`), with a clickable `UC_019` chip right inside the hub;
* **Intercept ambiguity into `Pending Confirmation`**: If a comment only carries raw pixel coordinates (pin `2`), targets a deleted entity, or matches multiple panels ambiguously without a panel qualifier, the engine refuses to guess—routing it into `PENDING_CONFIRMATION` with its original context preserved so the author inspects and clicks `Confirm Attachment` inside Section 3 of the `Figure Diff` hub.

### Pillar 5: Cross-Figure Entity Evidence Graphs and Automatic Epistemic Re-verification (`workspace.py + hypotheses.json`)

The fifth ring cures an LLM's worst habit: inventing smooth stories from pixels, or recycling stale conclusions after the underlying data changed.

`.gloss.work/` maintains four-tier epistemic hygiene: canonical bundle facts (`.gloss/`), provenance-tagged external evidence (`evidence.json`), mandatory data-reverified three-state hypotheses (`hypotheses.json`, preserving `supports`, `refutes`, and `unmeasured` branches side by side to stop cherry-picking), and human scientific decisions (`decisions.json`). Across a project folder, `.gloss-project.json` weaves shared patients, genes, strains, and `parent_capture_id` links into one cross-figure entity graph:

![Real capture of dual-figure cross-entity spotlighting and the anti-cherry-picking three-state epistemic ledger](/assets/gloss-for-ai-era/gloss-epistemic-graph.png)

*Figure 12: Real capture (dual-figure cross-entity linking and three-state hypothesis ledger). `ibd3` network and `ibd4` multi-omics heatmap sit side by side with synchronized spotlighting on `UC_019 / OSM / NR1H4`; the right panel preserves all three branches simultaneously—refuted winter batch bias (`HYP-WINTER-BATCH-BIAS`, Fisher `p = 0.74`), supported `baiCD`–FXR–OSM axis (`HYP-BAICD-FXR-OSM-AXIS`), and honest unmeasured crypt-base FXR IHC (`HYP-CRYPT-FXR-PROTEIN-IHC`).*

Once `Figure Diff` detects that v2 expanded or altered data backing those hypotheses, it never lets old green badges coast silently onto the new cohort. As seen in Figure 7, Section 4 automatically marks all three v1 hypotheses **`Needs Re-check on v2`** while preserving prior verdicts and refuted confounders—and `propose_investigation_plan` can recommend the next discriminating follow-up plot, whose capture feeds straight back into `Figure Diff`.

---

## 3. Beyond Demo Figures: Stress-Testing Six Real Public Datasets Across Three Geometry Classes

A natural question for any working bioinformatician is whether this lineage, view-replay, comment-override, and epistemic-recheck loop holds up outside our IBD showcase—on branching pathogen phylogenies, thousands of combinatorial single-cell perturbation points, and subcellular spatial cell polygons.

We built an independent benchmark and blind-test sandbox (`gloss-case-tests`) with **6 raw public datasets** (every dataset SHA-256 locked in `DATA_PROVENANCE.json`, zero synthetic counts) spanning **phylogeny (`phylogeny`)**, **combinatorial perturbation (`perturbation`)**, and **spatial transcriptomics (`spatial`)**, running the exact same multi-round parent-child loop on both an Apple Silicon MacBook (`50.1s`) and our lab's CentOS 7 Slurm compute node `cnode01` (`200.4s`, `1.0 GiB` peak RAM)—achieving **100% cross-platform identical** diagnostic codes, loop transitions, and hypothesis verdicts.

### 1. Pathogen Phylogenies: Human Canvas Pin Saves the 1977 Frozen Clade; MRCA Hashes Replay Multi-Ring Trees

On TempEst's classic **1918–2000 H1N1 influenza dataset** (`ice_viruses.fasta`, 52 real isolates including the 1977 USSR re-emerged lineage genetically frozen at 1950s divergence), Round 1's raw tree raises four alerts. An ordinary outlier script would delete the 1977 lineage alongside lab contaminants; in `gloss`, pinning a human canvas comment onto `A.USSR.90.1977` triggers `human_priority_override = true`, removing only 7 confirmed contaminants (`52 → 45` disclosed in `data_funnel`) before Round 3 fits a parallel-slope piecewise clock lifting $R^2$ from `0.8524` to **`0.9612`** and measuring **27.72 years** of stasis:

![Side-by-side live capture of the H1N1 1977 frozen-clade phylogeny and dual-slope root-to-tip clock regression](/assets/gloss-for-ai-era/gloss-case-ice-viruses.png)

*Figure 13: Real capture (`01a-ice-viruses`, final closed-loop round on 52 real TempEst H1N1 isolates). Left board shows the rooted `ggtree` phylogeny in its collision-free Okabe-Ito colorblind-safe view; center board shows the parallel-slope root-to-tip regression (`Dual-Slope RTT`, `27.7 yrs` shift, $R^2 = 0.961$); right dock discloses the `52 → 45` funnel and marks `HYP-1977-FROZEN-STASIS` as Data Supported.*

On the real **ICU carbapenem-resistant *Klebsiella pneumoniae* outbreak cohort** (REACT 47 isolates in a three-ring `ggtree + gheatmap + ggnewscale` atlas), pruning the outgroup (`47 → 46`) renumbers every internal node—yet content-based MRCA hashes (`clade_sha256`) replay the colorblind view across versions with zero drift, while `ape::ace()` model comparison (ER `AIC = 55.46` vs. ARD) plus Room 520 overlap across 4 patients refutes single-clonal origin (`HYP-CRE-SINGLE-CLONAL-ORIGIN = Excluded / Refuted`):

![Live capture of the ICU Klebsiella pneumoniae multi-ring AMR phylogeny with refuted clonal-origin hypothesis](/assets/gloss-for-ai-era/gloss-case-kpneumo-multiring.png)

*Figure 14: Real capture (`01b-react-kpneumo`, 47 real ICU Klebsiella pneumoniae isolates). Three `ggnewscale` rings map sample site, AMR phenotype, ICU ward, and Room 520 links; the top pill confirms MRCA-anchored cross-version view replay (`Colorblind-safe (replayed)`); the right dock discloses the `47 → 46` pruning funnel and refutes clonal origin.*

Two companion phylogeny cohorts validate restraint in both directions: on **Connecticut raccoon rabies phylogeography** (PMC11711587, 71 CT + 304 NA strains), stratified downsampling (`71 → 49`) to fix 56.3% West Corridor bias exposes 3 deep high-entropy nodes (`PROGRESSED_NEW_TENSION`), and after 200× tip permutations ($p = 0.005$), empirical BEAST tipswap controls, and 11 $\text{BF} \ge 10$ links, the ledger honestly leaves single-county deep root origin as `Unmeasured`; meanwhile **BactDating *Staphylococcus aureus*** (`staph.rda`, 58 isolates) converges cleanly in 2 rounds after `ape::rtt()` rooting ($R^2: 0.7024 \to 0.7378$, max robust $|z| = 1.994$) with zero false alarms.

### 2. Combinatorial CRISPRa Single-Cell Perturbations and Subcellular Spatial Polygons

On **100% real Norman et al. 2019 K562 combinatorial CRISPRa Perturb-seq data** (`3,764` cells × `618` HVGs joined 1-to-1 with real `GSE133344` `guide_identity`, zero synthetic counts), Round 1 catches 899 unactivated escaper cells (26.7%) and strong cell-cycle confounding ($|\rho| = 0.4659$); Round 2 cleans escapers and regresses out cell cycle ($|\rho|$ drops to `0.0884`), exposing two genuinely underpowered perturbations (`MAP2K6` `n = 11`, `C3orf72+FOXL2` `n = 28`); Rounds 3–4 verify dual-guide concordance (`IGDCC3+TGFBR2` cosine **`0.8945`** supported, `CEBPE+RUNX1T1` synergy refuted as buffering) and converge under `min_cells >= 30` with 200× bootstrap CIs:

![Side-by-side live capture of real Norman 2019 Perturb-seq UMAP and validated genetic interaction atlas](/assets/gloss-for-ai-era/gloss-case-norman-perturbseq.png)

*Figure 15: Real capture (`02a-norman2019-perturbseq`, 100% real Norman 2019 expression matrix). Right board renders Round 1's 3,764 K562 cells on UMAP using the Canvas2D dense-scatter accelerator; left board displays Round 4's 2,826-cell validated epistasis atlas; the right dock tracks the `3,764 → 2,826` funnel and both verified/refuted hypotheses.*

On the **human colorectal cancer Visium HD 400×400 μm tumor–stroma–immune ROI** (2,500 real 8 μm bins + RCTD deconvolution + H&E), Round 1 flags 384 edge-artifact bins, spatial fragmentation (purity `0.6385`), and spatial autocorrelation (Moran's $I = 0.7179$); Round 2 lifts domain purity to `0.8794` and uncovers **21.0%** boundary double-positive spillover (vs. `0.4%` in cores). Round 3 switches geometry from 8 μm bins to **`529` segmented `sf` cell polygons** with a `bin_8um ↔ cell_polygon` cross-resolution bridge (tracing 529 cells back to 2,116 bins), refuting the "hybrid boundary cell type" illusion (`HYP-BOUNDARY-HYBRID-CELLTYPE = Excluded / Refuted`), before Round 4 finishes with 200× spatial torus permutations ($p = 0.00498$):

![Live capture of human CRC Visium HD 529 sf cell polygons with stroke highlight and localized inspector](/assets/gloss-for-ai-era/gloss-case-visium-hd.png)

*Figure 16: Real capture (`03a-visium-hd-roi`, Round 4 final view). Clicking `cell_12_16` among 529 `ggplot2::geom_sf` cell hexagons highlights its polygon outline while dimming background cells; the right dock surfaces humanized cell measurements (`Spatial Niche: Desmoplastic CAF Stroma`, `Total UMI: 4435`, `EpCAM Marker: 0.213`, `Spatial Perm p-value: 0.005`, hiding raw WKT strings) alongside the `2,500 → 529` cross-resolution funnel.*

### 3. Dual-Platform Ledger and Four Real Bugs Flushed Out by Real Data

| Case ID | Domain Plugin | Real Public Dataset | Key Cross-Round Turning Point | MacBook / Slurm `cnode01` |
| :--- | :--- | :--- | :--- | :---: |
| `01a-ice-viruses` | `phylogeny` | TempEst 52 H1N1 strains | Human canvas pin saved the 1977 frozen clade; dual-slope clock $R^2: 0.8524 \to 0.9612$ (`27.72` yr stasis) | `CONVERGED` (`6.5s` / `33.4s`) |
| `01b-react-kpneumo` | `phylogeny` | REACT 47 ICU *K. pneumoniae* | Multi-ring `ggnewscale` + ER/ARD + Room 520 refuted clonal origin; MRCA `clade_sha256` zero-drift replay | `CONVERGED` (`4.8s` / `21.2s`) |
| `01c-rrv-rabies` | `phylogeny` | PMC11711587 71 CT + 304 NA rabies | Stratified downsampling exposed deep high-entropy nodes; 200× tipswap ($p=0.005$) left deep root `unmeasured` | `CONVERGED` (`4.1s` / `18.0s`) |
| `01d-bactdating-staph` | `phylogeny` | BactDating 58 *S. aureus* | Clean control: `ape::rtt()` rooting converged in 2 rounds ($R^2: 0.7024 \to 0.7378$), zero false alarms | `CONVERGED` (`3.0s` / `14.6s`) |
| `02a-norman2019-perturbseq` | `perturbation` | Norman 2019 real 3,764 cells | Flagged 899 real escapers + cell cycle ($\lvert\rho\rvert: 0.466 \to 0.088$); dual-guide $\cos=0.8945$ verified | `CONVERGED` (`20.3s` / `76.0s`) |
| `03a-visium-hd-roi` | `spatial` | CRC Visium HD 2,500 8 μm bins | Switched to `529` `sf` cell polygons + cross-resolution bridge refuting hybrid cells; 200× perm $p=0.00498$ | `CONVERGED` (`11.4s` / `37.1s`) |

More valuable than the green checkmarks were **four real engineering bugs that synthetic tests missed and real data exposed immediately**:
1. **Piercing leader lines on dense rectangular trees**: switching `01a` to colorblind-safe moved 29 aligned tip labels into collisions because `view_compiler.py` coupled label avoidance into palette presets, ignored unplaced neighbors, and anchored leaders to text horizontal midpoints; fixing all three dropped false moves from `29` to zero;
2. **484/529 unclickable Visium HD hexagons**: `ggplot2::StatSf` writes panel-wide tissue extents into `xmin/xmax` instead of per-cell bounds, causing `gloss` in R to skip per-`sfg` centroid parsing; fixing per-polygon centroids plus Canvas `scene/polygons/` hit-testing lifted exact binding from `45/529` to **`529/529 (row_exact)`**;
3. **Offline `Figure Diff` crash on multi-track heatmaps**: loading `ibd4 → ibd4_v2` live into the browser immediately exposed a latent bug where offline diff read `oTbl.columns` instead of `kernel.js`'s `tbl.cols` and skipped annotation tables; fixing it immediately surfaced all 604 per-patient value changes across the reshuffled cohort;
4. **`PRE_PLOT_FUNNEL_EXCLUSION` convergence friction**: after M3 (`057dfa9`) piped general audit checks into feedback packets, all 5 cohorts that properly disclosed excluded contaminants or escapers in `data_funnel` reached `CONVERGED` across rounds while single-bundle `compile_feedback_packet` still returned `RECOMPUTE_REQUIRED` on the informational notice—a boundary we are actively tightening.

---

## 4. Parasitic by Design, Unbroken Offline: Plug into Any Workbench, Deliver a Living Figure

That settles the product form: **`gloss` ships first not as a heavy standalone SaaS platform, but as a lightweight, parasitic, zero-friction kit**—following the open-engine discipline that **Boltz PBC** popularized across structural biology:

![Parasitic integration into mainstream AI workbenches and the offline human sign-off loop](/assets/gloss-for-ai-era/05-parasitic-loop.jpg)

*Figure 17: Parasitic workbench integration and the offline sign-off loop. On the left, standard `gloss-mcp` (18 tools including `gloss_diff`) and 9 portable `SKILL.md` packs plug into Claude Code / Claude Science, Codex / Cursor, and Antigravity; in the center sits a single-file `.gloss.html` Living Research Unit; on the right, a collaborator or PI inspects data, checks versions, pins comments, and returns a lightweight receipt completely offline.*

Building Block 1 is the standardized AI gatekeeper plug (`gloss-mcp` over `stdio` or zero-dependency Streamable HTTP + 9 portable `SKILL.md` packs + unified `glt` CLI), covering silent-error auditing, `Figure Diff` manuscript reconciliation, anomaly investigation, publication restyling, and the three domain closed-loop protocols.

Building Block 2 is the self-contained `.gloss.html` offline living figure with strict **single-figure isolation** and **three sharing modes**: full `archive` (preserving source cores, revision checklists, and full ledgers), internal `review` (allowlist-only starting from empty, stripping source code, private notes, and executable widgets by default), and human-double-confirmed `public` verified by unpack-time leak checks. Packed via browser-native Gzip streaming (`DecompressionStream`), the full 7-figure anti-TNF cohort unit is just `1.26 MB`, while 4-round Norman Perturb-seq or Visium HD polygon units stay around `4–6 MB`—small enough for WeChat or email.

On an offline train, a PI double-clicks the local `file://` webpage, switches smoothly across `Workbench`, `Manuscript Plate`, `Scrolly Story`, and `Entity Graph`, pins final review comments directly onto marks, and exports a **`1.6 KB`** `.gloss-comments.json` receipt:

![Real capture of opening a 1.26 MB single-file .gloss.html Manuscript Plate over offline file:// and exporting a 1.6 KB sign-off receipt](/assets/gloss-for-ai-era/gloss-offline-signoff.png)

*Figure 18: Real capture (zero-network, zero-R, zero-AI-window offline review and sign-off over local `file://`). Opening the `1.26 MB` `IBD_AntiTNF_MultiOmics_Living_Unit.gloss.html` directly in a browser and switching to `Manuscript Plate` (4-panel vector living plate A–D, with panel C toggled to double-column colorblind-safe), the reviewer pins a final comment on panel D's phylogeny and exports a `1.6 KB` `.gloss-comments.json` receipt for `glt comment import`, feeding straight back into the next `Figure Diff` cycle without touching the read-only `.gloss/` core.*

Back in the lab, `glt comment import` pulls that receipt into the workspace, and the next revision rerun flows straight back through the `Figure Diff` hub. AI speeds up exploration, deterministic code guards the math and text, and human experts hold final sign-off—without breaking a single link from draft to publication.

---

## Epilogue: Honest Progress Check, Ready to Try Today

Before closing, here is what is running in real code today versus what is still in progress.

Upstream R package [`gloss`](https://github.com/YuLab-SMU/gloss) natively captures `ggplot2` (including per-cell centroid binding for `geom_sf` polygons), `patchwork`, `ComplexHeatmap`, `ggtree`, and R `base`/`grid` figures in a single draw pass. Downstream [`gloss-tools`](https://github.com/YuLab-SMU/gloss-tools) ships the zero-dependency Python engine, 18-tool `gloss-mcp` server, 9 portable `SKILL.md` packs, three-tier sharing isolation, and the unified **five-pillar `Figure Diff` hub** wired directly into the static Canvas—with `72/72` Python regression tests and `32/32` frontend tests passing, plus dual-platform MacBook and Slurm verification across 6 real public omics datasets.

Four concrete items remain actively underway:
1. **Public Five-Arm Empirical Ablation Benchmark**: `evals/benchmark_ablation.py` already provides leak-free A–E blind evaluation bundles comparing frontier LLMs "reading plain PNGs" against "using `gloss` gates and `Figure Diff`" on silent-drop recall, false-claim interception, and revision time; we are now freezing external model versions and human revision timings for open release;
2. **Tightening Closed-Loop Feedback and Audit Boundaries**: resolving the `PRE_PLOT_FUNNEL_EXCLUSION` convergence friction and multi-ring `ggtree + gheatmap` plugin overlap surfaced by the six real public cohorts;
3. **Zero-Touch Pipeline Companion Capture and Native Python Compilers**: extending capture into Quarto, R Markdown, Nextflow, and RStudio / Positron while bringing `matplotlib`, `seaborn`, `plotnine`, and `scanpy` onto the same `.gloss/` contract;
4. **End-to-End Regulated Lineage Bridging**: connecting upstream object hashes with **LaminDB** and `AnnData` while extending downstream packages into preclinical and clinical biomarker review workflows.

Back to where we started: when AI can already run the entire analysis for you, why are we still saving dead figures?

Because we kept treating a figure as a static obituary of a single script run, forgetting that real science is a long sequence of reruns, cohort expansions, peer revisions, and re-verification. In human-AI collaborative research, every figure entering a manuscript or clinical decision deserves to be a living evidence crystal—with `Figure Diff` pulling auditing, semantics, layout, comments, and hypotheses into one auditable thread.

To try clicking marks, pulling comparison curtains, and inspecting ledgers inside an offline `.gloss.html` figure right in your browser:
* Live interactive demos & documentation portal: <https://yulab-smu.top/gloss-tools/>

To plug `gloss-tools` straight into Claude Code, Codex, Cursor, or Antigravity without manual setup, send this single line to your Agent:

```text
Please read https://cdn.jsdelivr.net/gh/YuLab-SMU/gloss-tools@main/docs/agent-setup.md and follow the steps to install and configure gloss-tools (glt CLI, gloss-mcp server, and Skills) for my current environment, then verify with `glt doctor`.
```

Keep the facts hard inside the core, and make every rerun and revision accountable.
