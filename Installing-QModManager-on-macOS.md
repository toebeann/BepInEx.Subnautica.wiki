> [!WARNING]
>
> **The information on this page is no longer relevant!**
>
> Since the [Subnautica Security Hotfix](https://store.steampowered.com/news/app/264710/view/507340830949770983?l=english) released on October 3rd 2025, the `legacy` branch of Subnautica is no longer available on Steam. As such, QModManager is no longer relevant for Subnautica modding, as mods for QModManager are _only_ compatible with the `legacy` branch.
>
> This page is left available as a reference material only.

***

**This guide was written for macOS Monterey. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

If you run into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.

***

## Prerequisites

- You must own Subnautica on Steam and be on the `legacy` Steam beta branch of Subnautica for QModManager to work. See the [How can I change branch?](https://github.com/toebeann/BepInEx.Subnautica/wiki/Compatibility-with-QModManager#how-can-i-change-branch) section of the [Compatibility with QModManager](https://github.com/toebeann/BepInEx.Subnautica/wiki/Compatibility-with-QModManager) page for details.
  
  **Please note**: most BepInEx plugins for Subnautica are NOT intended for use on the `legacy` branch and will not work. See the [Compatibility with QModManager](https://github.com/toebeann/BepInEx.Subnautica/wiki/Compatibility-with-QModManager) page for more information.
  
- Make sure you have BepInEx v5.4.21-payload.1.5.1 or newer successfully installed and working. Follow [the idiot's guide to macOS installation](Idiot's-guide-to-macOS-installation) if you are unsure!

## Installation

1. [Download the latest version of QModManager for Subnautica](https://www.nexusmods.com/subnautica/mods/201?tab=files).

1. Find Subnautica in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
   
   ![image](https://user-images.githubusercontent.com/45315526/215345943-b4b282d6-0471-4aa9-beda-0be647a88ea9.png)

1. Navigate into the `BepInEx` folder
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/4f58680d-6b3e-45f8-b9e6-b7221906b9a4)
   
1. Open the downloaded QModManager archive and navigate into the `BepInEx` folder.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/623d5954-3945-4968-ad71-2307181ff685)
  
1. Select both the `patchers` and `plugins` folders from the downloaded QModManager archive's `BepInEx` folder, then copy and paste them into the game's `BepInEx` folder - it is important to copy, not move! When asked, choose to `Merge` folders.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/40c7a50b-1185-47e0-a064-0dc690993d60)

1. In the downloaded QModManager archive, navigate into the `BepInEx/core` folder. Select both the `0Harmony12.dll` and `0Harmony109.dll` files, then drag them onto the game's `BepInEx/core` folder.
   
   ![image](https://github.com/toebeann/BepInEx.SubnauticaZero/assets/45315526/85674926-52ad-4f30-bd5e-dff9d9ebcde8)
   
1. At this point, you should be done! Run the game and you should see the Mods tab in the Options menu.
   
   ![image](https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/bbcf4705-b775-4d9c-877e-70df21d42f3c)
   
   This means QModManager is successfully installed, and you can install mods for QModManager to the game's `QMods` folder which has been generated.

***

If you ran into any unexpected issues while following this guide, join the [Subnautica Modding discord server](https://discord.gg/UpWuWwq) and send a message in one of the #help-and-support channels describing your problem. Make sure to mention you were following this guide, and what step you got stuck on, and I or someone else will help you out.