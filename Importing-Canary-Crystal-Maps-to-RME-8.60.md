# 🗺️ Importing Canary/Crystal Maps to RME 8.60

> **Complete guide to downgrade and import maps from Canary or Crystal Server to TFS 1.8 Downgrade 8.60**

---

## 📋 Overview

This tutorial will guide you through the process of importing maps from **Canary** or **Crystal Server** (modern TFS forks) into the **RME-CLIENTID** editor for use with **TFS 1.8 Downgrade 8.60**.

### What you'll need:

- ✅ RME-CLIENTID (modified map editor)
- ✅ CipSoft 8.60 client files (SPR/DAT)
- ✅ Source map from Canary or Crystal Server
- ✅ Patience (import can take 1-2 minutes)

---

## 🔧 Step 1 — Download and Setup RME-CLIENTID

### 1.1 Download RME-CLIENTID

**Repository**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)  
**Releases**: [github.com/Mateuzkl/RME-CLIENTID/releases](https://github.com/Mateuzkl/RME-CLIENTID/releases)

1. Go to the **Releases** page
2. Download the latest version (`.zip` or `.7z`)
3. Extract all files to a folder (e.g., `C:\RME-CLIENTID\`)

### 1.2 Download CipSoft Client Files

**Repository**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)

1. Download the **SPR** and **DAT** files from the repository
2. Extract them to the RME folder (same folder as `RME.exe`)

> ⚠️ **Important**: Use **CipSoft client files only** — do NOT use OTC client files

---

## ⚙️ Step 2 — Configure RME

### 2.1 Launch RME

1. Open `RME.exe` from the folder where you extracted it

### 2.2 Configure Preferences

1. Go to **Preferences** (or **Configurações** in Portuguese)
2. Select **Client Version**: `8.60`
3. **Uncheck** the option: `Check File Signatures`
4. Select the **CipSoft SPR/DAT** files you downloaded in Step 1.2
5. Click **Apply**, then **OK**

### Visual Reference:

```
Preferences
├── Client Version: 8.60
├── ☐ Check File Signatures (UNCHECKED)
├── Client Data Directory: [path to SPR/DAT files]
└── [Apply] [OK]
```

---

## 📥 Step 3 — Import the Map

### 3.1 Create a New Map

1. Go to **File → New**

### 3.2 Import Canary/Crystal Map

1. Go to **File → Import → Import Map**
2. Browse and select your Canary or Crystal `.otbm` map file
3. Click **Open**

### 3.3 Wait for Import

- ⏱️ Import time: **1-2 minutes** (depending on map size and PC specs)
- ⚠️ If dialog boxes appear, click **OK** and wait for the process to finish
- 🔄 Do NOT close RME during import

---

## ✅ Step 4 — Verify and Save

### 4.1 Verify Map Version

1. Press **Ctrl + P** (Map Properties)
2. Confirm the version is set to **8.6**
3. If not, change it to `8.6` and click **OK**

### 4.2 Save the Map

1. Go to **File → Save As** (or press **Ctrl + Alt + S**)
2. Choose a filename ending in `.otbm` (e.g., `world.otbm`)
3. Click **Save**

> ✅ Your map is now saved in 8.60 format!

---

## 🐉 Step 5 — Add Monsters and NPCs

### 5.1 Configure Creatures in RME

Monsters and NPCs won't appear in the editor palette by default. You need to register them manually.

#### 5.1.1 Locate `creatures.xml`

1. Navigate to: `%APPDATA%\RME\` (Windows)
   - Press **Win + R**, type `%appdata%`, press Enter
   - Open the `RME` folder
2. Open `creatures.xml` in a text editor (Notepad++, VSCode, etc.)

#### 5.1.2 Add Creature Entries

Add entries for each monster and NPC you want to appear in the palette:

```xml
<creature name="Dragon" type="monster" />
<creature name="Demon" type="monster" />
<creature name="Rashid" type="npc" />
```

#### 5.1.3 Save and Restart RME

1. Save `creatures.xml`
2. Close and reopen RME
3. Creatures will now appear in the **Creatures Palette**

---

## 🗺️ Step 6 — Import Spawn Data

Even after adding creatures to the palette, they won't appear on the map yet. You need to import spawn data.

### 6.1 Locate Spawn Files

From your **Canary** or **Crystal** server, locate:

- `data/world/yourmap-spawn.xml` (or `monster.xml`)
- `data/world/yourmap-npc.xml` (or `npc.xml`)

### 6.2 Merge Spawn Files

You need to combine both files into a single `world-spawn.xml`:

#### Option A: Manual Merge

1. Open both `monster.xml` and `npc.xml` in a text editor
2. Copy all `<spawn>` entries from both files
3. Create a new file called `world-spawn.xml`
4. Paste all entries into the new file
5. Ensure the XML structure is valid:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- Monster spawns -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>
    
    <!-- NPC spawns -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
</spawns>
```

#### Option B: Use a Script (Advanced)

If you have many spawns, consider writing a script to merge them automatically.

### 6.3 Place Spawn File

1. Copy `world-spawn.xml` to your server's `data/world/` folder
2. Replace the old spawn file if it exists

### 6.4 Reload RME

1. Close RME
2. Reopen RME
3. Open your map (`world.otbm`)
4. Monsters and NPCs should now appear on the map! 🎉

---

## 🛠️ Troubleshooting

### Problem: Creatures don't appear in the palette

**Cause**: `creatures.xml` not configured  
**Solution**: Follow Step 5.1 to add creature entries manually

### Problem: Creatures appear in palette but not on the map

**Cause**: Spawn data not imported  
**Solution**: Follow Step 6 to merge and import spawn files

### Problem: Map import fails or crashes

**Cause**: Incompatible client files or corrupted map  
**Solution**:
- Verify you're using **CipSoft SPR/DAT** files (not OTC)
- Try importing a smaller test map first
- Check RME logs for error messages

### Problem: Items appear as "?" or invisible

**Cause**: Item IDs don't exist in 8.60 client  
**Solution**:
- Some modern items from Canary/Crystal don't exist in 8.60
- Manually replace them with equivalent 8.60 items in RME

### Problem: Map version is wrong after import

**Cause**: RME didn't auto-detect version  
**Solution**: Press **Ctrl + P** and manually set version to `8.6`

---

## 📌 Important Notes

### ⚠️ Compatibility Warnings

- 🔴 **Modern items**: Items added after client 8.60 will not display correctly
- 🔴 **Custom sprites**: Custom sprites from Canary/Crystal won't work unless you add them to your 8.60 client
- 🟡 **Spawn rates**: You may need to adjust spawn times for balance
- 🟢 **Terrain and structures**: Generally import without issues

### 💡 Pro Tips

1. **Backup everything**: Always keep a copy of the original map before importing
2. **Test incrementally**: Import a small section first to verify the process works
3. **Document changes**: Keep notes on any manual adjustments you make
4. **Use version control**: Track your map changes with Git
5. **Verify spawns**: Walk through the map in-game to ensure spawns are correct

---

## 📦 Post-Import Checklist

After importing your map, verify:

- [ ] Map loads without errors in RME
- [ ] Map version is set to 8.6
- [ ] Terrain and structures look correct
- [ ] Creatures appear in the palette
- [ ] Spawns are visible on the map
- [ ] Teleports and doors work correctly
- [ ] Quest items are in the right places
- [ ] ActionID and UniqueID values are preserved
- [ ] Map saves successfully as `.otbm`

---

## 🔗 Additional Resources

- **RME-CLIENTID Repository**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **CipSoft Client Files**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)
- **TFS 1.8 Downgrade Repository**: [github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **Map Conversion Tutorial**: [ServerID to ClientID Guide](Map-Conversion-Tutorial-‐-ServerID-to-ClientID)

---

## ❓ Need Help?

If you encounter issues during the import process:

1. **Check this tutorial** for common problems
2. **Search existing issues** on GitHub
3. **Open a new issue** with:
   - Source server (Canary or Crystal)
   - Map size and complexity
   - Error messages or screenshots
   - Steps to reproduce the problem

👉 [Open an Issue on GitHub](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

<div align="center">

**Made with 💜 by [Mateuzkl](https://github.com/Mateuzkl)**

</div>
