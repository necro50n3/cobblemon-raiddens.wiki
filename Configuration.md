There are three config files for Raid Dens.

## Client Config
<details closed>
<summary>show_beam</summary>
<pre><code>Allows you to toggle the beam displays for raids. Toggleable by tier.</code></pre>
</details>

<details closed>
<summary>show_particles</summary>
<pre><code>Toggles the particles emitted by raid dens.</code></pre>
</details>

<details closed>
<summary>show_legacy_beacon</summary>
<pre><code>Toggle between the old beacon beam and light beams emitted by raid dens.</code></pre>
</details>

<details closed>
<summary>auto_accept_requests</summary>
<pre><code>Automatically accept raid join requests sent to you.</code></pre>
</details>

<details closed>
<summary>enable_raid_logs</summary>
<pre><code>Show raid logs during raids.</code></pre>
</details>

<details closed>
<summary>enable_health_bars</summary>
<pre><code>Show health bars above Pokemon during raids.</code></pre>
</details>

<details closed>
<summary>raid_status_x / raid_status_y</summary>
<pre><code>Set the relative position of the raid status overlay.</code></pre>
</details>

<details closed>
<summary>raid_popup_x / raid_popup_y</summary>
<pre><code>Set the relative position of the raid popup overlay.</code></pre>
</details>

## Blacklist Config
<details closed>
<summary>pokemon</summary>
<pre><code>Blacklists certain Pokemon from being used during raid battles.</code></pre>
</details>
<details closed>
<summary>abilities</summary>
<pre><code>Blacklists certain abilities from being used during raid battles.</code></pre>
</details>
<details closed>
<summary>held_items</summary>
<pre><code>Blacklists certain held items from being usable during raid battles.</code></pre>
</details>
<details closed>
<summary>moves</summary>
<pre><code>Blacklists certain moves from being used during raid battles which can be used to exploit the battle in your favour.
This file should not be edited unless you need to add additional moves from other mods.</code></pre>
</details>
<details closed>
<summary>commands</summary>
<pre><code>Blacklists certain commands from being used during raid battles.</code></pre>
</details>

## Common Config
Affects all raid dens.
<details closed>
<summary>enable_spawning</summary>
<pre><code>Enable natural spawning of raid dens.</code></pre>
</details>

<details closed>
<summary>dimension_tier_weights</summary>
<pre><code>Weighted probability of each raid tier from Tier 1 to Tier 7 per dimension.
If a dimension is not defined here it will default to the overworld weights, or the first one if there isn't one defined for the overworld.</code></pre>
</details>

<details closed>
<summary>dimension_spawn_rate</summary>
<pre><code>Refer to <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Den-Spawning" target="_blank">Raid Den Spawning</a></span>.
The chance of a raid den spawning in a dimension, calculated as 1 in X.
If a dimension is not defined here, raid dens will not spawn in that dimension.</code></pre>
</details>

<details closed>
<summary>reset_mode</summary>
<pre><code>The timer system raid dens use for resets.
- GAME_TIME: Based on the in-game world time. Pauses when offline.
- SYSTEM_TIME: Based on the computer's clock time. Continues when offline.
- GLOBAL_GAME_TIME: Same as GAME_TIME but all raids reset at the same time.
- GLOBAL_SYSTEM_TIME: Same as SYSTEM_TIME but all raids reset at the same time.
</code></pre>
</details>

<details closed>
<summary>reset_time</summary>
<pre><code>The time in seconds before raids reset. Raid resets are based on the world's in-game time.</code></pre>
</details>

<details closed>
<summary>cycle_mode</summary>
<pre><code>Determines what can be cycled between resets.
Changing this config will only apply the change to newly generated raid dens.
- ALL: Cycles everything between resets.
- LOCK_TYPE: Locks the den to the current elemental type but cycles the raid boss and tier.
- LOCK_TIER: Locks the den to the current tier but cycles the raid boss and type.
- LOCK_BOTH: Locks the den to the current tier and type but cycles the boss.
- NONE: The raid boss stays the same between resets.</li>
- BUCKET: Locks the den to only pool from its assigned raid pool. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Buckets" target="_blank">Raid Buckets</a></span>.
</code></pre>
</details>

<details closed>
<summary>max_clears_include_fails</summary>
<pre><code>Whether failed raids count towards the max clears. Only triggers if the raid battle has already started.</code></pre>
</details>

<details closed>
<summary>retry_failed_raids</summary>
<pre><code>Whether players can retry failed raids.</code></pre>
</details>

