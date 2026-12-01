# Intel Tracker

> In a D&D 5e world the categories hold 5e facts (AC & Saves, Vulnerabilities...) and Study replaces Recall Knowledge. See [D&D 5e](D%26D-5e#intel-and-study).

Intel is what the characters know about a creature. Combater records it per creature and per character, shows it to players, and limits their suggestions to it.

## What can be known

Thirteen categories: **Identity**, **Traits**, **Saves**, **Perception**, **Senses**, **Skills**, **Languages**, **Weaknesses**, **Resistances**, **Immunities**, **Strikes**, **Actions** and **Passives**.

- Identity is the creature's name. Knowing it also lets the planner use the creature's level and type.
- Actions are its activities and reactions; Passives are always-on abilities.
- Each fact can be known on its own, or a whole category at once.
- The GM can also write a free-text **Details** note and reveal it.

## Where it's stored

On the creature's **world actor**. Every token of that actor shares it, and it carries over to later fights. A duplicated or re-imported actor is a different creature and starts blank.

## Party and personal knowledge

A fact is known either by the **whole party** or by **particular characters**.

- A player sees the party's facts plus those of the characters they own.
- When Combater plans a character's turn, it uses the party's facts plus that character's own. It won't aim at a weakness only another character learned.
- Intel recorded before version 2.9.0 is party knowledge.

## How Intel is learned

| Source | What's learned | Who knows it |
|---|---|---|
| [[Recall Knowledge]] | What the GM ticks | The roller, unless the GM shares it |
| The GM's editor | Anything, at any time | Whoever the GM selects |
| **What the party sees** | During combat, an enemy's Strike is recorded when it attacks, and an action or reaction when it uses one in view. A Strike outside its own turn also reveals its Reactive Strike | The whole party |
| Exploit Vulnerability | Success: the highest weakness. Critical success: all weaknesses, resistances and immunities. Either one also reveals the Details note | The thaumaturge |

"What the party sees" is the world setting *Learn Intel from what the party sees*, on by default. Abilities posted only to the GM aren't learned.

## The GM's editor

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/intel-editor.png" alt="The GM's Intel editor" width="460"></p>

Open it by selecting a creature and clicking the **brain** tool in Token Controls (or **Alt+Shift+K**), from the brain button on the creature's combat tracker row, or from **Plan setup → Intel**. In PF2e HUD's tracker the GM's button is in the Ctrl row.

- Tick single facts, a whole category, or **Reveal all**. **Save intel** applies it and says what changed.
- **Reveal style:** **Exact DCs**, or **Bands** (Low / Mid / High against what's typical for the creature's level). The GM always sees exact numbers. The world setting *Default Intel reveal style* (from 2.9.4) chooses the style for every creature you haven't set one for; a creature whose editor you've saved keeps its own.
- Arrows mark the highest and lowest value in a category. **ⓘ** opens an ability's description.
- **Reset RK attempts** clears everyone's Recall Knowledge attempts against the creature.

### Known to

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/known-to-cards.png" alt="Known to cards" width="560"></p>

The cards at the top choose who learns what you tick.

- **Whole party**, or click one or more characters. Unselecting the last character goes back to the whole party.
- Facts the whole party knows are ticked and locked while characters are selected.
- Facts that other characters know are outlined in amber ("Known by Ezren"). Tick one to give it to the selection.
- **Give them everything any character knows** ticks all of those. With Whole party selected it reads **Share everything any character knows**.
- A number on a card is how many facts only that character knows.

Switching cards drops ticks you haven't saved.

### Who knows what

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/who-knows-what.png" alt="Who knows what" width="540"></p>

A table under the creature's name: characters across, known facts down. Each cell shows whether the whole party knows it, that character alone knows it, or it's a false fact they believe.

### False information

**+ False fact** on a category plants a wrong fact, such as a fake Reflex DC or weakness. The eye button reveals or hides it.

- A false fact is believed by the whole party, or only by the characters it was added for.
- Players see it as ordinary truth.
- **The player's planner believes it too** (from version 2.9.3). For the characters who believe it, Auto-fill treats a false weakness, resistance, immunity, save DC, Perception DC or trait as real, so a character told "weak to fire" gets fire suggested. A false fact replaces the real one of the same kind. In 2.9.2 and earlier, false facts were shown to players but ignored by the planner.
- The world setting *False information steers player Auto-fill* (on by default) turns this off, so false facts are shown but never planned around.
- A prepared false fact that is still hidden changes nothing.
- The GM's own planning always uses the real stats.

## What players see

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/intel-player.png" alt="A player's view of a creature" width="460"></p>

Players only see categories they know something about. They never see the editor or anything unrevealed.

Where to open it:

- **The brain button on a combat tracker row**, for creatures you know something about.
- **Plan setup → Intel** in the planner, or the **Intel** button in the minimal bar if you've turned it on.
- **Clicking a creature** as a step's target.
- **Known creatures:** the brain tool in Token Controls, or **Alt+Shift+K**.

### Known creatures

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/known-creatures.png" alt="The Known creatures journal" width="460"></p>

Everything your characters know about every creature, in or out of combat, with a search box. A creature whose identity isn't known is listed as "Unknown creature". The GM sees what anyone knows.
