# Action Tracker

Combater counts what each creature spends on its turn, and shows it as PF2e action diamonds plus a reaction glyph. You don't have to plan turns with Combater to use this.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tracker-only.png" alt="Action glyphs, upcoming turns and End turn" width="640"></p>

## What spends actions

| Source | Counts |
|---|---|
| PF2e chat cards and action rolls | The action's cost. A card edited later is re-read |
| Steps run through Combater | Their cost |
| Moving a token on the canvas | By Foundry's recorded path cost against the actor's Speed. At Speed 25, a 35-foot move is two actions |
| Losing Prone on your own turn | One action (Stand) |

**Cost no actions:** damage rolls, saving throws, flat checks, initiative, recovery and counteract checks, rerolls, free actions and passive abilities.

**Reactions** cost no actions either, but they are tracked: using one spends the creature's reaction. See [Reactions](#reactions) below.

- Continuing the same movement path shares its allowance; a new path starts another action. Foundry's movement undo gives the action back. Forced movement and teleports aren't Strides.
- Deleting a tracked chat card removes its spend.
- Tracking survives closing the window and reloading.

## Correcting the count

The **GM** adjusts by clicking the glyphs:

- **Left-click** an action diamond to spend an action, **right-click** to give one back. The quickened diamond works the same way.
- **Left-click** the reaction glyph to mark it used, **right-click** to give it back.

Players see the glyphs but can't change them.

## Reactions

The reaction glyph shows one of:

- **Reaction available**
- **Reaction used**, until the creature's next turn
- **Can't use reactions**, struck through in red, with the cause on hover: confused, dying, paralyzed, petrified, stunned, unconscious, or an effect such as Hideous Laughter or Uncontrollable Dance
- **No reaction until its first turn**, when the world setting *Reactions before a creature's first turn* is off

A chat card from a reaction spends the reaction. If PF2e Reaction Checker, Sundry or PF2e Guarder already tracks reactions, Combater reads theirs instead of counting twice. For guardians, PF2e Guarder's pool of several reactions is shown.

## Slowed, Stunned and Quickened

The turn's pool is worked out when the turn starts: 3 actions, minus slowed or stunned, plus one if quickened.

- Slowed and stunned overlap. A restricted quickened action is lost first.
- Stunned follows the Spring 2026 errata, including stunned gained in the middle of a turn.
- **Quickened:** Haste allows **Strike** or **Stride** automatically. For other sources the GM clicks **Set actions** and picks what the extra action may be used for. It never pays for a multi-action activity. Haste gained mid-turn shows **Quickened · next turn**.

## Next turn

Outside its turn, a creature's tracker shows **Next turn** with the actions it will have, in blue.

## In the combat tracker

*Show actions in the combat tracker* (your own setting, off by default) adds the same glyphs to Foundry's combat tracker and to PF2e HUD's tracker: the current creature's actions, next-turn glyphs for the others, and reactions.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tracker-hud.png" alt="PF2e HUD's tracker with action and reaction glyphs" width="250"></p>

- The GM can click them, as on the panel.
- Players see them only for creatures they own.

## On tokens

- An orange **↺** badge marks a token whose reaction is spent (*Show spent-reaction badge on tokens*).
- A dashed amber ring and bullseye mark a token with a readied action. See [[Turn Controls]].

Markers on player characters are visible to everyone. Markers on GM creatures are visible to the GM.

## Where the tracker shows

- The budget bar of the [[Planner Panel]], where the diamonds also carry the numbers of the plan steps that will use them.
- The [[minimal bar|Minimal Bar and Tracker Only Mode]].
- The combat tracker, with the setting above.
