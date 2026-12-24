# Raid Assisters
The Raid Flare item allows players to summon custom NPCs to help them out in a raid battle. The base mod contains 18 NPCs, one for each type, that the player can summon using the Raid Flare. Depending on the format of the data entry, it summon either an NPC or Trainer.

### Targeting a Raid Assister
Raid Flares can contain the `cobblemonraiddens:flare_support` item component, which lets them target a specific Raid Assister, instead of randomly rolling any assister.

### Locking Raid Assisters
Raid Assisters can be locked in their data registry, preventing players from being able to randomly roll them until they are unlocked for the player using the `/crd npc unlock` command. Unlocked assisters can be locked using `/crd npc lock`. Note that if the Raid Flare has the `cobblemonraiddens:flare_support` item component it will bypass the locking.

## Raid NPCs
<details open>
<summary>Raid NPC Format</summary>
<pre><code>data/cobblemonraiddens/raid/npc/ash_ketchum.json
{
    "npc": "cobblemon:ash_ketchum",
    "weight": 20.0,
    "min_tier": "TIER_ONE",
    "max_tier": "TIER_SEVEN",
    "locked": false
}
</code></pre>
</details>

Raid NPCs will summon a Cobblemon NPC to assist players in the raid. The NPC must be registered using Cobblemon's NPC registry.

## Raid Trainers
<details open>
<summary>Raid Trainer Format</summary>
<pre><code>data/cobblemonraiddens/raid/npc/ash_ketchum.json
{
    "trainer": "ash_ketchum",
    "weight": 20.0,
    "min_tier": "TIER_ONE",
    "max_tier": "TIER_SEVEN",
    "locked": false
}
</code></pre>
</details>

Raid Trainers will summon a RCT Mod Trainer Mob to assist players in the raid. The Trainer must be registered using RCT's Trainer registry, under the `rctmod` namespace. Must have both RCT API and RCT Mod installed.