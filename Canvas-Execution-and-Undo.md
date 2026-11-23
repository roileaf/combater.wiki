# Canvas, Execution and Undo

## On the canvas

- **Movement preview** for Strides: the path, the reachable squares, the start and the landing square, limited to the creature's Speed and the scene's diagonal rule.
- **Recommended landing spots.** A movement step offers up to three; cycle them on the step.
- **Movement type.** With more than one Speed, a Stride can **fly, burrow, swim or climb**. The chosen Speed sizes the reachable area and is what the token uses.
- **Tactical routes.** Cycle a Stride between **Approach, Shortest, Safest, Seek Cover, Flank and Escape**.
- **Vertical movement** for fly and burrow: hold **Shift** and scroll while placing a waypoint.
- **Teleports** show a range ring and let you click the destination.
- **Range and area overlays** when hovering ranged or template spells. An area spell offers up to three ranked placements; with several shapes, pick one from cards.
- **Lingering areas** (cloud, wall, darkness) create a linked countdown effect and remove the template when the duration ends.
- **Occupied squares.** Movement won't end on another creature's square, including companions, familiars and eidolons that aren't on the encounter tracker.

Right-click on the canvas is left alone, because it's Foundry's pan gesture. Cancel a picker from its button instead.

## Running steps

- **▶** on a step runs it. **Run next** and **Run all** are in the footer.
- Strikes read your current Foundry target and roll through PF2e at the step's multiple attack penalty.
- Spells cast through their spellcasting entry. Damage and healing roll through PF2e, so effects like Healing Hands apply.
- Moves go to the planned destination along the planned route.
- **Drag to reorder** a step. Grouped steps move as one block.
- **Duplicate** a step, with its target, weapon and MAP choices, from **⋯**.
- **Best target.** A normal click on the target button uses your current Foundry target; Shift-click uses the target scoring picked.

## Undo

- **Revert** a completed step's real effect: movement returns the token, Stand re-applies prone, area actions delete their template.
- **Reset** undoes the whole turn in reverse order.
- Effects that can't safely be undone are flagged for manual cleanup. A summoned creature must be removed by hand.
- Undo checks for conflicts. If a spell slot, consumable, reload state or position changed again after Combater used it, Revert leaves the newer value and tells you.
