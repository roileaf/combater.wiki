# Auto-fill

Auto-fill scores every action the creature can take, then searches for the best combination that fits the turn. It's always a suggestion: every step is editable, and **Browse** lets you build the turn by hand.

For the scoring itself, see [[How Auto-fill Decides]].

## Using it

- **Auto-fill** builds a turn. **Shift-click** discards the current plan and rebuilds.
- **‹ Plan N of M ›** steps through the next-best plans.
- **Right-click Auto-fill** for **Why this plan?**: what it gains and drops against the runner-up.
- If you add steps yourself first, Auto-fill fills around them, continuing their multiple attack penalty and Strike count.
- *Auto-fill at turn start* (per user, off by default) runs it automatically when a turn starts that is yours to plan. A plan you already made is kept.

## What it can plan

- **Strikes**, melee, ranged and thrown, with the multiple attack penalty.
- **Spells:** a curated catalog plus pattern-based classification, respecting slots, focus points and prepared/spontaneous/innate entries. Wands, scrolls and spell gems are tracked against their own charges.
- **Skill and basic actions** (Stride, Step, Demoralize, Trip, Grapple, Recall Knowledge, Raise a Shield…), only when usable now.
- **Feats and class actions** read from the actor's items.
- **Move-and-strike plays:** "Stride → Strike", Step-first and Stand-first variants, and Stride to flank.
- **Weapon handling:** Draw, Sheathe, Release, Reload and Swap Items.
- **Companions and minions:** Command an Animal, with the minion's two actions.
- **Summoners:** Act Together, and the eidolon's Strikes on shared actions.
- **Magus:** Spellstrike is tracked as spent and recharged; ranged Spellstrike is supported.
- **Summons, commander tactics, hazards:** with the matching module. See [[Integrations]].

It looks one turn ahead (a plan that ends where you can attack next round beats one that leaves you Striding again), and it considers the enemy's turn (ending next to more enemies costs more, and Striding away from a Reactive Strike counts the free attack).

## Steering it

### Resource use

**Conserve / Normal / Burst** in Plan setup. Conserve protects slots, consumables and limited uses; Burst spends more freely. A plan never spends the same slot, focus point or consumable twice.

### Tactic

- **NPCs (GM):** a role and a temperament, with optional fine-tuning. See [[GM Guide]].
- **Characters:** a role only: Auto, Melee Striker, Ranged Striker, Spell Damage, Healer, Buffer, Debuffer, Defender, Support, Skirmisher. The role changes which whole plans are preferred, not just single actions.

### Turn intent

Rules Auto-fill must follow this turn: lock the target, require an action, no spell slots, stay ranged, end in cover, or save an action. **Keep** carries a rule into later turns until the encounter ends.

### Learning from your choices

Thumbs up/down a plan, or edit what Auto-fill suggested (removing a step is a soft "no", adding your own a soft "yes"), and it learns what you like for that character. The "Why" text says so, and the Tactic window lists what it learned with **Forget** and **Forget all**. Learning is per player and per character.

## What players get

Player Auto-fill never reads enemy stats the character doesn't know. It uses the player's own numbers, plus exactly the facts their character has learned. See [[Intel and Recall Knowledge]].

The GM controls how much Auto-fill players have:

| Setting | Effect |
|---|---|
| *Auto-fill for players* | **Always**, **Last two actions only**, or **Last action only**. "Last action only" makes it a third-action suggester: players choose their first two actions, then Auto-fill appears with ideas for what's left |
| *Hide Auto-fill from players* | Removes it for players entirely |
| *Show PF2e check previews to players* | Lets players see success chances from PF2e's own roll context |
| *Enable spell recommendations* | Includes curated spells in full-turn plans |
| *Hide untrained skill actions* | Hides skill actions the combatant isn't trained in |

The GM always has Auto-fill.
