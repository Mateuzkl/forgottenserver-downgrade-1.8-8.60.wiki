# 📜 Sistema RevScript — Guia Completo

> **Sistema moderno de scripts para TFS 1.8 Downgrade 8.60 — Sem necessidade de registro XML**

---

## 🚀 O que é RevScript?

**RevScript** é uma forma moderna e alternativa de registrar scripts no TFS sem precisar de arquivos XML. Em vez de editar `actions.xml`, `movements.xml`, `talkactions.xml`, etc., você simplesmente coloca seus scripts Lua dentro de `data/scripts/` (ou qualquer subpasta), e eles são automaticamente registrados.

### Principais Vantagens

| Sistema Tradicional | Sistema RevScript |
|:-------------------|:-----------------|
| Requer registro XML | Auto-registro |
| Arquivos separados para cada tipo de evento | Múltiplos tipos de evento em um arquivo |
| Mapeamento manual de ID/palavras | Registro programático |
| Mais difícil de manter | Mais limpo e organizado |

---

## 📁 Estrutura de Arquivos

### Localização dos Scripts

```
data/
├── scripts/              ← Coloque seus RevScripts aqui
│   ├── actions/
│   ├── creatureevents/
│   ├── globalevents/
│   ├── movements/
│   ├── spells/
│   ├── talkactions/
│   └── weapons/
└── monster/              ← Scripts de monstros vão aqui
    └── scripts/
```

> 💡 **Dica**: Você pode organizar scripts em qualquer estrutura de subpastas dentro de `data/scripts/`

---

## 🧩 Metatables Disponíveis

RevScript suporta os seguintes tipos de eventos:

| Metatable | Uso |
|-----------|-----|
| `Action()` | Uso de itens (onUse) |
| `CreatureEvent("nome")` | Eventos de jogador/criatura (login, logout, morte, etc.) |
| `GlobalEvent("nome")` | Eventos globais do servidor (startup, shutdown, timers) |
| `MonsterType("nome")` | Definições e comportamentos de monstros |
| `MoveEvent()` | Pisar em tiles, equipar/desequipar itens |
| `Spell("nome")` | Lançamento de magias |
| `TalkAction("palavras")` | Comandos de chat |
| `Weapon(WEAPON_TYPE)` | Ataques com armas |

---

## 📝 Estrutura Básica de Script

Todo RevScript segue este padrão:

```lua
-- 1. Cabeçalho: Criar a metatable
local nomeScript = Metatable()

-- 2. Configuração (opcional)
nomeScript:metodo(valor)

-- 3. Função: Definir o comportamento
function nomeScript.onEvento(parametros)
    -- Seu código aqui
    return true
end

-- 4. Registro: Registrar IDs, palavras, etc.
nomeScript:id(1234)

-- 5. Rodapé: Registrar o script
nomeScript:register()
```

---

## 🔧 Action() — Uso de Itens

### Exemplo Básico

```lua
local action = Action()

function action.onUse(player, item, fromPosition, target, toPosition, isHotkey)
    player:sendTextMessage(MESSAGE_STATUS_DEFAULT, "Você usou o item: " .. item:getId())
    return true
end

action:id(2550) -- Foice
action:register()
```

### Métodos Disponíveis

| Método | Descrição | Exemplo |
|--------|-----------|---------|
| `id(ids)` | Registrar por ID(s) do item | `action:id(2550)` ou `action:id(2550, 2551, 2552)` |
| `aid(ids)` | Registrar por Action ID(s) | `action:aid(1000)` |
| `uid(ids)` | Registrar por Unique ID(s) | `action:uid(5000)` |
| `allowFarUse(bool)` | Permitir uso à distância | `action:allowFarUse(true)` |
| `blockWalls(bool)` | Bloquear uso através de paredes | `action:blockWalls(false)` |
| `checkFloor(bool)` | Exigir mesmo nível de andar | `action:checkFloor(false)` |

### Exemplo Avançado: Baú de Quest

