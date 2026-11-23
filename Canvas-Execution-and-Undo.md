# Canvas, Execution and Undo

## On the canvas

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/canvas-move.png" alt="A planned Stride previewed on the canvas" width="520"></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/panel-move-plan.png" alt="A Stride then Strike plan" width="440"></p>

**Movement.** Hover a Stride to see its path, distance and where the token ends. Choosing a square shows the reachable area, limited to the creature's Speed and the scene's rules.

- **Waypoints:** Shift-click adds one, Shift-double-click finishes, Shift-right-click removes the last.
- **Landing spots:** a movement step offers up to three recommended squares (**SPOT n/m** in the step's ⋯).
- **Movement type:** walk, fly, burrow, swim or climb, for creatures with those Speeds.
- **Height:** for fly and burrow, hold Shift and scroll while placing a waypoint.
- **Route:** Approach, Shortest, Safest, Seek Cover, Flank or Escape.
- **Occupied squares:** a move won't end on another creature's square, including companions and familiars that aren't in the encounter.

**Teleports** show a range ring; click the destination.

**Ranged and area spells** show a range ring with a live distance readout. An area spell offers up to three ranked placements (**AOE n/3**), and you can move the area yourself. Reach Spell's extra 30 feet is shown.

Plain right-click on the canvas is left alone, because it's Foundry's pan gesture. Cancel a picker from its button.

## Running steps

- **▶** on a step, a chip in the minimal bar, or **Run next** / **Run all**.
- **Strikes** roll through PF2e at the step's multiple attack penalty, on your current Foundry target.
- **Spells** are cast through their spellcasting entry. A spell attack is rolled at the right penalty, and damage or healing is rolled through PF2e, so effects that change the dice apply.
- **Movement** uses Foundry's own token movement along the planned route.
- **Areas** are placed as scene Regions. Sustained and lasting areas get a countdown effect and are removed when it ends.
- **Skill actions** run through PF2e's own actions.
- **Recall Knowledge** goes to the GM. See [[Recall Knowledge]].
- **Summons** go through PF2e Summons Assistant.

A step that needs something asks first: a target, a destination, an area, items to swap.

If the planned target is down, the step switches to the nearest living enemy in reach, or asks you to pick one.

## Undo

**Revert** undoes a completed step. **Reset** undoes the whole turn, newest first.

| Can be undone | Needs manual cleanup |
|---|---|
| Movement, conditions (Stand, Drop Prone), areas | Effects applied to a target |
| Spell slots, consumables, frequency uses | A summoned creature |
| Reload state, drawn and stowed items | Intel revealed by Recall Knowledge |
| Prepared Aid, Combater's own chat cards | Chat cards Combater didn't track |

Undo checks for conflicts. If a slot, consumable, reload state or position changed again after Combater used it, Revert leaves the newer value and tells you.
