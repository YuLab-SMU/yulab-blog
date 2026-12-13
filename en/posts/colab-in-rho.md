---
title: "Bringing Google Colab into Rho: Notes from a Detour, a Rewrite, and a 5-Minute Guide"
date: 2026-12-13
author: 夏永和
description: "What Google Colab is, what genuinely changes once it lives inside Rho as a cooperative plugin, how I caught myself building a lonely mini-webapp and threw it away, and how you can try it yourself in 5 minutes."
tags:
  - Rho
  - 插件
  - Google Colab
  - Agent
lang: en
translated_from: 24a71325a473142a
---

> A good plugin is not one that tries to do everything itself. It shoulders the one hard job no one else does, then hands the baton cleanly to the tools already sitting beside you.

![Full animated walkthrough inside Rho Studio connecting the code editor, Colab compute deck, interactive table, media viewer, and linked scatter plot](/assets/colab-in-rho/01-studio-tour.gif)

*Figure 1: Inside one Rho Studio workspace: write scripts on the left, connect to a remote Google Colab GPU in the top right, inspect cloud outputs directly in Rho's official table, media viewer, and scatter plot in the bottom right, and check a couple of rows to rerun only those on the cloud GPU.*

Anyone who does research, trains models, or runs data analyses has been in the exact same spot: you have a thin-and-light laptop that feels effortless for writing code and reading papers, until the moment you need to train a neural network, run a single-cell foundation model, or sweep a dozen hyperparameters. Suddenly the fans scream, memory hits red, and the lab GPU server either has a queue or takes half a day just to sort out environments.

At that moment, the first lifeline that comes to mind for a lot of people is **Google Colab**.

---

## 1. First, what is Google Colab — and why do people love and resent it at the same time?

If buying a high-end GPU workstation is like buying a car, **Google Colab** is Google's shared cloud garage. You don't spend thousands on hardware or wrestle with GPU drivers; with a Google account, you can borrow a cloud machine with a CPU, a T4, or on paid tiers an L4, A100, H100, or TPU, finish your run, and hand it back.

For students, independent researchers, and teams temporarily short on GPUs, Colab feels like a lifesaver.

Yet anyone who has tried to run a real project in the Colab web UI carries the same frustration: **Colab in a browser tab is an island cut off from your own computer.**

Your real scripts and Git repository live on your laptop, your notes and data sit in local folders, yet the moment you open Colab in a browser, you find yourself copying code cells over and uploading files one by one. When plots and result CSVs finish, you download them back by hand, and two days later you can't tell which parameter change produced `results_final_v3.csv`. Worse still, many of us now work locally alongside AI Agents like Claude Code or Codex — and those local Agents cannot easily reach a GPU trapped inside a browser tab.

When Google open-sourced `google-colab-cli`, making it possible to talk directly to remote Colab runtimes from a local machine, an idea clicked immediately:

We keep saying **plugins are one of Rho's signature strengths**, but saying it ourselves doesn't prove much. What if I took off my Rho-developer hat, started a brand-new standalone repository like any outside author, and wired Google Colab into Rho from scratch? Partly to give everyone a real example to borrow from, and partly to feel firsthand what it is actually like to build and use a third-party Rho plugin.

---

## 2. The big detour: how I almost built another "toy mini-webapp"

At first, things went suspiciously smoothly. Within two days, the first version worked end-to-end: it signed into my Colab account, spun up a real Tesla T4 GPU, ran a PyTorch script, saved plots back to my project, and passed browser checks with zero errors.

I was proud enough to grab a screenshot to show off — and then I stared at that screenshot for ten seconds and my heart sank.

![Screenshot of the v0.1.0 detour: a single plugin filling the entire Studio with a crude built-in code textarea and custom tabs](/assets/colab-in-rho/02-v1-island-mistake.png)

*Figure 2: The real v0.1.0 detour. One lonely panel swallowed the entire Studio workspace, complete with a crude hand-rolled Python textarea and custom tabs — completely ignoring Rho's own polished built-in plugins.*

Look at that screenshot. Doesn't it look like I just shoved the Colab webpage into a picture frame?

I had been talking about how Rho plugins should help one another, yet my hands had done the exact opposite: I stuck a plain `<textarea>` inside the plugin for editing Python, drew a rough file list, and even tacked a homemade sticky-note box onto the bottom. **Rho already has a real code editor, an interactive data grid, a media viewer, a scatter plot, and spatial sticky notes — and I had walked right past every single one of them.**

It was humbling, and it taught me something I won't forget: **the hardest part of building a Rho plugin is not piling on features, it is practicing restraint.** You shouldn't build a cramped second kitchen inside someone else's living room; bring the one dish you cook best to the table and let the tableware already there do its job.

So I threw away the v0.1.0 interface, deleted the fake code box and homemade sticky-note form, and trimmed the plugin down into a focused **Colab Compute Deck**.

