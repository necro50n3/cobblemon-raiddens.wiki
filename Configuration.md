There are three config files for Raid Dens.

## Client Config
Allows you to toggle the beam displays for raids depending on what tier they are.

## Move Config
Blacklists certain moves from being used during raid battles which can be used to exploit the battle in your favour. This file should not be edited unless you need to add additional moves from other mods.

## Common Config
This is the main config that affects raid dens.
<details closed>
<summary>enable_spawning</summary>
Enable natural spawning of raid dens.
</details>

<details closed>
<summary>dimension_tier_weights</summary>
Weighted probability of each raid tier from Tier 1 to Tier 7 per dimension.

If a dimension is not defined here it will default to the overworld weights, or the first one if there isn't one defined for the overworld.
</details>

<details closed>
<summary>requires_key</summary>
Whether raids require key items to join. See [[ Raid Den Keys ]].
</details>

<details closed>
<summary>max_players</summary>
The maximum number of players that can join a raid.
</details>

<details closed>
<summary>max_clears</summary>
The number of total clears a raid den can have before deactivating (until next reset).
</details>

<details closed>
<summary>reset_time</summary>
The time in seconds before raids reset. Raid resets are based on the world's in-game time.
</details>

<details closed>
<summary>cycle_mode</summary>
Determines what can be cycled between resets. Changing this config will only apply the change to newly generated raid dens.
<ul>
<li>ALL: Cycles everything between resets.</li>
<li>LOCK_TYPE: Locks the den to the current elemental type but cycles the raid boss and tier.</li>
<li>LOCK_TIER: Locks the den to the current tier but cycles the raid boss and type.</li>
<li>LOCK_BOTH: Locks the den to the current tier and type but cycles the boss.</li>
<li>NONE: The raid boss stays the same between resets.</li>
<li>BUCKET: Locks the den to only pool from its assigned raid pool. See [[ Raid Buckets ]].</li>
</ul>
</details>

<details closed>
<summary>tier_health_multiplier</summary>
The default HP multiplier by tier.
</details>

<details closed>
<summary>tier_level</summary>
The default Pokemon level by tier.
</details>

<details closed>
<summary>tier_ivs</summary>
The number of max IVs a raid Pokemon will have by tier.
</details>

<details closed>
<summary>shiny_rate</summary>
The default shiny rate of raid bosses.
</details>

<details closed>
<summary>ha_rate</summary>
The chance for raid bosses to have their hidden ability.
</details>

<details closed>
<summary>max_cheers</summary>
The max number of cheers a player can use per raid.
</details>

<details closed>
<summary>raid_party_size</summary>
The max number of Pokemon a player can bring into a raid battle.
</details>