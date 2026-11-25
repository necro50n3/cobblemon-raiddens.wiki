# Defining a Raid Boss
<details open>
<summary>How to create a raid boss</summary>
<pre><code>data/cobblemonraiddens/raid/boss/boss.json
{
    "pokemon": {                             // required
        "species": "charizard",              // required
        "gender": "MALE",
        "ability": "drought",
        "nature": "modest",
        "level": 50,
        "moves": [
            "flareblitz",
            "slash",
            "dragonclaw",
            "airslash"
        ],
        "dmax_level": 0,                     // the raid boss's dynamax level
        "tera_type": "FIRE"                  // an optional override for the raid boss's tera type
    },
    "boss": {                                // properties that will only be applied to the raid boss. Uses same format as "pokemon"
        "min_perfect_ivs": 6,                // "species" is not required here
        "level": 100,                        // Overlapping fields will be overridden by the "boss" field
        "evs": {
            "atk": 252,
            "spe": 252,
            "spd": 4
        },
        "held_item": "cobblemon:life_orb",
        "aspects": [],
        "form": "",
        "custom_properties": [
            {
                "name": "mega_evolution",    // non-x/y mega evolutions and regular dynamaxes do not need to be defined here
                "value": "mega_y"            // this should be the same "name=value" as when spawning a Pokemon with commands
            }
        ],
        "gmax": false
    },
    "raid_tier": "TIER_FIVE",                // required
    "raid_type": "ROCK",                     // required. If the feature is set to TERA this also assigns the tera type
    "raid_feature": "MEGA",                  // whether a gimmick is present. Valid values are DEFAULT, TERA, DYNAMAX, MEGA
    "loot_table": "modid:charizard",         // sets the raid boss's custom loot table. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Loot-&-Loot-Tables#boss-specific-loot-tables" target="_blank">Boss-Specific Loot Tables</a></span>
    "weight": 20.0,                          // default of 20.0
    "den": [                                 // the pool of raid den structures that can spawn with this raid boss
        "cobblemonraiddens:raid_den/basic",  // any specific raid den structure. note that all raid dens must be in the raid_den subfolder
        "#cobblemonraiddens:default"         // prefix with # to reference structure pools rather than specific structures
    ],
    "key": "minecraft:diamond",              // unique key requirements for the raid boss. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Den-Keys" target="_blank">Raid Den Keys</a></span>
    "boss_bar_text": {                       // follows minecraft text component formatting
        "translate": "cobblemon.species.charizard.name",
        "type": "translatable"
    },
    "scale": 3.0,                            // set a specific scale for the raid boss, rather than rely on the scaling algorithm
    "force_dynamax": false,                  // forces the raid boss into a permanent dynamax form (i.e. uses max moves)
    "music": "cobblemon:battle.pvw.default", // replaces the default raid music with a custom sound event
    "no_ai": true,                           // whether to disable the raid boss's ai to prevent it from moving and looking around
    "max_players": 4,                        // fields that overlap with the <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Configuration#tier-config" target="_blank">Tier Config</a></span> will take priority if present
    "max_clears": 3,
    "ha_rate: 0.2,
    "max_cheers": 3,
    "raid_party_size": 1,
    "health_multi": 0,
    "multiplayer_health_multi": 1.0,
    "shiny_rate": -1,
    "currency": 100000,
    "max_catches": -1,
    "script": {                              // custom boss battle events. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Scripting" target="_blank">Scripting</a></span>
        "turn:3": "RESET_BOSS"
    },
    "raid_ai": "RANDOM",                     // sets the battle AI for the raid boss (RANDOM/STRONG/RCT). RCT requires RCT API
    "marks": [],                             // list of marks which the reward Pokemon will have
    "lives": 1,
    "players_share_lives": false,
    "energy": 25,
    "required_damage": 0.0,
    "catch_rate": 1.0,
    "battle_format": "SINGLES",
    "attacks_per_turn": -1
}
</code></pre>
For more details on scripting, see [[ Scripting ]].
Note that for Tera and Dynamax raids to work properly, Mega Showdown needs to be installed.

For more details on custom raid den structures, see [[ Custom Raid Den Structures ]].
</details>

# Boss Additions
You can set boss additions in order to edit existing or create variants of raid bosses. Variants of other variants will not be created unless specifically targeted in `include`.
<details open>
<summary>How to create a boss addition</summary>
<pre><code>data/cobblemonraiddens/raid/boss_additions/example.json
{
    "priority": 0,                          // higher value priority will be applied first
    "include": [],                          // a list of raid bosses to apply the additions. Leave blank to apply to all
    "exclude": [                            // a list of raid bosses to be excluded from the additions
        "cobblemonraiddens:charizard",
        "#cobblemonraiddens:pikachu"        // both include and exclude support boss tags
    ],
    "additions": {                          // required. Follows the same structure as the raid boss json. See above. All fields are optional
        ...,
        "weight": 0.5                       // the weight is multiplied to the base weight rather than set
    },
    "replace": false,                       // whether the additions should edit the targeted raid boss or add a variant
    "suffix": "example"                     // the suffix to add to the end of the raid boss ID. Required only when "replace" is false
}
</code></pre>
</details>

