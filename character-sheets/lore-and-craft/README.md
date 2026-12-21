# Lore And Craft

A custom character sheet for **Lore And Craft** designed for Grimoire, featuring a desktop HTML/CSS layout (`lore-and-craft.html` and `lore-and-craft.css`) organized around two tabs:

* **Character**: Identity (name, color amplification, major, roles), level and **Floritz** currency, live vitals (**Life**, **Mana**, **Energy**, **Dodge**, **Initiative**), **Offensive & Defensive Rhythm**, **Attributes** with meal bonuses, **Defense & Encumbrance**, color-coded **Personality & Substats**, **Options**, **Disciplines**, and **Spheres / Skills**.
* **Gear & Inventory**: **Inventory** list with **IP** and **Encumbrance** tracking, **Useful Passives List**, **Chest** (unavailable during adventure), **Stuff / Equipped Gear** slots, and **Notes**.

## What it covers

* **Major & Minor Attributes** with separate **Base** and **Meal** bonus inputs that sum into a live **Total** (`Strength`, `Agility`, `Intellect`, `Stamina`, `Spirit`, `Charisma`), plus `Luck` for critical chance and critical strength.
* **Derived Vitals & Capacities**, all calculated automatically:
  * **Max Life (HP)**: `10 + 5 × Stamina + Life (Passive + Gear)`
  * **Max Mana**: `5 + 5 × Intellect + Mana (Passive + Gear)`
  * **Max Energy**: `Agility`
  * **Initiative**: `2 × Agility + INI (Passive + Gear)`
  * **Max Encumbrance**: `10 × Stamina`
  * **Total Inventory Points (IP)**: `General IP + Charisma`
* **Tier-10 Substats & Modifiers** grouped by color (`Purple` EP, `White` PR, `Black` AP, `Yellow` Negotiation, `Blue` Mana, `Red` AD, `Green` Life, `Grey` PP, `Orange` LS, `Common` INI). Every substat adds passive and gear bonuses, calculates its tier-10 modifier (`floor(total / 10)`), and tracks the remainder (`total % 10`) for **AD** and **AP**.
* **Battle Rhythm**: Start-of-combat `1d10` inputs for **Offensive Rhythm** (boosts `AD`, `AP`, and `LS`) and **Defensive Rhythm** (boosts `EP`, `PR`, and `PP`).
* **Defense & Parry Reduction**: Calculates base physical/elemental damage reduction from **Armor** and **Elemental Resistance** (`floor(total / 10)`), plus combined reduction when parrying with **PP** or **EP**.
* **Color Amplification**: Tracks the colors chosen by the player when leveling up.
* **Disciplines, Spheres & Options**: Dedicated fields for Concrete/Abstract/Social disciplines, the six spheres/skills, and optional tracks (`Weapon`, `Ether`, `Quantum`, `Art`).
* **Gear, Inventory & Storage**: Equipped slots (`Hat`, `Cloth`, `Magical Jewel`, `Hand 1`, `Hand 2`, `Other`), a dynamic inventory table (`Name`, `IP`, `Qty`, `Effect`), a list of useful passives, and a separate chest for items left behind during adventure.

## Files

* `lore-and-craft.json` — Field definitions, formulas (`computed`), and sheet metadata.
* `lore-and-craft.html` — Desktop two-tab character sheet layout.
* `lore-and-craft.css` — Theme-compatible styling using Grimoire's CSS tokens.

## Licence

This project and the **Lore And Craft** character sheet are released under a permissive attribution licence (**Lore And Craft Permissive Licence**).

## Licence

This project and the Lore And Craft character sheet are licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

To view a copy of this license, visit [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/).

### Summary

- **Share & Adapt:** You are free to copy, redistribute, remix, transform, and build upon the material for any purpose, even commercially.
- **Attribution:** You must give appropriate credit to **Lore And Craft**, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.

### Suggested Credit

> Based on **Lore And Craft** (custom character sheet for Grimoire), licensed under CC BY 4.0.
