# 📋 Map Conversion Tutorial — ServerID to ClientID

> **For use with TFS 1.8 Downgrade 8.60 (ClientID-only base)**

---

## ❓ Do You Need This Tutorial?

**Not every map needs conversion!** Read this before proceeding:

| Your Situation | What to Do |
|:---|:---|
| Custom map (you built it, only terrain) | **Skip this tutorial.** Go directly to [Importing Maps](Importing-Canary-Crystal-Maps-to-RME-8.60) |
| Map made in RME-CLIENTID | **Skip this tutorial.** Already ClientID — just import |
| Map from Canary/Crystal/TFS using ServerID | ✅ **Use this tutorial** to convert, then import |
| Map from standard TFS/OTServ | ✅ **Use this tutorial** if items look wrong after importing |

> 💡 **Simple test**: Import your map first. If items appear correctly → you don't need conversion. If items are wrong/invisible → come back here and convert.

---

## 🧬 Understanding the ClientID System

**TFS 1.8 Downgrade 8.60** uses **ClientID exclusively** — no ServerID/ClientID conversion layer.

| Traditional TFS (ServerID) | TFS 1.8 Downgrade (ClientID) |
|:---|:---|
| Uses internal ServerID for items | Uses ClientID directly from `.dat` file |
| Requires ServerID ↔ ClientID mapping | No mapping — what you see is what you get |
| Map editors use ServerID | Map editors use ClientID |
| Complex debugging | Simple — IDs match the client |

### ⚠️ Critical

- 🔴 **This base does NOT use ServerID** — ServerID maps will cause bugs and crashes
- 🔴 **Lua scripts, database, and OTBM** must all use ClientID
- 🟢 **After conversion**, all IDs match what you see in the client
- 🟢 **RME-CLIENTID** is already configured for this system

---

## 🔧 Method 1 — Automatic Conversion Tool (Recommended)

The fastest way to convert your map.

### Steps:

1. **Download the tool**
   👉 [OTLand — Convert any map between ServerID and ClientID](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)

2. **Place your `.otbm` file** in the `input_folder` directory

3. **Run** `autorun.bat` (Windows)

4. **Select** the option to convert to **ClientID**

5. **Get converted map** from `output_folder`

6. **Import the converted map** into RME-CLIENTID following the [Import Tutorial](Importing-Canary-Crystal-Maps-to-RME-8.60)

### ✅ Advantages

- Batch processing — convert multiple maps at once
- Fast — large maps in seconds
- Automated — no manual work

### ⚠️ Limitations

- ~1% of tiles may convert incorrectly
- Always review your map after conversion, especially: spawns, quest chests, teleports, custom items

---

## 🔧 Method 2 — RME-CLIENTID (Map Editor)

Convert directly through the map editor.

### Steps:

1. **Download RME-CLIENTID**
   👉 [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)

2. **Open your map** — launch RME-CLIENTID and open your `.otbm` file

3. **Convert** — go to **File → Convert to Client ID**

4. **Save** with a new name (recommended)

5. **Deploy** — copy the converted map to `data/world/` in your server

### ✅ Advantages

- Visual verification in real-time
- Manual control for fine-tuning
- Edit and convert in one tool

---

## 📥 After Converting — Import to 8.60

After converting your map from ServerID to ClientID, you still need to **import it** into a new 8.60 map:

👉 **Follow the [Importing Maps to RME 8.60](Importing-Canary-Crystal-Maps-to-RME-8.60) tutorial**

The full workflow is:
1. Convert ServerID → ClientID (this tutorial)
2. Import into 8.60 map (import tutorial)
3. Save and use

---

## 📦 Post-Conversion Checklist

After converting, verify:

- [ ] Spawn points — monsters spawn correctly
- [ ] Quest items — chests have correct items
- [ ] Teleports — all destinations work
- [ ] Doors and keys — IDs match
- [ ] Custom items — scripted items work
- [ ] Container contents — items inside backpacks/chests
- [ ] Ground tiles — no visual glitches
- [ ] ActionID/UniqueID — assignments are intact

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|:---|:---|:---|
| Items show as "?" | ID doesn't exist in 8.60 `.dat` | Replace with valid item in RME-CLIENTID |
| Server crashes on load | Map still has ServerID | Re-convert and use the converted file |
| Monsters don't spawn | Spawn XML has wrong references | Check monster names match `data/monsters/` |
| Quest items wrong | Container contents not converted | Manually verify in RME-CLIENTID |

---

## 📌 Resources

- **RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **OTLand Conversion Tool**: [Forum thread](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)
- **Import Tutorial**: [Importing Maps to RME 8.60](Importing-Canary-Crystal-Maps-to-RME-8.60)
- **Report Issues**: [GitHub Issues](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

## 💡 Pro Tips

1. **Always backup** your original map before converting
2. **Test on local server** before deploying to production
3. **Keep both versions** (ServerID and ClientID) in separate folders
4. **Document custom items** — note any custom IDs you've added
5. **Use Git** to track map changes

---

<div align="center">

**Made with 💜 by [Mateuzkl](https://github.com/Mateuzkl)**

</div>
