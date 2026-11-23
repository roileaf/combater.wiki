# GM Guide

## Tracking the fight

- Click the action and reaction glyphs to correct them: left-click spends, right-click gives back. See [[Action Tracker]].
- *Show actions in the combat tracker* puts every creature's glyphs in the tracker.
- **Set actions** on a Quickened condition chooses what its extra action allows.
- You can end any creature's turn, and bring a delaying creature back with its **Jump in** button. See [[Turn Controls]].
- *Reactions before a creature's first turn* (world): turn it off if creatures shouldn't react before they've acted.

## Running NPCs

Your window follows the **selected token**. For creatures you run, Auto-fill uses their real stats and the party's real defenses, and chooses targets.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/panel-npc.png" alt="An NPC's planned turn" width="460"></p>

### Tactic

**Plan setup → Tactic** can stay on **Auto** or be set by hand.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/tactic-npc.png" alt="NPC tactic window" width="420"></p>

- **Role:** Boss, Lieutenant, Minion, Brute, Skirmisher, Artillery, Controller, Defender, Support.
- **Temperament:** Aggressive, Cautious, Opportunist, Berserker, Coward.
- **Fine-tune priorities:** action and target scales from −3 to +3.
- Save for **This token** or **All tokens of this actor**. With several NPC tokens selected, one save applies to all.

Auto infers both from the sheet and the fight. A wounded Cautious or Coward creature will consider retreating. Tactics never change what's legal.

## Controlling what players get

| Goal | Setting |
|---|---|
| Suggestions only for the last action | *Auto-fill for players* → **Last action only** |
| No Auto-fill for players | *Hide Auto-fill from players* |
| Tracker and turn buttons only | *Default Combater mode for players* → **Tracker only** |
| No Combater for players at all | *Disable PF2e Combater for players* |
| Let players see success chances | *Show PF2e check previews to players* |
| Hide one action from a character | **Hide from Auto-fill** on that action in the browser |

*Disable PF2e Combater for players* removes their panel, toolbar tools, keybindings and tracker Intel buttons, and takes effect at once.

For yourself: *GM: auto-open only on NPC turns* opens the panel on NPC turns and closes it on player-owned turns.

## Players' plans

A player's plan is sent to the GM automatically as they build it. There's no share button.

- While the player is online, you see their plan read-only, and you can run it for them.
- When no owner of the character is connected, you can edit, Auto-fill and run it yourself.

## Intel

You decide what each character knows about each creature. See [[Intel Tracker]] and [[Recall Knowledge]].

- Select a creature and click the **brain** tool in Token Controls for its editor. With nothing selected it opens Known creatures.
- Each NPC row in the combat tracker has an **Edit Intel** brain button. In PF2e HUD's tracker, hold **Ctrl** to see it.

## Combat options without the panel

World settings that work even if nobody opens Combater:

- **Large creature flanking rule:** PF2e default (center to center), Any occupied square, Any corner, or Line through target.
- **Raise PC shields when Defending:** at combat start, for PCs using the Defend exploration activity with a usable held shield.
- **Enrage barbarians at combat start:** for PCs with Quick-Tempered and a Rage action with a self-applied effect.

If PF2e Avoid Notice already does the shield raise or Rage, Combater leaves it alone.

## When players need you

These go to the GM's client, so a GM must be connected:

- Players' End turn, Delay and Ready
- Recall Knowledge and Exploit Vulnerability outcomes
- The DC and result for Retch
- The DC for Aid, and for Assisted Recovery

## Reporting a bad plan

The **flask** button in the plan footer saves the turn as a test file. Attach it to an [issue](https://github.com/roileaf/pf2e-combater/issues).

*Show GM debug tab* adds scoring inputs and rejected actions to the action browser.
