Modules can be found in the `/mobs/` directory. These are the features that change mobs in the game. All modules are **disabled** by default. According to the [statistics](https://github.com/Vepnar/BetterMobs/wiki#statistics), more than 50% of the people don't have any module enabled.

THIS PAGE IS UNDER DEVELOPMENT

## Skeleton Tactics
![Skeleton Tactics Preview](https://github.com/Vepnar/BetterMobs/blob/master/docs/animations/SkeletonTactics.png)

Skeleton Tactics makes skeleton more aware of the situation they're in. When the player is in nearby, they will pull out their melee weapon and change strategy.

This can be applied to normal skeletons and wither skeletons. To balance this mechanic, normal skeletons will not switch to their melee weapon when it is day. In this way, skeletons take less risk and are more likely to survive another day. Wither skeletons have a special bow that always shoots fire arrows. To keep their advantage over normal skeletons.

All these settings can be changed in the configuration file.
```
includeWitherSkeleton: true
witherSkeletonShootFire: true
meleeRadius: 6
scanRadius: 12
```
