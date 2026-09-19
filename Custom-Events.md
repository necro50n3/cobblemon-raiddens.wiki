This is a **MOD ADDON ONLY** feature intended for developers.

# Raid Generation

## Set Raid Boss Event
A non-cancellable event that is fired before a raid spawns or refreshes.

The raid boss can be changed by subscribing to this event.

Parameters:
```
RaidBoss raidBoss
```

## Raid Den Spawn Event
A non-cancellable event that is fired when a raid spawns or refreshes.

Parameters:
```
ServerLevel level
BlockPos blockPos
RaidBoss raidBoss
```

## Raid Den Load Event
A non-cancellable event that is fired when a raid is loaded into the world.

Parameters:
```
ServerLevel level
BlockPos blockPos
RaidBoss raidBoss
```

## Raid Den Save Event
A non-cancellable event that is fired when a raid and its chunk is saved to the world.

Parameters:
```
ServerLevel level
BlockPos blockPos
RaidBoss raidBoss
```

# Raid Battling

## Raid Join Event
A cancellable event that is fired right before a player joins or hosts a raid.

Parameters:
```
ServerPlayer player
RaidBoss raidBoss
boolean isHost
```

## Raid Battle Start Event
A non-cancellable event that is fired when a player starts their raid battle.

Parameters:
```
ServerPlayer player
RaidBoss raidBoss
PokemonBattle battle
```

## Raid End Event
A non-cancellable event that is fired when the raid is completed.

Parameters:
```
ServerPlayer player
RaidBoss raidBoss
Pokemon pokemon
boolean isWin
```

# Raid Rewards

## Modify Catch Rate Event
A non-cancellable event that is fired when the catch rate is rolled for a player. Use this event to modify the catch rate before it is rolled.

Parameters:
```
ServerPlayer player
Pokemon reward
float catchRate
```

## Modify Shiny Rate Event
A non-cancellable event that is fired when the shiny roll is made. Use this event to modify the shiny rate before it is rolled.

Parameters:
```
ServerPlayer player
Pokemon reward
float catchRate
```

## Reward Pokemon Event
A cancellable event that is fired before a player receives their reward Pokemon.

The reward Pokemon can be modified with this event.

Parameters:
```
ServerPlayer player
Pokemon pokemon
```

## Raid Reward Post Event
A non-cancellable event that is fired after the player receives the Pokemon/item rewards. Use this event to give the player additional rewards.

Parameters:
```
RaidBoss raidBoss
ServerPlayer player
```

# Misc

## Open Pouch Event
A cancellable event that is fired before a player opens a raid pouch.

The reward items can be modified with this event.

Parameters:
```
ServerPlayer player
ItemStack pouch
List<ItemStack> rewards
```

## Use Raid Shard Event
A cancellable event that is fired before a player uses a Raid Shard to convert it to a Raid Den Crystal.

Parameters:
```
ServerPlayer player
ItemStack raidShard
```