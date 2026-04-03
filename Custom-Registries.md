# Custom Registries
Raid Dens offers custom registries for other developers to add their own implementation and logic for certain features. You can register new entries by accessing the registries in CustomRaidRegistries.

## Custom Raid AI Registry
Register a BattleAI supplier under a string key, which can then be set in the [[ tier config|Configuration#Tier Config ]] or [[ custom raid bosses|Raid Bosses ]].

Default Entries:
```
random: RandomBattleAI
strong: StrongBattleAI
rct: RCTBattleAI (Requires RCT API)
```

## Custom Reward Distribution
Register a function that takes in the list of eligible players and the raid instance, and determines which players are able to catch the raid boss, which can then be set in the [[ common config|Configuration#Common Config ]].

Default Entries:
```
random: Randomly sorts players
damage: Sorts players based on damage dealt
survivor: Sorts players by who is still standing, and then random
```

## Custom Script Events
Register a Map decoder to transform a JSON object into a [[ Showdown Event|Showdown Events ]].

For the default options, refer to [[ Scripting|Scripting#Actions ]].