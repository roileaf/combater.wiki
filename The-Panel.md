# The Panel

## Full planner

- **Header.** Portrait, name, **Player plan** and **Reaction used** badges, and **End turn ▾** (Delay, Ready). A turn-order strip shows who acts next; click a creature to pan to it.
- **Plan setup.** One dropdown holds **Tactic**, resource use (**Conserve / Normal / Burst**), **Intel**, **Intent** and **Loadout**.
- **Auto-fill** builds a turn. **‹ Plan N of M ›** steps through the next-best plans. Shift-click Auto-fill to rebuild from scratch. Right-click it for **Why this plan?**
- **Browse** opens the action browser.
- **Budget bar.** The action diamonds carry step numbers, so you can see which actions each step uses. "N of M planned" warns when a plan overspends. **Adjust** holds spend/refund controls; **Clock** opens timed effects.
- **Plan.** Numbered steps. Strikes show their attack bonus with the multiple attack penalty underneath (click to pin a MAP level). Each step's top reason has 1–3 stars. Target, weapon, movement type, route, duplicate and remove are behind **⋯**.
- **Footer.** **Run next** runs the next step. **Run all** runs the rest in order and stops at the first step that needs a choice, waits for the GM, or fails. Thumbs up/down rate the plan.

## Action browser

- Tabs per action cost with counts, and a search across every tab.
- One line per action with its reason and a **success-chance** column. One budget line replaces per-row warnings.
- Click a row for details, **Add as uncounted**, **Hide from Auto-fill** and **Open sheet**. Sort by **Best** or **A–Z**.
- **Favorites.** Star an action to pin it; drag to reorder. Saved per user, per actor.
- A **compact** layout shows actions as tiles; the **ⓘ** beside a name opens its details.
- **Run browser picks on your turn** (setting, on by default): on your own turn, an action you pick runs at once when it's next in the plan and needs nothing more. Otherwise it's added to the plan.

### Hidden actions

**Hide from Auto-fill** hides an action from player Browse and player Auto-fill for that actor. GMs see **Hidden for players** and can still use it; the **Hidden** toggle shows hidden actions so you can restore them.

### Uncounted actions

Multi-step activities such as Sudden Charge's Stride–Stride–Strike can run alongside the main plan without spending the 3-action budget. Each still runs and reverts independently.

## Minimal bar

A flat, see-through bar with no window frame: action glyphs, the reaction glyph, a Slowed/Stunned chip, the next turn and later turns as avatars, End turn, and a button that opens the full planner. It turns solid on hover, and you drag it by its background. Each mode remembers its own position.

- **Plan chips.** Each step still to run is a small chip. Click any chip to run that step, in any order. If the step needs something first (target, square, template, items, summon), the chip's badge shows it and the click does that.
- **Right-click a chip** for that step's buttons: target, square, template, items, summon, MAP, run, remove, and ⓘ for details.
- **Plan tools.** Auto-fill, Browse, Plan setup and plan choice sit in the bar.

### Customize minimal bar

In module settings, **Customize minimal bar** chooses which parts the bar shows. It only affects you. Parts: Auto-fill, Browse, Plan setup, **Intel** (off by default), Plan choice, Plan steps, Action tracker, Readied action, Delay, Upcoming turns, End turn.

## Tracker only mode

The *Combater mode* setting switches off the planner and keeps the small bar: action tracker, End turn, Delay and Ready.

- **Default** uses the GM's choice.
- The GM sets *Default Combater mode for players*; each player can still pick their own mode.

## Other windows

| Window | Opens from | What it's for |
|---|---|---|
| Tactic | Plan setup | NPC role and temperament, or a character's role; lists what Auto-fill learned |
| Intel | Plan setup, brain buttons | What is known about a creature. See [[Intel and Recall Knowledge]] |
| Turn intent | Plan setup | Rules Auto-fill must follow this turn |
| Loadout advisor | Plan setup | Suggested gear swaps, added to the plan in one click |
| Effect clock | Budget bar | Timed effects and conditions, grouped into **This turn** and **Later** |
