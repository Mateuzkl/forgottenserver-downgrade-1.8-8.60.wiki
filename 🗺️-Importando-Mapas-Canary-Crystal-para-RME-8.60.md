# 🗺️ Importando Mapas Canary/Crystal para RME 8.60

> **Guia completo para rebaixar e importar mapas do Canary ou Crystal Server para TFS 1.8 Downgrade 8.60**

---

## 📋 Visão Geral

Este tutorial vai te guiar no processo de importar mapas do **Canary** ou **Crystal Server** (forks modernos do TFS) para o editor **RME-CLIENTID** para uso com **TFS 1.8 Downgrade 8.60**.

### O que você vai precisar:

- ✅ RME-CLIENTID (editor de mapas modificado)
- ✅ Arquivos do cliente CipSoft 8.60 (SPR/DAT)
- ✅ Mapa original do Canary ou Crystal Server
- ✅ Paciência (importação pode levar 1-2 minutos)

---

## 🔧 Passo 1 — Baixar e Configurar o RME-CLIENTID

### 1.1 Baixar o RME-CLIENTID

**Repositório**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)  
**Releases**: [github.com/Mateuzkl/RME-CLIENTID/releases](https://github.com/Mateuzkl/RME-CLIENTID/releases)

1. Vá até a página de **Releases**
2. Baixe a versão mais recente (`.zip` ou `.7z`)
3. Extraia todos os arquivos para uma pasta (ex: `C:\RME-CLIENTID\`)

### 1.2 Baixar Arquivos do Cliente CipSoft

**Repositório**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)

1. Baixe os arquivos **SPR** e **DAT** do repositório
2. Extraia-os para a pasta do RME (mesma pasta do `RME.exe`)

> ⚠️ **Importante**: Use **apenas arquivos do cliente CipSoft** — NÃO use arquivos de cliente OTC

---

## ⚙️ Passo 2 — Configurar o RME

### 2.1 Abrir o RME

1. Abra o `RME.exe` da pasta onde você extraiu

### 2.2 Configurar Preferências

1. Vá em **Preferences** (ou **Configurações**)
2. Selecione **Client Version**: `8.60`
3. **Desmarque** a opção: `Check File Signatures`
4. Selecione os arquivos **SPR/DAT da CipSoft** que você baixou no Passo 1.2
5. Clique em **Apply** e depois em **OK**

### Referência Visual:

```
Preferences
├── Client Version: 8.60
├── ☐ Check File Signatures (DESMARCADO)
├── Client Data Directory: [caminho dos arquivos SPR/DAT]
└── [Apply] [OK]
```

---

## 📥 Passo 3 — Importar o Mapa

### 3.1 Criar um Novo Mapa

1. Vá em **File → New**

### 3.2 Importar Mapa do Canary/Crystal

1. Vá em **File → Import → Import Map**
2. Navegue e selecione o arquivo `.otbm` do seu mapa Canary ou Crystal
3. Clique em **Open**

### 3.3 Aguardar a Importação

- ⏱️ Tempo de importação: **1-2 minutos** (dependendo do tamanho do mapa e do seu PC)
- ⚠️ Se aparecerem janelas de diálogo, clique em **OK** e aguarde o processo terminar
- 🔄 NÃO feche o RME durante a importação

---

## ✅ Passo 4 — Verificar e Salvar

### 4.1 Verificar Versão do Mapa

1. Pressione **Ctrl + P** (Propriedades do Mapa)
2. Confirme se a versão está definida como **8.6**
3. Se não estiver, mude para `8.6` e clique em **OK**

### 4.2 Salvar o Mapa

1. Vá em **File → Save As** (ou pressione **Ctrl + Alt + S**)
2. Escolha um nome de arquivo terminando em `.otbm` (ex: `world.otbm`)
3. Clique em **Save**

> ✅ Seu mapa agora está salvo no formato 8.60!

---

## 🐉 Passo 5 — Adicionar Monstros e NPCs

### 5.1 Configurar Criaturas no RME

Monstros e NPCs não aparecerão na paleta do editor por padrão. Você precisa registrá-los manualmente.

#### 5.1.1 Localizar o `creatures.xml`

1. Navegue até: `%APPDATA%\RME\` (Windows)
   - Pressione **Win + R**, digite `%appdata%`, pressione Enter
   - Abra a pasta `RME`
2. Abra o arquivo `creatures.xml` em um editor de texto (Notepad++, VSCode, etc.)

#### 5.1.2 Adicionar Entradas de Criaturas

Adicione entradas para cada monstro e NPC que você quer que apareça na paleta:

```xml
<creature name="Dragon" type="monster" />
<creature name="Demon" type="monster" />
<creature name="Rashid" type="npc" />
```

#### 5.1.3 Salvar e Reiniciar o RME

1. Salve o `creatures.xml`
2. Feche e reabra o RME
3. As criaturas agora aparecerão na **Paleta de Criaturas**

---

## 🗺️ Passo 6 — Importar Dados de Spawn

Mesmo após adicionar criaturas à paleta, elas ainda não aparecerão no mapa. Você precisa importar os dados de spawn.

### 6.1 Localizar Arquivos de Spawn

Do seu servidor **Canary** ou **Crystal**, localize:

- `data/world/seumapa-spawn.xml` (ou `monster.xml`)
- `data/world/seumapa-npc.xml` (ou `npc.xml`)

### 6.2 Mesclar Arquivos de Spawn

Você precisa combinar ambos os arquivos em um único `world-spawn.xml`:

#### Opção A: Mesclagem Manual

1. Abra ambos `monster.xml` e `npc.xml` em um editor de texto
2. Copie todas as entradas `<spawn>` de ambos os arquivos
3. Crie um novo arquivo chamado `world-spawn.xml`
4. Cole todas as entradas no novo arquivo
5. Certifique-se de que a estrutura XML está válida:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spawns>
    <!-- Spawns de monstros -->
    <spawn centerx="1000" centery="1000" centerz="7" radius="5">
        <monster name="Dragon" x="0" y="0" z="0" spawntime="60" />
    </spawn>
    
    <!-- Spawns de NPCs -->
    <spawn centerx="1005" centery="1005" centerz="7" radius="1">
        <npc name="Rashid" x="0" y="0" z="0" />
    </spawn>
</spawns>
```

#### Opção B: Usar um Script (Avançado)

Se você tem muitos spawns, considere escrever um script para mesclá-los automaticamente.

### 6.3 Colocar Arquivo de Spawn

1. Copie o `world-spawn.xml` para a pasta `data/world/` do seu servidor
2. Substitua o arquivo de spawn antigo se existir

### 6.4 Recarregar o RME

1. Feche o RME
2. Reabra o RME
3. Abra seu mapa (`world.otbm`)
4. Monstros e NPCs agora devem aparecer no mapa! 🎉

---

## 🛠️ Solução de Problemas

### Problema: Criaturas não aparecem na paleta

**Causa**: `creatures.xml` não configurado  
**Solução**: Siga o Passo 5.1 para adicionar entradas de criaturas manualmente

### Problema: Criaturas aparecem na paleta mas não no mapa

**Causa**: Dados de spawn não importados  
**Solução**: Siga o Passo 6 para mesclar e importar arquivos de spawn

### Problema: Importação do mapa falha ou trava

**Causa**: Arquivos de cliente incompatíveis ou mapa corrompido  
**Solução**:
- Verifique se está usando arquivos **SPR/DAT da CipSoft** (não OTC)
- Tente importar um mapa de teste menor primeiro
- Verifique os logs do RME para mensagens de erro

### Problema: Itens aparecem como "?" ou invisíveis

**Causa**: IDs de itens não existem no cliente 8.60  
**Solução**:
- Alguns itens modernos do Canary/Crystal não existem no 8.60
- Substitua-os manualmente por itens equivalentes do 8.60 no RME

### Problema: Versão do mapa está errada após importação

**Causa**: RME não detectou a versão automaticamente  
**Solução**: Pressione **Ctrl + P** e defina manualmente a versão para `8.6`

---

## 📌 Notas Importantes

### ⚠️ Avisos de Compatibilidade

- 🔴 **Itens modernos**: Itens adicionados após o cliente 8.60 não serão exibidos corretamente
- 🔴 **Sprites customizadas**: Sprites customizadas do Canary/Crystal não funcionarão a menos que você as adicione ao seu cliente 8.60
- 🟡 **Taxas de spawn**: Você pode precisar ajustar os tempos de spawn para balanceamento
- 🟢 **Terreno e estruturas**: Geralmente importam sem problemas

### 💡 Dicas Profissionais

1. **Faça backup de tudo**: Sempre mantenha uma cópia do mapa original antes de importar
2. **Teste incrementalmente**: Importe uma seção pequena primeiro para verificar se o processo funciona
3. **Documente mudanças**: Mantenha notas sobre quaisquer ajustes manuais que você fizer
4. **Use controle de versão**: Rastreie mudanças no seu mapa com Git
5. **Verifique spawns**: Caminhe pelo mapa no jogo para garantir que os spawns estão corretos

---

## 📦 Checklist Pós-Importação

Após importar seu mapa, verifique:

- [ ] Mapa carrega sem erros no RME
- [ ] Versão do mapa está definida como 8.6
- [ ] Terreno e estruturas parecem corretos
- [ ] Criaturas aparecem na paleta
- [ ] Spawns estão visíveis no mapa
- [ ] Teleportes e portas funcionam corretamente
- [ ] Itens de quest estão nos lugares certos
- [ ] Valores de ActionID e UniqueID estão preservados
- [ ] Mapa salva com sucesso como `.otbm`

---

## 🔗 Recursos Adicionais

- **Repositório RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **Arquivos Cliente CipSoft**: [github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount](https://github.com/Mateuzkl/Client-cip-8.60-with-DLL-Mount)
- **Repositório TFS 1.8 Downgrade**: [github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- **Tutorial de Conversão de Mapas**: [Guia ServerID para ClientID](Map-Conversion-Tutorial-‐-ServerID-to-ClientID)

---

## ❓ Precisa de Ajuda?

Se você encontrar problemas durante o processo de importação:

1. **Consulte este tutorial** para problemas comuns
2. **Pesquise issues existentes** no GitHub
3. **Abra uma nova issue** com:
   - Servidor de origem (Canary ou Crystal)
   - Tamanho e complexidade do mapa
   - Mensagens de erro ou screenshots
   - Passos para reproduzir o problema

👉 [Abrir uma Issue no GitHub](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

<div align="center">

**Feito com 💜 por [Mateuzkl](https://github.com/Mateuzkl)**

</div>
