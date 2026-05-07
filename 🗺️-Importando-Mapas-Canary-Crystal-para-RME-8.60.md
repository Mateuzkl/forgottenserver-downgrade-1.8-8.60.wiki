# 🗺️ Importando Qualquer Mapa para o RME 8.60

> **Guia completo para importar mapas de qualquer fonte (Canary, Crystal, custom ou qualquer servidor OT) para o RME e usar com TFS 1.8 Downgrade 8.60**

---

## 🚀 O Atalho #1 Que a Maioria Não Percebe

> ⚠️ **LEIA ISSO PRIMEIRO — vai te poupar HORAS de trabalho!**
>
> Quando você cria um **mapa novo vazio** na versão 8.60 no RME e depois **importa** seu mapa nele, **a importação converte automaticamente a versão para 8.60**.
>
> - ✅ Mapa da versão 12.x? **Convertido automaticamente para 8.60** na importação
> - ✅ Mapa da versão 13.x? **Convertido automaticamente para 8.60** na importação
> - ✅ Mapa da versão 10.x? **Convertido automaticamente para 8.60** na importação
>
> **Você NÃO precisa converter a versão manualmente.** Esse único passo substitui ferramentas externas de conversão e múltiplas etapas intermediárias.

---

## ❓ Qual Tutorial Você Precisa?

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

- **Mapa custom** (você criou) → Não usa ServerID. Importe direto.
- **Canary, Crystal, TFS moderno** → Pode usar ServerID. Se os itens ficarem errados, [converta primeiro](📋-Tutorial-de-Conversão-de-Mapa-‐-ServerID-para-ClientID).
- **Feito no RME-CLIENTID** → Já é ClientID. Importe direto.

---

## 📋 Visão Geral

Funciona para **qualquer mapa .otbm**: Canary, Crystal, OTServBR, qualquer fork TFS, mapas custom, qualquer versão de client (10.x–13.x).

### O que você vai precisar:

- ✅ RME com suporte a ClientID (RME-CLIENTID do Mateuzkl **ou** RME do Marcelo)
- ✅ Arquivos SPR/DAT — do **OTCv8 ou CipSoft** (ambos funcionam!)
- ✅ Seu mapa fonte (arquivo `.otbm`)

---

## 🔧 Passo 1 — Baixar e Preparar o RME

### 1.1 Baixar um RME Compatível

