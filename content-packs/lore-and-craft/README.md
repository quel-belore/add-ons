# Lore And Craft Core Pack

Content for the [`lore-and-craft`](../../character-sheets/lore-and-craft/) character sheet, providing the core rules and stackable conditions for **Lore And Craft**:

| File | Entries | What it holds |
| --- | --- | --- |
| `condition.json` | 3 | Stackable conditions used in combat (**Poison**, **Burn**, and **Madness**) |
| `rule.json` | 8 | Core system rules — attributes & meal bonuses, vitals & initiative, tier-10 substats, offensive/defensive rhythm, defense & parry, disciplines & spheres, inventory (IP & encumbrance), and equipped gear & options |

Conditions and rules are reference material: no character picks one directly on the sheet, so the sheet does not declare them. The pack declares both types itself in `_meta.json` (`content_types`), and Grimoire displays them in the system's **Compendium** tab once the pack is linked to the system.

> **Monsters** are not included in this initial release (`1.0.0`) and will be added in a future update.

## What it covers

* **Conditions (`condition.json`)**

  * **Poison (Poisoned)** — At the end of your turn, take 1 HP of damage for every 10 stacks (rounded down), then remove 10 stacks.
  * **Burn (Burning)** — Each time you perform an Action (excluding Free Actions), take 1 HP of damage for every 10 stacks (rounded down), then remove 10 stacks.
  * **Madness (Folie)** — At the start of your turn, roll `1d6`. If the result is less than or equal to your current Madness stacks, you skip your turn and lose stacks equal to the result rolled.

* **Rules (`rule.json`)**

  * **Attributes & Meal Bonuses** — Base + Meal totals for Strength, Agility, Intellect, Stamina, Spirit, and Charisma, plus Luck.
  * **Vitals & Initiative** — Derived maximums for Life (HP), Mana, Energy, and Initiative.
  * **Tier-10 Substats (Modifiers & Remainders)** — Color-coded substats (`Purple` EP, `White` PR, `Black` AP, `Yellow` Nego, `Blue` Mana, `Red` AD, `Green` Life, `Grey` PP, `Orange` LS, `Common` INI) with `floor(Total / 10)` modifiers and `Total % 10` remainders.
  * **Offensive & Defensive Rhythm** — `1d10` combat rhythm dice boosting offensive (`AD`, `AP`, `LS`) and defensive (`EP`, `PR`, `PP`) substats.
  * **Defense, Reduction & Parry** — Physical and elemental damage reduction from Armor/ER alone and while parrying with `PP`/`EP`.
  * **Disciplines & Spheres** — Concrete/Abstract/Social disciplines and the six spheres/skills.
  * **Inventory Points (IP) & Encumbrance** — Carried limits (`General IP + Charisma`, `10 × Stamina`) and Chest storage.
  * **Equipped Gear (Stuff) & Options** — The six active gear slots and four optional specialization tracks (`Weapon`, `Ether`, `Quantum`, `Art`).

## Licence

This project and the Lore And Craft character sheet are licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

To view a copy of this license, visit [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/).

### Summary

- **Share & Adapt:** You are free to copy, redistribute, remix, transform, and build upon the material for any purpose, even commercially.
- **Attribution:** You must give appropriate credit to **Lore And Craft**, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.

### Suggested Credit

> Based on **Lore And Craft** (custom character sheet for Grimoire), licensed under CC BY 4.0.