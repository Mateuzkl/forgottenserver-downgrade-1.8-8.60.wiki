# 🗺️ Importing Canary or Crystal Maps to TFS 1.8 / 8.60

> Use **NexaMap Editor** to downgrade the map and export the correct spawn format. No external OTLand converter and no manual XML merge are required.

## What NexaMap Editor Handles

| Target format | Spawn output | Use it for |
|---|---|---|
| **TFS 1.8 / protocol 8.60** | One `*-spawn.xml` containing monsters and NPCs | This server |
| **Canary / Crystal 11.x** | Separate `*-monster.xml` and `*-npc.xml` files | Canary or Crystal projects |

The **Spawn format for Save As** dialog shows the source format, target format, destination, filenames, and a summary with the number of spawn areas, monsters, and NPCs. RME reopens and compares the generated XML before accepting the operation.

## Before You Start

1. Back up the original `.otbm` and spawn files.
2. Download [Mateuzkl/NexaMap-Editor](https://github.com/Mateuzkl/NexaMap-Editor).
3. Prepare the `.spr` and `.dat` files used by your 8.60 client.
4. In RME preferences, select those files, disable **Check File Signatures** when using modified assets, and select client version **8.60**.

## Step 1 — Import and Downgrade the Map

1. Choose **File → New** and create an empty map for client version **8.60**.
2. Choose **File → Import → Import Map**.
3. Select the Canary, Crystal, or other source `.otbm`.
4. Wait for the import to finish, then review missing or replaced items.
5. Open **Map Properties** and confirm the destination version is **8.60**.

> Items or sprites that do not exist in the 8.60 assets cannot be converted automatically. Replace them with valid 8.60 equivalents or add the required custom assets.

## Step 2 — Save in the TFS 8.60 Format

1. Choose **File → Save As**.
2. In **Spawn format for Save As**, select:
   - **Target format:** `TFS 1.8 / protocol 8.60 (one *-spawn.xml)`
   - **Destination:** the folder where the map files will be written
   - **TFS filename:** for example, `world-spawn.xml`
3. Check the summary totals for spawn areas, monsters, and NPCs.
4. Confirm the operation.

For this repository, place the generated files in `data/world/` using matching names:

```text
data/world/world.otbm
data/world/world-spawn.xml
```

The TFS output already combines monsters and NPCs in the same spawn XML. Do not rename one of the Canary/Crystal files or merge XML by hand.

## Exporting Back to Canary or Crystal

Use **File → Save As** and choose:

```text
Canary / Crystal 11.x (separate *-monster.xml and *-npc.xml)
```

Set the Monster and NPC filenames separately. The TFS filename field is disabled for this target.

## Verification Checklist

- [ ] The map opens as version 8.60.
- [ ] The spawn summary contains the expected monster and NPC totals.
- [ ] `world-spawn.xml` contains both `<monster>` and `<npc>` entries.
- [ ] Creature names exist in the server data files.
- [ ] Teleports, doors, quest items, ActionIDs, and UniqueIDs still work.
- [ ] The server loads the map without missing-item or missing-creature errors.

## Troubleshooting

| Problem | Fix |
|---|---|
| Items appear as `?` | The item is missing from the 8.60 assets; replace it or add the custom sprite/item definition |
| Separate monster and NPC XMLs were generated | Save again and choose the **TFS 1.8 / protocol 8.60** target |
| Monsters or NPCs are missing | Check the summary, output destination, filenames, and creature names |
| Map remains on a newer version | Import it into a new empty 8.60 map before saving |
| Generated XML is rejected | Fix the reported spawn data and retry; RME validates the generated XML |

## Quick Workflow

```text
New 8.60 map → Import source OTBM → Verify map → Save As
→ Target: TFS 1.8 / protocol 8.60 → world-spawn.xml → Test server
```

## Resources

- [Download NexaMap Editor](https://github.com/Mateuzkl/NexaMap-Editor)
- [TFS 1.8 Downgrade source](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- [Portuguese guide](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60)
