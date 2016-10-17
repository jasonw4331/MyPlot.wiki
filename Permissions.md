MyPlot has 3 types of permissions: `myplot.command.<>` for all commands, `myplot.admin.<>` for special permissions primarily for operators and `myplot.claimplots.<>` for specifying how much plots players can claim.

***

**Command permissions**

| Permission | Default |
------- | ------- |
myplot.command.generate|op
myplot.command.help|true
myplot.command.info|true
myplot.command.claim|true
myplot.command.addhelper|true
myplot.command.removehelper|true
myplot.command.denyplayer|true
myplot.command.undenyplayer|true
myplot.command.reset|true
myplot.command.biome|true
myplot.command.biomes|true
myplot.command.auto|true
myplot.command.clear|true
myplot.command.dispose|true
myplot.command.home|true
myplot.command.homes|true
myplot.command.name|true
myplot.command.give|true
myplot.command.warp|true
myplot.command.done|true
myplot.command.middle|true
myplot.command.list|true

<br>

**Admin permissions**

| Permission | Description | Default |
------- | ------- | ------- |
myplot.admin.clear|Allow clear command on every plot|op
myplot.admin.dispose|Allow dispose command on every plot|op
myplot.admin.reset|Allow reset command on every plot|op
myplot.admin.addhelper|Allow addhelper command on every plot|op
myplot.admin.removehelper|Allow removehelper command on every plot|op
myplot.admin.denyplayer|Allow deny command on every plot|op
myplot.admin.undenyplayer|Allow undeny command on every plot|op
myplot.admin.bypassdeny|Allow player to bypass denial|op
myplot.admin.name|Allows players to change the name of every plot|op
myplot.admin.warp|Allows players to warp to unclaimed plots|op
myplot.admin.build|Allow player to build outside his own plots|op
myplot.admin.build.plot|Allow player to build on all plots|op
myplot.admin.build.road|Allow player to build on the road|op
myplot.admin.done|Allow done command on every plot|op
myplot.admin.middle|Allow middle command on every plot|op
myplot.admin.list|Allow player to list every plot|op

<br>

**Claimplots permissions**

| Permission | Description | Default |
------- | ------- | ------- |
myplot.claimplots.2|Allow player to claim 2 plots|true
myplot.claimplots.unlimited|Allow player to claim an unlimited amount of plots|op
myplot.claimplots.\<plots>|Allow player to claim \<plots> plots|