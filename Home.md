# PF2e Combater

PF2e Combater is three tools for Pathfinder 2e combat in Foundry VTT, in one small window:

| | | |
|---|---|---|
| **🎯 Action tracker** | **🧭 Turn planner and executioner** | **🧠 Intel tracker** |
| Counts the actions and reactions each creature spends, from chat cards, rolls and token movement. Handles Slowed, Stunned and Quickened, and runs **End turn**, **Delay** and **Ready**. | Reads the creature's real options and the battlefield, builds a turn that fits its actions, previews it on the canvas, and runs it step by step with undo. | Records what each character knows about each creature. Runs Recall Knowledge through the GM, and keeps player suggestions limited to what their character has learned. |
| [[Action Tracker]] · [[Turn Controls]] | [[Planner Panel]] · [[Auto-fill]] | [[Intel Tracker]] · [[Recall Knowledge]] |

You don't have to use all three:

- **Tracker and Intel, no planner:** set *Combater mode* to **Tracker only** ([[Minimal Bar and Tracker Only Mode]]). Intel stays available from the brain tool and the combat tracker.
- **Intel only:** turn off *Auto-open on turn start* and leave the panel closed. The brain tool, the combat tracker's brain buttons, Known creatures and the GM's editor all work without it. Recall Knowledge itself is rolled from the planner or from PF2e HUD.
- **Planner for the GM only:** see the player limits in the [[GM Guide]].

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/panel-plan.png" alt="The Combater planner with a planned turn" width="460"></p>
<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/minimal-bar.png" alt="The minimal bar" width="700"></p>

> **No AI, no cloud.** Suggestions come from deterministic, rules-based scoring that runs in your browser. Nothing is sent anywhere, and the same board always produces the same plan.

## Pages

**Start**
- [[Installation and Requirements]]
- [[Getting Started]]

**Action tracker**
- [[Action Tracker]]: what spends actions, reactions, conditions, the combat tracker glyphs
- [[Turn Controls]]: End turn, Delay, Ready
- [[Minimal Bar and Tracker Only Mode]]

**Turn planner and executioner**
- [[Planner Panel]]: the full window
- [[Action Browser]]
- [[Auto-fill]]: getting a turn suggested and steering it
- [[What the Planner Can Plan]]: actions, spells, classes, combos and limits
- [[How Auto-fill Decides]]
- [[Canvas Execution and Undo]]

**Intel tracker**
- [[Intel Tracker]]: who knows what about each creature
- [[Recall Knowledge]]

**By role and reference**
- [[GM Guide]] · [[Player Guide]]
- [[Integrations]] · [[Settings]] · [[FAQ and Troubleshooting]]

## Links

- [Releases and changelog](https://github.com/roileaf/pf2e-combater/releases)
- [Report a bug or request a feature](https://github.com/roileaf/pf2e-combater/issues)
- License: GPL-3.0
