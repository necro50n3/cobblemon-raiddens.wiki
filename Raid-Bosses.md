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
        "moves": [
            "flareblitz",
            "slash",
            "dragonclaw",
            "airslash"
        ]
    },
    "raid_tier": "TIER_FIVE",                // required
    "raid_type": "ROCK",                     // required. If the feature is set to TERA this also assigns the tera type
    "raid_feature": "MEGA",                  // whether a gimmick is present. Valid values are DEFAULT, TERA, DYNAMAX, MEGA
    "raid_form": {                           // any raid boss-specific forms. The reward Pokemon will NOT have this form
        {
            "name": "mega_evolution",        // non-x/y mega evolutions and regular dynamaxes do not need to be defined here
            "value": "mega_y"                // this should be the same "name=value" as when spawning a Pokemon with commands
        }
    },
    "base_form": [],                         // same as raid_form except this will also apply to the reward Pokemon
    "loot_table": "modid:charizard",         // sets the raid boss's custom loot table (must be defined)
    "weight": 20.0,                          // default of 20.0
    "is_catchable": true,                    // whether players can catch the raid boss after defeating it
    "health_multi": 0,                       // overrides the default health multiplier for this raid boss if the value is more than 0
    "shiny_rate": -1,                        // overrides the default raid shiny rate if the value is more than or equal to 0
    "script": {                              // custom boss battle events.
        "turn:3": "RESET_BOSS"
    },
    "den": [                                 // the pool of raid den structures that can spawn with this raid boss
        cobblemonraiddens:raid_den/basic     // any specific raid den structure. note that all raid dens must be in the raid_den subfolder
        #cobblemonraiddens:default           // prefix with # to reference structure pools rather than specific structures
    ]
}
</code></pre>
For more details on scripting, see [[ Scripting ]].
Note that for Tera and Dynamax raids to work properly, Mega Showdown needs to be installed.

For more details on custom raid den structures, see [[ Custom Raid Den Structures ]].
</details>