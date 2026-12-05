<div align="center">
<h1>Cyberpunk 2077 Optimizer</h1>
<p><strong>Offline toolkit - Cyberpunk 2077 Stutter Fix & Graphics Config Optimizer</strong></p>
<p>Tune rendering, frame pacing and streaming budgets from one Night City tuning board.</p>

<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://agentairsoar.github.io/cyberpunk-2077-optimizer/"><img src="assets/hero.svg" alt="Cyberpunk 2077 Optimizer preview banner" width="920"></a>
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
<summary>Which Cyberpunk 2077 version does this work with?</summary>

The panel is not wired into the Cyberpunk 2077 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Cyberpunk 2077 online protection notice Cyberpunk 2077 Optimizer?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Cyberpunk 2077 files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Cyberpunk 2077 Optimizer itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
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