```lua
local questChest = Action()

function questChest.onUse(player, item, fromPosition, target, toPosition, isHotkey)
    local storage = 10001
    
    if player:getStorageValue(storage) == 1 then
        player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "O baú está vazio.")
        return true
    end
    
    player:addItem(2160, 10) -- 10 crystal coins
    player:setStorageValue(storage, 1)
    player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "Você encontrou 10 crystal coins!")
    return true
end

questChest:uid(5001)
questChest:register()
```

---

## 👤 CreatureEvent("nome") — Eventos de Jogador

### Interfaces Disponíveis

| Interface | Acionado Quando |
|-----------|-----------------|
| `onLogin(player)` | Jogador faz login |
| `onLogout(player)` | Jogador faz logout |
| `onThink(creature, interval)` | Criatura pensa (periódico) |
| `onPrepareDeath(creature, killer)` | Antes da criatura morrer |
| `onDeath(creature, corpse, killer, ...)` | Criatura morre |
| `onKill(creature, target)` | Criatura mata outra |
| `onAdvance(player, skill, oldLevel, newLevel)` | Jogador avança skill/level |
| `onModalWindow(player, modalWindowId, buttonId, choiceId)` | Interação com janela modal |
| `onTextEdit(player, item, text)` | Jogador edita texto (livros, placas) |
| `onHealthChange(creature, attacker, ...)` | Vida muda |
| `onManaChange(creature, attacker, ...)` | Mana muda |
| `onExtendedOpCode(player, opcode, buffer)` | Opcode estendido recebido |

### Exemplo: Mensagem de Boas-Vindas no Login

```lua
local loginEvent = CreatureEvent("MensagemBoasVindas")

function loginEvent.onLogin(player)
    player:sendTextMessage(MESSAGE_STATUS_DEFAULT, "Bem-vindo ao servidor, " .. player:getName() .. "!")
    player:getPosition():sendMagicEffect(CONST_ME_FIREWORK_YELLOW)
    return true
end

loginEvent:register()
```

### Exemplo: Recompensa por Level

```lua
local levelReward = CreatureEvent("RecompensaLevel")

function levelReward.onAdvance(player, skill, oldLevel, newLevel)
    if skill ~= SKILL_LEVEL then
        return true
    end
    
    if newLevel >= 100 and oldLevel < 100 then
        player:addItem(2160, 50) -- 50 crystal coins
        player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "Parabéns por alcançar o level 100! Você recebeu 50 crystal coins!")
    end
    
    return true
end

levelReward:register()
```

---

## 🌍 GlobalEvent("nome") — Eventos do Servidor

### Interfaces Disponíveis

| Interface | Acionado Quando |
|-----------|-----------------|
| `onThink(interval)` | Execução periódica |
| `onTime(interval)` | Horário específico do dia |
| `onStartup()` | Servidor inicia |
| `onShutdown()` | Servidor desliga |
| `onRecord(current, old)` | Novo recorde de jogadores |

### Exemplo: Mensagem de Inicialização

```lua
local startup = GlobalEvent("InicializacaoServidor")

function startup.onStartup()
    print(">> Servidor iniciado com sucesso!")
    return true
end

startup:register()
```

### Exemplo: Aviso de Reinício Diário

```lua
local avisoReinicio = GlobalEvent("ReinicioDiario")

function avisoReinicio.onTime(interval)
    Game.broadcastMessage("O servidor será reiniciado em 5 minutos!", MESSAGE_STATUS_WARNING)
    return true
end

avisoReinicio:time("05:55") -- 5:55 da manhã diariamente
avisoReinicio:register()
```

### Exemplo: Evento Periódico (A cada 30 segundos)

```lua
local eventoPeriodico = GlobalEvent("VerificacaoPeriodica")

function eventoPeriodico.onThink(interval)
    print("Isso executa a cada 30 segundos")
    return true
end

eventoPeriodico:interval(30000) -- 30000ms = 30 segundos
eventoPeriodico:register()
```

---

## 🚶 MoveEvent() — Eventos de Tile e Equipamento

### Interfaces Disponíveis

