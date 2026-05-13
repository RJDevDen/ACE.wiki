# ACE Wiki 🛠️

Welcome to the official documentation for ACE (Automated Compacting & ESLifier).

Bethesda's game engine has a hard limit of 254 active master and full plugin files (.esm / .esp). While Light plugins (ESL-flagged .esp) provide a way to bypass this limit, manually converting full plugins is notoriously difficult, time-consuming, and error-prone. Changing FormIDs creates a domino effect that breaks FaceGen data, mutes voice files, shatters Papyrus scripts, and corrupts configuration files.

ACE solves this. It is a fully automated, end-to-end orchestration solution that safely manages plugin compaction from start to finish.

## 🛡️ Why Use ACE?

* 100% Non-Destructive: ACE keeps your game and mod folders completely free from changes. It creates its own virtual copy of the Data folder using hard links and works on copies of your loose and BA2 asset files.
* Ready-to-Install Output: After processing, ACE packages the updated plugin and all patched assets into a brand new .zip archive ready to be installed via your Mod Manager.
* Smart Asset Patching: Automatically renames FaceGen/Voice files (or injects IOVR records), avoiding the dreaded "Brown Face" and silent NPC bugs.
* Papyrus Handling: Automatically decompiles, patches hardcoded FormIDs, and recompiles Papyrus scripts—whether they are loose or packed in a .ba2 archive.

### Supported Configs & Frameworks

ACE automatically detects and patches config files for the community's most popular frameworks:
* Mod Configuration Menu (MCM)
* RobCo Patcher
* Base Object Swapper (BOS)
* Spell Perk Item Distributor (SPID)
* Classic Holstered Weapons System (CHW)
* LooksMenu (Presets, Skins, and LUTs)
* Transfer Settlements (Blueprints)
* X-Cell / Addictol
* PipBoy Tabs
* Far Object LOD Improvement Project (FOLIP)
* Advanced Animation Framework (AAF)
* OCBP and OCBPC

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