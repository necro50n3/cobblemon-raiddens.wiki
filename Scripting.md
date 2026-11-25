# Scripts
When creating a raid boss, you can define scripts, which are actions that the raid boss will do at a certain point in the battle, making the boss fight even harder.

## Adding Scripts
Scripts are defined using a map which defines the trigger and then an action or list of actions.
```
{
  "trigger1": { "type": "action_1" },
  "trigger2": [{ "type": "action_2" }, { "type": "action_3" }]
}
```

## Triggers
Scripts can be triggered with the following keys:
- "turn:X": The action is triggered on turn X.
- "hp:0.X": The action is triggered when the boss reaches X0% HP.
- "after:X": The action is triggered once after X seconds.
- "repeat:X": The action is triggered every X seconds.
- "faint:X": The action is triggered when a player faints, up to X times (or set to -1 for no limit).
- "boost:X": The action is triggered when a player raises their Pokemon's stats, up to X times (or set to -1 for no limit).
- "unboost:X": The action is triggered when a player lowers the raid boss's stats, up to X times (or set to -1 for no limit).
- "damage:0.X": The action is triggered when a player has dealt X0% HP in total to the raid boss, once per player.
- "join:X": The action is triggered once after X players have joined the raid battle.
- "join_repeat:X": The action is triggered after X players have joined the raid battle and for every player after that.

## Legacy Action Format
The old format for actions is still supported for actions prior to v0.10.0. Refer to [[ Scripting [Pre-0.10.0] ]].

## Actions
<details open>
<summary>shield</summary>
<pre><code>{
    "type": "shield",
    "apply": true                                    // true to apply a shield, false to remove an applied shield
}
</code></pre>
</details>

<details open>
<summary>set_terrain</summary>
<pre><code>{
    "type": "set_terrain",
    "terrain": "electricterrain"                     // electricterrain / psychicterrain / mistyterrain / grassyterrain
}
</code></pre>
</details>

<details open>
<summary>set_weather</summary>
<pre><code>{
    "type": "set_weather",
    "weather": "raindance"                           // raindance / sunnyday / sandstorm / snow
}
</code></pre>
</details>

<details open>
<summary>reset_stats</summary>
<pre><code>{
    "type": "reset_stats",                           // remove player stat buffs or boss stat drops
    "target": "boss"                                 // boss / player
}
</code></pre>
</details>

<details open>
<summary>modify_catch_rate</summary>
<pre><code>{
    "type": "modify_catch_rate",
    "value": 0.5,
    "operation": "add",                              // add / multiply
    "apply_to_all": false
}
</code></pre>
</details>

<details open>
<summary>heal</summary>
<pre><code>{
    "type": "heal",
    "value": 0.5
}
</code></pre>
</details>

<details open>
<summary>reduce_timer</summary>
<pre><code>{
    "type": "reduce_timer",
    "value": 0.5                                     // percentage of total timer to be reduced
}
</code></pre>
</details>

<details open>
<summary>timer</summary>
<pre><code>{
    "type": "timer",
    "value": 60                                      // start timer in seconds
}
</code></pre>
</details>

<details open>
<summary>use_move</summary>
<pre><code>{
    "type": "use_move",
    "move": "swordsdance",
    "target": 1                                      // 1 for the player or 2 for the raid boss itself
}
</code></pre>
</details>

<details open>
<summary>player_stats</summary>
<pre><code>{
    "type": "player_stats",
    "stats": { "atk": 2, "def": 2 }                  // reduces player stats by stages
}
</code></pre>
</details>

<details open>
<summary>boss_stats</summary>
<pre><code>{
    "type": "boss_stats",
    "stats": { "atk": 2, "def": 2 }                  // increases boss stats by stages
}
</code></pre>
</details>

<details open>
<summary>forme_change</summary>
<pre><code>{
    "type": "forme_change",                          // requires mega showdown for visual changes. Refer to <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Scripting#Forme-Changes" target="_blank">Forme Changes</a></span>
    "form": "Zygarde-Complete"                       // based on showdown name
}
</code></pre>
</details>

<details open>
<summary>mega_evolve</summary>
<pre><code>{
    "type": "mega_evolve",                           // requires mega showdown. must meet mega evolution or ultra burst requirements
}
</code></pre>
</details>

<details open>
<summary>dynamax</summary>
<pre><code>{
    "type": "dynamax",                               // requires mega showdown for visual changes
}
</code></pre>
</details>

<details open>
<summary>terastallize</summary>
<pre><code>{
    "type": "terastallize",                          // requires mega showdown for visual changes
}
</code></pre>
</details>

<details open>
<summary>add_script</summary>
<pre><code>{
    "type": "add_script",
    "trigger": "hp:0.5",
    "scripts": [
        { "type": "reset_stats", "target": "boss" }
    ]
}
</code></pre>
</details>

<details open>
<summary>scale</summary>
<pre><code>{
    "type": "scale",
    "scale": 1.5,                                    // relative to the boss's current scale
    "rate": 0.05                                     // the percentage growth/shrink per tick (0.05 == 20 ticks to finish)
}
</code></pre>
</details>

<details open>
<summary>play_sound</summary>
<pre><code>{
    "type": "play_sound",
    "sound": "cobblemon:battle.pvw.default",
    "is_music": true                                 // whether the sound is music and should replace the current battle music, or a regular sound effect
}
</code></pre>
</details>

<details open>
<summary>with_chance</summary>
<pre><code>{
    "type": "with_chance",
    "chance": 0.5,
    "scripts": [
        { "type": "reset_stats", "target": "boss" }
    ]
}
</code></pre>
</details>

<details open>
<summary>run_command</summary>
<pre><code>{
    "type": "run_command",
    "target": "",
    "command": "say hello"
}
</code></pre>

The `command` field may have placeholders `%POS%` for the raid boss's position (note this does not include the dimension and the command must manually include that) and `%BOSS%` for the raid boss's entity id.

The `target` field is optional but if it is set to `player` then the command will run once for each player in the raid. It also enables the `%PLAYER%` placeholder for each players' names.
</details>

<details open>
<summary>clear_all_stats</summary>
<pre><code>{
    "type": "clear_all_stats",                       // whether to clear all stats (positive and negative) for the players or raid boss
    "target": "player"                               // boss / player
}
</code></pre>
</details>

<details open>
<summary>sos</summary>
<pre><code>{
    "type": "sos",                                   // summon an ally for the raid boss
    "properties": "pikachu level=10 shiny"           // the Pokemon Properties string of the ally to summon
}
</code></pre>
</details>

## Forme Changes
In order to successfully create a forme change, you will also need to ensure a battle_form data entry for the forme change is present. [Mega Showdown](https://github.com/yajatkaul/CobblemonMegaShowdown/tree/main/common/src/main/resources/data/mega_showdown/mega_showdown/battle_form) supports all in-battle transformations, and [Raid Dens](https://github.com/necro50n3/cobblemon-raiddens/tree/master/common/src/main/resources/data/mega_showdown/mega_showdown/battle_form) adds some additional custom transformations for specific raid bosses. For any raid bosses not in either lists, you will need to create your own in the datapack.

The name of the forme change follows Showdown's formatting. Refer to [Cobblemon Showdown](https://gitlab.com/cable-mc/cobblemon-showdown/-/blob/master/data/aliases.ts) for the correct names.