| Interface | Acionado Quando |
|-----------|-----------------|
| `onEquip(player, item, slot, isCheck)` | Jogador equipa item |
| `onDeEquip(player, item, slot, isCheck)` | Jogador desequipa item |
| `onStepIn(creature, item, position, fromPosition)` | Criatura pisa no tile |
| `onStepOut(creature, item, position, fromPosition)` | Criatura sai do tile |
| `onAddItem(moveitem, tileitem, position)` | Item adicionado ao tile |
| `onRemoveItem(moveitem, tileitem, position)` | Item removido do tile |

### Métodos Disponíveis

| Método | Descrição | Exemplo |
|--------|-----------|---------|
| `id(ids)` | Registrar por ID(s) do item | `moveevent:id(2550)` |
| `aid(ids)` | Registrar por Action ID(s) | `moveevent:aid(1000)` |
| `uid(ids)` | Registrar por Unique ID(s) | `moveevent:uid(5000)` |
| `position(positions)` | Registrar por posição | `moveevent:position({x=100, y=100, z=7})` |
| `level(lvl)` | Nível mínimo requerido | `moveevent:level(50)` |
| `magiclevel(lvl)` | Magic level mínimo | `moveevent:magiclevel(25)` |
| `premium(bool)` | Premium requerido | `moveevent:premium(true)` |
| `vocation(name, show, last)` | Restrição de vocação | `moveevent:vocation("Sorcerer", true, false)` |

### Exemplo: Bônus de Equipamento

```lua
local bonusEquip = MoveEvent()

function bonusEquip.onEquip(player, item, slot, isCheck)
    if isCheck then
        return true
    end
    
    player:addHealth(500)
    player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "Você se sente mais saudável! (+500 HP)")
    return true
end

function bonusEquip.onDeEquip(player, item, slot, isCheck)
    if isCheck then
        return true
    end
    
    player:addHealth(-500)
    player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "Você se sente mais fraco. (-500 HP)")
    return true
end

bonusEquip:id(2472) -- Magic plate armor
bonusEquip:register()
```

### Exemplo: Tile de Teleporte

```lua
local teleporte = MoveEvent()

function teleporte.onStepIn(creature, item, position, fromPosition)
    local player = creature:getPlayer()
    if not player then
        return true
    end
    
    local destino = Position(1000, 1000, 7)
    player:teleportTo(destino)
    destino:sendMagicEffect(CONST_ME_TELEPORT)
    return true
end

teleporte:aid(1234)
teleporte:register()
```

---

## ✨ Spell("nome") — Magias

### Exemplo: Magia Instantânea

```lua
local combat = Combat()
combat:setParameter(COMBAT_PARAM_TYPE, COMBAT_FIREDAMAGE)
combat:setParameter(COMBAT_PARAM_EFFECT, CONST_ME_FIREAREA)
combat:setArea(createCombatArea(AREA_CIRCLE3X3))

function onGetFormulaValues(player, level, magicLevel)
    local min = (level / 5) + (magicLevel * 5) + 20
    local max = (level / 5) + (magicLevel * 8) + 40
    return -min, -max
end

combat:setCallback(CALLBACK_PARAM_LEVELMAGICVALUE, "onGetFormulaValues")

local spell = Spell("instant")

function spell.onCastSpell(creature, variant)
    return combat:execute(creature, variant)
end

spell:name("Bomba de Fogo")
spell:words("exevo flam hur")
spell:group("attack")
spell:vocation("sorcerer", "master sorcerer")
spell:id(50)
spell:cooldown(4000) -- 4 segundos
spell:groupCooldown(2000) -- 2 segundos
spell:level(30)
spell:mana(150)
spell:isSelfTarget(true)
spell:isAggressive(true)
spell:needLearn(false)
spell:register()
```

### Métodos Disponíveis

