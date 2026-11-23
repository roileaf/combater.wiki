# FAQ and Troubleshooting

## General

**Does it use AI?**
No. Auto-fill is rules-based scoring that runs in your browser. Nothing is sent anywhere, and it works offline.

**Does it roll for me?**
It runs each step through PF2e: the same Strike, spell or check you'd roll from the sheet, with the same dialogs and modifiers.

**Can players cheat with it?**
Player suggestions never read enemy stats the character hasn't learned. See [[Intel and Recall Knowledge]].

**Does it work out of combat?**
Yes. Select a token and open the panel. Action tracking and turn buttons need an encounter.

**Which Foundry and PF2e versions?**
Foundry v14 and the current PF2e system. See [[Installation and Requirements]].

## Problems

**A fix or new feature doesn't seem to be there after updating.**
Hard-reload the browser (Ctrl+F5). Every player needs to reload too.

**End turn, Delay or Ready does nothing for a player.**
They need **socketlib** enabled and a **GM connected**.

**Recall Knowledge says it needs an active GM.**
Same cause: the roll is adjudicated by the GM's client.

**The panel doesn't open on my turn.**
Check *Auto-open on turn start*. For GMs, *GM: auto-open only on NPC turns* closes it on player-owned turns. Check that the GM hasn't enabled *Disable PF2e Combater for players*.

**Players don't see Auto-fill.**
Check *Hide Auto-fill from players* and *Auto-fill for players*. With "Last action only", it appears once one action is left. Check the player isn't in **Tracker only** mode.

**An action is missing from the browser.**
It may be unusable right now (its row says why), hidden by the GM for that character, or an untrained skill (*Hide untrained skill actions*). Unrecognized actor actions appear with *Show unknown custom actions in alternatives*.

**The action count is wrong.**
A card posted for reference counts as a spend. Use **Adjust** (or, as GM, click the glyphs) to refund or spend.

**A player sees nothing about a creature the party already identified.**
Intel is stored on the world actor. A token made from a duplicated or re-imported actor is a different creature. Since 2.9.0, a fact may also be known to one character only: open the creature's Intel window and check **Who knows what**.

**Reaction-used effects appear twice.**
A second GM client connected to the world makes some modules run their GM-side automation twice. Disconnect the extra GM.

**Foundry's package list shows an older version than GitHub.**
Foundry accepts one release per day, so a second same-day release appears there later. Installing by manifest URL always gets the latest.

**The canvas feels slow with the panel open.**
In testing, slowdowns came from other modules. Try with other UI modules disabled to find which one, and report it if Combater is the cause.

## Reporting a bug

[Open an issue](https://github.com/roileaf/pf2e-combater/issues) with:

- Combater, Foundry and PF2e versions,
- what you did and what you expected,
- any red errors from the browser console (F12),
- for a bad Auto-fill plan, the file saved by the GM's **flask** button in the plan footer.
