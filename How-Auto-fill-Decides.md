# How Auto-fill Decides

> The scores and weights below are current, not final. They change as the planner is tuned, so treat the numbers as illustrative. If it picks a strange turn, please [open an issue](https://github.com/roileaf/pf2e-combater/issues).

Auto-fill is deterministic math. It works in two stages.

## 1. Score each action

Every option starts from a base value by how well Combater understands it, then is adjusted for the situation.

| Source | Base | What falls here |
|---|---|---|
| Curated spell | 50 | A spell in the hand-tuned catalog |
| Curated actor action | 48 | A class feature or impulse Combater recognizes |
| Strike | 46 | Any weapon or unarmed Strike |
| Pattern-recognized action or spell | 44 | Feats, system actions, auto-classified spells |
| Basic action | 42 | Stride, Step, Demoralize, Trip, Seek… |
| Anything else | 20 | Still offered, ranked cautiously |

The base is only a small prior. The situation easily overturns it.

- **Ruled out** when there's no valid target, it's out of range, the target is immune, or the action is redundant (a buff the target already has, an untrained skill).
- **Rewarded** for expected impact: a Strike in range that hits hard, useful movement, setup that enables a payoff.
- **Penalized** for waste: moving toward a target already in reach, firing a volley weapon point-blank, re-applying a buff.

A few of the values (🔒 = uses hidden enemy stats: GM-run creatures only, or a player whose character knows that exact fact):

| Factor | Effect |
|---|---|
| Strike is in range | +24 |
| Strike damage | `min(avg × 2, 40) + avg × 0.25` |
| Multiple attack penalty, 2nd / 3rd attack | −15 / −30 (agile −12 / −24) |
| 🔒 Target weakness to the damage type | `+min(weakness × 4, 45)` |
| 🔒 Target resistance | `−min(resistance × 3, 35)` |
| 🔒 Target immunity | −70 |
| 🔒 Skill action vs the target's DC | Degree-of-success odds from your modifier, plus a per-action bonus (Demoralize +22, Feint/Trip +18, Grapple +16…) |
| Heal when someone is below half HP | +34; if nobody is hurt, −10 |
| Area spell hits several enemies | `+34 + 18 per enemy`; none −28 |
| An ally caught in your area | −18 each |
| Setup that enables a follow-up | +20, or +28 for precision damage |
| Stand up while prone | +18, more with an enemy in melee |
| Move toward a target already in reach | forced to −10 |
| Leftover unused action | −1 each |

This isn't the whole list. Class-specific tuning, NPC signature abilities (breath weapons, grab into swallow whole, auras), tactic roles and your own learned preferences add further adjustments.

## 2. Build the turn

- Works out the real **action budget**: 3, minus Slowed/Stunned/already spent, plus one if Quickened.
- Explores legal combinations and throws out nonsense: two moves in a row, Drop Prone then Stride, a Step you don't need, more than two Strikes.
- **Simulates the turn step by step.** After each step it re-scores what follows on the board that step leaves: a Stride brings the target into reach, a Trip leaves it prone, a Demoralize leaves it frightened. A setup is worth what it adds to the attacks after it, weighted by its chance to succeed.
- Drops wasted setup: a Feint with no attack after it.
- Orders the result: setup before payoff, Stand before you move, the big hit before the agile one.

Hard limits: at most 2 Strike steps per plan, and a Quickened action only on what it allows.

## No metagaming

Player Auto-fill never reads an NPC's unrevealed weaknesses, resistances, immunities, save DCs, hidden traits, AC or skill DCs. Hit chance is estimated against a typical AC for the player's own level, never the creature's real AC.

The only exception is Intel the character has learned, and then only that exact fact. See [[Intel and Recall Knowledge]].

GM-run creatures use full defenses, because the GM already knows them.

## Who to hit (GM-run NPCs)

For each possible target, the planner reads its kit and gives it priority by role:

| Target role | Priority |
|---|---|
| Healer | +42 |
| Controller | +26 |
| Nearly down (≤ 35% HP or dying) | +24, or +34 at ≤ 20% HP |
| Caster | +18, plus up to +12 for spells |
| Main defender (AC well above the others) | +18 |
| In your face (within 10 ft) | +10, or +18 at 5 ft |
| Main attacker | +8, scaled by stacked offense |

That priority is then weighted by the action: control and debuffs are worth much more against casters and controllers, and nearly everything is discouraged against the tank. The NPC's tactic adds its own weighting on top.

This layer only runs for GM-controlled NPCs. Players never see or benefit from it.

## Worked examples

**Swing twice, or hit and move?** A fighter with one goblin in reach and three actions. Strike #1 scores about 95, Strike #2 about 80 (MAP). A third Strike is blocked, so the last action goes to the next-best option. Result: **Strike → Strike → Demoralize**, not three swings.

**Which damage type?** 🔒 An enemy caster with a fire and a cold spell, against a PC with fire weakness 5: the fire spell gets +20 and is picked. If the PC were fire-immune, it takes −70 and drops out.

**Heal now, or keep swinging?** If nobody is below half HP, Heal takes −10 and a Strike wins. Once someone drops under 50%, Heal gains +34 and jumps ahead.

**Don't waste the spare action.** With the enemy already in reach, a Stride toward it is forced to −10, worse than −1 for leaving the action unused. The planner leaves it empty.

## When it gets it wrong

GMs have a **flask** button in the plan footer. It saves the turn's input with your verdict to `tests/recorded-turns/`. Attach that file to an [issue](https://github.com/roileaf/pf2e-combater/issues) and it becomes a regression test for the planner.
