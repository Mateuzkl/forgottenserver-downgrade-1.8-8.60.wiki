# 🗺️ Importing Any Map to RME 8.60

> **Complete guide to import maps from any source (Canary, Crystal, custom, or any OT server) into RME for use with TFS 1.8 Downgrade 8.60**

---

## 🚀 The #1 Shortcut Most People Miss

> ⚠️ **READ THIS FIRST — it will save you HOURS of work!**
>
> When you create a **new empty map** at version 8.60 in RME and then **import** your map into it, **the import automatically converts the version to 8.60**.
>
> - ✅ Map from 12.x? **Auto-converted to 8.60** on import
> - ✅ Map from 13.x? **Auto-converted to 8.60** on import
> - ✅ Map from 10.x? **Auto-converted to 8.60** on import
>
> **You do NOT need to manually downgrade the version.** This single step replaces external conversion tools and multiple intermediate steps.

---

## ❓ Which Tutorial Do You Need?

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

- **Custom map** (you built it) → No ServerID. Import directly.
- **Canary, Crystal, modern TFS** → May use ServerID. If items look wrong after import, [convert first](Map-Conversion-Tutorial-‐-ServerID-to-ClientID).
- **Made in RME-CLIENTID** → Already ClientID. Import directly.

---

## 📋 Overview

Works for **any .otbm map**: Canary, Crystal, OTServBR, any TFS fork, custom maps, any client version (10.x–13.x).

### What you'll need:

- ✅ RME with ClientID support (RME-CLIENTID by Mateuzkl **or** RME by Marcelo)
- ✅ SPR/DAT files — from **OTCv8 or CipSoft** (both work!)
- ✅ Your source map (`.otbm` file)

---

## 🔧 Step 1 — Download and Setup RME

### 1.1 Download a Compatible RME

| Option | Link |
|:---|:---|
| **RME-CLIENTID** (Mateuzkl) | [GitHub Releases](https://github.com/Mateuzkl/RME-CLIENTID/releases) |
| **RME by Marcelo** | Check OTLand or community channels |

Extract all files to a folder (e.g., `C:\RME-CLIENTID\`).

### 1.2 Get SPR and DAT Files

> 💡 **Both OTCv8 and CipSoft SPR/DAT produce identical results.** There is **zero difference** — use whichever you already have. Don't overthink this step.

| Source | Where to get |
|:---|:---|
| **OTCv8 Classic** | `.spr` and `.dat` from your OTCv8 folder |
| **CipSoft 8.60** | [Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount) |

---

## ⚙️ Step 2 — Configure RME

1. Open `RME.exe`
2. **Preferences** → select **SPR** and **DAT** files
3. **Uncheck** `Check File Signatures` ← **Mandatory!**
4. Set **Client Version** to `8.60`
5. **Apply** → **OK**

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

**File → New** — creates an empty map at version 8.60.

> ⚠️ **This is the magic step!** By creating a new 8.60 map first, you set the target version. When you import ANY map into it, RME **automatically converts everything to 8.60 format**. No external tools, no intermediate steps. This shortcut alone saves you from converting between versions one by one.

### 3.2 Import Your Map

1. **File → Import → Import Map**
2. Select your `.otbm` file (from any source)
3. Click **Open**

### 3.3 Wait for Import

- ⏱️ Takes **1-5 minutes** depending on map size
- ⚠️ **Error dialogs may appear** — click **OK** on each, let it continue
- 🔄 Do NOT close RME while importing!

> 💡 Errors are normal — items from newer versions that don't exist in 8.60 are skipped.

---

## ✅ Step 4 — Verify and Save

1. **Ctrl + P** (Map Properties) → confirm version is **8.6**
2. **File → Save As** (or **Ctrl + Alt + S**) → name it (e.g., `world.otbm`) → **Save**

> ✅ **Done!** Your map is saved in 8.60 format!

---

## 🗺️ Copying Parts Between Maps

1. Open your main map → **File → Import → Import Map** to merge another map
2. Or open two maps, select area, **Ctrl+C** / **Ctrl+V** between them

---

## 🐉 Step 5 — Spawns (Monsters and NPCs)

### The Problem

Canary/Crystal use **separate files** (`monster.xml` + `npc.xml`). TFS 1.8 Downgrade uses **a single** `world-spawn.xml`.

You **must** merge them. This is where many people get stuck because they don't **open the XML files and read the content inside**.

### How to Merge — Step by Step

> ⚠️ **Don't just rename or copy one file.** You need to take the `<spawn>` entries from **BOTH** files and combine them. Open both files in a text editor (Notepad, VS Code) and look at what's inside!

**Method 1 — AI-Assisted (Easiest)**:
1. Open both `monster.xml` and `npc.xml` in a text editor
2. Copy content of both files
3. Give them to an AI and ask: *"Merge these into a single `world-spawn.xml`"*

**Method 2 — Manual Merge**:

Open each file — you'll see `<spawn>` blocks. Create `world-spawn.xml` combining ALL of them:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- ===== MONSTERS (from monster.xml) ===== -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>
    <!-- ... copy ALL <spawn> blocks from monster.xml ... -->

    <!-- ===== NPCs (from npc.xml) ===== -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
    <!-- ... copy ALL <spawn> blocks from npc.xml ... -->
</spawns>
```

> ⚠️ **Common mistake**: Copying only a few entries or just one file. Real spawn files have hundreds/thousands of entries. You need **EVERY** `<spawn>` block from **BOTH** files!

Place `world-spawn.xml` in `data/world/`.

### Register Creatures in RME (Optional)

Open `%APPDATA%\RME\creatures.xml` and add:

```xml
<creature name="Dragon" type="monster" />
<creature name="Rashid" type="npc" />
```

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|:---|:---|:---|
| Items show as "?" | Item doesn't exist in 8.60 | Replace with 8.60 equivalent |
| RME crashes on import | Large/corrupted map | Try smaller portion first |
| Wrong version after import | RME didn't set it | Ctrl+P → set 8.6 → save |
| Creatures missing | Spawn file not loaded | Follow Step 5 |
| Server crashes | Map uses ServerID | [Convert to ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) first |
| Monsters/NPCs missing | Spawn files not merged | Re-read Step 5 — open the XML! |

---

## 📌 Important Notes

> 🟢 **No manual version conversion needed!** Create empty 8.60 map + import = automatic conversion.

> 🟢 **OTCv8 and CipSoft SPR/DAT both work identically.** Use whichever you have.

> 🟢 **Read your XML files!** When merging spawns, open the files and look inside. Most problems come from not understanding the contents.

- 🔴 Modern items (post-8.60) won't display
- 🔴 Custom sprites from modern servers need to be added to your 8.60 client
- 🟢 Terrain and structures import fine

---

## 📦 Quick Summary (TL;DR)

1. Open RME → SPR/DAT (OTCv8 or CipSoft) → uncheck signatures → version 8.60
2. **File → New** (empty 8.60 map) ← _sets target version_
3. **File → Import → Import Map** → your .otbm ← _auto-converts to 8.60!_
4. Wait (ignore errors) → **Ctrl+P** confirm 8.6 → **Save As** → done!
5. Spawns: **open** both XMLs, **read content**, merge ALL `<spawn>` entries into `world-spawn.xml`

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
