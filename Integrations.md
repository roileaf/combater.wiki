# Integrations

All of these are optional. Combater detects each module and does nothing when it's missing.

| Module | What changes |
|---|---|
| **PF2e HUD** | The Intel brain button appears in its combat tracker (players in the main row; the GM's editor in the Ctrl row). With *Show actions in the combat tracker*, action and reaction glyphs appear there too. A Recall Knowledge rolled from PF2e HUD runs through Combater's GM flow |
| **PF2e Hazarder** | On a character's turn, a "Disable <hazard>" step per tracked hazard part, using the option they're best at. It rolls through Hazarder, which applies the result. Hands-on disables need the character next to the hazard; others work within 30 ft |
| **PF2e Commanderer** | A commander's tactics are planned from its real state: prepared tactics only, the banner aura when needed, and valued by what the squadmates who can answer would do |
| **PF2e Summons Assistant** | Supported summon spells get **Choose summon**: pick the creature and placement before casting |
| **Bestiary Tracking** | Auto-fill also uses the party's shared knowledge: revealed traits, saves, Perception, weaknesses/resistances/immunities and known Reactive Strike |
| **PF2e Exploit Vulnerability** | Its roll decides the outcome, and Combater records what the thaumaturge learns as Intel |
| **PF2e Reaction Checker**, **Sundry** | Reactions they record count in Combater, and Combater updates them when it spends or restores one |
| **PF2e Guarder** | For guardians, Combater shows and spends Guarder's reaction pool |
| **Animater** | A plan step with finishers gets a "Finisher animation" choice |
| **PF2e Avoid Notice** | If it already handles Defend or Rage at combat start, Combater leaves that to it |
| **PF2e Visioner** | Detection state is read for targeting, so a hidden target is discounted |

## Exploit Vulnerability without a module

The Exploit Vulnerability check also feeds Intel when rolled from the character sheet. The GM picks the outcome against the standard DC for the creature's level.

## For module authors

Combater exposes `game.modules.get("pf2e-combater").api`. It currently holds `runLiveEngineMatrix()`, a read-only integration check for the console.
