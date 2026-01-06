# Raid Den Keys
You can [[ configure | Configuration#Common Config ]] raid dens to require a key to access, but there is no specific Raid Den Key item. Instead, you can implement keys in one of two ways.

## Data Components
You can assign a specific item as a key by giving it the "cobblemonraiddens:raid_den_key" data component and assigning it to ``true``.

## Item Tags
<details closed>
<summary>You can assign ALL of a type of item to act as a key by creating a data pack to add them to the "cobblemonraiddens:raid_den_key" item tag.</summary>
<pre><code>data/cobblemonraiddens/tags/item/raid_den_key.json
{
  "replace": false,
  "values": [
    "minecraft:diamond"
  ]
}
</pre></code>
</details>

# Unique Keys
You can alternatively set a unique key for individual raid bosses (a good example would be the items from Myths and Legends). See [[ Raid Bosses ]].

In addition, you can set whether only the host requires the unique key or all participants do in the [[ config | Configuration ]]. Note that this will bypass all Raid Den Key requirements from above if they were set.

Unique keys can be defined as a string id (e.g. `"minecraft:diamond"`), or a JSON object (e.g `{ "item": "minecraft:diamond" }`). This will make any raids with this unique key require a diamond to enter. You can also define the unique key data component (e.g `{ "item": "minecraft:diamond", "id": "example" }`), which will now set the unique key as a diamond with the `cobblemonraiddens:unique_key` data component value as `example`.