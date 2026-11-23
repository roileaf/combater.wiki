# GM Guide

## Running NPCs

Your window follows the **selected token**. Auto-fill for creatures you run uses their full kit and the party's real defenses, and picks targets for you.

### Tactic

**Plan setup → Tactic** can stay on **Auto** or be set by hand.

<p align="center"><img src="https://raw.githubusercontent.com/roileaf/pf2e-combater/main/media/readme/tactic.png" width="420"></p>

- **Role:** Boss, Lieutenant, Minion, Brute, Skirmisher, Artillery, Controller, Defender, Support.
- **Temperament:** Aggressive, Cautious, Opportunist, Berserker, Coward.
- **Fine-tune priorities:** six action scales (damage, survival, control, mobility, support, reaction) and six target scales, each from −3 to +3.
- Save for **This token** or **All tokens of this actor**. With several NPC tokens selected, one save applies to all of them.

Auto infers a role and temperament from the sheet and the fight: ranged Strikes and combat spells lean Artillery, healing leans Support, heavy melee leans Brute, and level gaps suggest Boss, Lieutenant or Minion.

Tactics never change legality or stats. They only bias which legal plan is preferred.

### Other NPC behaviour

- **Target choice:** healers, casters and nearly-down characters draw fire; the tank is avoided. See [[How Auto-fill Decides]].
- **Signature abilities:** breath weapons (with recharge countdown), grab into swallow whole, auras, troop actions.
- **Positional plays:** Skirmish/Kite and Flank-and-Strike when the situation favors them.
- **Wounded creatures retreat**, depending on temperament.

## Controlling what players get

| Goal | Setting |
|---|---|
| Players only get suggestions for their last action | *Auto-fill for players* → **Last action only** |
| Players never get Auto-fill | *Hide Auto-fill from players* |
| Players get the tracker and turn buttons, no planner | *Default Combater mode for players* → **Tracker only** |
| Players don't get Combater at all | *Disable PF2e Combater for players* |
| Players see success chances | *Show PF2e check previews to players* |
| One action hidden from a character | **Hide from Auto-fill** on that action in the browser |

You can also keep the panel out of your own way: *GM: auto-open only on NPC turns* opens it on NPC turns and closes it on turns of player-owned creatures.

## Players' plans

- Players can **share** their plan with you.
- While a player is online, you see their live plan read-only.
- If a player isn't connected, you get full Auto-fill, edit and run rights on that character, so you can run an AFK player's turn.

## Intel

You decide what each character knows about each creature. See [[Intel and Recall Knowledge]].

- The GM's brain button in each combat tracker row opens that creature's Intel editor. In PF2e HUD's tracker, hold **Ctrl** to see it.
- The brain button in Token Controls opens the selected creature's editor, or the Known creatures list.

## Combat options without the panel

These world settings work even if nobody opens Combater:

- **Large creature flanking rule:** PF2e default (center to center), any occupied square, any corner, or line through target.
- **Raise PC shields when Defending:** at combat start, raises a held shield for PCs using the Defend exploration activity.
- **Enrage barbarians at combat start:** applies Rage for PCs with Quick-Tempered.
- **Reactions before a creature's first turn.**

If PF2e Avoid Notice already handles Defend or Rage, Combater leaves it alone.

## Tracking tools

- Click action and reaction glyphs to spend or refund them.
- **Set actions** on a Quickened condition to choose what its extra action allows.
- **Bring in now** a creature that is delaying.
- *Show GM debug tab* adds a tab for inspecting scoring inputs and rejected actions.

## Reporting a bad plan

The **flask** button in the plan footer saves the turn as a test file. Attach it to an [issue](https://github.com/roileaf/pf2e-combater/issues).
