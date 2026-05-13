While ACE automates the difficult parts of FormID patching, it cannot fix inherent Bethesda Creation Engine bugs. Different record types carry vastly different levels of risk when compacted.

Understanding these distinctions is crucial. Some records are perfectly safe, some require manual fixes in the Creation Kit, and some trigger fatal, unfixable engine bugs.

# 🔴 High Risk (Heavy Discouraged)

Compacting these records often triggers fundamental engine bugs or breaks baked binary files. **Avoid ESLifying plugins that add or heavily modify these records unless you are prepared to regenerate data in the Creation Kit.**

* **New Worldspaces (WRLD):** Compacting these FormIDs severs the link to existing Level of Detail (LOD) files, requiring a complete regeneration via xLODGen. Most importantly, it triggers the Creation Engine's fatal CELL override bug: if any later plugin or patch attempts to modify these new exterior cells, the engine will fail to read the override, resulting in broken geometry, visual glitches, and crashes.

* **New Interior Cells (CELL):** The Creation Engine has a fatal, unfixable bug regarding ESL-flagged cells. If a plugin adds a new cell and any patch or mod loaded after it attempts to modify that cell, the engine fails to read the override. This results in broken precombines, infinite loading screens, and crashes.

* **Precombines/Previs (XCRI/VISI):** Compacting FormIDs permanently breaks existing Precombine `.nif` and Previs `.uvd` files because the original IDs are baked directly into their internal binary data. If you ESLify this plugin, you must regenerate Precombines and Previs in the Creation Kit; otherwise, your game will experience severe flickering and crashes.

Note: The **Plugin Selection** tab in ACE is set by default to hide the plugins with high risk records

# 🟡 Moderate Risk (Proceed with Caution)

These records either require manual touch-ups after compacting or are highly susceptible to breaking if you install new patches for the mod in the future.

**The Physical World & Pathing**

* **New NavMeshes (NAVM):** Compacting changes the FormIDs of these new NavMeshes. Even with xEdit's automated reference updating, NavMesh **Edge Links** (connections between cells) are notoriously fragile and prone to breaking during FormID changes. If you ESLify this plugin, you will likely need to open it in the Creation Kit and run **Finalize Navmeshes** to restore NPC pathing and prevent open-world crashes.

* **Existing NavMeshes:** While modifying a vanilla NavMesh doesn't change its base FormID, it often involves injected edge links or deleted NavMeshes (UDRs). If the plugin also adds new connected NavMeshes, compacting it can sever the edge links between the vanilla and new cells, requiring repairs in the Creation Kit.

* **References (REFR):** (e.g., placing objects into the world). ACE actively runs pre- and post-compaction error checks to ensure internal plugin stability. However, if these references are part of a Worldspace or Cell Precombine, compacting them will sever the optimization, requiring Precombine regeneration.

**The "Future Patch" Problem (ACE Handles, but future mods won't)**

ACE successfully patches the following records internally. However, the risk lies in future modding: if you download a new patch or add-on for this mod later, that new patch will look for the original, uncompacted FormIDs, which can cause instant startup crashes.

* **NPCs:** ACE automatically renames the external FaceGen meshes and textures to match the newly compacted FormIDs, preventing the "Brown Face" bug.
    * **Risk:** A future patch altering this NPC (like a custom hair overhaul) will crash the game.

* **Voice Lines / Dialogue:** ACE injects IOVR (Voice Override) records into the plugin, keeping the new compacted FormIDs seamlessly linked to the original audio files without needing to physically rename voice files.
    * **Risk:** Future uncompacted patches altering dialogue will fail to find the new IDs.

* **Papyrus Scripts:** ACE automatically decompiles, updates hardcoded FormIDs (like GetFormFromFile calls), and recompiles the .pex scripts.
    * **Risk:** Future mods relying on the original script properties will break.

* **Quests:** ACE fixes associated Papyrus scripts (like Quest Fragments) and xEdit updates dependent plugins.
    * **Risk:** Future patches/add-ons searching for original Quest FormIDs will break routing and crash on startup.

* **Scenes:** ACE handles the heavy lifting by updating associated scripts (Scene.Start() calls) and renaming localized voice files.
    * **Risk:** Future patches looking for original Scene FormIDs will cause startup crashes.

Fix to "Future Patch" issue is when installing new patches (which rely on the original mod plugin) to redo the ESLification. Same goes for updating the already ESLified mods.

# 🟢 Low Risk (Generally Safe)

These records are generally completely safe to compact and ESLify.

* **Existing Worldspaces (e.g., Commonwealth):** Because the base Worldspace belongs to a master file (like Fallout4.esm), its underlying FormID cannot be compacted. ESLifying these plugins is safe and will not break LOD filenames or trigger the CELL override bug, provided the mod does not contain other risky records (like new Precombines or Navmeshes).

* **Existing Interior Cells (e.g., vanilla buildings):** Because the base Cell belongs to a master file, its underlying FormID cannot be compacted. ESLifying these plugins avoids the CELL override bug, provided the mod does not break Precombines.

* **Global Variables (GLOB):** Internal data values (like custom economy tweaks or toggles) do not rely on external files and are completely safe to compact.

* **Texture Sets (TXST):** Internal records that point the engine to standard texture (.dds) file paths. Because their FormIDs do not dictate external file names, compacting them is completely safe and will not break visuals (as long as dependent patches are compacted simultaneously).