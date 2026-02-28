Raid Dens are spawned as a Placed Feature (like Trees, Bushes, etc.) and can be configured using a data pack. Raid Dens require sky access and at least one valid raid boss to be able to spawn.

## Modifying Spawns
<details open>
<summary>You can modify the spawn rate of raid dens by editing this file in a data pack.</summary>
<pre><code>data/cobblemonraiddens/worldgen/placed_feature/raid_den_placed.json
{
  "feature": "cobblemonraiddens:raid_den",
  "placement": [
    {
      "type": "minecraft:rarity_filter",
      "chance": 256       // 1 in 256 chance of spawning
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:heightmap",
      "heightmap": "MOTION_BLOCKING"
    },
    {
      "type": "minecraft:biome"
    }
  ]
}
</code></pre>
</details>

## Dimensions
<details open>
<summary>Raid den spawns are determined using the biome tag #cobblemonraiddens:raid_spawnable.</summary>
Due to the aforementioned spawning requirements, raid dens cannot spawn in the Nether or any custom dimension without sky access.
<pre><code>data/cobblemonraiddens/tags/worldgen/biome/raid_spawnable.json
{
  "values": [
    "#minecraft:is_overworld"          // Default is overworld only
  ]
}
</code></pre>
</details>

## Configuration
The default behaviour of raid dens can be configured in the common config. See [[Configuration | Configuration#Common Config]].
Note that for cycle mode, only newly generated raid dens will reflect the changes made.