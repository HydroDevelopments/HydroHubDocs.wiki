# Understanding config.yml

## Spawn and Misc

### > gotoSpawnOnJoin
This links directly to the spawn feature. If this is true, and you have set a custom spawn _(using /setspawn)_, this will telport players to the set spawn on join!
This accepts two values. true or false, and is true by default.

### > gotoSpawnOnDeath
This does the same as gotoSpawnOnJoin except it teleports the player to the set spawn if they were to die or respawn. _true by default_

### > spawnCommandDelay
This starts a 5 second timer for players when they use /spawn. Once the command is executed, the player has to wait 5 seconds before they are teleported to spawn. They are free to move during this timer. _true by default_

### > disableEntityDamage
This disables damage for players (and some entities). This is useful for things like fall damage, PVP, etc. _true by default_

## Chat Settings
### > announcePlayerJoin
This is what enables the custom join messages which are embedded in HydroHub. You can customize these messages in the messages.yml file.
_true by default_

### > disableDefaultJoinMessages
There is a default join message which is very basic and is mainly used for players who are unranked, or don't have the cosmetics. This is true by default, although this may change in later versions.

## BoostPads
### > boostPadBlock
This 