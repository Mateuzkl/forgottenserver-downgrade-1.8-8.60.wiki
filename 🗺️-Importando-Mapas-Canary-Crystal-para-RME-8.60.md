# 🗺️ Importando Qualquer Mapa para o RME 8.60

> **Guia completo para importar mapas de qualquer fonte (Canary, Crystal, custom ou qualquer servidor OT) para o RME e usar com TFS 1.8 Downgrade 8.60**

---

## ❓ Qual Tutorial Você Precisa?

Antes de começar, entenda **que tipo de mapa** você tem:

```
 ┌──────────────────────────────────────────────┐
 │      Seu mapa usa ServerID?                  │
 └──────────────┬───────────────┬───────────────┘
              SIM              NÃO (ou não sabe)
                │              │
                ▼              ▼
 ┌──────────────────┐  ┌──────────────────────────┐
 │ PRIMEIRO:        │  │ Vá direto pro Passo 1    │
 │ Converter        │  │ DESTE tutorial.          │
 │ ServerID→ClientID│  │                          │
 │                  │  │ A importação converte    │
 │ Veja: Tutorial   │  │ a versão                │
 │ de Conversão     │  │ automaticamente!         │
 └──────────────────┘  └──────────────────────────┘
```

### Como saber se meu mapa usa ServerID?

- **Mapa custom** (você mesmo criou, só terreno/casas/etc.) → **NÃO** usa ServerID. Só importar direto.
- **Mapa do Canary, Crystal, TFS moderno** → **Pode** usar ServerID. Se os itens ficarem errados depois de importar, precisa [converter ServerID → ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) antes.
- **Mapa feito no RME-CLIENTID** → Já está em ClientID. Importar direto.

---

## 📋 Visão Geral

Isso funciona para **qualquer mapa .otbm**:

- ✅ Canary, Crystal, OTServBR, qualquer fork TFS
- ✅ Mapas custom que você mesmo criou
- ✅ Mapas de qualquer versão de client (10.x, 11.x, 12.x, 13.x)

### ⚡ Conceito-Chave

Quando você cria um **mapa novo vazio** na versão 8.60 e **importa** seu mapa nele, **a importação converte automaticamente** para 8.60. Você **NÃO** precisa converter a versão manualmente!

### O que você vai precisar:

- ✅ RME com suporte a ClientID (RME-CLIENTID do Mateuzkl **ou** RME do Marcelo)
- ✅ Arquivos SPR/DAT — do **OTCv8 ou CipSoft** (ambos funcionam!)
- ✅ Seu mapa fonte (arquivo `.otbm`)

---

## 🔧 Passo 1 — Baixar e Preparar o RME

### 1.1 Baixar um RME Compatível

Escolha **um**:

