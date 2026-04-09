# 🧠 Smart Pointer Audit — TFS 1.8 (8.60 Downgrade)

> **Objetivo:** Eliminar dangling pointers, memory leaks e undefined behavior via modernização seletiva de raw pointers para smart pointers.  
> **Valgrind final:** ✅ 0 definitely lost • 0 indirectly lost • 0 possibly lost • 0 errors

---

## 📊 Estado Atual do Codebase

| Tipo | Quantidade | Status |
|---|---|---|
| `unique_ptr` | 170 (+1 `lua_State`) | ✅ Migrado |
| `shared_ptr` | 119 (+4: Vocation, Group, Town, MonsterType) | ✅ Migrado |
| `weak_ptr` | 40 (+1: Tile) | ✅ Migrado |
| Raw observing pointers | ~2968 | ✅ Correto — não migrar |
| Lua/C interop raw | 200+ | ✅ Manter raw (obrigatório) |

---

## ✅ Fases Concluídas

### Fase 1 — Creature dangling refs → `weak_ptr`
**Arquivos:** `creature.h/cpp`, `monster.cpp`, `player.cpp`, `game.h/cpp`  
`attackedCreature`, `followCreature`, `master` → `weak_ptr` + `creatureSharedRefs` âncora em `game.h`.

---

### Fase 1b — Party / shopOwner → `weak_ptr` + factory
**Arquivos:** `party.h/cpp`, `player.h/cpp`, `protocolgame.cpp`  
`Party::create()` + `enable_shared_from_this`; `shopOwner` → `weak_ptr<Npc>`.

---

### Fase 1c — Shutdown leak fix
**Arquivos:** `connection.h/cpp`, `protocol.h`, `server.cpp`  
`releaseAllProtocols()` chamado em `die()` — corrige 3 leaks Valgrind (Protocol/Depot/Inventory).

---

### Fase 1d — Guild Lua `__gc` fix
**Arquivos:** `luaguild.cpp`, `iologindata.cpp`  
`luaGuildDelete` `__gc` handler — corrige leak de 664B de `shared_ptr<Guild>` no Lua userdata.

---

### Fase 1e — Item `__gc` null-pointer (Lua Safety Fix 1)
**Arquivos:** `luaitem.cpp`, `luacontainer.cpp`, `luateleport.cpp`, `luascript.h`  
`luaItemGC` registrado como `__gc` para Item/Container/Teleport — anula userdata (`*itemPtr = nullptr`). Sem toque em refcount (causava use-after-free no shutdown).

---

### Fase 1f — `executeTimerEvent` Item re-resolve (Fix 2)
**Arquivo:** `luascript.cpp`  
Cases `LuaData_Item/Container/Teleport`: `isRemoved()` → `pushnil` se item removido. Creature + Condition* leak fix via `shared_ptr` wrapper no scheduler.

---

### Fase 1g — `addEvent` safety flags hardcoded (Fix 3)
**Arquivos:** `configmanager.cpp`, `config.lua`, `config.lua.dist`  
`warnUnsafeScripts` + `convertUnsafeScripts` hardcoded `true`. Removidos do config — operadores não podem desligar.

---

### Fase 1h — Monster spawn → `weak_ptr`
**Arquivos:** `monster.h`, `monster.cpp`  
`Spawn*` → `weak_ptr<Spawn>`. `friendList` → `CreatureWeakHashSet` (`set<weak_ptr, owner_less>`). `targetList` → `CreatureWeakList` (`vector<weak_ptr<Creature>>`). Refcount manual eliminado.

---

### Fase 1i — `ProtocolGame parseSwitchCast` refcount fix
**Arquivo:** `protocolgame.cpp`  
2 bugs: `player = newCaster` sem increment/decrement → corrigido em ambos os paths do switch cast. Previne dangling + refcount leak.

---

### Fase 1j — Revert `luaItemGC` refcount (fix regressão)
**Arquivos:** `item.h`, `luascript.cpp`, `luaitem.cpp`  
Refcount em `setItemMetatable` causava 89 erros Valgrind + SIGSEGV no shutdown. Removido `luaRefCount` + `incrementReferenceCounter` do `setItemMetatable`. `__gc` agora só anula ponteiro.

---

### Fase 1k — `mapcache.cpp` delete → `unique_ptr` RAII
**Arquivo:** `mapcache.cpp`  
`destroyUnownedMapItem` substituído por `UnownedMapItemDeleter` + `unique_ptr`. 3 call sites: `.release()` se `placeCachedMapItem` sucede, RAII cleanup automático se falha. Exception-safe.

---

### Fase 1l — `Creature::summons` → `shared_ptr<Creature>`
**Arquivos:** `creature.h/cpp`, `game.cpp`, `monster.cpp`, `luacreature.cpp`  
`list<Creature*>` → `list<shared_ptr<Creature>>`. `setMaster` usa `shared_from_this()` + `find_if` para erase. Ancora `weak_ptr`s enquanto summon vivo. 8 call sites atualizados.

---

### Fase 1m — `AreaCombat*` + `ConditionDamage*` → `unique_ptr`
**Arquivos:** `combat.h/cpp`, `monsters.cpp`, `luacombat.cpp`, `items.cpp`  
`setArea()` recebe `unique_ptr<AreaCombat>`. 5x `new ConditionDamage` → `make_unique`. Fix SIGSEGV: `std::move(conditionDamage)` movido para o final do bloco (após todos os `addDamage`/`setParam` calls).

---

