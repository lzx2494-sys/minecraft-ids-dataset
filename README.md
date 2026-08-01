# Minecraft IDs Dataset

A complete, machine-readable dataset of Minecraft **Java Edition** IDs — items, blocks, entities, enchantments and effects — plus the historical **pre-1.13 numerical (legacy) IDs**.

Current data version: **Java Edition 1.21.11**

| File | Records | Contents |
| --- | --- | --- |
| `data/items.json` | 1,505 | All items: numeric runtime id, namespaced name, display name, stack size |
| `data/blocks.json` | 1,166 | All blocks: id, name, display name, hardness, resistance, diggable, material |
| `data/entities.json` | 157 | All entities: id, name, display name, type, dimensions |
| `data/enchantments.json` | 43 | All enchantments: id, name, display name, max level, treasure-only, curse |
| `data/effects.json` | 40 | All status effects: id, name, display name, type (good/bad) |
| `data/legacy-ids.json` | — | Pre-1.13 numerical IDs with data values (`minecraft:stone:1` style mappings) |

## Example

```json
// data/items.json
{
  "id": 879,
  "name": "diamond_sword",
  "displayName": "Diamond Sword",
  "stackSize": 1
}
```

```python
import json

items = json.load(open("data/items.json", encoding="utf-8"))
by_name = {i["name"]: i for i in items}
print(by_name["diamond_sword"])      # {'id': 879, 'name': 'diamond_sword', ...}

legacy = json.load(open("data/legacy-ids.json", encoding="utf-8"))
# legacy["items"] maps "minecraft:stone" -> numerical id (pre-1.13)
```

## Who maintains this

Data maintained by [bestminecraftid.com](https://bestminecraftid.com) — a full Minecraft ID catalog (items, blocks, enchantments, effects, entities, biomes) with interactive command generators (/give, /summon, /fill, /tellraw) and a verified legacy numerical ID table.

## Source & license

Upstream data: [PrismarineJS/minecraft-data](https://github.com/PrismarineJS/minecraft-data) (MIT).

This dataset is released under the [MIT License](LICENSE). Attribution is appreciated: link back to this repo or to bestminecraftid.com.
