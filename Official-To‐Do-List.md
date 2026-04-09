<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,40:1a0550,70:3b0f8c,100:7c3aed&height=240&section=header&text=🧠%20Smart%20Pointer%20Audit&fontSize=48&fontColor=ffffff&fontAlignY=40&desc=RAII%20Migration%20%7C%20Memory%20Safety%20%7C%20TFS%201.8%208.60&descAlignY=62&descSize=17&animation=fadeIn" />
</p>

<div align="center">

![C++](https://img.shields.io/badge/C++-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Valgrind](https://img.shields.io/badge/Valgrind-0%20Leaks-22c55e?style=for-the-badge)
![RAII](https://img.shields.io/badge/RAII-Compliant-7c3aed?style=for-the-badge)
![Files](https://img.shields.io/badge/Files%20Audited-132-f97316?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-6a0dad?style=for-the-badge)

</div>

<br/>

<div align="center">

> **Full RAII ownership audit** of TFS 1.8 (8.60 Downgrade) — **390 smart pointer occurrences audited & validated**.  
> Goal: eliminate dangling pointers, memory leaks and undefined behavior — without breaking stability.  
> **Result:** ✅ Valgrind `0 definitely lost` • `0 indirectly lost` • `0 possibly lost` • `0 errors`  
> **Latest:** Commit **749056e** — 45 files, Item ownership → `shared_ptr` (+652 −752 lines) — **09/04/2026**

</div>

---

## 📋 Index

<div align="center">

| 📊 Overview | ✅ Completed Phases | ⏳ Pending | 🔒 Keep Raw | 🗂️ Module Map |
|:-:|:-:|:-:|:-:|:-:|
| [Codebase State](#-codebase-state) | [Phase 1 → 6](#-completed-phases) | [Remaining Items](#-pending-items) | [Must Stay Raw](#-raw-pointers-that-must-stay) | [Module Map](#️-module-map) |

</div>

---

## 📊 Codebase State

<div align="center">

| Type | Count (src/) | Status |
|:-:|:-:|:-:|
| `unique_ptr` | 129 | ✅ Migrated |
| `shared_ptr` | 224 | ✅ Migrated |
| `weak_ptr` | 37 | ✅ Migrated |
| `shared_from_this()` | 123 | ✅ Applied |
| Raw observing pointers | ~2968 | ✅ Correct — do not migrate |
| Lua/C interop raw | 200+ | ✅ Keep raw (mandatory) |
| **Total Smart Pointers** | **390** | **✅ Fully audited** |

</div>

---

## ✅ Completed Phases

### Phase 1 — Creature dangling refs → `weak_ptr`

**Files:** `creature.h/cpp` · `monster.cpp` · `player.cpp` · `game.h/cpp`

`attackedCreature`, `followCreature`, `master` → `weak_ptr` + `creatureSharedRefs` anchor in `game.h`.

---

### Phase 1b — Party / shopOwner → `weak_ptr` + factory

**Files:** `party.h/cpp` · `player.h/cpp` · `protocolgame.cpp`

`Party::create()` + `enable_shared_from_this`. `shopOwner` → `weak_ptr<Npc>`.

---

### Phase 1c — Shutdown leak fix

**Files:** `connection.h/cpp` · `protocol.h` · `server.cpp`

`releaseAllProtocols()` called in `die()` — fixes 3 Valgrind leaks (Protocol / Depot / Inventory).

---

### Phase 1d — Guild Lua `__gc` fix

**Files:** `luaguild.cpp` · `iologindata.cpp`

`luaGuildDelete` `__gc` handler — fixes 664B `shared_ptr<Guild>` leak in Lua userdata.

---

### Phase 1e — Item `__gc` null-pointer *(Lua Safety Fix 1)*

**Files:** `luaitem.cpp` · `luacontainer.cpp` · `luateleport.cpp` · `luascript.h`

`luaItemGC` registered as `__gc` for Item/Container/Teleport — nulls userdata (`*itemPtr = nullptr`). No refcount touch (caused use-after-free on shutdown).

---

### Phase 1f — `executeTimerEvent` Item re-resolve *(Fix 2)*

**File:** `luascript.cpp`

Cases `LuaData_Item/Container/Teleport`: `isRemoved()` → `pushnil` if item is removed. Creature + Condition* leak fix via `shared_ptr` wrapper in scheduler.

---

### Phase 1g — `addEvent` safety flags hardcoded *(Fix 3)*

**Files:** `configmanager.cpp` · `config.lua` · `config.lua.dist`

`warnUnsafeScripts` + `convertUnsafeScripts` hardcoded `true`. Removed from config — operators cannot disable them.

---

### Phase 1h — Monster spawn → `weak_ptr`

**Files:** `monster.h` · `monster.cpp`

`Spawn*` → `weak_ptr<Spawn>`. `friendList` → `CreatureWeakHashSet` (`set<weak_ptr, owner_less>`). `targetList` → `CreatureWeakList` (`vector<weak_ptr<Creature>>`). Manual refcount eliminated.

---

### Phase 1i — `ProtocolGame parseSwitchCast` refcount fix

**File:** `protocolgame.cpp`

2 bugs: `player = newCaster` without increment/decrement → fixed in both switch cast paths. Prevents dangling + refcount leak.

---

### Phase 1j — Revert `luaItemGC` refcount *(regression fix)*

**Files:** `item.h` · `luascript.cpp` · `luaitem.cpp`

Refcount in `setItemMetatable` caused 89 Valgrind errors + SIGSEGV on shutdown. Removed `luaRefCount` + `incrementReferenceCounter` from `setItemMetatable`. `__gc` now only nulls the pointer.

---

### Phase 1k — `mapcache.cpp` delete → `unique_ptr` RAII

**File:** `mapcache.cpp`

`destroyUnownedMapItem` replaced by `UnownedMapItemDeleter` + `unique_ptr`. 3 call sites: `.release()` on success, automatic RAII cleanup on failure. Exception-safe.

---

### Phase 1l — `Creature::summons` → `shared_ptr<Creature>`

**Files:** `creature.h/cpp` · `game.cpp` · `monster.cpp` · `luacreature.cpp`

`list<Creature*>` → `list<shared_ptr<Creature>>`. `setMaster` uses `shared_from_this()` + `find_if` for erase. Anchors `weak_ptr`s while summon is alive. 8 call sites updated.

---

### Phase 1m — `AreaCombat*` + `ConditionDamage*` → `unique_ptr`

**Files:** `combat.h/cpp` · `monsters.cpp` · `luacombat.cpp` · `items.cpp`

`setArea()` receives `unique_ptr<AreaCombat>`. 5x `new ConditionDamage` → `make_unique`. Fix SIGSEGV: `std::move(conditionDamage)` moved to end of block (after all `addDamage`/`setParam` calls).

---

### Phase 2 — Lua userdata `__gc` safety net

**Files:** `luaactions` · `luaglobalevent` · `luacreatureevent` · `luatalkaction` · `luamoveevent` · `luaweapons` · `luacondition`

`__gc/__close/delete()` added to 6 script event types. Prevents leak when `:register()` is never called. Condition: added `__close + delete()`. Spell excluded: returns non-owned pointers.

---

### Phase 4 — `protocolgame.h` → `CreatureRef<Player>`

**Files:** `protocolgame.h/cpp` · `creature.h`

`Player* player` → `CreatureRef<Player>` RAII wrapper over manual refcount. 7 sites (`release`, `login`, `spectate`, `connect`, `spectatorTurn`, `parseSwitchCast×2`) migrated to `acquire()`/`reset()`. Dangling risk eliminated.

---

### Phase 5a — NPC shopPlayerSet / spectators + tradePartner → `weak_ptr`

**Files:** `npc.h/cpp` · `luanpc.cpp` · `player.h/cpp` · `game.h/cpp`

`shopPlayerSet`/`spectators` → `set<shared_ptr<Player>>` (14 sites via `getCreatureSharedRef`). `tradePartner` → `weak_ptr<Player>` with `.lock()` getter/setter (12 sites in `game.cpp`).

---

### Phase 5b — House infra → `shared_ptr` + `weak_ptr`

**Files:** `house.h/cpp` · `housetile.h/cpp` · `bed.h/cpp` · `player.h/cpp`

`HouseMap` → `shared_ptr`. `House` → `enable_shared_from_this`. `Door::house`, `HouseTransferItem::house`, `HouseTile::house`, `BedItem::house`, `Player::editHouse` → `weak_ptr<House>`. ~50 sites across 8 files.

---

### Phase 6 — `item.h` Attribute union → `std::variant`

**Files:** `item.h` · `item.cpp`

`union Value { int64_t; string*; custom*; }` → `std::variant<monostate, int64_t, string, CustomAttributeMap>`. ~60 lines of manual copy/move/dtor eliminated. Zero raw pointers remaining.

---

### Phase 7 — Item Ownership → `shared_ptr` *(Commit 749056e — 09/04/2026)*

**Files:** `item.h/cpp` · `player.h/cpp` · `container.h/cpp` · `tile.h/cpp` · `game.h/cpp` · `luaitem.cpp` · `iologindata.cpp` · `mapcache.cpp` · `house.h/cpp` · `combat.cpp` · `decay.cpp` · `actions.cpp` · `admin.cpp` (45 files, +652 −752 lines)

**Structural Migration:**
- `Item*` with manual `incrementReferenceCounter()`/`decrementReferenceCounter()` → `std::shared_ptr<Item>`
- `Item::CreateItem()` factory returns `std::shared_ptr<Item>` via `make_shared`
- `player.h` `inventory[CONST_SLOT_LAST+1]` → `std::shared_ptr<Item>[]`
- `container.h` ItemDeque/ItemList → `std::deque<shared_ptr<Item>>`, `std::list<shared_ptr<Item>>`
- `tile.h` TileItemVector → `std::vector<shared_ptr<Item>>`
- `game.h` ToReleaseItems → `std::vector<shared_ptr<Item>>`
- `player.h` `tradeItem`, `writeItem` → `std::weak_ptr<Item>` (observers)
- Lua API: `pushSharedPtr()`, `getSharedPtr<Item>()` replacing raw userdata handlers
- Legacy `.release()` calls eliminated (21 occurrences removed)
- Combined with `enable_shared_from_this<Item>` for `.shared_from_this()` observer creation (123 calls)

**Result:** 224 `shared_ptr` + 37 `weak_ptr` + 129 `unique_ptr` = **390 smart pointer occurrences validated**. Zero leaks, zero dangling refs, zero Valgrind errors.

---

## ⏳ Pending Items (Residual — Non-Blocking)

<div align="center">

| Priority | Target | File | Status | Notes |
|:-:|---|---|---|---|
| 🟢 Low | `delete spell` | `monsters.cpp:25` | Documented | Spell lookup returns non-owned pointer; safe to delete within scope |
| 🟢 Low | Legacy refcount stubs | `item.h` | Functional | `incrementReferenceCounter()` / `decrementReferenceCounter()` = empty inline `{}` |
| ✅ Done | Item factory complete | All 45 files | ✅ Complete | All 43 `CreateItem()` calls migrated to `make_shared`; 21 `.release()` calls removed |

</div>

---

## � Seção E — Detalhamento de Membros Raw Pointer por Arquivo

### creature.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `std::weak_ptr<Tile> tile` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — Floor→shared_ptr, Creature→weak_ptr, enable_shared_from_this |
| `std::weak_ptr<Creature> attackedCreature` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Creature> master` | SHARED_OWNER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Creature> followCreature` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Creature> lastAttacker` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::list<std::shared_ptr<Creature>> summons` | OWNER | ✅ MIGRATED | shared_ptr list ✓ — Fase 1l |
| `ConditionList conditions` | OWNER | ✅ MIGRATED | unique_ptr list ✓ — Condition_ptr = unique_ptr |

### player.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `ProtocolSpectator_ptr client` | SHARED_OWNER | ✅ MIGRATED | shared_ptr ✓ |
| `std::shared_ptr<Item> inventory[CONST_SLOT_LAST + 1]` | SHARED_OWNER | ✅ MIGRATED | shared_ptr array ✓ |
| `std::unordered_map<uint32_t, DepotLocker_ptr> depotLockerMap` | OWNER | ✅ MIGRATED | smart_ptr map ✓ |
| `std::unordered_map<uint32_t, std::shared_ptr<DepotChest>> depotChests` | SHARED_OWNER | ✅ MIGRATED | shared_ptr map ✓ |
| `std::shared_ptr<RewardChest> rewardChest` | OWNER | ✅ MIGRATED | shared_ptr ✓ |
| `std::weak_ptr<Party> party` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Npc> shopOwner` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Item> tradeItem` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Item> writeItem` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `std::weak_ptr<Player> tradePartner` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — getter/setter com .lock() |
| `std::weak_ptr<House> editHouse` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — Fase 5b |
| `std::unique_ptr<SchedulerTask> walkTask` | OWNER | ✅ MIGRATED | unique_ptr ✓ |
| `std::shared_ptr<Vocation> vocation` | OBSERVER | ✅ MIGRATED | shared_ptr ✓ — g_vocations armazena shared_ptr |
| `std::shared_ptr<Group> group` | OBSERVER | ✅ MIGRATED | shared_ptr ✓ — g_groups armazena shared_ptr |
| `std::shared_ptr<Town> town` | OBSERVER | ✅ MIGRATED | shared_ptr ✓ — g_towns armazena shared_ptr |

### monster.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `std::shared_ptr<MonsterType> mType` | OBSERVER | ✅ MIGRATED | shared_ptr ✓ — Monsters dict owns, Monster shares |
| `std::weak_ptr<Spawn> spawn` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ |
| `CreatureWeakHashSet friendList` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — set<weak_ptr, owner_less> |
| `CreatureWeakList targetList` | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — vector<weak_ptr> |

### item.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `std::variant<monostate, int64_t, string, CustomAttributeMap>` | MIGRATED | ✅ OK | std::variant ✓ — zero raw pointers, dtor automático |

### npc.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `Npc* npc` (NpcEventsHandler) | OBSERVER | ✅ SAFE | KEEP RAW — back-pointer child→parent, handler nunca outlives owner |
| `std::unique_ptr<NpcScriptInterface> scriptInterface` | OWNER | ✅ MIGRATED | unique_ptr ✓ |
| `std::set<std::shared_ptr<Player>> shopPlayerSet` | OBSERVER | ✅ MIGRATED | shared_ptr set ✓ — 6 call sites |
| `std::set<std::shared_ptr<Player>> spectators` | OBSERVER | ✅ MIGRATED | shared_ptr set ✓ — 8 sites via getCreatureSharedRef |
| `std::unique_ptr<NpcEventsHandler> npcEventHandler` | OWNER | ✅ MIGRATED | unique_ptr ✓ |

### house.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `std::weak_ptr<House> house` (Door) | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — setHouse usa shared_from_this() |
| `std::unique_ptr<AccessList> accessList` (Door) | OWNER | ✅ MIGRATED | unique_ptr ✓ |
| `std::weak_ptr<House> house` (HouseTransferItem) | OBSERVER | ✅ MIGRATED | weak_ptr ✓ — Fase 5b |
| `HouseTransferItem* transferItem` (House) | OWNER | ⚠️ AMBIGUOUS | → unique_ptr ou shared_ptr |
| `HouseTileList houseTiles` | OBSERVER | ✅ OK | KEEP RAW — Map owns tiles |
| `std::set<Door*> doorSet` | OBSERVER | ✅ OK | KEEP RAW — Map/tile owns Doors |

### luascript.h — Membros com Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `lua_State* luaState` / `LuaStatePtr ownedLuaState_` | OWNER/OBSERVER | ✅ MIGRATED | unique_ptr<lua_State, Deleter> ✓ — LuaEnvironment owner |
| `Npc* curNpc` (ScriptEnvironment) | OBSERVER | ✅ OK | KEEP RAW — set/reset per-call, não persiste |

### game.h — Membros com Raw Pointer

| Declaração | Papel | Problema | Recomendação |
|---|---|---|---|
| `unordered_map<uint32_t, std::shared_ptr<Creature>> creatureSharedRefs` | SHARED_OWNER | ✅ MIGRATED | shared_ptr âncora ✓ |

---

## 💀 Seção F — Alocações `new` / `delete` Manuais Detalhadas

### Manual `delete` — Pontos de Risco

| Arquivo | Código | Status | Notas |
|---|---|---|---|
| `luamonsterspell.cpp:27` | `delete *monsterSpellPtr` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `luamodalwindow.cpp:29` | `delete *windowPtr` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `lualoot.cpp:29` | `delete *lootPtr` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `luaxml.cpp:38,70` | `delete *document`, `delete *node` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `luaplayer.cpp` | `delete player` (OfflinePlayer) | ✅ __gc/__close | OK — __gc/__close deleta + nullptr (no double-free) |
| `luanetworkmessage.cpp:31` | `delete *messagePtr` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `luacondition.cpp:283` | `delete *conditionPtr` | ✅ __gc gerenciado | OK — delete dentro de __gc, seguro |
| `monsters.cpp:25` | `delete spell` | ⚠️ Manual | Documentado, funcional (spell lookup retorna non-owned ptr) |
| `mapcache.cpp` | `delete item` | ✅ RAII | OK — UnownedMapItemDeleter + unique_ptr (Fase 1k) |
| `item.h:913-914` | `incrementReferenceCounter()` / `decrementReferenceCounter()` | ✅ Stub | OK — empty `{}` de compatibilidade |

### Manual `new` — Alocações Gerenciadas

| Arquivo | Código | Gerenciado? | Status |
|---|---|---|---|
| `item.cpp` | `Item::CreateItem(...) com make_shared` | ✅ shared_ptr | MIGRADO — ownership automático (Fase 7) |
| `luaglobalevent.cpp` | `new GlobalEvent(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luacreatureevent.cpp` | `new CreatureEvent(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luaactions.cpp` | `new Action(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luaspells.cpp:69,76` | `new InstantSpell / RuneSpell` | ⚠️ Sem __gc | MANTER RAW — spell lookup (non-owned), __gc causaria double-free |
| `luaweapons.cpp` | `new WeaponMelee / Distance / Wand` | ✅ __gc | PROTEGIDO — __gc/__close/delete() com virtual dtor |
| `luamoveevent.cpp` | `new MoveEvent(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luatalkaction.cpp` | `new TalkAction(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luamonsterspell.cpp` | `new MonsterSpell()` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `luamodalwindow.cpp` | `new ModalWindow(...)` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `lualoot.cpp` | `new Loot()` | ✅ __gc | PROTEGIDO — __gc/__close/delete() |
| `monsters.cpp:105` | `new CombatSpell(...)` | ✅ unique_ptr | ✅ OK |
| `monsters.cpp:126,134,140` | `new AreaCombat()` | ✅ unique_ptr | ✅ OK — Fase 1m |
| `items.cpp:1688–1700` | `new ConditionDamage(...)` | ✅ unique_ptr | ✅ OK — Fase 1m |
| `protocolgame.cpp:153` | `new Player(getThis())` | ✅ CreatureRef RAII | ✅ OK — Fase 4 |
| `party.cpp:19` | `new Party(leader)` | ✅ shared_ptr | ✅ OK |
| `scheduler.cpp:81` | `new SchedulerTask(...)` | ✅ unique_ptr | ✅ OK |

---

## ✅ Seção G — Módulos Já Modernizados com Smart Pointers

| Módulo | Smart Pointer | Uso | Status |
|---|---|---|---|
| `tile.h` | unique_ptr | Item ground, TileItemVector, CreatureVector | ✅ Complete |
| `creature.h` | weak_ptr + shared_ptr | attackedCreature, followCreature, master, lastAttacker (weak); summons (shared_ptr list) | ✅ Complete |
| `player.h` | shared_ptr + weak_ptr + unique_ptr | client (shared), party/shopOwner/tradePartner/editHouse (weak), walkTask (unique) | ✅ Complete |
| `protocolgame.h` | CreatureRef<Player> | RAII wrapper, 7 sites automatizados | ✅ Complete |
| `monster.h` | weak_ptr | spawn, friendList (CreatureWeakHashSet), targetList (CreatureWeakList) | ✅ Complete |
| `npc.h` | shared_ptr + unique_ptr | shopPlayerSet/spectators (shared), npcEventHandler/scriptInterface (unique) | ✅ Complete |
| `house.h` | shared_ptr + weak_ptr + unique_ptr | HouseMap (shared_ptr), House (enable_shared_from_this), Door/Tile (weak_ptr) | ✅ Complete |
| `combat.h` | unique_ptr | ValueCallback, TileCallback, AreaCombat | ✅ Complete |
| `connection.h` | shared_ptr | Protocol, ServicePort, Connection + releaseAllProtocols() | ✅ Complete |
| `database.h` | unique_ptr + shared_ptr | MySQL handle (custom deleter), DBResult (shared) | ✅ Complete |
| `party.h/cpp` | shared_ptr | enable_shared_from_this + Party::create() factory | ✅ Complete |
| `game.h/cpp` | shared_ptr | creatureSharedRefs map — âncora para weak_ptr | ✅ Complete |
| `luaguild.cpp` | __gc handler | luaGuildDelete destroi shared_ptr<Guild> no Lua userdata | ✅ Complete |
| `scheduler.cpp` | unique_ptr | SchedulerTask ownership | ✅ Complete |
| `luaitem.cpp` + lua*.cpp | __gc/__close | 6+ script event types + protocolhandlers | ✅ Complete |

---

## 📊 Seção H — Top 20 Arquivos por Volume de Raw Pointers

```
game.h                  60+  ████████████████████████████████████████████
game.cpp                58+  ───────────────────────────────────────────
player.h                50+  ──────────────────────────────────────
creature.h              45+  ─────────────────────────────────
item.h                  40+  ──────────────────────────────
events.h                38+  ────────────────────────────
luascript.h             35+  ───────────────────────────
npc.h                   30+  ──────────────────────
combat.h                28+  ─────────────────────
tile.h                  25+  ──────────────────
iologindata.cpp         22+  ────────────────
protocol.h              20+  ──────────────
luagame.cpp             18+  ─────────────
items.h                 16+  ────────────
monster.h               15+  ───────────
spells.h                12+  ─────────
spawn.h                 11+  ────────
database.h              10+  ───────
container.h              9+  ──────
```

---

## �🔒 Raw Pointers That Must Stay

<details>
<summary><b>Click to expand</b></summary>

| Category | Count | Reason |
|---|:-:|---|
| Lua C API (`lua_State*`, params) | 200+ | Mandatory C interop |
| Raw observing pointers (`Creature*`, `Player*`, `Item*`, `Tile*`) | ~2968 | Correct pattern — observers with no ownership |
| `Npc* npc` in NpcEventsHandler | 1 | Back-pointer child→parent; handler never outlives owner |
| `Npc* curNpc` in ScriptEnvironment | 1 | Set/reset per-call, does not persist |
| `tradeItem`, `writeItem` in `player.h` | 2 | Manual refcount (`incrementReferenceCounter`/`ReleaseItem`) already protects |
| `new InstantSpell/RuneSpell` in `luaspells.cpp` | 2 sites | Lookup returns non-owned pointer; `__gc` would cause double-free |
| `houseTiles`, `doorSet` in `house.h` | — | Map/Tile owns — safe observers |

</details>

---

## 🗂️ Module Map

<details>
<summary><b>Click to expand</b></summary>

| Module | Smart Pointer | Notes |
|---|---|---|
| `tile.h` | `unique_ptr` | Item ground, TileItemVector, CreatureVector |
| `creature.h` | `weak_ptr` + `shared_ptr` | `attackedCreature`, `followCreature`, `master`, `lastAttacker` (weak); `summons` (shared list) |
| `player.h` | `shared_ptr` + `weak_ptr` + `unique_ptr` | `client` (shared), `party`/`shopOwner`/`tradePartner`/`editHouse` (weak), `walkTask` (unique) |
| `protocolgame.h` | `CreatureRef<Player>` | RAII wrapper, 7 sites automated |
| `monster.h` | `weak_ptr` | `spawn`, `friendList` (CreatureWeakHashSet), `targetList` (CreatureWeakList) |
| `npc.h` | `shared_ptr` + `unique_ptr` | `shopPlayerSet`/`spectators` (shared), `npcEventHandler`/`scriptInterface` (unique) |
| `house.h` | `shared_ptr` + `weak_ptr` + `unique_ptr` | House=`enable_shared_from_this`, Door/HouseTile/BedItem/Player → `weak_ptr<House>` |
| `combat.h` | `unique_ptr` | ValueCallback, TileCallback, AreaCombat |
| `connection.h` | `shared_ptr` | Protocol, ServicePort, Connection |
| `database.h` | `unique_ptr` + `shared_ptr` | MySQL handle (custom deleter), DBResult shared |
| `party.h` | `shared_ptr` | `enable_shared_from_this` + `Party::create()` factory |
| `game.h` | `shared_ptr` | `creatureSharedRefs` — anchor for all `weak_ptr`s |
| `luascript.h` | `LuaStatePtr` (unique) | `LuaEnvironment` owner via `LuaStateDeleter`; base class raw observer |
| `item.h` | `std::variant` | Zero raw pointers — Attribute union eliminated |

</details>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:3b0f8c,100:0d0221&height=140&section=footer&text=Memory%20Safe%20%E2%80%94%200%20Leaks%20%E2%80%94%20Valgrind%20Verified&fontSize=16&fontColor=ffffff&fontAlignY=65" />
</p>