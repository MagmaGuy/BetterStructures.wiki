_Note: It is recommended you read the Basic Users page first!_

# Debugging


## Commands

### /betterstructures reload

`/betterstructures reload` (or `/bs reload`) reload the BetterStructures configurations and schematics.

Reloading allows you to add or remove structures after modifying the files in the schematic folder, or apply generator edits to the generators folder.

### /betterstructures place <schematicname> <schematictype>

`/betterstructures place <schematicname> <schematictype>` (or `/bs place <schematicname> <schematictype>`) places a schematic following the type logic. Valid types are `SURFACE`, `SKY`, `LIQUID_SURFACE`, `UNDERGROUND_SHALLOW` and `UNDERGROUND_DEEP`.

Placing allows you to see how a build gets placed in the world. This can be useful to see how well it fits, if it has any specific issues and to test mob spawning, among other things. This bypasses specific generator restrictions - if you want to test generators, you will have to do so by flying around and manually verifying it.


### /betterstructures lootify <generator>

`/betterstructures lootify <generator> <minamount> <maxamount> <chance>` allows you to add a held item to the loot list of the generator. This allows you to add complex custom items to the loot tables of chests, and possibly to do so with items from various plugins (compatibility should be good, but is not guaranteed).

If you don't know what a generator is, it is explained in the Customizing Content section.

## Permissions

Currently, there is only one permission in BetterStructures - betterstructures.warn . This permission is made for admins and notifies admins when a build gets placed by the plugin. Admins can click on this notification to teleport to the build. This is the best way of testing generator settings and build placement.

Everything else requires `betterstructures.*` which is the default OP permission.