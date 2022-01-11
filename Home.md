_BetterMobs is a highly configurable Minecraft plugin which allows you to make mobs much stronger and more unique. It creates custom mechanics and gameplay which makes the game challenging again. By default, all modules are turned off and can be turned on by a server admin._

## Index
* [Permissions](#permissions)
* [Statistics](#statistics)
* [Modules](https://github.com/Vepnar/BetterMobs/wiki/Modules)
* * [Skeleton Tactics](https://github.com/Vepnar/BetterMobs/wiki/Modules#skeleton-tactics)

## Permissions
Each command in BetterMobs has custom permissions. This can be used to tune the rights of the staff members. It is recommended to add all permissions to moderators & admins.

| Permission |Default | Functionality |
|---|---|---|
| bettermobs.features.reload | OP | Allow the player to reload the config files & features. |
| bettermobs.features.show | OP | Allow the player to see the status of all features. |
| bettermobs.features.enable | OP | Allow the player to user to enable features.
| bettermobs.features.disable | OP | Allow the player to user to disable features.
| bettermobs.messages.outdated | OP |  Allow the player to get notified when the plugin is outdated. |


## Statistics
BetterMobs collects anonymous statistics. These statistics are being used to motivate me developing the application & make the plugin more usable for people. These statistics are public and can be found on [bStats](https://bstats.org/plugin/bukkit/BetterMobs/13769). For some reason, most people don't enable any module which depresses me. Why download the plugin if you are not using any of it's features?

### What the statistics influenced so far
* Notify admins when they're using an outdated version of the plugin.

### Opt-out
If you don't like anonymous statistics and want to opt-out you can easily do that with the following steps.
Open the file `/plugins/bStats/config.yml` and set `enabled` to false.