| Método | Descrição |
|--------|-----------|
| `name(nome)` | Nome da magia |
| `words(palavras)` | Palavras mágicas |
| `group(grupo)` | Grupo da magia (attack, healing, support) |
| `vocation(voc1, voc2, ...)` | Vocações permitidas |
| `id(id)` | ID da magia |
| `cooldown(ms)` | Cooldown individual |
| `groupCooldown(ms)` | Cooldown do grupo |
| `level(lvl)` | Nível mínimo |
| `mana(mana)` | Custo de mana |
| `soul(soul)` | Custo de soul |
| `isPremium(bool)` | Premium requerido |
| `isAggressive(bool)` | Magia agressiva |
| `needLearn(bool)` | Precisa ser aprendida |
| `isSelfTarget(bool)` | Alvo próprio |

---

## 💬 TalkAction("palavras") — Comandos de Chat

### Exemplo: Comando Simples

```lua
local ola = TalkAction("!ola")

function ola.onSay(player, words, param, type)
    player:say("Olá, " .. player:getName() .. "!", TALKTYPE_MONSTER_SAY)
    return true
end

ola:separator(" ")
ola:register()
```

### Exemplo: Comando de Teleporte com Parâmetros

```lua
local comandoTeleporte = TalkAction("/tp")

function comandoTeleporte.onSay(player, words, param, type)
    if not player:getGroup():getAccess() then
        return false
    end
    
    local split = param:split(",")
    if #split < 3 then
        player:sendCancelMessage("Uso: /tp x,y,z")
        return false
    end
    
    local position = Position(tonumber(split[1]), tonumber(split[2]), tonumber(split[3]))
    player:teleportTo(position)
    position:sendMagicEffect(CONST_ME_TELEPORT)
    return true
end

comandoTeleporte:separator(" ")
comandoTeleporte:register()
```

---

## ⚔️ Weapon(WEAPON_TYPE) — Scripts de Armas

### Tipos de Armas

- `WEAPON_SWORD`
- `WEAPON_AXE`
- `WEAPON_CLUB`
- `WEAPON_SHIELD`
- `WEAPON_DISTANCE`
- `WEAPON_WAND`
- `WEAPON_AMMO`

### Exemplo: Munição Customizada

```lua
local flechaExplosiva = Weapon(WEAPON_AMMO)

local combat = Combat()
combat:setParameter(COMBAT_PARAM_TYPE, COMBAT_PHYSICALDAMAGE)
combat:setParameter(COMBAT_PARAM_EFFECT, CONST_ME_EXPLOSIONAREA)
combat:setParameter(COMBAT_PARAM_DISTANCEEFFECT, CONST_ANI_BURSTARROW)
combat:setParameter(COMBAT_PARAM_BLOCKARMOR, true)
combat:setFormula(COMBAT_FORMULA_SKILL, 0, 0, 1.5, 0)
combat:setArea(createCombatArea(AREA_CIRCLE2X2))

function flechaExplosiva.onUseWeapon(player, variant)
    return combat:execute(player, variant)
end

flechaExplosiva:id(2547) -- Power bolt
flechaExplosiva:register()
```

---

## 🐉 MonsterType("nome") — Definições de Monstros

### Criando um Monstro do Zero

