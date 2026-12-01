# Installation and Requirements

## Requirements

- **Foundry VTT v14**
- **Pathfinder 2e**, **Starfinder 2e** or **D&D 5e** (dnd5e 5.0 or later) system. See [[D&D 5e]] for what differs there
- **socketlib** module, enabled in the world. Players' turn controls (End turn, Delay, Ready), shared plans and Recall Knowledge go through it, and need a GM connected.

## Install

1. In Foundry, open **Add-on Modules → Install Module**.
2. Search for **PF2e Combater**, or paste the manifest URL:
   ```
   https://github.com/roileaf/pf2e-combater/releases/latest/download/module.json
   ```
3. Enable **PF2e Combater** and **socketlib** in your world.

## Updating

Update from Foundry's module list as usual. Each release lists its changes on the [releases page](https://github.com/roileaf/pf2e-combater/releases).

After an update, everyone at the table should reload Foundry so their browser picks up the new version.

## Optional modules

Combater works on its own. With these modules active it does more; see [[Integrations]] for details. They're PF2e modules: none of them does anything in a D&D 5e world.

| Module | What Combater does with it |
|---|---|
| PF2e HUD | Intel button and action glyphs in its combat tracker; its Recall Knowledge feeds Combater's Intel |
| PF2e Hazarder | "Disable hazard" steps for tracked hazards |
| PF2e Commanderer | Plans and issues a commander's tactics |
| PF2e Summons Assistant | Choose the creature and placement before casting a summon |
| PF2e Reaction Checker, Sundry | Shared "reaction used" state |
| PF2e Exploit Vulnerability | Its result is recorded as Intel |
| Animater | Pick a finisher animation for a step |
| PF2e Avoid Notice | Combater leaves Defend and Rage at combat start to it |
| PF2e Guarder | Uses its reaction pool for guardians |
| PF2e Visioner | Detection and cover are used for targeting |

## Languages

English and Japanese.
