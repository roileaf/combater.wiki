# D&D 5e

From 3.0.0, Combater runs on the **D&D 5e** system (dnd5e 5.0 or later; tested with 6.1). It's the same module, and the other pages in this wiki apply. This page covers what's different.

In a 5e world the module calls itself **Combater**: the panel, keybinding, settings and notices. The package keeps its "PF2e Combater" name in Foundry's module list.

## The turn

The tracker follows the 5e economy: **one action, one bonus action, one reaction and movement in feet**. The pips read **A** and **B**, the reaction glyph **R**, and a chip shows the feet left ("25 / 30 ft"). Dash adds your speed again.

It counts:

- usage cards posted from the sheet or by Combater (an action, a bonus action or a reaction, by the activity's activation);
- steps Combater runs;
- token movement on the canvas.

Two attacks clicked on the sheet by a character with Extra Attack cost one action, and so do a Multiattack card and the attacks it lists.

Off-turn, a reaction card spends the reaction, and so does an action used outside the creature's own turn. That's an opportunity attack, or the action it readied. **Ready** costs one action.

## What the planner reads

Options come from each item's **activities**: weapons, spells, features, and magic consumables (potions, scrolls, wands). A rope's "use" or a waterskin isn't a combat option.

- **Spells:** need to be prepared (or always prepared, at will, innate or pact) and have a slot. Spent uses and recharges show as unavailable.
- **Odds:** attacks are priced by chance to hit against AC, saves by the chance the target fails, and both by average damage or healing.
- **Areas:** cones, lines, spheres and cubes are aimed with the same search as PF2e and count the enemies and allies they catch, for example "Catches 3 enemies, about 24 damage in all. Also catches an ally." Cones use the 5e width: as wide at the end as they are long (about 53°). See [Area spells](#area-spells) for how they run.
- **Extra Attack** (and Extra Attack (2)/(3)) makes every attack of the Attack action.
- **Multiattack** is read from the monster's text, for example "one with its bite and two with its claws", and becomes one step that makes each attack. When the text offers alternatives ("Or it makes two ranged attacks"), only the first option is used.
- **Recharge** abilities are preferred while charged; dnd5e rolls the recharge at the start of the creature's turn.

## Auto-fill

Auto-fill plans **the action and free movement**, then adds **the bonus action** when one is worth it (Healing Word on a hurt ally, Rage, Cunning Action). Moving costs no action, so "Move, then attack" is a normal plan.

- **Opportunity attacks:** a Move that leaves an enemy's reach says who gets the attack, and the plan pays that enemy's expected damage. Enemies that can't react don't count. A bonus-action Disengage (Cunning Action, Nimble Escape) is slotted in front of the move when it's worth more than the bonus action it replaces.
- **Running steps** goes through the system's own activity use, so slots, uses, templates and cards behave as from the sheet, and midi-qol works if you use it. Spells use the lowest slot that works; **Shift**-click to open the cast dialog and upcast. **Undo** restores the slots, uses, ammunition and legendary points a step spent, and deletes its cards.

## Area spells

From 3.0.1, a planned area spell (Fireball, Burning Hands, Lightning Bolt, a breath weapon) runs like this:

1. The template is placed **where the plan aimed it**: the spot shown in the plan preview. It's a normal dnd5e template, named after the spell and tagged as the system's own.
2. **Every creature inside it is targeted**, so the damage and save cards list all of them.
3. The spell is cast through dnd5e, which **doesn't ask you to place a second template**.

An aura that moves with its caster (Spirit Guardians) is attached to the caster's token.

**Undo** removes the template along with the cards and gives the slot back. The template otherwise stays until you delete it, as dnd5e's own do.

To aim it somewhere else, change the area in the plan before running the step. A spell cast from the sheet, or a step with no planned area (no scene), places its template the usual dnd5e way.

## Reactions

Reactions are never part of the turn plan. Instead a card under the plan suggests what to hold.

- **Hold your reaction** names the best reaction for the round and why, for example "Shield: +5 AC when an attack hits (Orc can reach you)".
- **Reaction now** appears when its trigger lands in chat this turn: an attack on you, damage you take, or a spell an enemy within 60 feet casts. Shield shows "Turns Orc's hit (15 vs AC 11) into a miss" only when the total falls inside its +5. A miss, a critical hit, or a total that beats it anyway ranks it low.

The **+** on the card adds the reaction to uncounted actions, already aimed at its target; run it from there with ▶.

Reactions it understands: AC reactions (Shield, Parry, Defensive Duelist), Uncanny Dodge, damage reactions such as Hellish Rebuke (aimed at whoever damaged you), Counterspell and Absorb Elements. Every creature also gets an **Opportunity Attack** with its best equipped melee weapon.

## Legendary actions

Legendary actions are in their own **Legendary** tab, and the tracker shows the points left ("Legendary 3/3").

- **At the end of each turn** the GM gets a notice for every legendary creature with points left, naming its best option: "Adult Red Dragon (3/3 legendary): Tail Attack. 95% to hit Zanna, about 17 damage." The creature whose turn just ended is left out, and so is combat start.
- **On the creature's panel**, while another creature acts, a "Legendary action" card shows the same suggestion. Its **+** adds it to uncounted actions, aimed at the suggested target.
- A feature that only makes an attack (Tail Attack) posts the feature, spending the points, then rolls that weapon's attack. A 2-point action needs 2 points left.

## Tactics

The **Auto** role and temperament (see [[How Auto-fill Decides]]) are read from the 5e sheet:

- **Characters:** by class, best equipped weapon, and what their spells do. A barbarian is a Melee Striker, a ranger a Ranged Striker, a wizard Spell Damage, a cleric a Healer, a bard a Buffer.
- **Monsters:** by CR against the party's levels, their attacks and a few signature traits.
  - Legendary actions make a **Boss**, and creatures far below the party are **Minions**.
  - Nimble Escape makes an **Opportunist**, Aggressive or Rage a **Berserker**, and Parry a **Defender**.
  - A badly hurt creature turns **Cautious** or **Coward**.

Features whose value is about timing:

- **Rage** is the bonus action when a fight is on, never twice. A Rage card from earlier in the encounter counts as active even if its effect wasn't applied.
- **Hunter's Mark** and **Hex** are cast once, before the attacks they boost.
- **Bardic Inspiration** goes to an ally within 60 feet.

## Flanking (optional rule)

The world setting **D&D 5e: Flanking** is **Off** by default. **Advantage** follows the DMG; **+2 to hit** is the common variant.

With it on:

- melee attacks against an enemy that an ally flanks from the opposite side are priced with the edge, and the reason says so ("Flanking Orc with Krusk: advantage.");
- **Move to flank** steps offer the square opposite the ally, so Auto-fill can plan "Move to flank Orc, then Longsword";
- the **roll itself** gets advantage (or +2), whether it comes from Combater, the sheet or the chat card.

Incapacitated allies don't flank.

## Intel and Study

The [[Intel Tracker]] works on 5e, read from the dnd5e sheet. The same thirteen categories hold 5e facts:

| Category | On 5e |
|---|---|
| Identity | The creature's name (and, for planning, its CR) |
| Type & Size | Creature type, subtype, size |
| AC & Saves | AC and the six saving throws |
| Passive Perception | Passive Perception |
| Senses, Skills, Languages | As on the sheet |
| Vulnerabilities, Resistances, Immunities | Damage types; immunities include conditions |
| Attacks | Weapon and natural attacks |
| Actions, Traits | Features with an activation; passive features |

**Player plans use only what the party knows.** An unknown AC or save is assumed typical for the creature's challenge: its CR once identified, otherwise the party's level. Known vulnerabilities double a step's expected damage, resistances halve it and immunities zero it, and the reason says so. The GM's plans read the sheet.

**Study** (2024 rules) is the 5e version of [[Recall Knowledge]]. It's an action that rolls the knowledge skill for the creature's type against **DC 10 + CR** and posts how it went. Then the GM ticks what was learned in the Intel window. The skills are Arcana for aberrations, constructs, elementals and fey; Nature for beasts, dragons, monstrosities, oozes and plants; History for giants and humanoids; Religion for celestials, fiends and undead. Auto-fill suggests it when a creature is mostly unknown and the character is good at the skill. Undo removes the roll and the card.

The Intel window drops the PF2e-only parts on 5e: the Bands reveal style and Recall Knowledge attempt resets.

## Not on 5e (yet)

- PF2e-specific integrations (PF2e HUD, Hazarder, Commanderer, Guarder and the rest) do nothing on 5e.
- Class features beyond those above (Action Surge, Wild Shape, Divine Smite, Channel Divinity) are scored like any other activity.
- Study doesn't reveal facts by itself; the GM decides.
- Japanese translations of the 5e text.

Found a 5e problem? [Open an issue](https://github.com/roileaf/pf2e-combater/issues) and mention the system version.
