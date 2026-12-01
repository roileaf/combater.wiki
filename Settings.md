# Settings

Open **Configure Settings → PF2e Combater** (called **Combater** in a D&D 5e world). *World* settings are set by the GM for everyone. *User* settings are your own, saved per browser.

## Components

World settings, from 2.10.0. Each switches one of Combater's three parts off for everyone, the GM included. Changes apply at once.

| Setting | Default | Off means |
|---|---|---|
| Component: Action tracker | On | No action or reaction glyphs, End turn / Delay / Ready, upcoming turns, combat tracker glyphs, or readied and reaction markers on tokens. The planner still knows how many actions are left |
| Component: Turn planner and executioner | On | Everyone gets the tracker bar only. With the tracker off too, the Combater window and its toolbar button are gone |
| Component: Intel tracker | On | No brain buttons, Known creatures, Recall Knowledge or Exploit Vulnerability flows, and nothing is learned from what the party sees. Recall Knowledge is rolled from the sheet, and players plan with no knowledge of enemy stats. Stored Intel is kept |

## Panel

| Setting | Scope | Default | What it does |
|---|---|---|---|
| Combater mode | User | Default | **Tracker only** shows the action tracker, End turn and Delay/Ready in a small bar. **Full planner** is the complete window. **Default** uses the GM's choice |
| Default Combater mode for players | World | Full planner | What players get unless they choose a mode themselves |
| Minimal mode by default | User | Off | Open as the small floating bar before any saved panel state exists |
| Customize minimal bar | User | All parts except Intel | Which parts the minimal bar shows |
| Auto-open on turn start | User | On | Open the panel when a combatant's turn starts |
| GM: auto-open only on NPC turns | User | Off | For the GM: open on NPC turns, close on player-owned creatures' turns |
| Remember panel position | User | On | Save the panel's position |
| Show turn navigation | User | On | Show upcoming turns, End turn, Delay and Ready |
| Run browser picks on your turn | User | On | An action picked from the browser runs at once when it's next and needs nothing more |
| Show spent-reaction badge on tokens | User | On | Draw the orange badge on a token whose reaction is spent |
| Show actions in the combat tracker | User | Off | Show action and reaction glyphs in Foundry's and PF2e HUD's combat tracker. Players see them for creatures they own |
| Show GM debug tab | User | Off | Adds scoring inputs, rejected actions and detected actions to the action browser, for the GM |

## Auto-fill

| Setting | Scope | Default | What it does |
|---|---|---|---|
| Auto-fill at turn start | User | Off | Run Auto-fill automatically when a turn starts that is yours to plan |
| Auto-fill for players | World | Always | **Always**, **Last two actions only** or **Last action only** |
| Hide Auto-fill from players | World | Off | Remove Auto-fill for players |
| Enable spell recommendations | World | On | Include curated spells in full-turn plans |
| Hide untrained skill actions | World | On | Hide skill actions the combatant isn't trained in |
| Show unknown custom actions in alternatives | World | Off | Show actor actions Combater detects but can't score |
| Show PF2e check previews to players | World | Off | Let players see success chances and use them in ranking. GMs always have them |

## Table rules

| Setting | Scope | Default | What it does |
|---|---|---|---|
| Disable PF2e Combater for players | World | Off | Remove the panel, toolbar tools, keybindings and tracker Intel buttons for players |
| Default Intel reveal style | World | Exact DCs | **Exact DCs** or **Bands (Low / Mid / High)** for creatures you haven't set a style for (from 2.9.4) |
| False information steers player Auto-fill | World | On | On: a false fact a character believes is treated as true by that player's plans. Off: players still see it, but plans use real facts only (from 2.9.3) |
| Learn Intel from what the party sees | World | On | Record an enemy's Strikes, reactions and abilities used in plain view |
| Reactions before a creature's first turn | World | On | Off: a creature gets its reaction only when its first turn starts |
| Large creature flanking rule | World | PF2e default | How flanking lines are traced for large creatures. Works without the panel. Hidden in D&D 5e worlds |
| D&D 5e: Flanking | World | Off | D&D 5e only. The optional flanking rule: **Off**, **Advantage** or **+2 to hit**. Prices melee attacks, plans moves into flanking squares and applies to the roll. See [[D&D 5e]] (from 3.0.0) |
| Raise PC shields when Defending | World | Off | At combat start, raise a held shield for PCs using Defend. Works without the panel |
| Enrage barbarians at combat start | World | Off | At combat start, apply Rage for PCs with Quick-Tempered. Works without the panel |

## Keybindings

Change these in **Configure Controls**.

| Action | Default |
|---|---|
| Toggle PF2e Combater | Alt+Shift+C |
| Open Known creatures | Alt+Shift+K |

## Stored per character or creature

These aren't in the settings menu:

- **Tactic** is saved on the token or the actor.
- **Intel** is saved on the creature's world actor.
- **Hidden actions** are saved on the actor.
- **Learned preferences** are saved with your Foundry user, per character.
- **Favorites** and **resource use** (Conserve/Normal/Burst) are saved in your browser.

See also: [[Minimal Bar and Tracker Only Mode]] for the bar's parts, and [[GM Guide]] for which settings limit players.