<details closed>
<summary>sync_rewards</summary>
<pre><code>Whether the reward Pokemon attributes (IVs/Shiny/etc.) are synced between all players.
Shiny raid bosses will appear shiny in the world if this is enabled.
The shiny status is cached so players will not be able to reset the raid to reroll for shinies.</code></pre>
</details>

<details closed>
<summary>can_break</summary>
<pre><code>Whether raid crystals can be broken. If a player is already in a raid the raid crystal will not be breakable.</code></pre>
</details>

<details closed>
<summary>reward_distribution</summary>
<pre><code>The reward distribution method for the reward Pokemon when a raid is defeated.
- random: Randomly selects players when participants exceeds max catches.
- damage: Distributes based on player damage when participants exceeds max catches.
- survivor: Distributes to survivors only. If survivors exceeds max catches then they are randomly selected.</code></pre>
</details>

<details closed>
<summary>max_players_for_support</summary>
<pre><code>The maximum number of players in a raid that synchronised battles is supported. Increasing this number may cause raids with a large number of players to be extremely unbalanced.</code></pre>
</details>

<details closed>
<summary>required_energy</summary>
<pre><code>The amount of energy needed for a Raid Shard to be able to be converted to a Raid Den Crystal.</code></pre>
</details>

<details closed>
<summary>raid_cap</summary>
<pre><code>The maximum number of raids that can occur simultaneously.</code></pre>
</details>

<details closed>
<summary>raid_allocation</summary>
<pre><code>How raid location allocation is determined.
- spiral: Raids start at (0,0) and spiral outwards.
- random: Raids start randomly in one of the nine closest available regions to (0,0).</code></pre>
</details>

<details closed>
<summary>use_natural_ivs</summary>
<pre><code>Whether the guaranteed IVs from raid bosses is natural or hyper trained.</code></pre>
</details>

<details closed>
<summary>player_invulnerability</summary>
<pre><code>Whether players are invulnerable to damage in the raid dimension.
WARNING: Player deaths in the raid dimension is not directly supported. Disable at your own risk.</code></pre>
</details>

<details closed>
<summary>wish_uses</summary>
<pre><code>How many times a Wishing Piece can be used on a Raid Crystal before next reset.</code></pre>
</details>

<details closed>
<summary>obscure</summary>
<pre><code>Whether the Jade/WTHIT preview for Raid Crystals should obscure the Pokemon icon and name.
- ALWAYS: Always obscure the preview.
- UNREGISTERED: Only obscure Pokemon unregistered in the Pokedex.
- NEVER: Never obscure the preview.</code></pre>
</details>

<details closed>
<summary>enable_raid_flare</summary>
<pre><code>Whether Raid Flare's functionality is enabled. May cause incompatibility issues with some mods when used.</code></pre>
</details>

<details closed>
<summary>scanner_radius</summary>
<pre><code>The chunk radius that a raid scanner searches for raid crystals, i.e. 1 chunk = 16 blocks.</code></pre>
</details>

## Tier Config
Each tier has its own config to configure various settings.

<details closed>
<summary>requires_key</summary>
<pre><code>Whether raids require key items to join. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Den-Keys" target="_blank">Raid Den Keys</a></span>.</code></pre>
</details>

<details closed>
<summary>all_require_unique</summary>
<pre><code>Whether raids requiring a unique key require all players to have the key, or just the raid host. See <span style="background-color:#f6f8fa; padding:10px; border-radius:6px; font-family:monospace; white-space:pre;"><a href="https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Den-Keys" target="_blank">Raid Den Keys</a></span>.</code></pre>
</details>

<details closed>
<summary>max_players</summary>
<pre><code>The maximum number of players that can join a raid.</code></pre>
</details>

<details closed>
<summary>max_clears</summary>
<pre><code>The number of total clears a raid den can have before deactivating (until next reset).</code></pre>
</details>

<details closed>
<summary>max_cheers</summary>
<pre><code>The max number of cheers a player can use per raid.</code></pre>
</details>

<details closed>
<summary>ha_rate</summary>
<pre><code>The chance for raid bosses to have their hidden ability.</code></pre>
</details>

<details closed>
<summary>raid_party_size</summary>
<pre><code>The max number of Pokemon a player can bring into a raid battle.</code></pre>
</details>

<details closed>
<summary>health_multiplier</summary>
<pre><code>The default HP multiplier.</code></pre>
</details>

<details closed>
<summary>multiplayer_health_multiplier</summary>
<pre><code>The added HP multiplier when additional players join the raid battle.</code></pre>
</details>

