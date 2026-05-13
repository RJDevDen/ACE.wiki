# 🚧 Under construction

To understand why ACE is such a powerful tool, it helps to understand exactly what happens when you click "ESLify". ACE is not just a simple flag toggler; it is a complex, multi-stage pipeline that coordinates xEdit functions, file system operations, script compilation, and asset renaming.

Here is the step-by-step breakdown of the ACE pipeline.

**Phase 1: Pre-Flight Analysis & Backups**

Before a single byte of data is changed, ACE ensures the environment is safe.

1. **Dependency Mapping:** ACE scans your entire load order to find every active patch or plugin that relies on your target mod as a master. These dependent plugins must be loaded and patched simultaneously, or they will break.

2. **Error Checking:** ACE checks the plugin for unresolved errors. If a plugin is already broken (e.g., missing masters), ACE halts the process to prevent compounding the damage.

3. Backup Generation: ACE creates a complete, timestamped backup of the target plugin, its dependent patches, and all associated external assets (scripts, FaceGen, etc.) in a dedicated backup folder.

# Phase 2: Compaction & Record Updating (The xEdit Engine)

This is where the core FormID changes happen, utilizing xEdit's powerful background engine.

1. FormID Compaction: ACE shifts the FormIDs of the target plugin into the safe ESL range (xx000800 to xx000FFF).

2. Internal Reference Updating: As the IDs change, the xEdit engine automatically updates all internal references within the plugin (e.g., making sure an NPC's inventory still points to the correct, newly-compacted weapon ID).

3. External Patch Updating: ACE simultaneously updates all dependent patches found in Phase 1, changing their master references to match the new ESLified FormIDs of the parent mod.

# Phase 3: Asset Synchronization (The "ACE Magic")

This is where traditional manual ESLifying becomes a nightmare, and where ACE truly shines. Because FormIDs have changed, external files named after those IDs are now "orphaned." ACE fixes this automatically:

1. FaceGen Renaming: ACE scans the mod's meshes and textures folders. It finds any exported FaceGen data (.nif and .dds files) named after the old NPC FormIDs and renames them to match the new, compacted FormIDs. This prevents the infamous "Brown Face" bug.

2. Voice & Dialogue (IOVR Injection): Renaming voice files can be messy and break localization. Instead, ACE injects IOVR (Voice Override) records directly into the plugin. This seamlessly links the newly compacted dialogue FormIDs back to the original audio files, requiring zero changes to the actual .fuz or .wav files.

# Phase 4: Script & Framework Patching

Modern mods rely heavily on external configuration files and compiled scripts, which often contain hardcoded FormIDs.

1. Papyrus Script Decompilation: ACE scans the mod's .pex (compiled script) files. It decompiles them back into readable .psc source code.

2. FormID Replacement: It searches the source code for specific functions—like GetFormFromFile()—that reference the old FormIDs and updates them to the new ones.

3. Recompilation: ACE recompiles the scripts back into .pex format using the engine's Papyrus compiler.

4. Framework INI Patching: ACE scans for popular framework configuration files—such as Base Object Swapper (_BOS.ini), Spell Perk Item Distributor (_SPID.ini), and Mod Configuration Menu (MCM/Config) files. It parses the text, finds old FormID references, and safely replaces them with the new compacted IDs.

# Phase 5: ESL Flagging & Final Output

1. Header Flagging: With all records compacted and external files synchronized, ACE applies the ESL (Lightweight) flag to the plugin's header.

2. Verification: ACE runs a final pass to ensure no unresolved references were generated during the compaction process.

3. Cleanup: Temporary files generated during decompilation and analysis are cleared out, leaving you with a clean, perfectly ESLified mod that takes up zero slots in your standard load order limit.