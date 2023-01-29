## What is this?

BepInEx is a general purpose framework for Unity modding. This is a BepInEx pack for Subnautica, preconfigured and ready to use.

## Will this load my broken QModManager mods?

No. BepInEx is only capable of loading mods which were made for BepInEx. Mods made for QModManager still rely on QModManager.

## Where can I find mods made for BepInEx?

You can find some under the `Requirements` section of [the Description tab on the Nexus Mods mod page](https://www.nexusmods.com/subnautica/mods/1108?tab=description), under the heading `Mods requiring this file`. You can also find more at [this third-party website](https://ramuneneptune.github.io/misc/livinglarge.html). More will be coming soon, please be patient.

## What's with the weird console window that opens whenever I start the game with BepInEx installed?

This was added to this installation of BepInEx as an easy way for Windows users to determine whether BepInEx has been installed correctly. We have had a number of users think it isn't working simply because they didn't see any difference in-game after installing BepInEx and nothing else.

## Can I close the console window?

If you close the console window it will also close the game, so we advise against it.

If you would like to disable the console window entirely, you can do this easily with [Configuration Manager](https://www.nexusmods.com/subnautica/mods/1112). In-game, press F5. then enable `Advanced settings`. Click the heading `BepInEx`, and then under the heading `Logging.Console` simply uncheck the `Enabled` setting. You will need to restart Subnautica for this change to take effect.

## I've installed this with Vortex and it doesn't work!

Please ensure you have the [Subnautica Support Vortex extension](https://www.nexusmods.com/site/mods/202) installed and that it is fully up-to-date, then reinstall BepInEx and all Subnautica mods.

## On Steam, I see the console window briefly but it suddenly closes and mods don't work!

The TL;DR for this is to restart Steam and/or your PC until the problem goes away. For details, read on:

There is a rare bug that sometimes happens where Steam fails to inject the Steam DRM into the game. The game realises it is meant to have the Steam DRM there, so it relaunches itself to try to fix it. When it does this, it detaches BepInEx from the game process (which is why you see the console open and then close itself), and so BepInEx is now no longer running and neither are the mods.

You can confirm if this is what is happening by navigating to the `[game dir]\BepInEx` folder and opening the file LogOutput.log. If you see these two lines, then you're having this issue:

```
[Warning: Unity Log] Missing Steam DRM
[Warning: Unity Log] Couldn't initialize Steamworks
```

At this time, the only known fix for the issue is to restart Steam and/or your PC until the problem goes away. Most of the time you only need to restart once, but if you're unlucky it sometimes requires multiple reboots. The root cause of the issue seems to be a bug with Steam itself.

## I'm running a pirated copy of the game and it doesn't work with BepInEx installed!

Tough luck. We won't be helping you with that. If you have problems running mods on a pirated copy of a game... the pirated copy is the problem, not the mods.

Mods operate under the assumption that the game is in a specific state, has specific code which does specific things that they can rely on. If these assumptions are proven false, then their mod is not going to be able to function correctly. Pirated copies of games frequently break these assumptions, and therefore frequently break mods. If you're getting bugs when running a pirated copy of a game, the most likely solution is to run a legitimate copy of the game. No developer is going to help you until you try that first, because otherwise you're just wasting their time.

## I have a problem that isn't described above!

Your best option for troubleshooting is to join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and post details of your issue in one of the `#help-and-support` channels. You may not get instant answers, but you'll usually get help for your issues far more quickly than by any other means. **Please be _respectful_ to those trying to help you** - they are community volunteers.