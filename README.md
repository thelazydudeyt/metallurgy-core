# Metallurgy Core (`metallurgy_core`)

A lightweight, pure-vanilla **Minecraft Java Edition 26.3** (Data Pack Format `121.0`) dependency library that adds two component-driven custom workstations—the **Alloy Machine** and **Advanced Crafter**—along with a custom ore overlay framework.

Built to be 100% compatible with **Crop & Kettle**, **Smithed Crafter**, and the **Common Trait Convention (CTC)**.

---

## Features

* **Alloy Machine:** 2-input smelting/blending workstation (`Slot 3` + `Slot 5` → `Slot 4`) with locked UI border panes.
* **Advanced Crafter:** Full 3×3 shaped crafting grid (`Slots 0–8`) for custom alloy armor, tools, and weapons.
* **Redstone Quick-Eject:** Powering either machine with a lever, button, or redstone pulse safely ejects active ingredients and outputs above the block (`~ ~1.1 ~`) without dropping UI panes.
* **Stone + `item_display` Custom Ores:** Solid `minecraft:stone` base blocks paired with `1.002f` scaled `item_display` entities so textures, mining speeds, and custom drops stay synced without neighbor-update resets.
* **Addon Event Hooks:** Function tags (`#metallurgy_core:event/...`) and helper functions so external datapacks can add alloys, tools, armor, and custom ores without modifying core files.

---

## Repository Structure

```text
metallurgy-core/
├── .github/
│   └── workflows/
│       └── release.yml
├── datapack/
│   ├── pack.mcmeta
│   └── data/
│       ├── minecraft/
│       │   └── tags/
│       │       └── function/
│       │           ├── load.json
│       │           └── tick.json
│       └── metallurgy_core/
│           ├── tags/
│           │   └── function/
│           │       └── event/
│           │           ├── alloy_recipes.json
│           │           ├── crafter_recipes.json
│           │           └── ore_break.json
│           └── function/
│               ├── load.mcfunction
│               ├── tick.mcfunction
│               ├── give_items.mcfunction
│               ├── api/
│               │   ├── consume_alloy_inputs.mcfunction
│               │   └── consume_crafter_all.mcfunction
│               └── machines/
│                   ├── place_check.mcfunction
│                   ├── spawn_alloy_machine.mcfunction
│                   ├── spawn_advanced_crafter.mcfunction
│                   ├── alloy_tick.mcfunction
│                   ├── alloy_eject.mcfunction
│                   ├── crafter_tick.mcfunction
│                   ├── crafter_eject.mcfunction
│                   └── break_check.mcfunction
└── resourcepack/
    ├── pack.mcmeta
    └── assets/
        └── metallurgy_core/
            └── items/
```

---

## Addon Developer API

### 1. Check Dependency Version
On load, verify that `metallurgy_core` is installed (`100` = `v1.0.0`):
```mcfunction
execute unless score #version metallurgy_core.data matches 100.. run tellraw @a {"text":"[Addon] Missing Metallurgy Core v1.0+!","color":"red"}
```

### 2. Event Function Tags
Append your addon's functions to any of these tags inside `data/metallurgy_core/tags/function/event/`:

| Function Tag | Execution Context | Purpose |
| :--- | :--- | :--- |
| `#metallurgy_core:event/alloy_recipes` | `as` Alloy Machine `item_display`, `at ~ ~ ~` | Check `container.3` + `container.5` and output to `container.4` |
| `#metallurgy_core:event/crafter_recipes` | `as` Advanced Crafter `item_display`, `at ~ ~ ~` | Check `container.0`–`8` and spawn gear above the block |
| `#metallurgy_core:event/ore_break` | `as` Custom Ore `item_display`, `at ~ ~ ~` | Spawn custom loot tables when matching your ore tag |

### 3. Public Helper Functions
* `function metallurgy_core:api/consume_alloy_inputs` — Subtracts `1` item from `container.3` and `container.5` and plays the forge sound.
* `function metallurgy_core:api/consume_crafter_all` — Subtracts `1` item from all occupied slots (`0–8`) and plays the smithing sound.

---

## Compatibility & Coding Conventions (AI / Contributor Guide)

When adding or modifying files in this repository:
1. **Target Version:** Minecraft Java Edition **26.3** (`pack_format` / `min_format` / `max_format`: `121` for datapacks, `97.1` for resource packs). Use modern item components (`minecraft:item_model`, `minecraft:custom_data`, `minecraft:item_name`).
2. **Item Tagging:** Every custom item must include `smithed:{ignore:{crafting:1b,functionality:1b}}` inside `minecraft:custom_data` to prevent vanilla recipe leaks and Crop & Kettle container conflicts, plus `ctc:{id:"...",from:"...",traits:{...}}` for cross-pack metal compatibility.
3. **Entity Protection:** Tag all workstation and ore `item_display` entities with `global.ignore` and `global.ignore.kill` alongside namespaced tags (`metallurgy_core.*`).
4. **Performance:** Never scan world blocks globally; always anchor machine and ore checks strictly `as @e[type=item_display,tag=metallurgy_core.*] at @s`.
