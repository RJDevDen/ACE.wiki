This guide walks you through the practical, step-by-step process of using the Automated Compacting Engine (ACE) to safely compact and ESLify plugins in your Fallout 4 load order.

Before starting, ensure you have completed the [Requirements & Initial Setup](https://github.com/RJDevDen/ACE/wiki/Requirements-&-Initial-Setup).

# Step 1: Preparation

1. **Check your Plugin Count:** ACE relies on xEdit, which is bound by the Bethesda engine limit. If you have more than 254 active ESM/ESP plugins, xEdit will fail to load.
    * Fix: Temporarily disable some active plugins in your mod manager (MO2/Vortex) until you are under the 254 limit. (You can re-enable them after you process some with ACE).

2. **Resolve Errors:** Ensure the plugins you want to compact do not have missing masters, CTD errors, or severe unpatched conflicts. Garbage-in means garbage-out.

3. **Close Applications:** Ensure Fallout 4, your Mod Manager, and xEdit are completely closed before running ACE to prevent file locking issues.

# Step 2: Configure ACE Settings

1. Launch the ACE application.

2. Navigate to the **Settings** tab.

3. Verify all paths are provided.

4. **Choose your Mode:** Select either Save-Safe Mode (skips compacting if it breaks ongoing saves i.e. ESLification for plugin will fail if conflict is found) or Standard Mode (forces compaction, breaking ongoing saves but maximizing ESLification potential).

# Step 3: Scan Your Load Order

1. Navigate to the **Welcome** tab.

2. Click the refresh ⟳ button for ACE to scan your Data folder for any plugins which are deployed by your mod manager. That will highlight the potential candidates of ESP plugins.

3. Click on the **Candidates Validation** button which will start xEdit which will be assessing the plugins whether they can be ESLified (this is a rough estimate whether those can be ESLified and not guarantee).

4. When xEdit starts make sure all plugins are selected and click **OK** for the process to start.

5. Wait for the scan to complete (first time the scan might the a while).

6. Once the scan had finishes you can close xEdit anc come back to ACE.

# Step 4: Select Plugins to Compact

1. Once the scan is complete, move to the Plugin Selection tab.

2. You will see a list of your active plugins. ACE will help highlight plugins that are prime candidates for ESLification (e.g., plugins with under 2048 records).

3. Select your targets: Check the boxes next to the plugins you wish to process.
    * Tip: If you select a plugin that is a "master" for other patches lower in your load order, ACE will automatically identify and handle those dependent patches so they don't break.

# Step 5: Run the Job

1. Click the Run (or Start) button.

2. ACE will now take over. You will see progress indicators as it orchestrates the workflow:
    * Creating the virtual data folder.
    * Sending the compaction job to xEdit.
    * Extracting archives, decompiling scripts, and patching FormIDs in FaceGen, Voice, and config files.
    * Recompiling scripts and repackaging the .ba2 archives.

3. Do not interrupt the process. Depending on the size of the mods and scripts, this can take anywhere from a few seconds to several minutes.

# Step 6: Review Results & Install

1. When the process finishes, you will be taken to the Results tab.

2. Review the Log: Carefully check which plugins succeeded and which failed. If a plugin failed, ACE will provide a reason (e.g., "Too many records", "Pre-existing errors", or "Unpatchable FormID references").

3. Locate the Output: ACE will place the successfully processed .esp and .ba2 files into a dedicated Output Folder (usually defined in your settings).

4. Install the New Files: * MO2 Users: Zip the contents of the ACE Output folder and install it as a new mod, or create an empty mod, open it in Explorer, and paste the output files inside. Ensure it overwrites the original mod files.

Vortex Users: Drop the output files into your mod staging folder, replacing the original files, and redeploy.

# Step 7: Final Steps

1. Re-enable any plugins you temporarily disabled in Step 1.

2. Sort your load order using LOOT.

3. Boot up Fallout 4 and test your game! Verify that the compacted mods (and any related faces, voices, or quests) are functioning correctly.