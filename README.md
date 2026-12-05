<div align="center">
<h1>Cyberpunk 2077 Optimizer</h1>
<p><strong>Offline toolkit - Cyberpunk 2077 Stutter Fix & Graphics Config Optimizer</strong></p>
<p>Tune rendering, frame pacing and streaming budgets from one Night City tuning board.</p>

<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/#download"><img src="https://img.shields.io/badge/get-the%20build-9a6b2f?style=flat-square" alt="Get the build"></a>
<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/"><img src="https://img.shields.io/badge/landing-page-9a6b2f?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-9a6b2f?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-9a6b2f?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/"><img src="assets/hero.svg" alt="Cyberpunk 2077 Optimizer panel preview" width="920"></a>
</div>

## The short version

For **Cyberpunk 2077 Stutter Fix & Graphics Config Optimizer**, Cyberpunk 2077 Optimizer keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Everything included

| Feature | What it does |
|---|---|
| **Frame presets by scene load** | Choose a preset tuned for dense crowd zones, rain-slicked streets or quiet interiors, and each one rewrites the rendering values that matter for that load. |
| **Settings the menus hide** | Reveal rendering values that the in-game sliders skip, including crowd density, decal lifetime, screen-space reflections and shadow cascade ranges, each with a short note about what it costs. |
| **Where the hitch comes from** | Log frame times while you play, then read a timeline that marks long frames against streaming spikes, shader compilation bursts and background traffic so you know which value to change. |
| **Config editing with context** | Edit rendering values directly, with each key shown beside its in-game effect and its safe range, and see the diff before anything is written to your settings. |
| **Snapshots before you tune** | Every apply creates a named snapshot of your current settings, and restoring one returns the exact values you had before, including entries the game rewrote on its own. |
| **Run comparisons side by side** | Capture two runs of the same route and compare average frame rate, one percent lows and frame time spread, so a change is judged by numbers rather than by how the street felt. |

## The current build

Downloads come from the project page: [https://agentairsoar.github.io/cyberpunk-2077-optimizer/](https://agentairsoar.github.io/cyberpunk-2077-optimizer/). Pick the build, keep the file, unzip to a folder you control. The link tracks version 1.0.0.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## What it avoids

Most tools in this space bury the useful part under installers, dashboards and upsells. This project keeps one build, a short setup and a clear list of what it does.

- **Plain files.** Profiles are stored where you can back them up yourself.
- **Reversible.** Any change can be undone before the next launch.
- **Local data.** Entries never leave the machine.

## Start here

1. **Profile the scene.** Load the save that stutters, walk a fixed route through the crowded market and let the tool record frame times for ninety seconds.
2. **Choose and adjust.** Pick the closest preset, then open the hidden values one by one and read the note about cost before you move any slider.
3. **Compare and keep.** Repeat the same route, compare both runs on the chart, and keep the snapshot only when the lows improve without a visible drop in detail.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## Questions

<details>
<summary>Will this stop every stutter in Cyberpunk 2077?</summary>

No tool can promise that. It finds the pattern behind your long frames and shows which rendering value is likely responsible, so you can test a fix on a repeatable route instead of guessing.
</details>
<details>
<summary>Which settings can a preset change?</summary>

Presets cover crowd density, decal lifetime, screen-space reflections, shadow cascades, texture streaming budget and volumetric fog. Each preset shows a plain summary of the values it will change before anything is written.
</details>
<details>
<summary>Do I need to edit values by hand?</summary>

No. The editor presents every value with its current number, its allowed range and a short note about the visual cost, and it writes only the fields you confirm, so nothing changes behind your back.
</details>
<details>
<summary>How does the benchmark comparison work?</summary>

You pick a route, run it twice and the chart puts average frame rate, one percent lows and frame time spread side by side, so a single change stands out from normal run-to-run noise.
</details>
<details>
<summary>Can I undo a change that looks worse?</summary>

Yes. Every confirmed change creates a snapshot first, and restoring one returns the earlier values exactly, including the entries the game rewrote in the background between sessions. You can also compare two snapshots before you decide.
</details>
<details>
<summary>Which Windows versions run the tool?</summary>

It runs on 64-bit Windows 10 and 11 and reads the game's own settings on startup, so the first screen already shows your current values rather than a blank form.
</details>

## Boundaries

- Keep the tool to your own single-player save and never run it on a shared or competitive profile.
- Record only frame times and settings that belong to your machine, and keep captured data local.
- Restore a snapshot before you install any game patch, since updates rewrite many rendering values.
- Read each setting's note before lowering it, because some values trade image clarity for a few frames.
- Keep a copy of the snapshot you liked best, so a failed experiment never costs you a good evening.

This build is for offline sessions and single-player modes. It does not interact with other players, modify game servers or bypass ownership checks. Read the notes on the landing page before your first launch.

## Machine requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game edition | Cyberpunk 2077 with Phantom Liberty installed |
| Memory | 8 GB of RAM or more |
| Graphics driver | A driver released in the last twelve months |

## Rights and names

Cyberpunk 2077 Optimizer is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