<details closed>
<summary>boss_level</summary>
<pre><code>The default raid boss level.</code></pre>
</details>

<details closed>
<summary>reward_level</summary>
<pre><code>The default reward Pokemon level.</code></pre>
</details>

<details closed>
<summary>ivs</summary>
<pre><code>The number of max IVs a raid Pokemon will have.</code></pre>
</details>

<details closed>
<summary>shiny_rate</summary>
<pre><code>The default shiny rate of raid bosses.</code></pre>
</details>

<details closed>
<summary>currency</summary>
<pre><code>How much currency is rewarded for clearing a raid. Requires CobbleDollars.</code></pre>
</details>

<details closed>
<summary>max_catches</summary>
<pre><code>The max number of Pokemon that can be caught from a raid battle.
If there are more players than max catches, the players will be randomly rolled to determine who can catch.</code></pre>
</details>

<details closed>
<summary>default_scripts</summary>
<pre><code>The default script to add to raid bosses without a script.</code></pre>
</details>

<details closed>
<summary>raid_ai</summary>
<pre><code>The battle AI used by the raid boss (random/strong/rct). "rct" requires RCT API.</code></pre>
</details>

<details closed>
<summary>marks</summary>
<pre><code>The list of marks to give to reward Pokemon.</code></pre>
</details>

<details closed>
<summary>lives</summary>
<pre><code>The number of lives a player has before failing a raid.</code></pre>
</details>

<details closed>
<summary>players_share_lives</summary>
<pre><code>Whether all players share the same life pool in raids.</code></pre>
</details>

<details closed>
<summary>energy</summary>
<pre><code>The amount of energy given by a raid to a Raid Shard.</code></pre>
</details>

<details closed>
<summary>required_damage</summary>
<pre><code>The proportion of damage, as a decimal, a player must do to get any rewards from a raid.</code></pre>
</details>

<details closed>
<summary>catch_rate</summary>
<pre><code>The base catch rate of the raid boss as a decimal.</code></pre>
</details>

<details closed>
<summary>battle_format</summary>
<pre><code>The battle format for the raid battle.
- SINGLES: 1 active Pokemon.
- DOUBLES: 2 active Pokemon.
- TRIPLES: 3 active Pokemon.
- QUADRUPLES: 4 active Pokemon.
- PENTUPLES: 5 active Pokemon.
- SEXTUPLES: 6 active Pokemon.
- RAID: (Up to) 4 players with 1 active Pokemon each in the same battle.</code></pre>
</details>

<details closed>
<summary>attacks_per_turn</summary>
<pre><code>The number of attacks the raid boss makes in one turn. Set to -1 to scale based on the number of active Pokemon per-battle.</code></pre>
</details>

## Conditions Config
Defines what battle conditions are synced between raid battles. This is mostly only for adding custom moves and effects not in base Cobblemon.
<details closed>
<summary>primal_weather</summary>
<pre><code>List of primal weather.</code></pre>
</details>

<details closed>
<summary>screens</summary>
<pre><code>List of screens. If the screen name is more than one word, only the last word is read.</code></pre>
</details>

<details closed>
<summary>tailwind</summary>
<pre><code>List of tailwind effects.</code></pre>
</details>

<details closed>
<summary>hazards</summary>
<pre><code>List of hazards. According to Cobblemon, only spikes, stealth rocks and sticky web are considered hazards by their engine interpreter.</code></pre>
</details>

<details closed>
<summary>terrain</summary>
<pre><code>List of terrains.</code></pre>
</details>

## Generator Config
Configures the auto raid boss generator.
<details closed>
<summary>enabled</summary>
<pre><code>Whether the auto raid generator is enabled.</code></pre>
</details>

<details closed>
<summary>pokemon_whitelist</summary>
<pre><code>A list of Pokémon species to whitelist from encounters.
If this list is not empty, all other config filters are ignored.</code></pre>
</details>

<details closed>
<summary>pokemon_blacklist</summary>
<pre><code>A list of Pokémon species to blacklist from encounters.</code></pre>
</details>

<details closed>
<summary>label_blacklist</summary>
<pre><code>A list of Pokémon labels to blacklist from encounters.</code></pre>
</details>

<details closed>
<summary>forms_list</summary>
<pre><code>The list of forms to generate raids for.</code></pre>
</details>

<details closed>
<summary>bst_threshold</summary>
<pre><code>Tier definitions based on a Pokémon's Base Stat Total. Configurable by tier.</code></pre>
</details>