# Planner Panel

The full window of the turn planner and executioner: plan a turn, see why, and run it.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/panel-plan.png" alt="The planner with a planned turn" width="480"></p>

## Header

- Portrait and name, with **Player plan** and **Reaction used** badges.
- **End turn ▾**, with Delay and Ready. See [[Turn Controls]].
- **Upcoming turns:** click a creature to pan to it.

## Plan setup

One dropdown, labelled with the current tactic and resource use.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/plan-setup.png" alt="The Plan setup menu" width="480"></p>

| Item | What it does |
|---|---|
| **Tactic** | The creature's role (and, for NPCs, temperament). See [[Auto-fill]] |
| **Intel** | What is known about the enemies. See [[Intel Tracker]] |
| **Conserve / Normal / Burst** | How freely to spend limited resources. Click cycles forward, right-click back |
| **Intent** | Rules this turn's plan must follow |
| **Loadout** | Suggested gear swaps for this fight |

## Toolbar

- **Auto-fill** builds a turn. **Shift-click** throws the plan away and rebuilds.
- **‹ Plan N of M ›** steps through the alternatives.
- **⚖ Why this plan?**
- **Browse** opens the [[Action Browser]].
- **Refresh**, and **Minimal mode**.

With an empty plan, a card offers **Auto-fill**, **Browse actions** and **Minimal mode** instead.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/why-this-plan.png" alt="Why this plan?" width="480"></p>

**Why this plan?** shows which plan it beat and by how much, what it gains and gives up, whether it ends next to or away from enemies, Reactive Strikes it would provoke, and Strides it saves next turn.

## Budget bar

- The action diamonds carry the numbers of the steps that will use them. Hover a step to light its diamonds.
- **"N of M planned"** turns red when the plan needs more actions than you have.
- Chips for Slowed, Stunned and Quickened.
- **Clock** opens the effect clock.

See [[Action Tracker]] for how the diamonds are counted.

## The plan

A target shared by every step is shown once above the plan; click it to open that creature's Intel.

Each step shows:

- Its number, cost, name and target. Click the target to open its Intel.
- **Done** or **Failed** once run.
- The traits that matter for the decision, with the rest behind a **+N** chip.
- Its top reason, with 1 to 3 stars.

Buttons on the step:

| Button | What it does |
|---|---|
| Drag handle | Reorder. Grouped steps move together |
| Attack bonus / MAP | Shows the bonus at the current multiple attack penalty. Click to pin 0, −5 or −10 |
| Target | Uses your current Foundry target. Shift-click uses the best target |
| Choose square / Set template / Choose summon / Swap items | Appears when the step needs that choice |
| **▶** | Run the step |
| Revert | Undo a completed step |
| **✕** | Remove |
| **⋯** | Area placement (AOE n/3), which Speed a Stride uses, the route, the landing spot (SPOT n/m), the weapon, a finisher animation, remove template, duplicate |

Below the steps:

- **Sustained spells**, with **+ Add Sustain a Spell**.
- **Uncounted actions:** steps that don't spend your three actions, such as the parts of a multi-action activity.

## Footer

- **Run next** runs the next step. **Run all** runs the rest in order and stops at the first step that needs a choice, waits for the GM, or fails.
- **Clear**, then **Undo clear**. **Reset** undoes everything run this turn.
- Progress ("2/3 done"), then **Turn complete**.
- **👍 / 👎** rate the plan. Auto-fill learns from it.
- **Flask** (GM): save this turn as a planner test, for bug reports.

## Other windows

| Window | Opens from | What it's for |
|---|---|---|
| Tactic | Plan setup | Role and temperament, and what Auto-fill has learned about your choices |
| Turn intent | Plan setup | Rules for this turn |
| Loadout advisor | Plan setup | Gear swaps, added to the plan in one click |
| Effect clock | Clock | Timed effects and conditions, grouped as **This turn**, **Within 2 rounds**, **Handled this turn** and **Later** |
| Known creatures / Intel editor | Brain tool in Token Controls, **Alt+Shift+K** | See [[Intel Tracker]] |

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/turn-intent.png" alt="Turn intent" width="380"> <img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/loadout.png" alt="Loadout advisor" width="380"></p>
<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/effect-clock.png" alt="Effect clock" width="420"></p>
