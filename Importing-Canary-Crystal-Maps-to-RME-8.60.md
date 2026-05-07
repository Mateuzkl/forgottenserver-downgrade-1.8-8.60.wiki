# 🗺️ Importing Any Map to RME 8.60

> **Complete guide to import maps from any source (Canary, Crystal, custom, or any OT server) into RME for use with TFS 1.8 Downgrade 8.60**

---

## ❓ Which Tutorial Do You Need?

Before you begin, understand **what type of map** you have:

```
 ┌─────────────────────────────────────────────┐
 │        Does your map use ServerID?           │
 └──────────────┬──────────────┬────────────────┘
              YES              NO (or unsure)
                │              │
                ▼              ▼
 ┌──────────────────┐  ┌──────────────────────────┐
 │ FIRST: Convert   │  │ Go directly to Step 1    │
 │ ServerID→ClientID│  │ of THIS tutorial.        │
 │                  │  │                          │
 │ See: Conversion  │  │ Import automatically     │
 │ Tutorial         │  │ converts the version!    │
 └──────────────────┘  └──────────────────────────┘
```

### How do I know if my map uses ServerID?

- **Custom map** (you built it yourself) → Does NOT use ServerID. Just import directly.
- **Map from Canary, Crystal, modern TFS** → May use ServerID. If items look wrong after importing, [convert ServerID → ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) first.
- **Map already made in RME-CLIENTID** → Already ClientID. Import directly.

---

## 📋 Overview

This works for **any .otbm map**:

- ✅ Canary, Crystal, OTServBR, any TFS fork
- ✅ Custom maps you built yourself
- ✅ Maps from any client version (10.x, 11.x, 12.x, 13.x)

### ⚡ Key Concept

When you create a **new empty map** at version 8.60 and **import** your map into it, **the import automatically converts** to 8.60. You do **NOT** need to manually convert versions!

### What you'll need:

- ✅ RME with ClientID support (RME-CLIENTID by Mateuzkl **or** RME by Marcelo)
- ✅ SPR/DAT files — from **OTCv8 or CipSoft client** (both work!)
- ✅ Your source map (`.otbm` file)

---

## 🔧 Step 1 — Download and Setup RME

### 1.1 Download a Compatible RME

Pick **one**:

| Option | Link |
|:---|:---|
| **RME-CLIENTID** (Mateuzkl) | [GitHub Releases](https://github.com/Mateuzkl/RME-CLIENTID/releases) |
| **RME by Marcelo** | Check OTLand or community channels |

Extract all files to a folder (e.g., `C:\RME-CLIENTID\`).

### 1.2 Get SPR and DAT Files

**Either of these works — choose one:**

| Source | Where to get |
|:---|:---|
| **OTCv8 Classic** | Use `.spr` and `.dat` from your OTCv8 folder |
| **CipSoft 8.60** | [Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount) |

> ⚠️ **Both OTCv8 and CipSoft SPR/DAT work perfectly.** Use whichever you already have.

---

## ⚙️ Step 2 — Configure RME

1. Open `RME.exe`
2. Go to **Preferences**
3. Select your **SPR** and **DAT** files (OTCv8 or CipSoft)
4. **Uncheck** `Check File Signatures` ← **Mandatory!**
5. Set **Client Version** to `8.60`
6. Click **Apply** → **OK**

```
Preferences
├── SPR File: [your .spr file]
├── DAT File: [your .dat file]
├── ☐ Check File Signatures  ← UNCHECK THIS!
├── Client Version: 8.60
└── [Apply] [OK]
```

> 🔴 If you don't uncheck "Check File Signatures", RME will reject your files!

---

## 📥 Step 3 — Create New Map and Import

### 3.1 Create a New Empty Map

**File → New** — this creates an empty map at version 8.60.

> 💡 This is essential! The new map sets the target version. Import will convert automatically.

### 3.2 Import Your Map

1. **File → Import → Import Map**
2. Select your `.otbm` file (from any source)
3. Click **Open**

### 3.3 Wait for Import

- ⏱️ Takes **1-5 minutes** depending on map size
- ⚠️ **Error dialogs may appear** — click **OK** on each, let import continue
- 🔄 Do NOT close RME while importing!

> 💡 Errors are normal — items from newer versions that don't exist in 8.60 are skipped.

---

## ✅ Step 4 — Verify and Save

### 4.1 Check Version

1. Press **Ctrl + P** (Map Properties)
2. Confirm version is **8.6**
3. If not, change to `8.6` and click **OK**

### 4.2 Save

1. **File → Save As** (or **Ctrl + Alt + S**)
2. Name it (e.g., `world.otbm`)
3. **Save**

> ✅ **Done!** Your map is saved in 8.60 format!

---

## 🗺️ Copying Parts Between Maps

You can also copy specific areas from one map to another:

1. Open your main map in RME
2. **File → Import → Import Map** to merge another map in
3. Or open a second map, select an area, **Ctrl+C** / **Ctrl+V** between maps

---

## 🐉 Step 5 — Spawns (Monsters and NPCs)

### The Problem

Canary/Crystal use separate files (`monster.xml` + `npc.xml`). TFS 1.8 Downgrade uses one `world-spawn.xml`.

### Merge into One File

**Easiest method**: Give both files to an AI and ask it to merge them.

**Manual method**: Create `world-spawn.xml` combining all `<spawn>` entries:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- From monster.xml -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>

    <!-- From npc.xml -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
</spawns>
```

Place `world-spawn.xml` in your server's `data/world/` folder.

### Register Creatures in RME (Optional)

To see creatures in RME's palette: open `%APPDATA%\RME\creatures.xml` and add entries:

```xml
<creature name="Dragon" type="monster" />
<creature name="Rashid" type="npc" />
```

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|:---|:---|:---|
| Items show as "?" | Item doesn't exist in 8.60 | Replace with 8.60 equivalent in RME |
| RME crashes on import | Large/corrupted map | Try smaller portion first |
| Wrong version after import | RME didn't set it | Ctrl+P → set to 8.6 → save again |
| Creatures missing | Spawn file not loaded | Follow Step 5 |
| Server crashes | Map uses ServerID | [Convert to ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) first |

---

## 📌 Important Notes

> 🟢 **You do NOT need to manually convert** from 11.x/12.x/13.x to 8.60. Import does it automatically!

> 🟢 **Both OTCv8 and CipSoft SPR/DAT work.** No difference in results.

- 🔴 Modern items (post-8.60) won't display
- 🔴 Custom sprites from modern servers need to be added to your 8.60 client
- 🟢 Terrain and structures import fine

---

## 📦 Quick Summary (TL;DR)

1. Open RME → select SPR/DAT (OTCv8 or CipSoft) → uncheck signatures → version 8.60
2. **File → New** (empty 8.60 map)
3. **File → Import → Import Map** → select your .otbm
4. Wait (ignore errors)
5. **Ctrl+P** → confirm version 8.6
6. **Save As** → done!
7. Spawns: merge monster.xml + npc.xml into one file

---

## 🔗 Resources

- **RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **CipSoft Client**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)
- **TFS 1.8 Downgrade**: [github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **ServerID → ClientID**: [Conversion Tutorial](Map-Conversion-Tutorial-‐-ServerID-to-ClientID)

---

<div align="center">

**Made with 💜 by [Mateuzkl](https://github.com/Mateuzkl)**

</div>
