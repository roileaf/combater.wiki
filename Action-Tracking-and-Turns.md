# Action Tracking and Turns

## Action tracking

During a combatant's turn, **Actions left** updates from:

- PF2e chat cards and action rolls,
- steps run through Combater,
- token movement on the canvas.

Auto-fill and Browse plan against what's left. Damage rolls, saving throws, rerolls, free actions and reactions spend nothing.

- A card posted only for reference still counts. Use **Adjust** to refund it, or to spend an action that wasn't posted.
- Deleting a tracked card removes its spend.
- Tracking survives closing the panel and reloading.

### Movement

Canvas movement spends actions using Foundry's recorded path cost and the actor's Speed. At Speed 25, a 35-foot move costs two actions. Continuing the same path shares its allowance; a new path starts another action; Foundry's movement undo refunds it. Forced movement and teleports don't count as Strides. Standing up from prone takes an action.

### GM: click the glyphs

The GM can left-click an action glyph to spend an action and right-click to refund one. In the minimal bar, left-click the reaction glyph to mark it used and right-click to give it back. Players use the **Adjust** menu.

### In the combat tracker

*Show actions in the combat tracker* (per user, off by default) shows the current creature's remaining actions and every creature's reaction in Foundry's combat tracker and PF2e HUD's tracker.

### Next turn

Outside its turn, a creature's tracker shows **Next turn** with the expected action total, and Auto-fill plans against that forecast.

## Conditions and Quickened

The turn's action pool accounts for **slowed, stunned and quickened**. Slowed and stunned overlap, and a restricted quickened action is lost first. Stunned follows the Spring 2026 errata. Slowed or stunned gained mid-turn is handled too.

**Quickened.** An active Haste automatically allows **Strike** or **Stride**. For other sources the GM clicks **Set actions** and picks the allowed actions as cards. The extra action never pays for a multi-action activity. Haste gained mid-turn shows **Quickened · next turn**.

## Reactions

- The panel shows **Reaction used** until the creature's next turn, and the token gets an orange **↺** badge (*Show spent-reaction badge on tokens*).
- The reaction glyph is struck through in red when the creature **can't react** (confused, dying, paralyzed, petrified, stunned, unconscious, or certain spell effects). Hover it to see why.
- *Reactions before a creature's first turn* (world setting, on by default): off means a creature gets its reaction only when its first turn starts.
- Reactions recorded by PF2e Reaction Checker, Sundry or PF2e Guarder count too.

## End turn and Delay

**End turn** advances combat through Foundry's normal turn handling. Owners end their own turn; the GM can end any.

**Delay** works at turn start, before actions are spent. Choose a creature to return after; Combater moves initiative, advances combat, and keeps your plan and remaining actions. Once delayed, Delay becomes **Jump in**, which queues your turn right after the current creature's. The GM can bring in any waiting creature.

Player turn controls need socketlib and a connected GM.

## Ready

**Ready** (2 actions) prepares one action and ends the turn. Pick it from cards: your Strikes, Stride, Step, Raise a Shield, Interact, a skill action (Trip, Grapple, Shove, Demoralize, Recall Knowledge, Seek, Hide, Take Cover and more), or one you type.

- A readied Strike keeps the multiple attack penalty you had.
- A readied Stride or Step asks for its destination on the canvas.
- The token shows an **amber ring and bullseye** until the creature's next turn, and the panel shows **Readied · <action>** with **Use** and **Discard**.
- **Use** rolls it (or moves the token) and **spends the creature's reaction**.
- Fleeing and Confused prevent Ready.

Markers are visible to everyone for player characters, and only to the GM for GM creatures.

<p align="center"><img src="https://raw.githubusercontent.com/roileaf/pf2e-combater/main/media/readme/ready-dialog.png" width="380"> <img src="https://raw.githubusercontent.com/roileaf/pf2e-combater/main/media/readme/token-markers.png" width="380"></p>

## Special turns

- **Dying:** the plan is the recovery check, rolled through PF2e.
- **Persistent damage:** Assisted Recovery rolls a real PF2e flat check.
- **Sickened, prone, grabbed:** Retch, Stand/Crawl and Escape appear only when they apply.
- **Prepare to Aid** is offered as an action.
