# Intel and Recall Knowledge

Intel is what the party knows about a creature. Player suggestions use it and nothing else, so what you reveal decides how well Auto-fill can plan against an enemy.

Intel is saved on the creature's **world actor**. Every token of that actor shares it, and it carries over to later fights. A duplicated or re-imported actor is a different creature and starts blank.

## Recall Knowledge

1. A player picks **Recall Knowledge** and chooses what they're trying to recall.
2. They roll one secret d20.
3. The GM sees the degrees of success across every applicable skill and Lore DC and chooses the outcome.
4. On a success, the GM's Intel window opens to tick the facts learned.

Combater counts attempts and blocks further attempts on that creature after a failure. **Reset RK attempts** clears that for a creature. Dubious Knowledge is flagged for the GM to handle by hand.

## The GM's Intel window

<p align="center"><img src="https://raw.githubusercontent.com/roileaf/pf2e-combater/main/media/readme/intel.png" width="420"></p>

- One row per category: identity, traits, saves, Perception, senses, skills, languages, weaknesses, resistances, immunities, Strikes, actions, passives.
- Tick single facts, a whole category, or **Reveal all**.
- **Exact DCs** or **Bands** (Low / Mid / High) per creature.
- The highest and lowest value in a category are marked, and **ⓘ** opens an ability's description.
- A banner shows what the player asked, the outcome and the attempt number.
- **Details:** a free-text note you can write and reveal.

### Who learns it

At the top, **Known to** has a card for **Whole party** and one for each party character.

- A Recall Knowledge result opens on the **roller**. Only that player sees what you tick.
- Click more characters to tell several at once, or **Whole party** to share with everyone.
- Facts the whole party knows are ticked and locked while a character is selected.
- Facts other characters know are outlined in amber ("Known by Ezren"). Tick one to give it to the selection, or click **Give them everything any character knows**.
- A number on a card is how many facts only that character knows.

**Who knows what** is a table under the creature's name: characters across, known facts down, marked as known by the whole party, by that character only, or as a false fact they believe.

Intel recorded before version 2.9.0 is party-wide.

### False information

**+ False fact** on a category plants a wrong fact (a fake Reflex DC, trait or weakness). You can prepare it hidden and reveal it later.

- On a **critical failure**, the false fact is believed by the roller alone.
- Players see it as ordinary truth.
- Auto-fill, best target and scoring only ever use real facts.

## What players see

- The party's Intel plus what their own characters learned.
- **Where:** the panel's **Intel** option, the brain button on a combat tracker row, an NPC target on a plan step, or the Intel button in the minimal bar.
- **Known creatures:** the brain button in the Token Controls toolbar, or **Alt+Shift+K**, opens everything your characters know about every creature, in or out of combat, with search. A creature whose identity isn't known is listed as "Unknown creature".
- Players never see the GM's editor or unrevealed facts.

For the GM, the same brain button opens the selected creature's Intel editor, or the full Known creatures list with nothing selected.

## Other ways Intel is learned

- **What the party sees** (*Learn Intel from what the party sees*, on by default): when an enemy uses a Strike, reaction or ability in plain view, it's recorded. A Strike outside its turn marks its Reactive Strike as known.
- **Exploit Vulnerability:** a success reveals the creature's highest weakness to the thaumaturge; a critical success reveals all weaknesses, resistances and immunities. Works from the sheet, PF2e HUD or PF2e Exploit Vulnerability.
- **PF2e HUD's Recall Knowledge** runs through the same GM flow.
- **Bestiary Tracking:** revealed traits, saves, Perception, weaknesses and resistances are used too. Combater's own Intel wins where they overlap.

## Planning

When Combater plans a character's turn, it uses only what **that character** knows: the party's Intel plus their own. It won't aim for a weakness that only another character learned.
