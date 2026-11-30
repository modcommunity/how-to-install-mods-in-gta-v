A full guide on how to **download** and **install** mods in **Grand Theft Auto V (GTA V)** for PC. The guide is written for *Windows*, though I did manage to get mods loading on my *Linux* laptop through **Proton** and **Wine**. We've only included in-depth instructions with screenshots for the **legacy** edition of the game. However, we've added notes for **Enhanced** as well, which may be found [here](#legacy-vs-enhanced)!

[**View Guide On TMC (Recommended Due To Better Formatting)**](https://moddingcommunity.com/blog/how-to-install-mods-in-gta-v/)

I'll be honest, I was never big on the GTA singleplayer missions. What actually kept me coming back over the last 13 - 14 years was messing around in the open world with mods, in both GTA IV and GTA V. Getting home from high school and loading up the games with mods is still one of those memories that stuck with me. I even made a few mod videos back then that did alright, including one on a [Zombie Infection mod](https://www.youtube.com/watch?v=4Pcz3xZj81U).

## Table of Contents
- [Requirements](#requirements)
- [Backup Your Files](#backup-your-files)
- [Script Hook V](#script-hook-v)
    - [How to Install ScriptHookV](#how-to-install-scripthookv)
    - [Other Plugins](#other-plugins)
        - [ScriptHookV Nightly](#script-hook-v-nightly)
            - [How to install ScriptHookV Nightly](#how-to-install-scripthookv-nightly)
        - [ScriptHookV DotNet](#scripthookv-dotnet)
            - [How to install ScriptHookV DotNet](#how-to-install-scripthookv-dotnet)
        - [Lua Plugin For Script Hook V](#lua-plugin-for-script-hook-v)
- [Where to Download Mods](#where-to-download-mods)
- [How to Install Mods](#how-to-install-mods)
    - [Mods We're Installing](#mods-were-installing)
        - [Manual](#manual)
        - [Vortex](#vortex)
    - [Manually (Most Common)](#manually-most-common)
    - [Using Vortex (Mod Manager)](#using-vortex-mod-manager)
    - [Installing With The GameSpice App (Experimental)](#installing-with-the-gamespice-app-experimental)
- [Other Tools](#other-tools)
    - [GTA V Mod Manager from 5mods](#gta-v-mod-manager-from-5mods)
    - [OpenIV](#openiv)
        - [How to Install OpenIV](#how-to-install-openiv)
        - [Getting started](#getting-started)
            - [ASI Loader](#asi-loader)
- [Notes](#notes)
    - [Legacy vs Enhanced](#legacy-vs-enhanced)
    - [Virtual Keys](#virtual-keys)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

## Requirements
- A PC copy of GTA V (Steam, Epic Games, or Rockstar Games Launcher).
- [7-Zip](https://www.7-zip.org/) or any other archive extraction software.
- [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) - needed for ScriptHookV .NET (covered below).
- [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) (x64).
- A basic understanding of copying and moving files around on Windows.

**WARNING** - Never load mods in **GTA Online**. Rockstar bans for it and they don't care that you only meant to use it in singleplayer. Script Hook V actually closes the game for you if it detects Online, which is a nice safety net, but don't rely on it - keep your modded install for singleplayer only.

**NOTE** - Since March 2025 there are two separate PC versions of GTA V - **Legacy** (the original) and **Enhanced**. This guide targets **Legacy**, which is what the vast majority of mods still target. Nexus Mods even splits them into separate game pages, so double check which one a mod is listed under before downloading. See [Legacy vs Enhanced](#legacy-vs-enhanced) for what changes if you're on Enhanced.

## Backup Your Files
Before you touch anything, **back up your game folder and saves**. GTA V modding involves dropping `.dll` and `.asi` files straight into the game directory, and a bad one can stop the game launching entirely.

Here are the common paths to the game folder.

- **Steam**: `C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V`
- **Epic Games**: `C:\Program Files\Epic Games\GTAV`
- **Rockstar**: `C:\Program Files\Rockstar Games\Grand Theft Auto V`

Your singleplayer saves live here.

```
C:\Users\<user>\Documents\Rockstar Games\GTA V\Profiles
```

**TIP** - Rather than copying the whole 100+ GB game folder, just copy the loose files in the root of it (the `.dll`, `.asi`, `.exe` and `.txt` files). Those are the ones mods touch, and Steam/Epic can verify the game installation for you if something goes badly wrong.

## Script Hook V
[Script Hook V](https://www.dev-c.com/gtav/scripthookv/) is a library that allows users to create and use mods via GTA V's native script functions in custom ASI plugins. It is the most popular library from what I've found for GTA V mods. It also automatically closes GTA V if detected in GTA V Online mode to prevent accidentally launching it with mods enabled which is nice.

Many mods including the ones we will install in this guide require Script Hook V which is why we're going over this before installing any of them. Many mods depend on Script Hook V and its functions to work correctly.

### How to Install ScriptHookV
Head to the [official Script Hook V page](https://www.dev-c.com/gtav/scripthookv/).

![Downloading Script Hook V](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthookv_download.png)

1. **Download & Extract file using 7-Zip or similar**: Grab the **Download** link at the bottom of the page and extract the archive.
2. **Script Hook V Install Instructions**: The author's own install steps, which are worth reading. Copy `ScriptHookV.dll` into the game's main folder (where `GTA5.exe` lives), and use the included `dinput8.dll` as your ASI loader. If you already have an older ASI loader (`dsound.dll`), delete it first.
3. **Native Trainer**: I will be installing a separate trainer called "Simple Trainer", which I prefer over the built-in one.
    - Technically you can install both, but they use the same shortcut keys (IIRC), which results in both menus popping up and overlapping.
    - You may change the key bindings in the trainer's configuration file if needed.
    - **WARNING**: If you intend to change the key mappings, you will need to look up the virtual key code for the key you want and set that number in the config file. Read [Virtual Keys](#virtual-keys) for more info!

Once extracted, copy the files into your GTA V folder.

![Script Hook V Files In The Game Folder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthookv_explorer_install.png)

1. **Confirm path to GTA V game folder**: Make sure you're in the root of the game folder, the one with all the `.rpf` files and `GTA5.exe` in it.
2. **ScriptHookV.dll in main game folder**: The library itself, sits alongside the game files.
3. **I meant to remove Native Trainer, oops**: `NativeTrainer.asi` also got copied here. If you're planning on using a different trainer (like we are), you can safely delete this one to avoid two trainers fighting over the same keybinds.

**NOTE** - Script Hook V has to match your game version. After a GTA V update it will stop working until Alexander Blade releases a new build, and every script mod you have will stop working with it. This is normal and it's the single most common reason mods break.

### Other Plugins
Script Hook V on its own only handles ASI plugins written in C++. Most of the mods you'll actually want also need one or more of the plugins below, so it's worth installing them up front.

#### Script Hook V Nightly
When Rockstar patches GTA V, the official Script Hook V build breaks and you're stuck waiting for an update. **Nightly** builds are community-maintained versions that get updated much faster, and they're what a lot of people run these days, especially since BattlEye showed up.

##### How to install ScriptHookV Nightly
Nightly builds ship with their own readme, and it's worth actually reading because the install differs slightly from the official one.

![Script Hook V Nightly Install Instructions](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthook_install.png)

1. **Install Instructions**: Copy the contents of the `bin\` folder into the game's main folder (where `GTA5.exe` is). For most people that's it. The in-game anticheat gets disabled by the included `args.txt` usually.
2. **If BattleEye Anti-Cheat is enabled**: If BattlEye still pops up, the readme gives you two options. Either remove `GTA5_BE.exe` from the game folder and hit **Retry** when the launcher complains about missing files, or open the Rockstar Games Launcher, go to **Settings**, untick the **BattlEye** checkbox under GTA V, and add `-nobattleye` to the launch arguments.

**NOTE** - Nightly builds replace the official `ScriptHookV.dll` rather than sitting alongside it. Don't try to run both.

#### ScriptHookV DotNet
[Community Script Hook V .NET](https://www.gta5-mods.com/tools/scripthookv-net) (usually shortened to **SHVDN**) is an ASI plugin that lets mods be written in C# and other .NET languages. A huge number of the most popular GTA V mods are .NET mods, including the Crazy Drivers mod we're installing later.

![Script Hook V .NET Install Instructions](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/5mods_mod_install_instructions.png)

1. **Install Instructions**: The 5mods page spells out the three requirements - .NET Framework 4.8, the Visual C++ Redistributable for Visual Studio 2019 (x64), and the latest Script Hook V. Then you copy `ScriptHookVDotNet.asi`, `ScriptHookVDotNet2.dll` and `ScriptHookVDotNet3.dll` into your game directory.

If you don't already have .NET Framework 4.8, grab it from Microsoft first.

![Downloading .NET Framework 4.8](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/win_net_framework_download.png)

1. **Download & install if not already**: You want the **Runtime**, not the Developer Pack. The Developer Pack is for building applications and you don't need it.

![.NET Framework Already Installed](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/win_net_framework_install.png)

1. **I already have the framework installed**: If you're on a reasonably up-to-date Windows 10 or 11 install, you'll probably see this message saying 4.8 or later is already there. That's fine, just close it.
2. **Click if you need to install and continue**: Otherwise click **Continue** and let it install.

##### How to install ScriptHookV DotNet
The nightly builds of SHVDN are hosted on GitHub and are what most people use, since they keep pace with game updates.

![Downloading Script Hook V .NET](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthookvnightly_download.png)

1. **Download & Extract**: Grab the `.zip` from the **Assets** section of the latest release. You want the actual release zip, not the source code.
2. **Other versions you can choose to download**: The **Release list** on the left lets you roll back to an older build, which is handy if the newest nightly misbehaves.

Extract it and you'll get more files than you actually need.

![Extracted Script Hook V .NET Files](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthookvdotnet_explorer.png)

1. **Copy selected files to main GTA V game folder.**: You only need `ScriptHookVDotNet.asi`, `ScriptHookVDotNet.ini`, `ScriptHookVDotNet2.dll` and `ScriptHookVDotNet3.dll`. The `.pdb` files are debug symbols and the `Docs`/`Licenses` folders aren't needed.

Copy those into the root of your game folder.

![Script Hook V .NET Installed](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/scripthookvdotnet_explorer_installed.png)

1. **ScriptHookVDotNet files copied to main GTA V folder**: All four files sitting in the game directory alongside `ScriptHookV.dll`.

**NOTE** - `ScriptHookVDotNet2.dll` and `ScriptHookVDotNet3.dll` are two different API versions. Older mods target v2 and newer ones target v3, so keep both - they coexist happily and dropping one will break whichever mods depend on it.

#### Lua Plugin For Script Hook V
Lua is a powerful programming and scripting language and the [Lua Plugin for Script Hook V](https://www.gta5-mods.com/tools/lua-plugin-for-script-hook-v) allows users to create mods using Lua. It's **not needed** for the mods in this guide, but it's still common enough that plenty of older mods expect it.

To install, please perform the following steps.

1. Download the Lua Plugin from [here](https://www.gta5-mods.com/tools/lua-plugin-for-script-hook-v).
2. Extract the downloaded file.
3. Copy the `LUA.asi` file and the `scripts/` folder to your GTA V directory.

You'll notice some Lua plugins in `scripts/addins/`. That's the folder Lua-based mods get installed into. You may delete the default Lua plugins in that folder if you don't plan on using them.

## Where to Download Mods
There are two main places you'll be getting GTA V mods from.

- [**GTA5-Mods (5mods)**](https://www.gta5-mods.com/) - by far the biggest GTA V specific mod site. Most scripts, vehicles, and trainers live here.
- [**Nexus Mods**](https://www.nexusmods.com/grandtheftautovlegacy) - smaller selection for GTA V, but it's the one that works with Vortex.
- [TMC](https://moddingcommunity.com/grand-theft-auto-v/mods) - us, but new!

![Browsing GTA V Mods On Nexus Mods](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/nexus_browse.png)

1. **May need to switch to Enhanced.**: Note the **Legacy** in the page title. Nexus splits GTA V into *Grand Theft Auto V Legacy* and the Enhanced release, and mods are not interchangeable between them. If you're on Enhanced, switch pages.
2. **Browse and find mods to download & install!**: The category filters down the left (Scripts, Vehicles, Models and Textures, Maps, and so on) are the quickest way to narrow things down.

**TIP** - Always read the mod description and check the requirements before downloading. Nearly every GTA V script mod needs Script Hook V, many need SHVDN too, and "it didn't work" is almost always a missing dependency.

## How to Install Mods
There are two realistic ways to install mods in GTA V - **manually**, which is what the overwhelming majority of guides and mod authors assume, and through **Vortex**, which only works for mods hosted on Nexus Mods.

Manual is the one you'll use most. 5mods doesn't integrate with any mod manager, so if the mod you want is there (and it usually is), manual is your only option.

### Mods We're Installing
To keep this practical we're installing a few real mods rather than talking in the abstract.

#### Manual
We are installing the [Crazy Drivers](https://www.gta5-mods.com/scripts/crazy-npc-driver) mod which requires ScriptHookV (plus Nightly and DotNet versions) plus a separate trainer mod called [Simple Trainer](https://www.gta5-mods.com/scripts/simple-trainer-for-gtav).

Crazy Drivers turns every NPC driver in the city into a maniac, which makes it extremely obvious when the mod is working. Simple Trainer is a general purpose trainer menu that lets you spawn vehicles, change the weather, teleport, and so on - it's the tool I use to actually test whether other mods are doing anything.

#### Vortex
We are installing a simple [Field of View (FoV) changer](https://www.nexusmods.com/grandtheftautovlegacy/mods/1234). It's a small mod hosted on Nexus Mods, which makes it a good demonstration of the Vortex workflow.

### Manually (Most Common)
Let's start with **Simple Trainer**. Head to its [5mods page](https://www.gta5-mods.com/scripts/simple-trainer-for-gtav).

![Downloading Simple Trainer](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/5mods_trainer_dl.png)

1. **Download & Extract file using a program such as 7-Zip or WinRAR**: The big green **Download** button. The **All Versions** list underneath lets you grab an older release if the current one doesn't play nicely with your game version.
2. **Consider donating if you like the mod :)**: Most 5mods authors have a donation link on their profile. Modders do this for free, so throw them a few quid if a mod becomes part of your regular setup.

Extract the archive and take a look at what's inside.

![Extracted Simple Trainer Files](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/simpletrainer_explorer.png)

1. **Trainer mod file**: `TrainerV.asi` - the actual plugin. ASI files are loaded by the ASI loader you installed with Script Hook V.
2. **Trainer config file**: `trainerv.ini` - the settings and keybindings.
3. **Both files go into your main GTA V folder**: Not a subfolder. ASI plugins live in the root of the game directory.

Copy both files into your GTA V folder.

![Simple Trainer Installed](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/simpletrainer_explorer_installed.png)

1. **Simple Trainer files in main GTA V folder**: `TrainerV.asi` and `trainerv.ini` sitting alongside the game's own files.

Simple Trainer's keybindings are worth a look before you launch, particularly if you're running several mods.

![Simple Trainer Keybindings](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/simpletrainer_keybindings.png)

1. **Keybindings for Simple Trainer. You may need to change if you're using other mods that conflict**: Open `trainerv.ini` in a text editor and scroll to the `[KeyBindings]` section. The defaults are `F3` to open the menu and `F4` to hide it, with the number pad handling navigation. Every line has a comment telling you the default key, so changing one is straightforward.

Now for **Crazy Drivers**. Download it from [5mods](https://www.gta5-mods.com/scripts/crazy-npc-driver) and extract it the same way.

![Extracted Crazy Drivers Files](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/crazydriver_explorer.png)

1. **Mod file/plugin**: `CrazyDriver.dll` - a .NET mod, which is why we installed ScriptHookVDotNet earlier.
2. **Mod's config file**: `CrazyDriver.ini` for the mod's settings.
3. **Copy both files to your GTA V main folder's scripts/ folder. So "GTA V/scripts/CrazyDriver.dll"**: This is the important difference. `.asi` plugins go in the game root, but **.NET mods go in the `scripts` folder**. Create it if it doesn't exist.

That distinction catches people out constantly, so it's worth repeating.

- `.asi` files -> the **root** of your GTA V folder.
- `.dll` .NET mods -> the **`scripts`** folder inside your GTA V folder.

Launch the game and open the SHVDN console (the `~` key by default) to check the mod actually loaded.

![Crazy Drivers Loaded In The Console](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/ingame_console_confirm.png)

1. **Available commands you may run.**: The console accepts C# expressions and has a handful of built-in commands. `ListScripts()` is the one you want.
2. **Crazy Driver mod loaded and running!**: `CrazyDriver.dll CrazyDriver.CrazyDriver [running]` - the mod was found and started. If a mod isn't in this list, SHVDN never loaded it.

**TIP** - `Reload()` in that same console reloads every script in the `scripts` folder without restarting the game. It's a huge time saver when you're testing mods.

I ran outside and after a minute or so, I'd say the mod is working, lol:

![Crazy Drivers Working In-Game](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/ingame-confirmed.gif)

![Crazy Drivers Definitely Working](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/ingame_working.png)

### Using Vortex (Mod Manager)
[Vortex](https://www.nexusmods.com/vortex) is the official mod manager from Nexus Mods. GTA V support comes from a community extension, and it only works with mods hosted on Nexus - which for GTA V is a much smaller pool than 5mods. Still, it's a lot more convenient when the mod you want is there.

We have two dedicated guides on Vortex if you haven't set it up yet.

- [**How to Download & Install Vortex**](https://moddingcommunity.com/blog/how-to-download-install-vortex/)
- [**How to Use Vortex & The Basics**](https://moddingcommunity.com/blog/how-to-use-vortex-and-basics/)

First, tell Vortex to manage GTA V.

![Managing GTA V In Vortex](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_manage.png)

1. **Click add button or go to "Games" tab**: Either the **+** button in the sidebar or the **Games** tab.
2. **Search or find GTA V**: Type `grand theft` into the search bar.
3. **Click the "Manage" button**: Hover the **Grand Theft Auto V** tile and click **Manage**. Note it's marked **COMMUNITY**, meaning the extension is community-maintained rather than official. Don't confuse it with **Grand Theft Auto: The Trilogy** sitting next to it.

Vortex will ask which store you bought the game from.

![Choosing Your Game Store](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_game_platform.png)

1. **Choose where you have GTA V installed**: Steam, Epic Games Launcher, GOG, Origin, Uplay, Xbox, or Other. Vortex usually guesses correctly - it just wants confirmation, since folder structures differ between stores.
2. **Click to continue**: Click **Select**.

If Vortex can't find the install on its own, you'll get this instead.

![Game Not Discovered](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_manual_path.png)

1. **Click to select GTA V folder manually**: Click **Continue** and point Vortex at the folder containing `GTA5.exe`.

You may also run into this warning once the game is being managed.

![ScriptHookV False Positive](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_scripthook_false_positive.png)

1. **Ignore this error since it's likely a glitch and still works (3889 is present in both but different places)**: Vortex claims `ScriptHookV is outdated. The game is version 1.0.3889.0, the hook version 3889.0.1158.13`. Both numbers contain `3889`, just in different positions, so the version check is comparing them wrong. Mods worked fine for me regardless. Click **Close** rather than **Fix**.

Now grab a mod. Head to a mod page on Nexus Mods.

![Downloading A Mod With Vortex](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/nexus_download.png)

1. **Download using Vortex (Mod Manager)**: The orange **Vortex** button hands the download straight to the app.
2. **Download manually (Advanced)**: **Manual** downloads through your browser instead, if you'd rather install it by hand.
3. **Mod files mostly verified. Given upload date, downloads: Assumed safe**: The **Virus scan** box. This one reads *Some manually verified files* rather than a clean automated pass, but given the upload date and download count it's safe enough. It's always worth a glance.

If you do pick **Manual**, Nexus will offer you a choice of download speeds.

![Nexus Download Options](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/nexus_download_confirm.png)

1. **Click for slow download (free tier)**: Free accounts get throttled speeds and a short delay before each download. That's normal. Premium removes the wait, but the free tier works fine for the occasional mod.

Once installed, the mod shows up on the **Mods** page, which is also your hub for everything else Vortex offers.

![The Mods Page In Vortex](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_mod_enabled.png)

1. **Mod Status**: The **Status** drop-down - enable, disable, or uninstall a mod.
2. **Remove mod and/or additional options in drop-down menu**: **Remove** uninstalls, and the arrow opens the full actions menu (**Reinstall**, **Check for Updates**, **Manage File Conflicts**, **Open in File Manager**, **Open Archive**, **Refresh Content**, **Create Report**, and **Open on Nexus Mods**).
3. **Toggle columns**: The **gear** icon picks which columns are shown.
4. **Collections**: Manage installed collections.
5. **Browse mods**: Browse Nexus Mods from inside the app.
6. **Tools**: External programs and launch options.
7. **Health status**: Vortex's checks for your setup.
8. **Additional settings/preferences**: GTA V specific preferences.
9. **Drag and drop mod files here!**: You can drop an archive you downloaded manually straight onto this box and Vortex will install it.

The **Status** drop-down gives you three states.

![Mod Status Dropdown](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_mod_enabled_dropdown.png)

- **Enabled** - the mod is active and deployed to your game.
- **Disabled** - installed in Vortex but not deployed. The fastest way to work out which mod is breaking things.
- **Uninstalled** - removes the files but keeps the downloaded archive.

**Collections** are curated groups of mods published by other users, installable in one go.

![Browsing Collections](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_collections.png)

1. **Click to install collection (group of mods)**: **Add collection** installs everything in it. Handy if you want a full overhaul without researching 40 individual mods, though you are trusting whoever built it to have tested the combination.

![The Collections Page](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_collections_workshop.png)

1. **Workshop isn't used for GTA V in Vortex**: The **Workshop** tab is where you'd build and publish your own collections. It isn't used for GTA V, so you can ignore it - **Added Collections** and **Discover more collections** are the tabs that matter.

The **Tools** page lists external programs that run alongside the game.

![The Tools Page](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_tools.png)

1. **Will most likely just see OpenIV here**: OpenIV is the only tool the GTA V extension sets up by default. You can add your own with the **+** button, and pin up to five to the left menu.

**Preferences** holds the GTA V specific settings.

![The Preferences Page](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_preferences.png)

1. **Change if you'd like**: The **Mod Staging Folder** is where Vortex keeps mods before deploying them. This needs to be on the same drive as your game install.
2. **ScriptHookV false-positive is in notifications, so bug?**: **No deployment method available** showing up here appears to be tied to that same bogus ScriptHookV version check. Mods still deployed and worked for me, so it looks like a bug in the extension rather than a real problem.

Finally, the **Health check** page reviews your setup.

![The Health Check Page](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/vortex_healthy.png)

1. **Healthy status!**: A green **Health check passed** means Vortex is happy. If something's actually wrong it'll explain it here, which is a better first stop than digging through logs.

### Installing With The GameSpice App (Experimental)
There is another route, and it is ours. [**GameSpice**](https://gamespice.net) is our **open source** gaming platform (games, mods, servers and addons), and the [GameSpice App](https://gamespice.net/app) is its desktop home. It manages mods per game with **sandboxes**: named mod sets, each with its own load order and deploy method, switchable without re-downloading anything.

**It is experimental and only partly tested.** GTA V is in its supported games list, but none of the per-game mod deployments have been verified yet, so use it **alongside** Vortex, not instead of it. It is open source (GPL 3.0) on [GitHub](https://github.com/gamespice-platform/app); bugs and requests go in [the issue tracker](https://github.com/gamespice-platform/app/issues).

**Install it**

* **Linux**: one line, no root.

```bash
curl -fsSL https://gamespice.net/install.sh | sh
```

* **Windows**: `setup.exe` or `setup.msi` from the [releases page](https://github.com/gamespice-platform/app/releases). The portable build does not register the launcher or the `gs://` link handler.
* **macOS**: the `.dmg` from the same releases page.

**Add a mod**

The app does not download from 5mods (or another site this guide uses) itself, so you fetch the file the way you normally would and hand it over.

1. Download the mod archive from 5mods (or another site this guide uses) in your browser.
2. In the app, **import** it by dragging it onto the window or using the import dialog. It lands in your library as a local mod and is placed where the rules for GTA V say.

![GameSpice App importing a downloaded mod archive](https://raw.githubusercontent.com/modcommunity/how-to-install-mods-in-gta-v/main/images/gamespice-import-mod.webp)

3. Open the imported mods list to enable, disable and reorder mods.

![GameSpice App imported mods list](https://raw.githubusercontent.com/modcommunity/how-to-install-mods-in-gta-v/main/images/gamespice-local-mods.webp)

4. Put the mods in a sandbox to keep sets separate (for example a clean one and a modded one), then launch from the app.

![GameSpice App sandboxes](https://raw.githubusercontent.com/modcommunity/how-to-install-mods-in-gta-v/main/images/gamespice-sandboxes.webp)

**Scope:** `.asi` and `.dll` plugins go into the game root and scripts (`.lua`, `.cs`, or an archive of them) into `scripts`. Only direct deployment is offered. The app does not install Script Hook V or OpenIV for you, so set those up first as described above. Mods are for single player only: never go into GTA Online with mods deployed, and use the sandbox's purge to put the game folder back first.

## Other Tools
### GTA V Mod Manager from 5mods
[GTA V Mod Manager](https://www.gta5-mods.com/tools/gtav-mod-manager) is a community-made mod manager built specifically for GTA V, which makes it a decent alternative to Vortex given how many GTA V mods only exist on 5mods.

![GTA V Mod Manager On 5mods](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/5mods_gtav_modmanager.png)

1. **Community-made mod manager just for GTA V!**: Download it from the 5mods page. The preview shows the interface - a checklist of installed mods with **Enable All**, **Disable All**, and **Open Mod Folder** buttons, plus **Import Modded RPF** and separate **Single Player** / **GTA:Online** launch buttons.
2. **Consider donating if you like :)**: The author, Bilago, has a donation link if you find it useful.

After downloading and extracting, run the executable. You'll need to accept an agreement and specify your GTA V folder if it doesn't detect the path automatically. It may run under Wine on Linux, but I haven't tested that personally.

**NOTE** - Don't run two mod managers against the same install. Pick Vortex **or** GTA V Mod Manager and stick with it.

### OpenIV
[OpenIV](https://openiv.com/) is a completely different kind of tool. Rather than managing mods, it lets you open and edit the game's own archive files - the `.rpf` files that hold GTA V's models, textures, audio, and configuration. It's what you need for vehicle mods, texture replacements, map edits, and sometimes scripts.

It's also the tool that creates the `mods` folder, which is the safest way to mod GTA V. Instead of editing the real game archives, you edit copies inside `mods\` and the ASI plugin redirects the game to load those. Break something and you just delete the copy.

#### How to Install OpenIV
Head to [openiv.com](https://openiv.com/).

![Downloading OpenIV](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_download.png)

1. **Click to download installer**: The big green **Download now** button.
2. **Consider donating if you like :)**: OpenIV has been maintained for well over a decade, so there's a donate button if you want to support it.

Run the installer.

![OpenIV Language Selection](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_language.png)

1. **Change if needed**: English or Russian. More languages become available after installation.
2. **Click to continue**: Click **Continue**.

![OpenIV License Agreement](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_agreement.png)

1. **Read (or not)**: The End User License Agreement.
2. **Check to agree**: Tick **I accept the terms of this agreement**.
3. **Click to continue**: Click **Continue**.

![Choosing The OpenIV Installation](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_confirm.png)

1. **Configure and confirm**: **Install the OpenIV to this computer** is what you want. Leave **Run OpenIV after installation** ticked. The install path can't be changed.
2. **Creates an installer for another PC**: The second option just downloads an offline installer to move to a different machine.
3. **Click to continue**: Click **Continue**.

![Confirming The Download](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_yes.png)

1. **Click to continue**: It's a small download (around 20 MB), so click **Yes**.

![OpenIV Installing](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_installing.png)

1. **Give it time to install**: Shouldn't take long.

![OpenIV Installed Successfully](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_successful.png)

1. **Install successful!**: Installation completed.
2. **Click to continue**: Click **Close**.

#### Getting started
On first launch OpenIV asks which game and platform you're working with.

![Choosing Game And Platform](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_choose_platform.png)

1. **Pick your GTA V platform (Most will choose Windows)**: Click **Windows** on the **Grand Theft Auto V** row. OpenIV also supports GTA IV, Episodes from Liberty City, Max Payne 3, and Red Dead Redemption 2.

Next it needs to know where the game is installed.

![Choosing The GTA V Folder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_step1.png)

1. **Click to choose**: Click **Browse...**.

![Selecting The Game Folder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_gtav_folder.png)

1. **Steam path to main GTA V folder**: Navigate to `SteamLibrary\steamapps\common\Grand Theft Auto V` (or wherever yours lives).
2. **Click to select folder and continue**: Click **Select Folder**.

![Game Folder Confirmed](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_step1_success.png)

1. **Confirm GTA V folder**: The path should now be filled in.
2. **Make sure it's successful!**: You want the green `Successfully: GTA5.exe, version 1.0.3889.0 / OpenIV can work with this file.` message. If you get an error here, you've picked the wrong folder.
3. **Click to continue**: Click **Continue**.

![Backup Reminder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_install_backup.png)

1. **Back up your files!!!**: OpenIV reminds you to back up before editing, and it's right to. Editing archives is the most destructive thing in this whole guide.
2. **Click to continue**: Click **Continue**.

OpenIV opens read-only by default. To change anything you need edit mode.

![Enabling Edit Mode](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_edit_mode.png)

1. **Click "File" dropdown menu**: Open the **File** menu.
2. **Click to go into edit mode**: Click **Edit mode**.

Now, the single most important habit in OpenIV.

![Copy To Mods Folder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_archive_copy_mods_folder.png)

1. **Before editing an archive, make sure you click the "Copy to mods folder" button. This makes it so if your changes break the game, you can easily disable/revert the change without touching the game files.**: When you open an archive that isn't in `mods\`, OpenIV shows a red banner. Always click **Copy to "mods" folder** before making changes.

Do this every single time. Editing the real archives directly means a bad edit forces a full game file verification, whereas an edit inside `mods\` can be undone by deleting a file.

##### ASI Loader
For any of this to work, the game needs the ASI Loader and the OpenIV.ASI plugin installed. OpenIV can handle both.

![The ASI Manager Button](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_asi_manager_btn.png)

1. **Click to install ASI Manager files to GTA V main folder.**: OpenIV shows an **Install plugin for GTA V** banner with an **ASI Manager** button. Click it.

The first time you open it, OpenIV offers to create the `mods` folder.

![Creating The Mods Folder](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_mods_create.png)

1. **Change if you'd like**: Two options - **Show notification while editing archive outside of "mods" folder** (leave this on, it's the red banner from earlier) and **Allow edit mode only for archives inside "mods" folder** (turning this on is a good safety net if you're worried about editing the wrong thing).
2. **Click "Yes" to create "mods" folder**: Click **Yes**.

![The ASI Manager](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/openiv_asi_installs.png)

1. **You'll most likely want both of these installed!**: **ASI Loader** loads `.asi` plugins into the game process, and **OpenIV.ASI** is what makes the game read modified archives out of the `mods` folder. You need both.
2. **Only intended for singleplayer**: OpenIV warns that using modifications in GTA Online is unsupported and may get you banned. Take it seriously.
3. **Click after done to close**: Click **Close** when both are installed.

**NOTE** - `openCamera` is also listed here. It just extends the Rockstar Editor's free camera limits and is entirely optional.

## Notes
- We are not affiliated with [Rockstar Games](https://www.rockstargames.com/), Alexander Blade, the OpenIV team, or [Nexus Mods](https://www.nexusmods.com/). This guide was put together independently.
- Everything here was accurate at the time of writing. GTA V, Script Hook V, and the various plugins all update regularly, so the odd screenshot may drift out of date.
- Keep mods to **singleplayer only**. Rockstar bans for modded GTA Online sessions and there's no appeal worth relying on.
- Add mods a few at a time. When something breaks, you'll actually know what caused it.
- If you plan on switching between modded and vanilla regularly, it's worth keeping a copy of your unmodded loose files somewhere so you can swap them back quickly.

### Legacy vs Enhanced
This guide covers the **legacy edition** of GTA V. In March 2025, Rockstar released **GTA V Enhanced** as a completely separate install on PC, and I only had Legacy set up while writing this, so everything above was done on Legacy.

I was hoping the two would be close enough that one set of instructions would cover both. They're a lot closer than they were at launch, but they aren't the same. The general shape is identical - you still need an ASI loader and Script Hook V, `.asi` files still go in the game root, .NET mods still go in `scripts\`, and you still want a `mods` folder rather than editing the real archives. What changes is that every tool is a different build, and the mods themselves are not interchangeable.

Here's what's different at the time of writing.

* **Script Hook V** - the official build supports Enhanced now (there was a compatibility update in March 2026 targeting Enhanced build `1.0.1013.17`). Same tool, different download. You can't reuse the Legacy one.
* **ScriptHookVDotNet** - you'll want the [ScriptHookVDotNetEnhanced](https://github.com/dev-Akdelay/ScriptHookVDotNetEnhanced) fork rather than the nightly builds used above. It works as a drop-in replacement for both editions, and scripts built for Legacy generally run as-is unless they rely on their own memory patterns.
* **OpenIV.asi doesn't work on Enhanced at all.** It's been replaced by [OpenRPF](https://www.gta5-mods.com/tools/openrpf-openiv-asi-for-gta-v-enhanced), which does the same `mods` folder redirection. Setup differs slightly since you create `mods\update\` and copy `update.rpf` plus the `x64` folder in yourself.
* **Asset mods are not cross-compatible.** Legacy (gen8) files will crash Enhanced (gen9). Vehicles, maps, and textures have to be built for Enhanced or converted with CodeWalker, which rules out a big chunk of what's currently on 5mods.
* **FiveM doesn't support Enhanced**, which is a large part of why plenty of people went back to Legacy.

Simple texture, clothing, and sound swaps often carry over without much trouble. ENB presets and script mods generally need an Enhanced-specific update.

**NOTE** - I haven't tested any of the above myself since I only have Legacy installed, so treat the version numbers as approximate. Enhanced modding has moved quickly and is still moving, so check each tool's own page before installing anything.

If you're picking between the two purely for modding, Legacy is still the safer bet. It's what the overwhelming majority of mods target and what the tooling has over a decade of history with. Enhanced is the better-looking version if you mostly play vanilla.

### Virtual Keys
When changing key mappings in trainers or other mods, you'll need to use **virtual key codes** rather than the name of the key itself. These are the numbers Windows uses to identify each key on your keyboard, and they're what the config files expect.

Simple Trainer is a good example of this in practice.

![Simple Trainer Keybindings](https://github.com/modcommunity/how-to-install-mods-in-gta-v/raw/main/images/simpletrainer_keybindings.png)

1. **Keybindings for Simple Trainer. You may need to change if you're using other mods that conflict**: Look at the `[KeyBindings]` section. `MenuKey=114` is what opens the menu, and the comment next to it tells you that `114` means **F3**. If you wanted to open the menu with **F5** instead, you'd look up F5 in the table below and change the line to `MenuKey=116`.

Most mod authors are kind enough to leave comments like these in their config files, but plenty don't, which is where the full list comes in handy.

Below is the full list of codes. You can also find it on the [gta-modding website](https://www.gta-modding.com/iv/tutorials/virtual_key_codes.html).

<details>
<summary>Click to expand</summary>

| Code | Key |
| --- | --- |
| `1` | Left mouse button |
| `2` | Right mouse button |
| `3` | Control-break processing |
| `4` | Middle mouse button |
| `8` | Backspace |
| `9` | Tab |
| `12` | Clear |
| `13` | Enter |
| `16` | Shift |
| `17` | Ctrl |
| `18` | Alt |
| `19` | Pause |
| `20` | Caps lock |
| `27` | Escape |
| `32` | Spacebar |
| `33` | Page up |
| `34` | Page down |
| `35` | End |
| `36` | Home |
| `37` | Left arrow |
| `38` | Up arrow |
| `39` | Right arrow |
| `40` | Down arrow |
| `41` | Select |
| `42` | Print |
| `43` | Execute |
| `44` | Print screen |
| `45` | Insert |
| `46` | Delete |
| `47` | Help |
| `48` | 0 |
| `49` | 1 |
| `50` | 2 |
| `51` | 3 |
| `52` | 4 |
| `53` | 5 |
| `54` | 6 |
| `55` | 7 |
| `56` | 8 |
| `57` | 9 |
| `65` | A |
| `66` | B |
| `67` | C |
| `68` | D |
| `69` | E |
| `70` | F |
| `71` | G |
| `72` | H |
| `73` | I |
| `74` | J |
| `75` | K |
| `76` | L |
| `77` | M |
| `78` | N |
| `79` | O |
| `80` | P |
| `81` | Q |
| `82` | R |
| `83` | S |
| `84` | T |
| `85` | U |
| `86` | V |
| `87` | W |
| `88` | X |
| `89` | Y |
| `90` | Z |
| `96` | Numpad 0 |
| `97` | Numpad 1 |
| `98` | Numpad 2 |
| `99` | Numpad 3 |
| `100` | Numpad 4 |
| `101` | Numpad 5 |
| `102` | Numpad 6 |
| `103` | Numpad 7 |
| `104` | Numpad 8 |
| `105` | Numpad 9 |
| `106` | Numpad multiply (*) |
| `107` | Numpad add (+) |
| `108` | Numpad separator |
| `109` | Numpad subtract (-) |
| `110` | Numpad decimal (.) |
| `111` | Numpad divide (/) |
| `112` | F1 |
| `113` | F2 |
| `114` | F3 |
| `115` | F4 |
| `116` | F5 |
| `117` | F6 |
| `118` | F7 |
| `119` | F8 |
| `120` | F9 |
| `121` | F10 |
| `122` | F11 |
| `123` | F12 |
| `144` | Num lock |
| `145` | Scroll lock |
| `160` | Left shift |
| `161` | Right shift |
| `162` | Left control |
| `163` | Right control |

</details>


## Troubleshooting
- **Mods stopped working after a game update.** This is the normal state of affairs in GTA V. Script Hook V ties itself to a specific game build, so you'll need an updated (or nightly) build before anything works again.
- **The game crashes on startup.** Remove your most recently added `.asi` files and `scripts\*.dll` files, then add them back one at a time. `asiloader.log` in your game folder will often tell you which plugin failed.
- **A .NET mod does nothing.** Open the SHVDN console and run `ListScripts()`. If it isn't listed, check the `.dll` is in `scripts\` and not the game root, and that both `ScriptHookVDotNet2.dll` and `ScriptHookVDotNet3.dll` are present.
- **An .asi mod does nothing.** Check the file is in the game root (not `scripts\`) and that you have an ASI loader (`dinput8.dll`) installed. Having an old `dsound.dll` loader lying around alongside it will also cause problems.
- **BattlEye keeps launching.** See the [nightly install steps](#how-to-install-scripthookv-nightly) above - either remove `GTA5_BE.exe` or add `-nobattleye` to your launch arguments via the Rockstar Games Launcher.
- **Vortex says ScriptHookV is outdated when it isn't.** Compare the two version numbers it shows. If they both contain the same build number in different positions, it's the false positive described above and you can ignore it.
- **A trainer's keys don't work.** Two mods are probably fighting over the same keybind. Edit the trainer's `.ini` and change them.

## Conclusion
That's about it! You should now have Script Hook V and its plugins installed, a couple of mods running, and a reasonable idea of when to use manual installs versus a mod manager.

The short version - install **Script Hook V** first, add **ScriptHookVDotNet** if any of your mods are .NET based, remember that `.asi` files go in the game root while .NET `.dll` mods go in `scripts\`, and use **OpenIV's `mods` folder** whenever you're editing the game's own archives.

If you have any questions or feedback regarding this guide, please reply to its forum topic [here](https://forum.moddingcommunity.com/t/how-to-install-mods-in-gta-v-2025/510)! This guide will be worked and improved on over time.

Join our [Discord server](https://discord.moddingcommunity.com)!