```lua
local mType = Game.createMonsterType("Senhor Demônio")
local monster = {}

monster.description = "um senhor demônio"
monster.experience = 10000
monster.outfit = {
    lookType = 35,
    lookHead = 0,
    lookBody = 0,
    lookLegs = 0,
    lookFeet = 0,
    lookAddons = 0,
    lookMount = 0
}

monster.health = 8200
monster.maxHealth = monster.health
monster.race = "fire"
monster.corpse = 5995
monster.speed = 280
monster.maxSummons = 2

monster.changeTarget = {
    interval = 4000,
    chance = 20
}

monster.flags = {
    summonable = false,
    attackable = true,
    hostile = true,
    convinceable = false,
    pushable = false,
    canPushItems = true,
    canPushCreatures = true,
    targetDistance = 1,
    staticAttackChance = 90
}

monster.summons = {
    {name = "Fire Elemental", chance = 15, interval = 2000, max = 2}
}

monster.voices = {
    interval = 5000,
    chance = 10,
    {text = "CURVE-SE AO PODER DOS SETE IMPIEDOSOS!", yell = true},
    {text = "ALMAS PARA BELIAL!", yell = true}
}

monster.loot = {
    {id = "gold coin", chance = 100000, maxCount = 100},
    {id = "platinum coin", chance = 100000, maxCount = 50},
    {id = "crystal coin", chance = 50000, maxCount = 10},
    {id = "magic plate armor", chance = 1500},
    {id = "demon shield", chance = 2000}
}

monster.attacks = {
    {name = "melee", attack = 130, skill = 100, effect = CONST_ME_DRAWBLOOD, interval = 2000},
    {name = "combat", type = COMBAT_FIREDAMAGE, chance = 20, interval = 2000, minDamage = -200, maxDamage = -400, range = 7, radius = 3, shootEffect = CONST_ANI_FIRE, effect = CONST_ME_FIREAREA, target = true}
}

monster.defenses = {
    defense = 55,
    armor = 55,
    {name = "combat", type = COMBAT_HEALING, chance = 15, interval = 2000, minDamage = 200, maxDamage = 400, effect = CONST_ME_MAGIC_BLUE}
}

monster.elements = {
    {type = COMBAT_PHYSICALDAMAGE, percent = 20},
    {type = COMBAT_ENERGYDAMAGE, percent = 20},
    {type = COMBAT_EARTHDAMAGE, percent = 20},
    {type = COMBAT_FIREDAMAGE, percent = 100},
    {type = COMBAT_LIFEDRAIN, percent = 0},
    {type = COMBAT_MANADRAIN, percent = 0},
    {type = COMBAT_DROWNDAMAGE, percent = 0},
    {type = COMBAT_ICEDAMAGE, percent = -10},
    {type = COMBAT_HOLYDAMAGE, percent = -10},
    {type = COMBAT_DEATHDAMAGE, percent = 20}
}

monster.immunities = {
    {type = "paralyze", condition = true},
    {type = "outfit", condition = false},
    {type = "invisible", condition = true},
    {type = "bleed", condition = false}
}

mType:register(monster)
```

---

## 💡 Melhores Práticas

### 1. **Organize Seus Scripts**

```
data/scripts/
├── actions/
│   ├── quests/
│   ├── tools/
│   └── doors/
├── movements/
│   ├── teleports/
│   └── tiles/
└── talkactions/
    ├── player/
    └── admin/
```

### 2. **Use Nomes Descritivos**

```lua
-- ❌ Ruim
local a = Action()

-- ✅ Bom
local bauQuestAction = Action()
```

### 3. **Comente Seu Código**

```lua
local action = Action()

function action.onUse(player, item, fromPosition, target, toPosition, isHotkey)
    -- Verifica se o jogador já completou a quest
    if player:getStorageValue(10001) == 1 then
        player:sendTextMessage(MESSAGE_EVENT_ADVANCE, "O baú está vazio.")
        return true
    end
    
    -- Dá a recompensa e marca a quest como completa
    player:addItem(2160, 10)
    player:setStorageValue(10001, 1)
    return true
end

action:uid(5001)
action:register()
```

### 4. **Combine Múltiplos Eventos em Um Arquivo**

```lua
-- Sistema de quest com múltiplos tipos de evento
local questAction = Action()
local questMovement = MoveEvent()

function questAction.onUse(player, item, fromPosition, target, toPosition, isHotkey)
    -- Lógica da action
    return true
end

function questMovement.onStepIn(creature, item, position, fromPosition)
    -- Lógica do movement
    return true
end

questAction:uid(5001)
questAction:register()

questMovement:aid(5002)
questMovement:register()
```

---

## 🔗 Recursos Adicionais

- **Wiki Oficial TFS**: [github.com/otland/forgottenserver/wiki/Revscriptsys](https://github.com/otland/forgottenserver/wiki/Revscriptsys)
- **Repositório TFS**: [github.com/otland/forgottenserver](https://github.com/otland/forgottenserver)
- **Fórum OTLand**: [otland.net](https://otland.net)

---

<div align="center">

**Feito com 💜 por [Mateuzkl](https://github.com/Mateuzkl)**

</div>
