# 🚧 Under construction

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

# Step 3: Scan Your Plugins

1. Navigate to the **Welcome** tab.

2. Click the refresh ⟳ button for ACE to scan your Data folder for any plugins which are deployed by your mod manager. That will highlight the potential candidates of ESP plugins.

3. Click on the **Candidates Validation** button which will start xEdit which will be assessing the plugins whether they can be ESLified (this is a rough estimate whether those can be ESLified and not guarantee).

4. When xEdit starts make sure all plugins are selected and click **OK** for the process to start.

5. Wait for the scan to complete (first time the scan might the a while).

6. Once the scan has finishes you can close xEdit and come back to ACE.

# Step 4: Select Plugins to Compact and ESLify

1. Go to the **Plugin Selection** tab.

2. You will see a list of your active plugins. ACE will help highlight plugins that are prime candidates for ESLification.

3. Check the boxes next to the plugins you wish to process.

# Step 5: Run the Job

1. Click the **Run ACE** button which will start xEdit which will start plugins ESLification and asset files patching one plugin at a time.

2. When xEdit starts make sure all plugins are selected and click **OK** for the process to start.

3. Do not interrupt the process. Depending on the quantity of plugins selected, the plugins records count, the size of the mods, their asset/config/script files, this can take anywhere from a few minutes to several hours.

4. Once the process has finishes you can close xEdit and come back to ACE.

5. At this point ACE will start packaging the ESLified plugins, their dependencies and any patched asset/config files into new mods archives in the Output folder.

# Step 6: Review Results & Install Mods

1. When the process finishes, you will be taken to the **Results** tab.

2. In the table on the left you will be able to see:
    * which plugins were successfully ESLified
    * which plugins were ESLified but had pre-existing errors which are known to cause CTDs
    * which plugins failed ESLification 

3. In the right pane check the log file for details why certain plugins failed ESLification.

Note: If you click on a plugin its name will automatically be populated in the search bar of the log viewer.

4. Next, you can choose to either install all the successfully ESLified mods to your mod manager mods staging folder, or do them one at a time via the table in the left pane.

5. Alternatively, by clicking on any of the mod zip files, or by clicking on the **Output Folder** button ACE will take you to the Output folder where all the new mods zip files are located and you can install them manually in your mod manager as any other manually installed mod.

6. Once you have the mods you want installed via ACE there are few more steps on the mod manage side:
    * For Vortex users
        * When you start Vortex and do **Deploy Mods** it will detect the new mods been added to its mods staging folder
        * Accept any warnings about files changed on this (as that is what happens when you directly extract a mod in Vortex's mods staging folder)
        * The new mods may have to be enabled in Vortex and **Deploy Mods** started
        * When prompted about files conflicts make sure the new mods files are loaded after any other conflicting files
    * For MO2 users
        * TBC

# Step 7: Final Steps

1. Re-enable any plugins you temporarily disabled in Step 1.

2. Sort your load order.

3. Start Fallout 4 and test your game! Verify that the compacted mods (and any related faces, voices, or quests) are functioning correctly.