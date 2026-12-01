# PF2e Combater

PF2e Combater is three tools for Pathfinder 2e combat in Foundry VTT, in one small window. It also runs on Starfinder 2e and, from 3.0.0, on **D&D 5e**: see [[D&D 5e]].

| | | |
|---|---|---|
| **🎯 Action tracker** | **🧭 Turn planner and executioner** | **🧠 Intel tracker** |
| Counts the actions and reactions each creature spends, from chat cards, rolls and token movement. Handles Slowed, Stunned and Quickened, and runs **End turn**, **Delay** and **Ready**. | Reads the creature's real options and the battlefield, builds a turn that fits its actions, previews it on the canvas, and runs it step by step with undo. | Records what each character knows about each creature. Runs Recall Knowledge through the GM, and keeps player suggestions limited to what their character has learned. |
| [[Action Tracker]] · [[Turn Controls]] | [[Planner Panel]] · [[Auto-fill]] | [[Intel Tracker]] · [[Recall Knowledge]] |

You don't have to use all three. From version 2.10.0 the GM can switch each one off for the whole world, in the module settings:

| Setting | Off means |
|---|---|
| **Component: Action tracker** | No glyphs, turn buttons, upcoming turns or token markers |
| **Component: Turn planner and executioner** | Everyone gets the tracker bar only |
| **Component: Intel tracker** | No brain buttons, Known creatures or Recall Knowledge flow; players plan without enemy knowledge |

So "Intel only" is the first two off, and "Tracker and Intel" is the planner off. Each player can also choose **Tracker only** for themselves with *Combater mode*. See [[Settings]].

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

**Other systems**
- [[D&D 5e]]: the 5e turn, reactions, legendary actions, flanking, Intel and Study

**By role and reference**
- [[GM Guide]] · [[Player Guide]]
- [[Integrations]] · [[Settings]] · [[FAQ and Troubleshooting]]

## Links

- [Releases and changelog](https://github.com/roileaf/pf2e-combater/releases)
- [Report a bug or request a feature](https://github.com/roileaf/pf2e-combater/issues)
- License: GPL-3.0
