# Integrations

All optional. Combater detects each module and does nothing when it's missing.

| Module | What changes |
|---|---|
| **PF2e HUD** | Intel brain buttons in its combat tracker (the GM's is in the Ctrl row). Action and reaction glyphs there too, with *Show actions in the combat tracker*. A Recall Knowledge rolled from PF2e HUD goes through Combater's GM flow |
| **PF2e Hazarder** | On a character's turn, a "Disable {hazard}" step for each tracked hazard part, using the option they're best at. It rolls through Hazarder, which applies the result. Hands-on disables need the character next to the hazard; others work within 30 feet |
| **PF2e Commanderer** | A commander's tactics are planned from its prepared tactics, squad and banner aura, and issued through it |
| **PF2e Summons Assistant** | Summon spells get **Choose summon**: pick the creature and its square before casting |
| **PF2e Exploit Vulnerability** | Its roll decides the outcome with no extra dialog, and Combater records what the thaumaturge learns |
| **PF2e Reaction Checker**, **Sundry** | Their "reaction used" state is read and updated, so reactions aren't counted twice. Sundry counts when its reaction tracking is on |
| **PF2e Guarder** | For guardians, its pool of reactions replaces Combater's single reaction |
| **Animater** | A step with finishers gets a finisher animation choice |
| **PF2e Avoid Notice** | If it raises shields or starts Rage at combat start, Combater doesn't |
| **PF2e Visioner** | Detection and cover are read for targeting, Seek and retreat. Hidden targets are worth less; undetected ones aren't targeted |
| **PF2e Sustain Reminder** | If it handles a sustained spell, Combater doesn't add its own reminder effect |
| **PF2e Workbench** | Its Battle Medicine macro is used when present |

## Bestiary Tracking

You don't need it: Combater's own [[Intel Tracker]] records what the party knows. If Bestiary Tracking is already active in your world, Combater also reads its revealed entries, and Combater's own Intel wins where they overlap.

## Without any module

- **Exploit Vulnerability** rolled from the character sheet also feeds Intel. The GM picks the outcome against the standard DC for the creature's level.

## For module authors

- `game.modules.get("pf2e-combater").api` holds `runLiveEngineMatrix()`, a read-only integration check for the console.
- Combater fires hooks when its own settings change (for example `pf2e-combater.playerAccessChanged` and `pf2e-combater.panelModeChanged`). It has no hooks for plan or Intel events.
- Intel is stored in flags on the creature's world actor under `pf2e-combater`.
