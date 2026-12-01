# Recall Knowledge

> D&D 5e uses **Study** instead: see [D&D 5e](D%26D-5e#intel-and-study).

Recall Knowledge runs through the GM, who decides the outcome and what is learned. It needs socketlib and a connected GM.

## For the player

1. Add **Recall Knowledge** to your plan and run it, with the creature as its target.
2. Choose what you're trying to recall:

   | Question | Can reveal |
   |---|---|
   | Notable traits | Traits |
   | Defenses and saves | Saves, Perception |
   | Weaknesses | Weaknesses |
   | Resistances and immunities | Resistances, Immunities |
   | Abilities and attacks | Strikes, Actions, Passives |
   | Senses, skills and languages | Senses, Skills, Languages |

   Questions you already know the answer to are marked "Already known".
3. One secret d20 is rolled and sent to the GM. You see "Roll sent. Waiting for the GM…".
4. The GM tells you what you learn. It then appears in that creature's Intel for you.

After a failed check you can't try again on that creature ("A failed Recall Knowledge check prevents further attempts against this creature").

## For the GM

1. The **Recall Knowledge Outcome** dialog shows the one d20 applied to every skill that could apply: Arcana, Crafting, Medicine, Nature, Occultism, Religion, Society and all the character's Lores (Computers in Starfinder).
2. It shows the creature's DC, plus the easier DCs for a broad and a specific Lore, and suggests an outcome. You decide which check applies and click **Critical Success**, **Success**, **Failure** or **Critical Failure**.
3. What happens next:

   | Outcome | Result |
   |---|---|
   | Success or Critical Success | The Intel editor opens with the asked categories tagged **Asked**, identity pre-ticked, and the roller selected under **Known to**. Tick what they learn and save |
   | Failure | The attempt is recorded and the roller is blocked from trying again |
   | Critical Failure | The roller is blocked, and the editor opens with a false fact ready in the asked category, believed only by the roller. If you'd prepared a hidden false fact there, it's used |

The DC rises with each attempt a character makes against the same creature.

To tell the whole party instead of only the roller, click **Whole party** under **Known to** before saving. See [[Intel Tracker]].

**Dubious Knowledge:** on a failure by a character with that feat, you're reminded to give one true and one false answer yourself. Intel is left unchanged so it can't reveal which is which.

**Reset RK attempts** in the editor clears every character's attempts and blocks for that creature.

## Other ways to roll it

- **PF2e HUD's Recall Knowledge** goes through the same flow: the player is asked the question after the roll.
- **Ready:** Recall Knowledge can be a readied skill action.
- **Exploit Vulnerability** records Intel on its own. See [[Intel Tracker]].

## Undo

Reverting a Recall Knowledge step doesn't remove what was revealed. Untick it in the editor.