The moment I did that, the whole workspace came alive.

---

## 3. What actually gets better once Colab becomes a Rho plugin?

After the rewrite, I spun up a real Tesla T4 on my own account and ran a full experiment from start to finish. These five benefits aren't slide-deck promises — they are the tangible relief I felt sitting in front of the screen.

### Benefit 1: Keep writing code locally, borrow cloud GPUs effortlessly, and get caught before running unsaved edits

You no longer paste code into a browser tab or hop between windows. You write and refine scripts in Rho's left-hand code editor with line numbers and native sticky notes, while the Colab deck on the right automatically recognizes which file you have open and whether you have unsaved edits.

Click **Run on Colab** and your script ships straight to the remote T4. If you tweaked two hyperparameters and forgot to hit save, the plugin gently stops you and reminds you to save first — like a careful lab partner saving you from burning half an hour on yesterday's code.

![Rho's official editor on the left paired with the slim Colab Compute Deck on the right showing the live T4 card, compute balance, and one-click artifact buttons](/assets/colab-in-rho/06-runtime-cost-deck.png)

*Figure 3: Rho's official code editor on the left and the slimmed-down Colab Compute Deck on the right. The deck detects `sweep_t4.py`, displays the active `gpu-1 (T4)` runtime card and compute-unit balance, and offers one-click buttons to open remote outputs inside Rho's official views.*

### Benefit 2: Cloud figures and tables arrive "alive" inside Rho's table, media viewer, and scatter plot

In browser Colab, downloaded PNGs and CSVs land in your Downloads folder as disconnected files — Preview for images, Excel for tables, another script to plot them.

Now, plots rendered on the remote T4 are captured back into your project and registered directly in Rho. Click **Open in Rho Media** and the curve opens right in the bottom-right viewer, ready to zoom or annotate with sticky notes. Pull back a metrics CSV, click **Open in Rho Table** and **Plot**, and it immediately becomes a sortable, filterable interactive grid and linked scatter plot that match light and dark mode seamlessly — you barely notice they were computed on a GPU thousands of miles away.

![Dark mode: Rho's official media viewer displaying the accuracy curve rendered on a remote Tesla T4](/assets/colab-in-rho/04-media-plot-dark.png)

*Figure 4: Dark mode capture. The curve generated on a remote Tesla T4 lands directly in Rho's official media viewer in the bottom right, ready to zoom or pin sticky notes on.*

![Dark mode: Rho's official scatter plot displaying the downloaded metrics table with selected points highlighted](/assets/colab-in-rho/05-scatter-linked-dark.png)

*Figure 5: The downloaded metrics CSV opens in Rho's official scatter plot with one click, staying live-linked to your row selections in the table.*

### Benefit 3: Check two rows in a table, and the cloud GPU reruns only those two

This was the moment that genuinely gave me goosebumps.

My first sweep on the T4 tested 6 hyperparameter trials, and the pulled metrics table opened in the bottom-right grid. Glancing at the numbers, `trial_03` and `trial_05` looked clearly strongest, so I checked their two boxes in the table.

The matching two points lit up immediately in the scatter plot — and at the exact same moment, **the Colab deck in the top right sensed my selection** and showed: `2 selected in sweep_metrics.csv: trial_03, trial_05`.

Without changing a single filter line in my script, I clicked **Run on Colab** again. The remote GPU received those exact two trial IDs and reran only that subset. **From spotting a pattern with your eyes to rerunning it on a cloud GPU, there is no manual copying and no editing throwaway filter code.**

![Light mode three-pane coordination: script with native sticky note on the left, Colab deck showing two selected rows top-right, official AG Grid with trial_03 and trial_05 checked bottom-right](/assets/colab-in-rho/03-studio-overview-light.png)

*Figure 6: The full human-in-the-loop snapshot. A native sticky note sits on line 1 of the script, `trial_03` and `trial_05` are checked in the table, and the Colab deck immediately surfaces both the 2 selected rows and the open sticky note so one click sends that subset back to the T4.*

### Benefit 4: Compute spending stays in plain sight, even when sharing a GPU with an AI Agent

Everyone borrowing cloud GPUs shares one quiet anxiety: accidentally burning through compute units — especially when handing runs to an AI Agent that might retry a stalled command and quietly spin up a second pricey GPU.

Inside Rho, that anxiety drops sharply:

* Your **remaining compute units** and **hourly burn rate** (such as `120.50 CU · 1.32/hr`) sit right at the top of the deck, and drop visibly back to `0.00/hr` the moment you stop the VM;
* **Stop VM** uses a two-step confirmation so you never kill a long run by misclicking, yet can release a machine cleanly in two seconds once finished;
* If a network hiccup drops a reply, retrying observes the original launch or run instead of silently spinning up a second billable GPU;
* Because the plugin ships an Agent guide, Claude Code or Codex checks for an existing GPU to reuse first, can export the finished cloud session as a clean `.ipynb` right into your project, and reminds you to stop the VM.

### Benefit 5: No changes to Rho's core — install it from a third-party market like an app

What made me happiest about building this independently is that it lives completely in a separate GitHub repository, needs no Rho release or rebuild, and publishes its own tiny market index. Anyone can paste one URL into Rho, install it like an app, and open it right beside Rho's built-in Studio views.

![Installing Google Colab Runtime from an independent third-party market on Rho's Plugins page](/assets/colab-in-rho/07-plugins-install-card.png)

*Figure 7: The installed card on Rho's Plugins page pulled from an independent market index, showing its pinned commit, views, Agent guide, and the `Open in Studio` button.*

---

## 4. Want to try it this afternoon? A 5-minute quickstart

If you already have Rho and a Google account, three short steps get you running — each with an instant check so you know it worked before moving on.

### Step 1: Install Google's official Colab CLI

In your local terminal, `uv` is the cleanest option:

```sh
uv tool install google-colab-cli
```

(If you don't use `uv`, `pip install google-colab-cli` works too.)

> **Check it worked:** run `colab version`. Seeing something like `Version: 0.8.1` confirms it is ready.

### Step 2: Sign into your Google account once in your terminal

Always complete login yourself in a local terminal — never ask an AI Agent to run browser sign-in for you. Choose whichever fits best:

* **Fastest for personal use (browser click):** run `colab sessions`, open the printed Google URL in your browser, approve access, and paste the code back into the terminal. Run `colab whoami` to confirm your email shows up.
* **Steadiest for AI Agents or headless runs:** if you have `gcloud`, grant all four required scopes in one command:

```sh
gcloud auth application-default login \
  --scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory
```

> **Check it worked:** run `colab --auth=adc usage` (or `colab usage` if you used browser OAuth2). Seeing `Current balance: ... compute units` confirms both sign-in and network access work.

### Step 3: Add `rho-colab` in Rho

Open any project in Rho, go to **Plugins → Third-party plugins → Plugin markets**, and add:

```text
https://raw.githubusercontent.com/xiayh0107/rho-colab/main/market.json
```

Click **Install** on **Google Colab Runtime**, then click **Open in Studio**. (If you prefer the CLI, `rho plugin market add` followed by `rho plugin market install` does the exact same thing.)

> **Check it worked:** when **Colab Compute Deck** opens in Studio and shows the green email pill plus your compute-unit balance pill, everything is connected — and you still haven't spent a single compute unit yet.

### Four quick tips learned the hard way

1. **Don't get fooled by the name `colab auth`**: that command injects credentials *inside the remote VM*, not into your local CLI. Use Step 2 above for local sign-in.
2. **Leave `matplotlib.use('Agg')` out of your plotting scripts**: I tripped over this myself — forcing `Agg` hides the inline figure so `plot.png` won't be captured. Just call `plt.show()` and the figure comes back automatically.
3. **Don't panic if A100/H100 returns `400`**: free or standard accounts usually don't have quota for top-tier GPUs; switch to `GPU · T4` or `CPU` and it will start right up.
4. **Always click `Stop VM` twice when finished**: stopping the local log client does not shut down the cloud machine. Click **Stop VM → Confirm stop** on the runtime card and watch the burn rate return to `0.00/hr`.

---

## 5. Closing thought: being a good puzzle piece

Looking back on building `rho-colab`, the most valuable moment wasn't getting the T4 GPU working — it was **getting humbled by my own v0.1.0 screenshot and having the nerve to rewrite it**.

Tool builders have a strong urge to hoard everything inside one box: our own editor, our own file list, our own notes. Yet in real work, that only breeds more islands.

Once `rho-colab` let go of that habit and settled into being a focused compute bridge — leaving code to the editor, tables to the grid, figures to the media viewer, and discussion to native sticky notes — the whole workspace clicked together. Along the way, testing it on a real machine also uncovered and fixed two genuine third-party plugin rough edges in Rho itself (proxy/config environment forwarding and dry-run checks), which is the best kind of dogfooding there is.

The plugin is open-source in a small, zero-dependency repository. You can install it straight into Rho today, or fork it as a starting point to wire your own lab cluster, Slurm queue, Modal, or favorite compute tool into Rho:

* **Repository & full docs:** [github.com/xiayh0107/rho-colab](https://github.com/xiayh0107/rho-colab)
* **Third-party plugin market URL:** `https://raw.githubusercontent.com/xiayh0107/rho-colab/main/market.json`

If you're short on a handy cloud GPU — or curious about building a small Rho plugin of your own — give it a spin and drop an issue anytime with whatever feels great or awkward.
