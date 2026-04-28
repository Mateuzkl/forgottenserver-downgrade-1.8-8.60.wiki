<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,40:1a0550,70:3b0f8c,100:7c3aed&height=240&section=header&text=%F0%9F%93%9C%20RevScript%20NPC%20System&fontSize=48&fontColor=ffffff&fontAlignY=40&desc=Guia%20Avan%C3%A7ado%20de%20NPCs%20%7C%20TFS%201.8%20(PT-BR)&descAlignY=62&descSize=17&animation=fadeIn" />
</p>

## 📋 Guia Completo: NpcsHandler

Este tutorial cobre tudo o que você precisa saber sobre o moderno sistema **NpcsHandler**, projetado para alta performance e scripts declarativos.

---

## Compatibilidade com NPC RevScript do Crystal Server

O TFS 1.8-8.60 agora carrega NPCs RevScript de qualquer pasta direta dentro de `data/npc/`, exceto `data/npc/lib/`, e faz busca recursiva em cada pasta.

Estrutura suportada:

```text
data/npc/
├── lib/
│   ├── npc.lua
│   └── crystalcompat/
├── lua/
├── npc_CRYSTALSERVER_REV/
│   └── subpasta/
│       └── Delowen.lua
└── qualquer_pasta/
    └── sub/
        └── npc.lua
```

Detalhes importantes:

- O nome da pasta nao e hardcoded. Pode renomear `npc_CRYSTALSERVER_REV` que continua carregando.
- Subpastas funcionam automaticamente.
- Arquivos `.lua` sao ordenados antes do load.
- Arquivos com `#` no nome continuam ignorados.
- `data/npc/lib/` fica reservado para libs e helpers de compatibilidade.
- `dofile()` no estilo Crystal e resolvido dinamicamente por `data/npc/lib/crystalcompat/`.

Quando um NPC nao e encontrado, a engine agora mostra diagnostico detalhado em ingles, dizendo que nao achou RevScript nas pastas escaneadas de `data/npc/` e que o XML fallback tambem nao existe.

---

### 📑 Índice

