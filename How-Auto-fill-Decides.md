# How Auto-fill Decides

> The planner is tuned continuously. The scoring numbers on this page come from the project's README and are **illustrative**: they show the shape of the scoring, and individual values change between releases. If it picks a strange turn, please [open an issue](https://github.com/roileaf/pf2e-combater/issues).

Auto-fill is deterministic math in two stages.

## 1. Score each action

Every option starts from a small base value by how well Combater understands it, then is adjusted for the situation.

| Source | Base |
|---|---|
| Hand-tuned spell | 50 |
| Recognised class action | 48 |
| Strike | 46 |
| Pattern-recognised feat, action or spell | 44 |
| Basic action | 42 |
| Anything else | 20 |

- **Ruled out** when there's no valid target, it's out of range, the target is immune, or it's redundant (a buff the target already has, an untrained skill).
- **Rewarded** for expected impact: a Strike in range that hits hard, useful movement, setup that enables a payoff.
- **Penalized** for waste: moving toward a target already in reach, re-applying a buff.

Examples of adjustments (🔒 = uses enemy stats, so GM-run creatures only, or a player whose character knows that exact fact):

| Factor | Effect |
|---|---|
| Strike is in range | +24 |
| Strike damage | grows with average damage, capped |
| 🔒 Target weakness to the damage type | up to +45 |
| 🔒 Target resistance | up to −35 |
| 🔒 Target immunity | −70 |
| 🔒 Skill action vs the target's DC | by the odds of each degree of success |
| Heal when someone is below half HP | +34; if nobody is hurt, −10 |
| Area spell hits several enemies | more per enemy; an ally in the area costs |
| Setup that enables a follow-up | +20 or more |
| Move toward a target already in reach | forced negative |

Class tuning, NPC signature abilities (breath weapons, grab into swallow whole, auras), tactic roles and your learned preferences add further adjustments.

## 2. Build the turn

- Works out the **action budget**: 3, minus slowed or stunned and what's already spent, plus one if quickened.
- Searches legal combinations of the best-scoring actions, under the rules in [[What the Planner Can Plan]].
- **Simulates the turn step by step.** After each step it re-scores what follows on the board that step leaves: a Stride brings a target into reach, a Trip leaves it prone, a Demoralize leaves it frightened. A setup is worth what it adds to the attacks after it, weighted by its chance to succeed.
- Drops wasted setup, such as a Feint with no attack after it.
- Orders the result: setup before payoff, Stand before moving, the big hit before the agile one.

Then it weighs the whole plan:

- **Danger at the end of the turn:** each enemy that can reach you costs. Cautious and Coward temperaments feel it more, Aggressive and Berserker less, and back-line roles more. Near death, it costs a lot.
- **Reactive Strikes provoked** along the way.
- **Next turn:** each Stride you won't need next round is worth something.
- **Allies:** leaving an ally dying or nearly dead costs heavily. Defenders are rewarded for covering allies.
- **Your preferences:** up to ±20 per action and ±24 per plan from what it learned.

## No metagaming

Player Auto-fill never reads an NPC's unrevealed weaknesses, resistances, immunities, save DCs, traits, AC or skill DCs.

- It uses the party's Intel plus what the acting character personally learned. See [[Intel Tracker]].
- A fact revealed as a band (Low / Mid / High) is used as an approximate number.
- A creature's level is only used once its identity is known.
- An NPC's reach is taken from its size unless its Strikes are known.
- A Reactive Strike is only avoided once it's known.
- False information a character believes is used as if it were true (from version 2.9.3), so a planted weakness or DC misleads the plan the same way it misleads the player. A world setting turns this off.

GM-run creatures use real stats.

## Who to hit (GM-run NPCs)

For each possible target, the planner reads its kit and gives it priority by role:

| Target | Priority |
|---|---|
| Healer | highest |
| Controller | high |
| Nearly down, or dying | high, more at very low HP |
| Caster | medium, more with more spells |
| Main defender (AC clearly above the others) | discouraged for most actions |
| Adjacent | small |
| Main attacker | small, scaled by offense |

That priority is weighted by the action: control and debuffs are worth more against casters and controllers, and most things are discouraged against the tank. The NPC's tactic adds its own weighting.

This layer only runs for GM-controlled NPCs.

A target only detected by an imprecise sense (hidden) is worth half, because the flat check can fail first. Undetected and unnoticed creatures aren't targeted.

## When it gets it wrong

GMs have a **flask** button in the plan footer. It saves the turn's input with your verdict as a file. Attach it to an [issue](https://github.com/roileaf/pf2e-combater/issues) and it becomes a regression test.
