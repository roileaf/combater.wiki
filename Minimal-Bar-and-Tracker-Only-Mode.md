# Minimal Bar and Tracker Only Mode

## Minimal bar

A flat floating bar with no window frame. It's see-through until you hover it, and you drag it by its background. The full planner and the bar each remember their own position.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/minimal-bar.png" alt="The minimal bar" width="760"></p>

From left to right:

| Part | What it does |
|---|---|
| **Auto-fill** | Click fills the turn. Right-click opens **Why this plan?** |
| **Browse** | Opens the [[Action Browser]] |
| **Plan setup** | Tactic, Intel, resource use, Intent, Loadout |
| **Intel** | Opens what you know about the enemies (the GM gets the editor). Off by default |
| **Plan choice** "n/m" | Click for the next plan, right-click for the previous. Appears after Auto-fill has filled the plan |
| **Clear** | Clears the plan; then **Undo clear** |
| **Plan chips** | One per step. See below |
| **Action tracker** | The diamonds, the reaction glyph, and Slowed/Stunned icons |
| **Readied action** | **Readied · {action}** with Use and Discard |
| **Delay** | Delaying, Jump in, and the GM's Jump in for waiting creatures |
| **Upcoming turns** | Who acts next |
| **End turn ▾** | With Delay and Ready |
| **Expand** | Opens the full planner |

The **Clock** (timed effects) is only in the full planner.

### Plan chips

- **Click** a chip to run that step, in any order. A targeted step runs on your current Foundry target; **Shift-click** uses the best target.
- If the step still needs something (a summon choice, an area, items to swap, a square), the chip's badge shows it and the click does that first.
- A finished chip stays, dimmed. Click it to undo that step.
- **Hover** a chip to see the step and preview it on the canvas.
- **Right-click** a chip for its buttons: details, summon, target, template, swap, square, multiple attack penalty, run, remove.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/minimal-chip-menu.png" alt="A chip's right-click buttons" width="760"></p>

### Customize minimal bar

In module settings, **Customize minimal bar** chooses which parts the bar shows. It only affects you. Everything is on by default except **Intel**.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/customize-minimal-bar.png" alt="Customize minimal bar" width="380"></p>

*Minimal mode by default* opens the bar first, before you've ever resized or moved the window.

## Tracker only mode

For tables that want the tracker and turn buttons without the planner.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tracker-only.png" alt="Tracker only mode" width="640"></p>

- Set *Combater mode* to **Tracker only**. The GM can set *Default Combater mode for players*; a player's own choice wins over the GM's default.
- **Shows:** action and reaction glyphs, condition icons, the readied banner, Delay, upcoming turns, End turn ▾ with Delay and Ready.
- **Hides:** Auto-fill, Browse, Plan setup, plan chips and the Clock. The bar can't be expanded into the planner.
- No plan is built in this mode.

From 2.10.1 the bar also has a **brain** button for Intel, shown whenever there is Intel to open (turn the Intel part off in Customize minimal bar to hide it). Intel is also available from the brain tool in Token Controls and the combat tracker. See [[Intel Tracker]].