| 🏗️ Fundamentos | ⚙️ Mecânicas | 🎒 Sistemas | 🆘 Extra |
| :--- | :--- | :--- | :--- |
| [1. Estrutura Básica](#1-estrutura-b%C3%A1sica) | [3. Sistema de Keywords](#3-keyword-system) | [6. Sistema de Loja](#6-shop-system) | [9. Fun%C3%A7%C3%B5es Dispon%C3%ADveis](#9-available-functions) |
| [2. Tipo de NPC](#2-creating-the-npc-type) | [4. Callbacks](#4-callbacks-and-responses) | [7. Sistema de Viagem](#7-travel-system) | [10. Exemplos Completos](#10-complete-examples) |
| | [5. Requisitos](#5-requirements) | [8. Storage e Dados](#8-storage-and-data) | [🐛 Solu%C3%A7%C3%A3o de Problemas](#-troubleshooting) |

---


## 1. Basic Structure

### Modern Pattern (Recommended)

```lua
-- Create NPC Type
local npcType = Game.createNpcType("NPC Name")
npcType:outfit({lookType = 128, lookHead = 0, lookBody = 0, lookLegs = 0, lookFeet = 0, lookAddons = 0})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

-- Create Handler
local handler = NpcsHandler("NPC Name")

-- Configure greeting and farewell keywords
handler:setGreetKeywords({"hi", "hello"})
handler:setFarewellKeywords({"bye", "farewell"})
handler:setFarewellResponse({"Farewell, |PLAYERNAME|."})

-- Greeting keyword
local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello |PLAYERNAME|!"})
```

### Legacy Pattern

```lua
local internalNpcName = "NPC Name"
local npcType = Game.createNpcType(internalNpcName)
local npcConfig = {}

npcConfig.name = internalNpcName
npcConfig.description = internalNpcName
npcConfig.health = 100
npcConfig.maxHealth = npcConfig.health
npcConfig.walkInterval = 2000
npcConfig.walkRadius = 2
npcConfig.outfit = {lookType = 128}
npcConfig.flags = {floorchange = false}

local keywordHandler = KeywordHandler:new()
local npcHandler = NpcHandler:new(keywordHandler)

npcType.onAppear = function(npc, creature)
    npcHandler:onCreatureAppear(creature)
end
npcType.onDisappear = function(npc, creature)
    npcHandler:onCreatureDisappear(creature)
end
npcType.onSay = function(npc, creature, type, message)
    npcHandler:onCreatureSay(creature, type, message)
end
npcType.onCloseChannel = function(npc, creature)
    npcHandler:onCloseChannel(creature)
end
npcType.onThink = function(npc, interval)
    npcHandler:onThink()
end

-- Required callback
local function creatureSayCallback(npc, creature, type, message)
    local player = Player(creature)
    if not npcHandler:checkInteraction(npc, creature) then
        return false
    end
    return true
end

npcHandler:setCallback(CALLBACK_MESSAGE_DEFAULT, creatureSayCallback)
npcHandler:setMessage(MESSAGE_GREET, "Hello |PLAYERNAME|!")
npcHandler:setMessage(MESSAGE_FAREWELL, "Goodbye!")
npcHandler:addModule(FocusModule:new(), npcConfig.name, true, true, true)

npcType:register(npcConfig)
```

---

## 2. Creating the NPC Type

### NPC Properties

```lua
local npcType = Game.createNpcType("NPC Name")

-- Appearance
npcType:outfit({
    lookType = 128,      -- Outfit type
    lookHead = 0,        -- Head color (0-132)
    lookBody = 0,        -- Body color (0-132)
    lookLegs = 0,        -- Legs color (0-132)
    lookFeet = 0,        -- Feet color (0-132)
    lookAddons = 0       -- Addons (0, 1, 2, 3)
})

-- Attributes
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)  -- Movement interval (ms)
npcType:walkSpeed(100)       -- Movement speed
npcType:spawnRadius(3)       -- Spawn radius

-- Behavior
npcType:defaultBehavior()
```

---

## 3. Keyword System

### Creating Keywords

```lua
local handler = NpcsHandler("NPC Name")

-- Simple keyword
local keyword1 = handler:keyword("trade")

-- Multiple keywords
local keyword2 = handler:keyword({"promote", "promotion"})

-- Sub-keyword system
local greet = handler:keyword(handler.greetWords)
local trade = greet:keyword("trade")
local yes = trade:keyword("yes")
local no = trade:keyword("no")
```

### Greeting and Farewell

```lua
-- Greeting words
handler:setGreetKeywords({"hi", "hello", "hey"})

-- Greeting responses
handler:setGreetResponse({
    "Hello |PLAYERNAME|!",
    "Welcome |PLAYERNAME|!"
})

-- Farewell words
handler:setFarewellKeywords({"bye", "farewell"})

-- Farewell responses
handler:setFarewellResponse({
    "Goodbye |PLAYERNAME|!",
    "See you later!"
})

-- Greeting keyword
local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello |PLAYERNAME|!"})
```

---

## 4. Callbacks and Responses

### Simple Response

```lua
local trade = greet:keyword("trade")
trade:respond("I sell many items!")
```

### Callback Response

```lua
local promote = greet:keyword("promote")

function promote:callback(npc, player, message, handler)
    if player:getLevel() < 20 then
        return true, "You need level 20!"
    end
    return true, "Do you want promotion for 20000 gold?"
end
```

### Complex Callback

```lua
local yes = promote:keyword("yes")

function yes:callback(npc, player, message, handler)
    if player:getLevel() < 20 then
        return true, "You need level 20!"
    end

    local vocation = player:getVocation()
    local promotion = vocation:getPromotion()

    if not promotion then
        return true, "You are already promoted!"
    end

    if not player:removeMoney(20000) then
        return true, "You don't have enough money!"
    end

    player:setVocation(promotion)
    player:setStorageValue(PlayerStorageKeys.promotion, 1)
    player:getPosition():sendMagicEffect(CONST_ME_FIREWORK_RED)

    return true, "Congratulations! You are now promoted!"
end
```

### Special Variables

* |PLAYERNAME| = Player name
* |NPCNAME| = NPC name

---

## 5. Requirements

### Using Requirements

```lua
local buy = trade:keyword("yes")
buy:respond("Here you go!")

local require = buy:requirements()

-- Minimum level
require:level(20)

-- Premium account
require:premium(true)

-- Money removal
require:removeMoney(10000)

-- Required item
require:item(2148, 100)

-- Remove item
require:removeItem(2148, 100, -1, true)

-- Storage condition
require:storage(10001, 1, "==")

-- Not in PZ lock
require:isPzLocked(false)

-- Not in combat
require:isInfight(false)

-- Custom failure message
buy:failureRespond("You don't meet the requirements!")
```

### Storage Operators

* "==" equal
* "!=" not equal
* ">" greater
* "<" less
* ">=" greater or equal
* "<=" less or equal

````

---

## 6. Shop System

### Creating a Shop

```lua
local trade = greet:keyword("trade")
trade:respond("Here are my items!")
trade:shop(1)

local shop = NpcShop("NPC Name", 1)

shop:addItem(3031, 100, 50)   -- gold coin
shop:addItem(2152, 10000, 0)  -- platinum coin
shop:addItem(3003, 0, 50)     -- rope

shop:addDiscount(10001, 10)   -- 10% discount
````

---

## 7. Travel System

```lua
local destinations = {
    temple = {
        position = Position(1000, 1000, 7),
        money = 100,
        level = 1,
        premium = false
    }
}

handler:travelTo(destinations)
```

---

## 8. Storage and Data

```lua
keyword:setStorageValue(10001, 1)
keyword:onStorageValue(10001, 1, "==")
```

---

## 9. Available Functions

### Handler

```lua
handler:keyword(words)
handler:setGreetKeywords(words)
handler:setFarewellKeywords(words)
handler:setGreetResponse(texts)
handler:setFarewellResponse(texts)
```

### Keyword

```lua
keyword:respond(text)
keyword:requirements()
keyword:shop(id)
keyword:teleport(position)
```

---

## 10. Notes

> [!NOTE]
> * Sempre use callback para lógica complexa
> * Retorno: true, "mensagem"
> * Requisitos são verificados antes do callback
> * storage -1 = não definido
> * |PLAYERNAME| é substituído automaticamente
> * defaultBehavior() é obrigatório

---

## 🐛 Troubleshooting

* NPC not responding: check defaultBehavior()
* Callback not working: use function keyword:callback
* Shop not opening: check shop ID

---

**System:** RevScript NpcsHandler
**Version:** 1.0
