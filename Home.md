# ACE Wiki 🛠️

Welcome to the official documentation for **ACE (Automated Compacting & ESLifier)**.

Bethesda's game engine has a hard limit of 254 active master and full plugin files (.esm / .esp). While Light plugins (ESL-flagged .esp) provide a way to bypass this limit, manually converting full plugins is notoriously difficult, time-consuming, and error-prone. Changing FormIDs creates a domino effect that breaks FaceGen and Voice files, shatters Papyrus scripts, and corrupts configuration files.

ACE solves this. It is a fully automated, end-to-end orchestration solution that safely manages plugin compaction from start to finish.

## 🛡️ Why Use ACE?

* **100% Non-Destructive:** ACE keeps your game and mod folders completely free from changes. It creates its own virtual copy of the Data folder using hard links and works on copies of your plugins and creates copies of the mods loose and BA2 asset files.
* **Ready-to-Install Output:** After processing, ACE packages the ESLified plugin, its patched dependent plugins, and all patched asset and config files into a brand new mod .zip archive ready to be installed via your Vortex or MO2 mod manager.
* **Smart Asset Patching:** Automatically renames FaceGen/Voice files (or injects **IOVR Overwrite FileName FormID** records), avoiding the dreaded "Brown Face" and silent NPC bugs.
* **Papyrus Handling:** Automatically decompiles, patches hardcoded FormIDs, and recompiles Papyrus scripts—whether they are loose or packed in a .ba2 archive.

### Supported Configs & Frameworks

ACE automatically detects and patches config files for the following frameworks:
* _Mod Configuration Menu (MCM)_
* _RobCo Patcher_
* _Base Object Swapper (BOS)_
* _Spell Perk Item Distributor (SPID)_
* _Classic Holstered Weapons System (CHW)_
* _LooksMenu (Presets, Skins, and LUTs)_
* _Transfer Settlements (Blueprints)_
* _X-Cell / Addictol_
* _PipBoy Tabs_
* _Far Object LOD Improvement Project (FOLIP)_
* _Advanced Animation Framework (AAF)_
* _OCBP and OCBPC_

## 📚 Documentation Directory
(Note: Use the sidebar on the right to navigate, or click the links below)

### 1. Getting Started

* [Requirements & Initial Setup](https://github.com/RJDevDen/ACE/wiki/Requirements-&-Initial-Setup) - Setting up xEdit, BSArch, Champollion, and Caprica.
* [General Warnings & Disclaimers](https://github.com/RJDevDen/ACE/wiki/General-Warnings-&-Disclaimers) - Crucial things to know before you start compacting (Engine bugs, DLL warnings, and update risks).

### 2. Using ACE

* [The ACE User Interface](https://github.com/RJDevDen/ACE/wiki/ACE-User-Interface) - A guide to the Welcome, Settings, Plugin Selection, Results, and Support tabs.
* [How to Compact a Mod](https://github.com/RJDevDen/ACE/wiki/How-to-Compact-a-Mod) - A step-by-step walkthrough of the scanning, validation, and ESLification process.
* [Save-Safe vs Standard Mode](https://github.com/RJDevDen/ACE/wiki/Save%E2%80%90Safe-vs-Standard-Mode) - Understanding FormID compacting modes and how they affect your save games.

### 3. Advanced Technical Information

* [Record Types & Compacting Risks](https://github.com/RJDevDen/ACE/wiki/Record-Types-&-Compacting-Risks) - A detailed breakdown of the dangers associated with compacting specific records (New Worldspaces, Cells, NavMeshes, Precombines, etc.).
* [How ACE Works (The Process Flow)](https://github.com/RJDevDen/ACE/wiki/How-ACE-Works-(The-Process-Flow)) - A behind-the-scenes look at the step-by-step job ACE sends to xEdit.

### 4. Help & Support

* [Troubleshooting & FAQ](https://github.com/RJDevDen/ACE/wiki/Troubleshooting-&-FAQ) - Solutions to common errors.
* [How to Report a Bug (Support Bundles)](https://github.com/RJDevDen/ACE/wiki/How-to-Report-a-Bug-(Support-Bundles)) - How to use the Support Tab to generate a bundle for bug reports.