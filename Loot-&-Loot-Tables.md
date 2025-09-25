# Loot
Loot from raids can be broken up into 3 loot tables.
## Tiered Loot Tables
Each tier has its own specific loot table and is where the main loot comes from.

## Feature-Based Loot Tables
You can specify loot that can appear in Dynamax, Mega and Tera raids.
By default, mega raids do not have extra loot from here while by default dynamax and tera raids are defined by a function which depends on the tier (and type for tera) and are not customisable.

### Dynamax
Max Mushrooms
| Tiers | Min Roll | Max Roll |
|-------|----------|----------|
|  1-2  |    0     |    1     |
|  3-4  |    0     |    2     |
|   5   |    1     |    2     |
|   6   |    2     |    3     |
|   7   |    3     |    3     |

### Tera
Tera Shards
| Tiers | Min Roll | Max Roll |
|-------|----------|----------|
|  1-2  |    1     |    3     |
|  3-4  |    2     |    5     |
|   5   |    5     |    10    |
|   6   |    10    |    20    |
|   7   |    30    |    30    |

## Boss-Specific Loot Tables
When [[ creating a raid boss | Raid Bosses#Defining a Raid Boss ]], you have the option to set a specific loot table for the boss which is added onto the tier and feature loot tables. The naming convention and location is up to you, but the official addons for Mega, Legendary and Mythicals have it at "cobblemonraiddens:raid/boss/name".

# Loot Tables
<details closed>
<summary>The loot table locations can be found here.</summary>
<pre><code>loot_table/
└── raid/
    ├── boss/
    │   └── ...
    ├── feature/
    │   ├── dynamax.json
    │   ├── mega.json
    │   └── tera.json
    ├── tier/
    │   ├── tier_one.json
    │   ├── tier_two.json
    │   ├── tier_three.json
    │   ├── tier_four.json
    │   ├── tier_five.json
    │   ├── tier_six.json
    │   └── tier_seven.json
    └── type/
        └── gems.json
</code></pre>
The gems.json loot table is used to get the Cobblemon Type Gem for the corresponding raid type, and can be nested into any loot table.
</details>

# Loot Predicates
When defining tier or feature loot tables, you can define conditional predicates for extra customisation or fine tuning. Note that relying on predicates can get very messy, very quickly.

## Tier Predicate
The loot table entry will only roll if the tier matches the predicate.

## Type Predicate
The loot table entry will only roll if the raid type matches the predicate.

## Adding a Predicate Entry
<details closed>
<summary>How to add a predicate entry.</summary>
<pre><code>{
  "type": "minecraft:chest",
  "pools": [
    {
      "bonus_rolls": 0.0,
      "conditions": [
        {
          "condition": "minecraft:entity_properties",
          "entity": "this",
          "predicate": {
            "equipment": {
              "mainhand": {
                "items": "cobblemonraiddens:raid_pouch",
                "predicates": {                                   // the actual predicate check
                  "cobblemonraiddens:raid_type": "NORMAL"         // and/or "cobblemonraiddens:raid_tier"
                }
              }
            }
          }
        }
      ],
      "entries": [
        {
          "type": "minecraft:item",
          "functions": [
            {
              "add": false,
              "count": 1.0,
              "function": "minecraft:set_count"
            }
          ],
          "name": "cobblemon:normal_gem"
        }
      ],
      "rolls": 1.0
    }
  ]
}
</code></pre>
</details>