| Opção | Link |
|:---|:---|
| **RME-CLIENTID** (Mateuzkl) | [GitHub Releases](https://github.com/Mateuzkl/RME-CLIENTID/releases) |
| **RME do Marcelo** | Procure no OTLand ou canais da comunidade |

Extraia todos os arquivos para uma pasta (ex: `C:\RME-CLIENTID\`).

### 1.2 Pegar os Arquivos SPR e DAT

> 💡 **SPR/DAT do OTCv8 e do CipSoft produzem resultados idênticos.** Tem **zero diferença** — use o que você já tiver. Não complique nessa etapa.

| Fonte | Onde pegar |
|:---|:---|
| **OTCv8 Classic** | `.spr` e `.dat` da pasta do seu OTCv8 |
| **CipSoft 8.60** | [Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount) |

Escolha um, pegue os dois arquivos, pronto.

---

## ⚙️ Passo 2 — Configurar o RME

1. Abra o `RME.exe`
2. **Preferences** → selecione seus arquivos **SPR** e **DAT**
3. **Desmarque** `Check File Signatures` ← **Obrigatório!**
4. Defina **Client Version** como `8.60`
5. **Apply** → **OK**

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

**File → New** — cria um mapa vazio na versão 8.60.

> ⚠️ **Esse é o passo mágico!** Ao criar um mapa novo em 8.60, você define a versão de destino. Quando você importar QUALQUER mapa nele, o RME **converte tudo para 8.60 automaticamente**. Sem ferramentas externas, sem etapas intermediárias. Esse atalho sozinho te poupa de ficar convertendo entre versões uma por uma.

### 3.2 Importar Seu Mapa

1. **File → Import → Import Map**
2. Selecione seu arquivo `.otbm` (de qualquer fonte)
3. Clique em **Open**

### 3.3 Aguardar a Importação

- ⏱️ Leva **1-5 minutos** dependendo do tamanho
- ⚠️ **Janelas de erro podem aparecer** — clique **OK** em cada uma
- 🔄 NÃO feche o RME enquanto importa!

> 💡 Os erros são normais — itens de versões mais novas que não existem no 8.60 são pulados.

---

## ✅ Passo 4 — Verificar e Salvar

1. **Ctrl + P** (Propriedades do Mapa) → confirme que a versão é **8.6**
2. **File → Save As** (ou **Ctrl + Alt + S**) → nomeie (ex: `world.otbm`) → **Save**

> ✅ **Pronto!** Seu mapa está salvo no formato 8.60!

---

## 🗺️ Copiar Partes de Outro Mapa

1. Abra seu mapa principal → **File → Import → Import Map** para mesclar outro
2. Ou abra dois mapas, selecione uma área, **Ctrl+C** / **Ctrl+V** entre eles

---

## 🐉 Passo 5 — Spawns (Monstros e NPCs)

### O Problema

Canary/Crystal usam **arquivos separados** (`monster.xml` + `npc.xml`). O TFS 1.8 Downgrade usa **um único** `world-spawn.xml`.

Você **precisa** mesclar os dois. Aqui é onde muita gente trava porque não **abre os arquivos XML pra ler o conteúdo de dentro**.

### Como Mesclar — Passo a Passo

> ⚠️ **Não é só renomear ou copiar um arquivo.** Você precisa pegar as entradas `<spawn>` de **AMBOS** os arquivos e juntar tudo. Abra os dois em um editor de texto (Notepad, VS Code) e olhe o que tem dentro!

**Método 1 — Com IA (Mais Fácil)**:
1. Abra `monster.xml` e `npc.xml` em um editor de texto
2. Copie o conteúdo de ambos
3. Dê pra uma IA e peça: *"Mescle esses dois arquivos de spawn em um único `world-spawn.xml`"*

**Método 2 — Manual**:

Abra cada arquivo — você vai ver blocos `<spawn>`. Crie `world-spawn.xml` combinando TODOS:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- ===== MONSTROS (do monster.xml) ===== -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>
    <!-- ... copie TODOS os blocos <spawn> do monster.xml ... -->

    <!-- ===== NPCs (do npc.xml) ===== -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
    <!-- ... copie TODOS os blocos <spawn> do npc.xml ... -->
</spawns>
```

> ⚠️ **Erro comum**: Copiar só algumas entradas ou só um arquivo. Arquivos de spawn reais têm centenas/milhares de entradas. Você precisa de **TODOS** os blocos `<spawn>` de **AMBOS** os arquivos!

Coloque o `world-spawn.xml` em `data/world/`.

### Registrar Criaturas no RME (Opcional)

Abra `%APPDATA%\RME\creatures.xml` e adicione:

```xml
<creature name="Dragon" type="monster" />
<creature name="Rashid" type="npc" />
```

---

## 🛠️ Solução de Problemas

| Problema | Causa | Solução |
|:---|:---|:---|
| Itens aparecem como "?" | Item não existe no 8.60 | Substitua por equivalente 8.60 |
| RME trava na importação | Mapa grande/corrompido | Tente parte menor |
| Versão errada após importar | RME não definiu | Ctrl+P → defina 8.6 → salve |
| Criaturas não aparecem | Spawn não carregado | Siga o Passo 5 |
| Server crasheia | Mapa usa ServerID | [Converta para ClientID](📋-Tutorial-de-Conversão-de-Mapa-‐-ServerID-para-ClientID) primeiro |
| Monstros/NPCs sumiram | Spawns não mesclados | Releia o Passo 5 — abra os XMLs! |

---

## 📌 Notas Importantes

> 🟢 **Não precisa converter versão manualmente!** Criar mapa vazio 8.60 + importar = conversão automática.

> 🟢 **SPR/DAT do OTCv8 e CipSoft são idênticos.** Use o que tiver.

> 🟢 **Leia seus arquivos XML!** Na hora de mesclar spawns, abra os arquivos e olhe o conteúdo. A maioria dos problemas vem de não entender o que tem dentro.

- 🔴 Itens modernos (pós-8.60) não vão aparecer
- 🔴 Sprites custom de servers modernos precisam ser adicionadas ao client 8.60
- 🟢 Terreno e estruturas importam sem problemas

---

## 📦 Resumo Rápido (TL;DR)

1. Abrir RME → SPR/DAT (OTCv8 ou CipSoft) → desmarcar signatures → versão 8.60
2. **File → New** (mapa vazio 8.60) ← _define a versão de destino_
3. **File → Import → Import Map** → seu .otbm ← _converte automaticamente!_
4. Esperar (ignorar erros) → **Ctrl+P** confirmar 8.6 → **Save As** → pronto!
5. Spawns: **abra** os dois XMLs, **leia o conteúdo**, mescle TODOS os `<spawn>` em `world-spawn.xml`

---

## 🔗 Recursos

- **RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **Cliente CipSoft**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)
- **TFS 1.8 Downgrade**: [github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **ServerID → ClientID**: [Tutorial de Conversão](📋-Tutorial-de-Conversão-de-Mapa-‐-ServerID-para-ClientID)

---

<div align="center">

**Feito com 💜 por [Mateuzkl](https://github.com/Mateuzkl)**

</div>
