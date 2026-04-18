Guia completo para criar NPCs usando o sistema RevScript (NpcsHandler) no forgottenserver-downgrade-1.8-8.60.

---

## 📋 Índice

1. [Estrutura Básica](#estrutura-básica)
2. [Criando o NPC Type](#criando-o-npc-type)
3. [Sistema de Keywords](#sistema-de-keywords)
4. [Callbacks e Respostas](#callbacks-e-respostas)
5. [Requirements (Requisitos)](#requirements-requisitos)
6. [Shop System](#shop-system)
7. [Travel System](#travel-system)
8. [Storage e Data](#storage-e-data)
9. [Funções Disponíveis](#funções-disponíveis)
10. [Exemplos Completos](#exemplos-completos)

---

## 1. Estrutura Básica

### Padrão Moderno (Recomendado)

```lua
-- Criar o NPC Type
local npcType = Game.createNpcType("Nome do NPC")
npcType:speechBubble(0)  -- 0=none, 2=trade, 3=quest
npcType:outfit({lookType = 128, lookHead = 0, lookBody = 0, lookLegs = 0, lookFeet = 0, lookAddons = 0})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

-- Criar o Handler
local handler = NpcsHandler("Nome do NPC")

-- Configurar keywords de saudação e despedida
handler:setGreetKeywords({"hi", "hello"})
handler:setFarewellKeywords({"bye", "farewell"})
handler:setFarewellResponse({"Farewell, |PLAYERNAME|."})

-- Keyword de saudação
local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello |PLAYERNAME|!"})
```

### Padrão Antigo (Sistema Legado)

```lua
local internalNpcName = "Nome do NPC"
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

-- Callback obrigatório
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

## 2. Criando o NPC Type

### Propriedades do NPC

```lua
local npcType = Game.createNpcType("Nome do NPC")

-- Aparência
npcType:outfit({
    lookType = 128,      -- Tipo de outfit
    lookHead = 0,        -- Cor da cabeça (0-132)
    lookBody = 0,        -- Cor do corpo (0-132)
    lookLegs = 0,        -- Cor das pernas (0-132)
    lookFeet = 0,        -- Cor dos pés (0-132)
    lookAddons = 0       -- Addons (0, 1, 2, 3)
})

-- Atributos
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)  -- Intervalo entre movimentos (ms)
npcType:walkSpeed(100)       -- Velocidade de movimento
npcType:spawnRadius(3)       -- Raio de spawn

-- Comportamento
npcType:defaultBehavior()    -- Comportamento padrão
npcType:speechBubble(0)      -- 0=none, 2=trade, 3=quest
```

---

## 3. Sistema de Keywords

### Criando Keywords

```lua
local handler = NpcsHandler("Nome do NPC")

-- Keyword simples
local keyword1 = handler:keyword("trade")

-- Múltiplas keywords (mesmo comportamento)
local keyword2 = handler:keyword({"promot", "promotion", "promote"})

-- Sub-keyword (keyword dentro de keyword)
local greet = handler:keyword(handler.greetWords)
local trade = greet:keyword("trade")
local yes = trade:keyword("yes")
local no = trade:keyword("no")
```

### Greet e Farewell

```lua
-- Configurar palavras de saudação
handler:setGreetKeywords({"hi", "hello", "oi"})

-- Configurar respostas de saudação
handler:setGreetResponse({
    "Hello |PLAYERNAME|!",
    "Welcome |PLAYERNAME|!"
})

-- Configurar palavras de despedida
handler:setFarewellKeywords({"bye", "farewell", "tchau"})

-- Configurar respostas de despedida
handler:setFarewellResponse({
    "Goodbye |PLAYERNAME|!",
    "See you later!"
})

-- Keyword de saudação
local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello |PLAYERNAME|!"})
```

---

## 4. Callbacks e Respostas

### Resposta Simples

```lua
local trade = greet:keyword("trade")
trade:respond("I sell many items!")
```

### Resposta com Callback

```lua
local promote = greet:keyword("promote")

function promote:callback(npc, player, message, handler)
    if player:getLevel() < 20 then
        return true, "You need level 20!"
    end
    return true, "Do you want to be promoted for 20000 gold?"
end
```

### Callback com Lógica Complexa

```lua
local yes = promote:keyword("yes")

function yes:callback(npc, player, message, handler)
    -- Verificar level
    if player:getLevel() < 20 then
        return true, "You need level 20!"
    end
    
    -- Verificar se já está promovido
    local vocation = player:getVocation()
    local promotion = vocation:getPromotion()
    
    if not promotion then
        return true, "You are already promoted!"
    end
    
    -- Verificar dinheiro
    if not player:removeMoney(20000) then
        return true, "You don't have enough money!"
    end
    
    -- Promover
    player:setVocation(promotion)
    player:setStorageValue(PlayerStorageKeys.promotion, 1)
    player:getPosition():sendMagicEffect(CONST_ME_FIREWORK_RED)
    
    return true, "Congratulations! You are now promoted!"
end
```

### Variáveis Especiais

- `|PLAYERNAME|` - Nome do player
- `|NPCNAME|` - Nome do NPC

---

## 5. Requirements (Requisitos)

### Usando Requirements

```lua
local buy = trade:keyword("yes")
buy:respond("Here you go!")

local require = buy:requirements()

-- Level mínimo
require:level(20)

-- Premium account
require:premium(true)

-- Dinheiro (remove automaticamente)
require:removeMoney(10000)

-- Item necessário
require:item(2148, 100)  -- 100 gold coins

-- Remover item
require:removeItem(2148, 100, -1, true)

-- Storage value
require:storage(10001, 1, "==")

-- Não estar em PZ Lock
require:isPzLocked(false)

-- Não estar em combate
require:isInfight(false)

-- Mensagem de falha customizada
buy:failureRespond("You don't meet the requirements!")
```

### Operadores de Storage

- `"=="` - Igual
- `"!="` - Diferente
- `">"` - Maior que
- `"<"` - Menor que
- `">="` - Maior ou igual
- `"<="` - Menor ou igual

---

## 6. Shop System

### Criando uma Shop

```lua
-- No handler
local trade = greet:keyword("trade")
trade:respond("Here are my items!")
trade:shop(1)  -- ID da shop

-- Criar a shop
local shop = NpcShop("Nome do NPC", 1)

-- Adicionar itens (itemId, buyPrice, sellPrice)
shop:addItem(3031, 100, 50)   -- gold coin
shop:addItem(2152, 10000, 0)  -- platinum coin (não compra)
shop:addItem(3003, 0, 50)     -- rope (só compra)

-- Desconto por storage
shop:addDiscount(10001, 10)  -- 10% desconto se storage 10001 = 1
shop:addDiscount(10002)      -- Desconto = valor do storage
```

### Shop com Múltiplas Categorias

```lua
local trade = greet:keyword("trade")
trade:respond("I sell {weapons} and {armor}!")

local weapons = trade:keyword("weapons")
weapons:respond("Here are my weapons!")
weapons:shop(1)

local armor = trade:keyword("armor")
armor:respond("Here is my armor!")
armor:shop(2)

-- Shop 1: Weapons
local shop1 = NpcShop("Nome do NPC", 1)
shop1:addItem(3285, 2000, 1000)  -- longsword

-- Shop 2: Armor
local shop2 = NpcShop("Nome do NPC", 2)
shop2:addItem(3412, 200, 50)  -- wooden shield
```

---

## 7. Travel System

### Sistema de Viagem Simples

```lua
local handler = NpcsHandler("Captain")

local destinations = {
    temple = {
        position = Position(1000, 1000, 7),
        money = 100,
        level = 1,
        premium = false
    },
    city = {
        position = Position(1000, 998, 7),
        money = 300,
        level = 20,
        premium = true
    }
}

handler:travelTo(destinations)
```

### Travel Manual

```lua
local travel = greet:keyword("travel")
travel:respond("Where do you want to go?")

local toCity = travel:keyword("city")
toCity:respond("Do you want to travel to the city for 100 gold?")

local yes = toCity:keyword("yes")
yes:respond("Have a nice trip!")
yes:teleport(Position(1000, 1000, 7), CONST_ME_TELEPORT, CONST_ME_TELEPORT)

local require = yes:requirements()
require:removeMoney(100)
require:level(10)
require:isPzLocked(false)
```

---

## 8. Storage e Data

### Storage Value

```lua
-- Definir storage ao completar keyword
local quest = greet:keyword("quest")
quest:setStorageValue(10001, 1)

-- Verificar storage antes de responder
local reward = greet:onStorageValue(10001, 1, "==")
reward:respond("You already completed this quest!")

local noReward = greet:onStorageValue(10001, -1, "==")
noReward:respond("You haven't completed the quest yet!")
```

### Player Data (Temporário)

```lua
function keyword:callback(npc, player, message, handler)
    -- Adicionar data
    handler:addData(player, "questStep", "2")
    
    -- Obter data
    local step = handler:getData(player, "questStep")
    
    -- Obter todos os dados
    local allData = handler:getAllData(player)
    
    -- Resetar data
    handler:resetData(player)
    
    return true, "Step: " .. (step or "none")
end
```

### Talk State

```lua
-- Definir talk state
handler:setTalkState(keyword, player)

-- Obter talk state
local state = handler:getTalkState(player)

-- Resetar talk state
handler:resetTalkState()
```

---

## 9. Funções Disponíveis

### Handler Functions

```lua
-- Keywords
handler:keyword(words)
handler:setGreetKeywords(words)
handler:setFarewellKeywords(words)
handler:setGreetResponse(texts)
handler:setFarewellResponse(texts)

-- Responses
keyword:respond(text)
keyword:getResponse()
keyword:getResponses()
keyword:failureRespond(text)

-- Requirements
keyword:requirements()

-- Shop
keyword:shop(id)
handler:setActiveShop(player, id)
handler:getActiveShop(player)

-- Storage
keyword:setStorageValue(key, value)
keyword:onStorageValue(key, value, operator)

-- Data
handler:addData(player, key, data)
handler:getData(player, key)
handler:getAllData(player)
handler:resetData(player)

-- Talk State
handler:setTalkState(state, player)
handler:getTalkState(player)
handler:resetTalkState()

-- Actions
keyword:teleport(position, effectFrom, effectTo)
keyword:addItems(items, container, inbox)
keyword:farewell()

-- Callback
function keyword:callback(npc, player, message, handler)
    return true, "Response text"
end
```

### Player Functions

```lua
player:getLevel()
player:getVocation()
player:isPremium()
player:getMoney()
player:removeMoney(amount)
player:addMoney(amount)
player:addItem(itemId, count)
player:removeItem(itemId, count)
player:getStorageValue(key)
player:setStorageValue(key, value)
player:getPosition()
player:sendMagicEffect(effect)
player:getName()
player:getGuid()
```

---

## 10. Exemplos Completos

### Exemplo 1: NPC de Promotion

```lua
local npcType = Game.createNpcType("Promotion Master")
npcType:speechBubble(0)
npcType:outfit({lookType = 133, lookHead = 20, lookBody = 39, lookLegs = 45, lookFeet = 7, lookAddons = 0})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

local handler = NpcsHandler("Promotion Master")
handler:setGreetKeywords({"hi", "hello"})
handler:setFarewellKeywords({"bye", "farewell"})
handler:setFarewellResponse({"Farewell, |PLAYERNAME|."})

local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello |PLAYERNAME|! I can {promote} you."})

local promote = greet:keyword({"promot", "promotion", "promote"})

function promote:callback(npc, player, message, handler)
    return true, "I can promote you for 20000 gold. Do you want to be promoted?"
end

local yes = promote:keyword("yes")

function yes:callback(npc, player, message, handler)
    if player:getStorageValue(PlayerStorageKeys.promotion) == 1 then
        return true, "You are already promoted!"
    end
    
    if player:getLevel() < 20 then
        return true, "You need level 20!"
    end
    
    local vocation = player:getVocation()
    local promotion = vocation:getPromotion()
    
    if not promotion then
        return true, "Your vocation cannot be promoted!"
    end
    
    if not player:removeMoney(20000) then
        return true, "You don't have enough money!"
    end
    
    player:setVocation(promotion)
    player:setStorageValue(PlayerStorageKeys.promotion, 1)
    player:getPosition():sendMagicEffect(CONST_ME_FIREWORK_RED)
    
    return true, "Congratulations! You are now promoted!"
end

local no = promote:keyword("no")
no:respond("Come back when you're ready!")
```

### Exemplo 2: NPC de Shop

```lua
local npcType = Game.createNpcType("Merchant")
npcType:speechBubble(2)
npcType:outfit({lookType = 128, lookHead = 40, lookBody = 95, lookLegs = 114, lookFeet = 27, lookAddons = 1})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

local handler = NpcsHandler("Merchant")
handler:setGreetKeywords({"hi", "hello"})
handler:setFarewellKeywords({"bye", "farewell"})
handler:setFarewellResponse({"Farewell!"})

local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello! I sell {weapons} and {armor}."})

local weapons = greet:keyword("weapons")
weapons:respond("Here are my weapons!")
weapons:shop(1)

local armor = greet:keyword("armor")
armor:respond("Here is my armor!")
armor:shop(2)

local shop1 = NpcShop("Merchant", 1)
shop1:addItem(3285, 2000, 1000)  -- longsword
shop1:addItem(3267, 50, 25)      -- dagger

local shop2 = NpcShop("Merchant", 2)
shop2:addItem(3412, 200, 50)     -- wooden shield
shop2:addItem(3409, 500, 200)    -- steel shield
```

### Exemplo 3: NPC de Travel

```lua
local npcType = Game.createNpcType("Captain")
npcType:speechBubble(0)
npcType:outfit({lookType = 151, lookHead = 78, lookBody = 115, lookLegs = 85, lookFeet = 114, lookAddons = 2})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

local handler = NpcsHandler("Captain")

local destinations = {
    temple = {
        position = Position(1000, 1000, 7),
        money = 100,
        level = 1,
        premium = false,
        isPzLocked = false,
        isInfight = false
    },
    city = {
        position = Position(1000, 998, 7),
        money = 300,
        level = 20,
        premium = true,
        isPzLocked = false,
        isInfight = false
    }
}

handler:travelTo(destinations)
```

### Exemplo 4: Quest NPC

```lua
local npcType = Game.createNpcType("Quest Master")
npcType:speechBubble(3)
npcType:outfit({lookType = 130, lookHead = 114, lookBody = 114, lookLegs = 114, lookFeet = 114, lookAddons = 0})
npcType:health(100)
npcType:maxHealth(100)
npcType:walkInterval(2000)
npcType:walkSpeed(100)
npcType:spawnRadius(3)
npcType:defaultBehavior()

local handler = NpcsHandler("Quest Master")
handler:setGreetKeywords({"hi", "hello"})
handler:setFarewellKeywords({"bye", "farewell"})
handler:setFarewellResponse({"Farewell!"})

local greet = handler:keyword(handler.greetWords)
greet:setGreetResponse({"Hello! I have a {quest} for you."})

-- Player não tem a quest
local noQuest = greet:onStorageValue(10001, -1, "==")
local quest = noQuest:keyword("quest")
quest:respond("Can you bring me 10 wolf paws?")

local accept = quest:keyword("yes")
accept:respond("Great! Come back when you have them.")
accept:setStorageValue(10001, 1)

-- Player tem a quest mas não completou
local hasQuest = greet:onStorageValue(10001, 1, "==")
local mission = hasQuest:keyword({"quest", "mission"})

function mission:callback(npc, player, message, handler)
    if player:getItemCount(5897) >= 10 then
        return true, "You have the wolf paws! Do you want your {reward}?"
    end
    return true, "You still need to bring me 10 wolf paws!"
end

local reward = mission:keyword("reward")

function reward:callback(npc, player, message, handler)
    if player:getItemCount(5897) >= 10 then
        player:removeItem(5897, 10)
        player:addItem(2152, 1)  -- platinum coin
        player:setStorageValue(10001, 2)
        player:getPosition():sendMagicEffect(CONST_ME_FIREWORK_YELLOW)
        return true, "Here is your reward! Thank you!"
    end
    return true, "You don't have the items!"
end

-- Player completou a quest
local completed = greet:onStorageValue(10001, 2, "==")
local thanks = completed:keyword("quest")
thanks:respond("Thank you for your help!")
```

---

## 📝 Notas Importantes

1. **Sempre use `function keyword:callback()`** para lógica complexa
2. **`return true, "message"`** no callback para responder
3. **Requirements são verificados automaticamente** antes do callback
4. **Storage -1** significa que não existe
5. **|PLAYERNAME|** é substituído automaticamente
6. **Callbacks recebem**: `npc, player, message, handler`
7. **Shop IDs** devem ser únicos por NPC
8. **defaultBehavior()** é necessário para o NPC funcionar

---

## 🐛 Troubleshooting

### NPC não responde
- Verifique se usou `defaultBehavior()`
- Verifique se as keywords estão corretas
- Use `/reload npcs` após modificar

### Callback não funciona
- Use `function keyword:callback()` não `keyword:onAnswer()`
- Sempre retorne `true, "message"`

### Shop não abre
- Verifique se o shop ID está correto
- Verifique se criou o `NpcShop` com o mesmo nome do NPC

### Requirements não funcionam
- Requirements são verificados ANTES do callback
- Use `failureRespond()` para mensagem customizada

---

**Desenvolvido para**: forgottenserver-downgrade-1.8-8.60  
**Sistema**: RevScript NpcsHandler  
**Versão**: 1.0  
**Autor**: Mateuzkl
