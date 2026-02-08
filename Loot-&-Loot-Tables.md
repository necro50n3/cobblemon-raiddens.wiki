# Loot
Loot from raids can be broken up into 3 loot tables.
## Tiered Loot Tables
Each tier has its own specific loot table and is where the main loot comes from.

## Feature-Based Loot Tables
You can specify loot that can appear in Dynamax, Mega and Tera raids.
By default, mega raids do not have extra loot, while dynamax and tera raids are defined by a function which depends on the tier (and type for tera) and are not customisable. If you want to make changes to the latter two, you may need to use predicate (see below).

### Dynamax
<details closed>
<summary>Max Mushrooms</summary>
<table>
  <thead>
    <tr>
      <th>Tiers</th>
      <th>Min Roll</th>
      <th>Max Roll</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1-2</td><td>0</td><td>1</td></tr>
    <tr><td>3-4</td><td>0</td><td>2</td></tr>
    <tr><td>5</td><td>1</td><td>2</td></tr>
    <tr><td>6</td><td>2</td><td>3</td></tr>
    <tr><td>7</td><td>3</td><td>3</td></tr>
  </tbody>
</table>
</details>

### Tera
<details closed>
<summary>Tera Shards</summary>
<table>
  <thead>
    <tr>
      <th>Tiers</th>
      <th>Min Roll</th>
      <th>Max Roll</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1-2</td><td>1</td><td>3</td></tr>
    <tr><td>3-4</td><td>2</td><td>5</td></tr>
    <tr><td>5</td><td>5</td><td>10</td></tr>
    <tr><td>6</td><td>10</td><td>20</td></tr>
    <tr><td>7</td><td>30</td><td>30</td></tr>
  </tbody>
</table>
</details>

## Boss-Specific Loot Tables
When [[ creating a raid boss | Raid Bosses [0.7.0]#Defining a Raid Boss ]], you have the option to set a specific loot table for the boss which is added onto the tier and feature loot tables. The naming convention and location is up to you, but the official addons for Mega, Legendary and Mythicals have it at "cobblemonraiddens:raid/boss/name".

### 0.7.3+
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
When defining tier or feature loot tables, you can define conditional predicates for extra customisation or fine tuning. Note that relying on predicates can get very messy, very quickly, and the raid pouch will need to be in the player's main hand.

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