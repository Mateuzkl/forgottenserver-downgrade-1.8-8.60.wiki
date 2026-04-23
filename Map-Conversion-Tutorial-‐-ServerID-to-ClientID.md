# 📋 Map Conversion Tutorial — ServerID to ClientID

> **For use with TFS 1.8 Downgrade 8.60 (ClientID-only base)**

---

## 🧬 Understanding the ClientID System

The **TFS 1.8 Downgrade 8.60** base uses **ClientID exclusively** — this means that all items in the map, Lua scripts, and database use the ID that appears in the client, **without any ServerID/ClientID conversion layer**.

### Why is this important?

| Traditional TFS (ServerID) | TFS 1.8 Downgrade (ClientID) |
|:---------------------------|:-----------------------------|
| Uses internal ServerID for items | Uses ClientID directly from `.dat` file |
| Requires ServerID ↔ ClientID mapping | No mapping needed — what you see is what you get |
| Map editors use ServerID | Map editors use ClientID |
| Complex debugging | Simple debugging — IDs match the client |

### ⚠️ Critical Information

🔴 **This base does NOT use ServerID** — any map in standard TFS format will cause bugs and crashes  
🔴 **Lua scripts, database, and OTBM** must all use ClientID  
🟢 **After conversion**, all IDs you see in the client are the same as those used on the server  
🟢 **RME-CLIENTID** is already configured to work with this system

---

## 🔧 Method 1 — Automatic Conversion Tool (Recommended)

The fastest and most reliable way to convert your map is using the **OTLand automatic conversion tool**.

### Step-by-step:

1. **Download the tool**  
   👉 [otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)

2. **Place your `.otbm` file**  
   Copy your map file into the `input_folder` directory

3. **Run the converter**  
   Execute `autorun.bat` (Windows) or the equivalent script for your OS

4. **Select conversion option**  
   In the menu that appears, select the option to **convert to ClientID**

5. **Retrieve converted map**  
   The converted map will appear in the `output_folder` directory

6. **Verify and save**  
   Open the converted map in **RME-CLIENTID** and save it normally

### ✅ Advantages

- **Batch processing**: Convert multiple maps at once
- **Fast**: Processes large maps in seconds
- **Automated**: No manual intervention required

### ⚠️ Known Limitations

- In approximately **~1% of cases**, some tiles may be incorrectly converted
- **Always review your map** after conversion, especially:
  - Spawn areas
  - Quest chests and containers
  - Custom scripted items
  - Teleports and special tiles

---

## 🔧 Method 2 — RME-CLIENTID (Map Editor)

If you prefer to convert directly through the map editor, use the modified RME version.

### Step-by-step:

1. **Download RME-CLIENTID**  
   👉 [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)

2. **Open your map**  
   Launch RME-CLIENTID and open your `.otbm` file normally

3. **Convert to ClientID**  
   Go to: **File → Convert to Client ID**

4. **Save the map**  
   Save the converted map with a new name (recommended)

5. **Deploy to server**  
   Copy the converted map to your server's `data/world` folder

### ✅ Advantages

- **Visual verification**: See changes in real-time
- **Manual control**: Fine-tune specific areas if needed
- **Integrated workflow**: Edit and convert in one tool

### ⚠️ Considerations

- Slower than the automatic tool for large maps
- Requires manual processing for each map file

---

## 🗺️ Using RME-CLIENTID for Map Editing

Once your map is converted, you should **always use RME-CLIENTID** for editing.

### Why?

- Standard RME uses ServerID and will corrupt your ClientID map
- RME-CLIENTID is specifically configured for this system
- Item IDs will match exactly what you see in the client

### Download

👉 **[RME-CLIENTID on GitHub](https://github.com/Mateuzkl/RME-CLIENTID)**

---

## 📦 Post-Conversion Checklist

After converting your map, verify the following:

- [ ] **Spawn points** — Check that monsters spawn correctly
- [ ] **Quest items** — Verify quest chests contain the correct items
- [ ] **Teleports** — Test all teleport destinations
- [ ] **Doors and keys** — Ensure door IDs match key IDs
- [ ] **Custom items** — Check any scripted or special items
- [ ] **Container contents** — Verify items inside containers (backpacks, chests, etc.)
- [ ] **Ground tiles** — Look for any visual glitches or missing tiles
- [ ] **Action/Unique IDs** — Confirm ActionID and UniqueID assignments are intact

---

## 🛠️ Troubleshooting

### Problem: Items appear as "?" or invisible

**Cause**: Item ID doesn't exist in the client's `.dat` file  
**Solution**: 
- Verify you're using the correct client version (8.60)
- Check if the item ID is valid in your `.dat` file
- Use RME-CLIENTID to replace with a valid item

### Problem: Server crashes on map load

**Cause**: Map still contains ServerID references  
**Solution**:
- Re-convert the map using Method 1 or Method 2
- Ensure you're using the converted `.otbm` file, not the original

### Problem: Monsters don't spawn

**Cause**: Spawn XML files may reference incorrect item IDs  
**Solution**:
- Check `data/world/yourmap-spawn.xml`
- Verify monster names match your `data/monsters/` definitions

### Problem: Quest items are wrong

**Cause**: Container contents weren't properly converted  
**Solution**:
- Manually verify quest chests in RME-CLIENTID
- Update item IDs to match ClientID values

---

## 📌 Additional Resources

- **GitHub Repository**: [forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **RME-CLIENTID**: [Download here](https://github.com/Mateuzkl/RME-CLIENTID)
- **OTLand Conversion Tool**: [Forum thread](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)
- **Report Issues**: [GitHub Issues](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

## 💡 Pro Tips

1. **Always backup your original map** before converting
2. **Test the converted map** on a local server before deploying to production
3. **Keep both versions** (ServerID and ClientID) in separate folders
4. **Document custom items** — note any custom IDs you've added
5. **Use version control** (Git) to track map changes over time

---

## ❓ Need Help?

If you encounter issues during conversion:

1. **Check this tutorial** for common problems
2. **Search existing issues** on GitHub
3. **Open a new issue** with:
   - Map size and complexity
   - Conversion method used
   - Error messages or screenshots
   - Steps to reproduce the problem

👉 [Open an Issue on GitHub](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

<div align="center">

**Made with 💜 by [Mateuzkl](https://github.com/Mateuzkl)**

</div>
