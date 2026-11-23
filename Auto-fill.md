# Auto-fill

Auto-fill scores every action the creature can take, then searches for the best combination that fits its actions. It's a suggestion: every step can be changed, and you can build the turn by hand in the [[Action Browser]].

- What it can plan: [[What the Planner Can Plan]]
- How it scores: [[How Auto-fill Decides]]

## Using it

- **Auto-fill** builds a turn. **Shift-click** rebuilds from scratch.
- **‹ Plan N of M ›** steps through the alternatives. The first few are spread across different kinds of turn (Strikes, class actions, skills, support, movement, items, spells).
- **Why this plan?** explains the choice. See [[Planner Panel]].
- If you add steps yourself first, Auto-fill fills around them and continues their multiple attack penalty.
- *Auto-fill at turn start* (your own setting, off by default) runs it when a turn starts that is yours to plan. A plan you already made is kept.

## Steering it

### Resource use

**Conserve / Normal / Burst**, in Plan setup. Conserve protects spell slots, consumables and limited uses; Burst spends them more freely. Your choice is saved in your browser. A plan never spends the same slot, focus point or consumable twice.

### Tactic

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tactic-pc.png" alt="A character's tactic window" width="400"> <img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tactic-npc.png" alt="An NPC's tactic window" width="400"></p>

**Characters** pick a role: Auto, Melee Striker, Ranged Striker, Spell Damage, Healer, Buffer, Debuffer, Defender, Support, Skirmisher. The role changes which whole plans are preferred.

**NPCs** (GM) get a role and a temperament, with optional fine-tuning:

- **Role:** Auto, Boss, Lieutenant, Minion, Brute, Skirmisher, Artillery, Controller, Defender, Support.
- **Temperament:** Auto, Aggressive, Cautious, Opportunist, Berserker, Coward.
- **Fine-tune priorities**, each from −3 to +3. Actions: damage, survival, control, mobility, support, reaction. Targets: finish wounded, pressure specialists, punish threats, avoid defenders, prefer nearest, prefer objective.

A tactic never changes what's legal. It only changes which legal plan is preferred.

### Turn intent

Rules the plan must follow this turn:

- lock the target
- require an action
- no spell slots
- stay ranged
- end in cover
- save the final action

Each rule has its own **Keep** lock that carries it into later turns.

### Learning from you

Thumbs up or down a plan, or edit what Auto-fill suggested (removing a step is a soft "no", adding your own a soft "yes"), and it learns what you like for that character. The Tactic window lists what it learned, with **Forget** and **Forget all**. Learning is saved with your Foundry user, per character.

## What players get

Player Auto-fill never uses enemy stats the character doesn't know. See [[Intel Tracker]].

The GM controls how much of it players have:

| Setting | Effect |
|---|---|
| *Auto-fill for players* | **Always**, **Last two actions only**, or **Last action only**. With "Last action only", players choose their first two actions themselves and Auto-fill appears for the third |
| *Hide Auto-fill from players* | Removes it for players |
| *Show PF2e check previews to players* | Lets players see success chances |
| *Enable spell recommendations* | Includes curated spells in full-turn plans |
| *Hide untrained skill actions* | Hides skill actions the creature isn't trained in |

While Auto-fill is held back from a player, their resource use, Intent, Loadout and Clock controls are hidden too. The GM always has Auto-fill.
