# Loot
Loot from raids can be broken up into 2 loot tables.
## Tiered Loot Tables
Each tier has its own specific loot table and is where the main loot comes from. For example, a Tier 5 raid will pull items from the `tier_5` loot table.

## Boss-Specific Loot Tables
When [[ creating a raid boss | Raid Bosses [0.7.0]#Defining a Raid Boss ]], you have the option to set a specific loot table for the boss which is added onto the tiered loot table. The naming convention and location is up to you, but the official addons for Mega, Legendary and Mythicals are located at "cobblemonraiddens:raid/boss/name".

In addition, you can also define whether this loot table will replace the raid pouch loot entirely by instead defining the loot table as:
```
{
    ...
    "loot_table": {
        "replace": true,
        "id": "cobblemonraiddens:raid/boss/name"     // or whatever the loot table is named.
    }
    ...
}
```

# Loot Tables
<details closed>
<summary>The loot table locations can be found here.</summary>
<pre><code>data/cobblemonraiddens/loot_table/
└── raid/
    ├── boss/
    │   └── ...
    ├── tier/
    │   ├── tier_one.json
    │   ├── tier_two.json
    │   ├── tier_three.json
    │   ├── tier_four.json
    │   ├── tier_five.json
    │   ├── tier_six.json
    │   └── tier_seven.json
</code></pre>
</details>

# Raid Pouch Loot Condition
When defining loot tables, you can include the `cobblemonraiddens:raid_pouch_condition` loot condition to the loot pool or loot entry for extra customisation or fine tuning to the raid's feature, tier or type.

## Adding a Condition
<details closed>
<summary>How to add a condition.</summary>
<pre><code>{
  "pools": [
    {
      "bonus_rolls": 0.0,
      "conditions": [                                               // condition applied to the entire loot pool
        {
          "condition": "cobblemonraiddens:raid_pouch_condition",
          "feature": "DYNAMAX",                                     // all fields are optional
          "tier": "TIER_FIVE",
          "type": "FIRE"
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
          "conditions": [                                               // condition applied to the specific loot entry
            {
              "condition": "cobblemonraiddens:raid_pouch_condition",
              "feature": "DYNAMAX",
              "tier": "TIER_FIVE",
              "type": "FIRE"
            }
          ],
          "name": "cobblemon:fire_gem"
        }
      ],
      "rolls": 1.0
    }
  ]
}
</code></pre>
</details>