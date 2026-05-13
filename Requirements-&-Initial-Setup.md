ACE acts as a powerful bridge and orchestrator, but it doesn't do all the heavy lifting alone. To manage the ESLification process from start to finish, ACE requires a few essential community tools to be installed on your system.

This page covers what you need to download and how to configure ACE for its first run.

# 🛠️ Required External Tools

Before launching ACE, ensure you have downloaded and extracted the following tools. You do not need to install them in the Fallout 4 directory; just place them somewhere accessible on your PC.

## 1. FO4Edit (xEdit)

* **Purpose:** xEdit is the core engine ACE uses to validate ESLification candidates, check record counts, check plugins for errors, update plugin headers, and safely compact FormIDs without corrupting your data.
* **Download:** [xEdit Mod Page](https://www.nexusmods.com/fallout4/mods/2737), [xEdit GitHub](https://github.com/TES5Edit/TES5Edit/releases) or for the latest version [xEdit Discord] (https://discord.gg/pF9U5FmD6w)
* **Install:**
    * To install xEdit just extract the archive into a folder on your disk
    * We will need the 64-bit version of xEdit ``xEdit64.exe``
    * Create a .bat file with the following content _(OPTIONAL: useful if you plan to use xEdit for other modding/patching needs)_

        ``xEdit64.exe -FO4 -IKnowWhatImDoing -autoload``

## 2. BSArch

* **Purpose:** Required for handling mod BA2 archives. ACE uses BSArch to extract .ba2 archives to a temporary folder, allowing safe renaming/patching of assets and config files, and then repackages them into a new archive when finished.
* **Download:** [BSArch CLI Mod Page](https://www.nexusmods.com/newvegas/mods/64745), or as BSArch is part of xEdit [xEdit GitHub](https://github.com/TES5Edit/TES5Edit/releases) or for the latest version [xEdit Discord] (https://discord.gg/pF9U5FmD6w)
* **Install:**
    * To install BSArch just extract the archive into a folder on your disk
    * We will need the 64-bit version of BSArch CLI ``BSArch64.exe``

## 3. Champollion

* **Purpose:** A Papyrus scripts decompiler. When a plugin is compacted, if its scripts use hardcoded FormIDs instead of variables those will break. ACE uses Champollion to decompile ``.pex`` scripts into readable source files so it can find and update the original FormIDs.
* **Download:** [Champollion Mod Page](https://www.nexusmods.com/skyrim/mods/35307) or [Champollion GitHub](https://github.com/Orvid/Champollion/releases)
* **Install:**
    * To install Champollion just extract the archive into a folder on your disk
    * We will need the CLI version of Champollion ``Champollion.exe``

## 4. Caprica

* **Purpose:** A Papyrus scripts compiler. Once ACE has successfully patched the decompiled scripts, it uses Caprica to recompile them back into ``.pex`` format for the game to read.
* **Download:** [Caprica Mod Page](https://www.nexusmods.com/fallout4/mods/7380) or [Caprica GitHub](https://github.com/Orvid/Caprica/releases)
* **Install:**
    * To install Caprica just extract the archive into a folder on your disk
    * We will need the ``Caprica.exe`` executable

_Note: The process of using Caprica with FO4 scrips is a bit convoluted but ACE abstracts all the complexity_

# ⚙️ Initial Setup (The Settings Tab)

When you launch ACE for the first time, your first stop should be the Settings Tab.

ACE features a multi-tab UI with extensive tooltips to guide you. Most settings are pre-set to safe default values for your convenience, but you must define the paths to your game and tools.

1. Open **ACE** and navigate to the **Settings** tab.
2. Set an Output/Workspace folder for ACE where it will be processing mods files
3. Choose your mod manager from the drop-down list
* For Vortex users:
    * Click on **Get Game/Mods Folders** for ACE to try and find required mods staging and game folder
    * In case ACE fails to find the folders choose them manually
* For MO2 users:
    * Point ACE to your MO2 executable path
    * Click on **Get Game/Mods Folders** for ACE to try and find required mods staging and game folder
    * In case ACE fails to find the folders choose them manually
2. **Fallout 4 Game Directory:** Point ACE to your main Fallout 4 installation folder (where `Fallout4.exe` is located).

3. **Tool Paths:** Set the executable file paths for the four tools listed above:
* FO4Edit.exe
* Bsarch.exe
* Champollion.exe
* Caprica.exe

4. **FormID Compacting Mode:** While in the settings, take note of this crucial option:
* **Save-safe mode:** Attempts to preserve ongoing save games by carefully selecting how it compacts.
* **Standard mode:** Forces ESLification regardless of the impact, which will break ongoing save games. (Use this if you are building a new load order for a new playthrough).

(Note: ACE is completely non-destructive. It keeps your game and mod folders free from changes by creating its own virtual copy of the Data folder via hard links for xEdit to use.)

# ⚠️ Crucial Pre-Flight Checks

Before moving to the Welcome Tab to scan for plugins, you must ensure your load order meets the following criteria:

🛑 **The 254 Plugin Limit**
You cannot use ACE to fix a load order that is already over the limit. xEdit will not be able to load your plugins if you currently have more than 254 active ESM/ESP plugins. You must disable some plugins in your mod manager to get below the 254 limit before ACE and xEdit can process them.

🩹 **Fix Existing Errors First**
Any errors or issues with your plugins should be fixed prior to attempting ESLification. If a plugin has missing masters or critical ITM/UDR errors, compacting it may cause the process to fail or carry those CTD-causing errors into your new ESL-flagged file. ACE runs pre- and post-compaction error checks to track this.