# Turn Controls

**End turn**, **Delay** and **Ready** sit in the panel header and in the minimal bar. *Show turn navigation* (your own setting) shows or hides them along with the upcoming-turns strip.

Players need **socketlib** and a **connected GM** for all three. Without a GM they show "An active GM is required for turn controls."

## End turn

Advances combat through Foundry's normal turn handling. Owners end their own turn; the GM can end anyone's. The **▾** beside it opens Delay and Ready, and each says why when it isn't available.

## Upcoming turns

A strip shows who acts next and after that. Click a creature to pan to its token.

## Delay

- **Click Delay** to leave initiative with no set return.
- **Shift-click** to choose a creature to return after. Creatures that already acted are tagged **next round**.
- Delay is only available at the start of your turn, before you spend an action. Fleeing and Confused prevent it.

While you wait, the panel shows **Delaying**, and Delay becomes **Jump in**, which puts your turn right after the current creature's. Your plan and remaining actions are kept.

The GM gets a **"{name} · Jump in"** button for every other waiting creature.

## Ready

**Ready** costs 2 actions, prepares one action and ends your turn. Fleeing and Confused prevent it.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/roileaf/pf2e-combater/images/ready-dialog.png" alt="The Ready dialog" width="420"></p>

Pick what to ready from cards:

- **A Strike**, each showing its attack bonus. A readied Strike keeps the multiple attack penalty you had: choose 1st, 2nd or 3rd attack, shown with your real bonus.
- **Stride** or **Step**. You pick the destination on the canvas now.
- **Raise a Shield** (with a held shield) or **Interact**.
- **A skill action**, with a search box: Trip, Grapple, Shove, Disarm, Reposition, Demoralize, Feint, Create a Diversion, Tumble Through, Recall Knowledge, Seek, Sense Motive, Hide, Sneak, Take Cover, Command an Animal, Steal, Palm an Object, Force Open, Escape. Disarm and Feint need training.
- **Another action…** that you type in.

Readying posts a chat card (whispered to the GM for GM creatures). Declare the trigger at the table.

Until your next turn:

- The token shows a **dashed amber ring and bullseye**.
- The panel shows **Readied · {action}** with **Use** and **Discard**. For a readied move, **⌖** changes the destination, and hovering the banner previews the route.
- **Use** rolls the Strike at its stored penalty, rolls the skill action, or moves the token, and **spends your reaction**.
- **Discard** drops it and spends nothing.

**Prepare to Aid** uses the same slot. Its button reads **Aid**.

## Special turns

- **Dying:** the turn is the recovery check, rolled through PF2e.
- **Sickened:** Retch. The GM sets the DC, the player rolls, the GM rules.
- **Persistent damage:** Assisted Recovery rolls a real PF2e flat check (DC 15, or 10 for especially fitting help).