| Opção | Link |
|:---|:---|
| **RME-CLIENTID** (Mateuzkl) | [GitHub Releases](https://github.com/Mateuzkl/RME-CLIENTID/releases) |
| **RME do Marcelo** | Procure no OTLand ou canais da comunidade |

Extraia todos os arquivos para uma pasta (ex: `C:\RME-CLIENTID\`).

### 1.2 Pegar os Arquivos SPR e DAT

**Qualquer um destes funciona — escolha um:**

| Fonte | Onde pegar |
|:---|:---|
| **OTCv8 Classic** | Use o `.spr` e `.dat` da pasta do seu OTCv8 |
| **CipSoft 8.60** | [Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount) |

> ⚠️ **Tanto OTCv8 quanto CipSoft funcionam perfeitamente.** Use o que você já tiver.

---

## ⚙️ Passo 2 — Configurar o RME

1. Abra o `RME.exe`
2. Vá em **Preferences** (Preferências)
3. Selecione seus arquivos **SPR** e **DAT** (OTCv8 ou CipSoft)
4. **Desmarque** a checkbox `Check File Signatures` ← **Obrigatório!**
5. Defina **Client Version** como `8.60`
6. Clique em **Apply** → **OK**

```
Preferences
├── SPR File: [seu arquivo .spr]
├── DAT File: [seu arquivo .dat]
├── ☐ Check File Signatures  ← DESMARQUE ISSO!
├── Client Version: 8.60
└── [Apply] [OK]
```

> 🔴 Se você não desmarcar "Check File Signatures", o RME vai rejeitar seus arquivos!

---

## 📥 Passo 3 — Criar Mapa Novo e Importar

### 3.1 Criar um Mapa Vazio

**File → New** — isso cria um mapa vazio na versão 8.60.

> 💡 Esse passo é essencial! O mapa novo define a versão de destino. A importação converte automaticamente.

### 3.2 Importar Seu Mapa

1. **File → Import → Import Map**
2. Selecione seu arquivo `.otbm` (de qualquer fonte)
3. Clique em **Open**

### 3.3 Aguardar a Importação

- ⏱️ Leva **1-5 minutos** dependendo do tamanho do mapa
- ⚠️ **Janelas de erro podem aparecer** — clique **OK** em cada uma, deixe continuar
- 🔄 NÃO feche o RME enquanto importa!

> 💡 Os erros são normais — itens de versões mais novas que não existem no 8.60 são pulados.

---

## ✅ Passo 4 — Verificar e Salvar

### 4.1 Verificar Versão

1. Pressione **Ctrl + P** (Propriedades do Mapa)
2. Confirme que a versão é **8.6**
3. Se não for, mude para `8.6` e clique **OK**

### 4.2 Salvar

1. **File → Save As** (ou **Ctrl + Alt + S**)
2. Dê um nome (ex: `world.otbm`)
3. **Save**

> ✅ **Pronto!** Seu mapa está salvo no formato 8.60!

---

## 🗺️ Copiar Partes de Outro Mapa

Você também pode copiar áreas específicas de um mapa para outro:

1. Abra seu mapa principal no RME
2. Use **File → Import → Import Map** para mesclar outro mapa
3. Ou abra dois mapas, selecione uma área, **Ctrl+C** / **Ctrl+V** entre eles

---

## 🐉 Passo 5 — Spawns (Monstros e NPCs)

### O Problema

Canary/Crystal usam arquivos separados (`monster.xml` + `npc.xml`). O TFS 1.8 Downgrade usa um único `world-spawn.xml`.

### Mesclar em Um Único Arquivo

**Método mais fácil**: Dê ambos os arquivos para uma IA e peça para mesclar.

**Método manual**: Crie `world-spawn.xml` combinando todas as entradas `<spawn>`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- Do monster.xml -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>

    <!-- Do npc.xml -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
</spawns>
```

Coloque o `world-spawn.xml` na pasta `data/world/` do seu servidor.

### Registrar Criaturas no RME (Opcional)

Para ver criaturas na paleta do RME: abra `%APPDATA%\RME\creatures.xml` e adicione:

```xml
<creature name="Dragon" type="monster" />
<creature name="Rashid" type="npc" />
```

---

## 🛠️ Solução de Problemas

| Problema | Causa | Solução |
|:---|:---|:---|
| Itens aparecem como "?" | Item não existe no 8.60 | Substitua por equivalente 8.60 no RME |
| RME trava na importação | Mapa grande/corrompido | Tente importar parte menor primeiro |
| Versão errada após importar | RME não definiu | Ctrl+P → defina 8.6 → salve de novo |
| Criaturas não aparecem | Spawn não carregado | Siga o Passo 5 |
| Server crasheia | Mapa usa ServerID | [Converta para ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) primeiro |

---

## 📌 Notas Importantes

> 🟢 **NÃO precisa converter manualmente** de versão 11.x/12.x/13.x para 8.60. A importação faz isso automaticamente!

> 🟢 **SPR/DAT do OTCv8 e CipSoft ambos funcionam.** Sem diferença no resultado.

- 🔴 Itens modernos (pós-8.60) não vão aparecer
- 🔴 Sprites custom de servers modernos precisam ser adicionadas ao client 8.60
- 🟢 Terreno e estruturas importam sem problemas

---

## 📦 Resumo Rápido (TL;DR)

1. Abrir RME → selecionar SPR/DAT (OTCv8 ou CipSoft) → desmarcar signatures → versão 8.60
2. **File → New** (mapa vazio 8.60)
3. **File → Import → Import Map** → selecionar seu .otbm
4. Esperar (ignorar erros)
5. **Ctrl+P** → confirmar versão 8.6
6. **Save As** → pronto!
7. Spawns: mesclar monster.xml + npc.xml em um único arquivo

---

## 🔗 Recursos

- **RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **Cliente CipSoft**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)
- **TFS 1.8 Downgrade**: [github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **ServerID → ClientID**: [Tutorial de Conversão](Map-Conversion-Tutorial-‐-ServerID-to-ClientID)

---

<div align="center">

**Feito com 💜 por [Mateuzkl](https://github.com/Mateuzkl)**

</div>