If you do not want variants to be created from a raid boss (i.e. mega evolution raid bosses), you can add them to the `cobblemonraiddens:additions_blacklist` boss tag. This will not prevent edits from boss additions, only the creation of variants.

# Raid Adventures
You can convert a raid boss to a raid adventure by adding the `adventure` field into the raid boss json and providing a list of nodes.
<details open>
<summary>How to create a raid adventure</summary>
<pre><code>data/cobblemonraiddens/raid/boss/example.json
{
    "pokemon": { ... },
    ...
    "adventure": [
        {
            "type": "raid",
            "bosses": [ "@cobblemonraiddens:tier_three" ]
        },
        {
            "type": "raid",
            "bosses": [ "@cobblemonraiddens:tier_four" ]
        }
    ],
    "key": "cobblemonraiddens:raidite"
}
</code></pre>
</details>

## Nodes
There are three nodes available for raid adventures:
<details>
<summary>Raid Node</summary>
The `can_catch` field toggles whether players are allowed to catch the raid boss from this node.

The `bosses` field lists the available raid bosses that can be chosen. Supports raid tags with a `#` prefix and raid buckets with a `@` prefix.
<pre><code>{
    "type": "raid",
    "can_catch": false,
    "bosses": [
        "cobblemonraiddens:charizard",
        "@cobblemonraiddens:tier_five",
        "#cobblemonraiddens:pikachu"
    ]
}
</code></pre>
</details>

<details>
<summary>Recover Node</summary>
Fully heals the player's Pokemon. Useful if you want to make raid adventures less punishing.
<pre><code>{
    "type": "recover"
}
</code></pre>
</details>

<details>
<summary>Boss Node</summary>
Summons the final raid boss for the raid adventure. One is already added at the end of a raid adventure, but you can add additional nodes for multiple rounds.
<pre><code>{
    "type": "boss"
}
</code></pre>
</details>

# Boss Moveset Builder
Cobblemon 1.8 introduced the Moveset Builder feature which lets Pokemon generate with dynamic movesets. This feature has been further expanded for Raid Dens. This follows the same format as the `moves` field for a raid boss, but with expanded functionality. Raid Bosses without a `moves` field will now smartly select moves based on pre-set moveset builders.

## Move Selectors
In addition to Cobblemon's default move selectors, Raid Dens introduces a ton of new move selectors for better customisation of the moveset.
<details closed>
<summary>level_up_primary</summary>
<pre><code>Selects the best move the Pokemon can learn by level up that matches its primary typing.</code></pre>
</details>

<details closed>
<summary>level_up_secondary</summary>
<pre><code>Selects the best move the Pokemon can learn by level up that matches its secondary typing.</code></pre>
</details>

<details closed>
<summary>level_up_any</summary>
<pre><code>Selects the best move the Pokemon can learn by level up.</code></pre>
</details>

<details closed>
<summary>tm_primary</summary>
<pre><code>Selects the best move the Pokemon can learn by TM that matches its primary typing.</code></pre>
</details>

<details closed>
<summary>tm_secondary</summary>
<pre><code>Selects the best move the Pokemon can learn by TM that matches its secondary typing.</code></pre>
</details>

<details closed>
<summary>tm_any</summary>
<pre><code>Selects the best move the Pokemon can learn by TM.</code></pre>
</details>

<details closed>
<summary>move_primary</summary>
<pre><code>Selects the best move the Pokemon can learn by level up or TM that matches its primary typing.</code></pre>
</details>

<details closed>
<summary>move_secondary</summary>
<pre><code>Selects the best move the Pokemon can learn by level up or TM that matches its secondary typing.</code></pre>
</details>

<details closed>
<summary>move_any</summary>
<pre><code>Selects the best move the Pokemon can learn by level up or TM.</code></pre>
</details>

<details closed>
<summary>level_up_coverage</summary>
<pre><code>Selects a random move (weighted by how good it is) the Pokemon can learn by level up that is a different type to the moves the Pokemon already knows.</code></pre>
</details>

<details closed>
<summary>tm_coverage</summary>
<pre><code>Selects a random move (weighted by how good it is) the Pokemon can learn by TM that is a different type to the moves the Pokemon already knows.</code></pre>
</details>

<details closed>
<summary>move_coverage</summary>
<pre><code>Selects a random move (weighted by how good it is) the Pokemon can learn by level up or TM that is a different type to the moves the Pokemon already knows.</code></pre>
</details>

<details closed>
<summary>offensive_tm</summary>
<pre><code>Selects a random move (weighted by how good it is) the Pokemon can learn by TM.</code></pre>
</details>

## Defining the Moveset Builder
The `moves` field must be an array, and can support values for a list of strings or a singular string. For a list of strings, the moveset builder will use the first move selector, and only if it fails to select a move will it go to the next move selector in the list. You can also input specific move names to set that move slot.
<details open>
<summary>example</summary>
<pre><code>{
    "pokemon": {
        ...
        "moves": [
            "flamethrower",                                           // specify a move
            "level_up_secondary",                                     // specify a move selector
            ["dragonclaw"],                                           // supports lists, with a primary selector and fallbacks
            ["tm_coverage", "offensive_tm", "move_any"]               // the moveset builder will check tm_coverage -> offensive_tm -> move_any
        ],
        ...
    },
    ....
}</code></pre>
</details>