### Fase 2 — Lua userdata `__gc` safety net
**Arquivos:** `luaactions`, `luaglobalevent`, `luacreatureevent`, `luatalkaction`, `luamoveevent`, `luaweapons`, `luacondition`  
`__gc/__close/delete()` adicionado a 6 script event types. Previne leak quando `:register()` nunca é chamado. Condition: adicionado `__close + delete()`. Spell excluído: retorna ponteiros não-owned.

---

### Fase 4 — `protocolgame.h` → `CreatureRef<Player>`
**Arquivos:** `protocolgame.h/cpp`, `creature.h`  
`Player* player` → `CreatureRef<Player>` RAII wrapper sobre refcount manual. 7 sites (`release`, `login`, `spectate`, `connect`, `spectatorTurn`, `parseSwitchCast×2`) migrados para `acquire()`/`reset()`. Dangling risk eliminado.

---

### Fase 5a — NPC shopPlayerSet/spectators + tradePartner → `weak_ptr`
**Arquivos:** `npc.h/cpp`, `luanpc.cpp`, `player.h/cpp`, `game.h/cpp`  
`shopPlayerSet`/`spectators` → `set<shared_ptr<Player>>` (14 sites via `getCreatureSharedRef`). `tradePartner` → `weak_ptr<Player>` com getter/setter `.lock()` (12 sites em `game.cpp`).

---

### Fase 5b — House infra → `shared_ptr` + `weak_ptr`
**Arquivos:** `house.h/cpp`, `housetile.h/cpp`, `bed.h/cpp`, `player.h/cpp`  
`HouseMap` → `shared_ptr`, `House` → `enable_shared_from_this`. `Door::house`, `HouseTransferItem::house`, `HouseTile::house`, `BedItem::house`, `Player::editHouse` → `weak_ptr<House>`. ~50 sites, 8 arquivos.

---

### Fase 6 — `item.h` Attribute union → `std::variant`
**Arquivos:** `item.h`, `item.cpp`  
`union Value { int64_t; string*; custom*; }` → `std::variant<monostate, int64_t, string, CustomAttributeMap>`. Eliminadas ~60 linhas de copy/move/dtor manuais. Zero raw pointers restantes.

---

## ⏳ Pendências

| Tipo | Arquivo | Detalhe |
|---|---|---|
| `inventory[]` → `unique_ptr` array | `player.h` | Ownership ambíguo |
| `depotChests` → `unique_ptr`/`shared_ptr` map | `player.h` | Ownership ambíguo |
| `transferItem` → `unique_ptr`/`shared_ptr` | `house.h` | Ownership ambíguo |
| `spellList` → `unique_ptr` no container | `monsters.cpp` | `delete spell` manual |
| `new NetworkMessage(msg)` em lambda | `protocolgame.cpp:897` | Ownership não claro |

---

## 🔒 Raw Pointers que DEVEM Permanecer

| Categoria | Qtd | Motivo |
|---|---|---|
| Lua C API (`lua_State*`, parâmetros) | 200+ | C interop obrigatório |
| Raw observing pointers (`Creature*`, `Player*`, `Item*`, `Tile*`) | ~2968 | Pattern correto — observers sem ownership |
| `Npc* npc` em NpcEventsHandler | 1 | Back-pointer child→parent; handler nunca sobrevive ao dono |
| `Npc* curNpc` em ScriptEnvironment | 1 | Set/reset per-call, não persiste |
| `tradeItem`, `writeItem` em `player.h` | 2 | Refcount manual já protege (`incrementReferenceCounter`/`ReleaseItem`) |
| `new InstantSpell/RuneSpell` em `luaspells.cpp` | 2 sites | Lookup retorna ponteiro não-owned; `__gc` causaria double-free |
| `houseTiles`, `doorSet` em `house.h` | — | Map/Tile owns — observers seguros |

---

## 🗂️ Mapa de Módulos

| Módulo | Smart Pointer Usado | Observação |
|---|---|---|
| `tile.h` | `unique_ptr` | Item ground, TileItemVector, CreatureVector |
| `creature.h` | `weak_ptr` + `shared_ptr` | `attackedCreature`, `followCreature`, `master`, `lastAttacker` (weak); `summons` (shared list) |
| `player.h` | `shared_ptr` + `weak_ptr` + `unique_ptr` | `client` (shared), `party`/`shopOwner`/`tradePartner`/`editHouse` (weak), `walkTask` (unique) |
| `protocolgame.h` | `CreatureRef<Player>` | RAII wrapper, 7 sites automatizados |
| `monster.h` | `weak_ptr` | `spawn`, `friendList` (CreatureWeakHashSet), `targetList` (CreatureWeakList) |
| `npc.h` | `shared_ptr` + `unique_ptr` | `shopPlayerSet`/`spectators` (shared), `npcEventHandler`/`scriptInterface` (unique) |
| `house.h` | `shared_ptr` + `weak_ptr` + `unique_ptr` | House=`enable_shared_from_this`, Door/HouseTile/BedItem/Player → `weak_ptr<House>` |
| `combat.h` | `unique_ptr` | ValueCallback, TileCallback, AreaCombat |
| `connection.h` | `shared_ptr` | Protocol, ServicePort, Connection |
| `database.h` | `unique_ptr` + `shared_ptr` | MySQL handle (custom deleter), DBResult compartilhado |
| `party.h` | `shared_ptr` | `enable_shared_from_this` + `Party::create()` factory |
| `game.h` | `shared_ptr` | `creatureSharedRefs` — âncora para todos os `weak_ptr` funcionarem |
| `luascript.h` | `LuaStatePtr` (unique) | `LuaEnvironment` owner via `LuaStateDeleter`; base class raw observer |
| `item.h` | `std::variant` | Zero raw pointers — Attribute union eliminada |
