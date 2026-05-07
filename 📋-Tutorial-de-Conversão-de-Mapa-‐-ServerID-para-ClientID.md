# 📋 Tutorial de Conversão de Mapa — ServerID para ClientID

> **Para uso com TFS 1.8 Downgrade 8.60 (base somente ClientID)**

---

## ❓ Você Precisa Deste Tutorial?

**Nem todo mapa precisa de conversão!** Leia antes de prosseguir:

| Sua Situação | O que Fazer |
|:---|:---|
| Mapa custom (você criou, só terreno) | **Pule este tutorial.** Vá para [Importar Mapas](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60) |
| Mapa feito no RME-CLIENTID | **Pule este tutorial.** Já é ClientID — só importar |
| Mapa do Canary/Crystal/TFS usando ServerID | ✅ **Use este tutorial** para converter, depois importe |
| Itens ficaram errados/invisíveis após importar | ✅ **Use este tutorial** — seu mapa provavelmente usa ServerID |

> 💡 **Teste rápido**: Importe seu mapa primeiro. Itens corretos → não precisa converter. Itens errados/invisíveis → volte aqui e converta.

---

## 🧬 Entendendo o Sistema ClientID

O **TFS 1.8 Downgrade 8.60** usa **ClientID exclusivamente** — sem camada de conversão ServerID/ClientID.

| TFS Tradicional (ServerID) | TFS 1.8 Downgrade (ClientID) |
|:---|:---|
| Usa ServerID interno para itens | Usa ClientID direto do arquivo `.dat` |
| Precisa de mapeamento ServerID ↔ ClientID | Sem mapeamento — o que você vê é o que você usa |
| Editores de mapa usam ServerID | Editores de mapa usam ClientID |
| Debug complexo | Simples — os IDs batem com o client |

### ⚠️ Importante

- 🔴 **Esta base NÃO usa ServerID** — mapas com ServerID vão causar bugs e crashes
- 🔴 **Scripts Lua, banco de dados e OTBM** devem todos usar ClientID
- 🟢 **Após a conversão**, todos os IDs batem com o que você vê no client
- 🟢 **RME-CLIENTID** já vem configurado para este sistema

---

## 🔧 Método 1 — Ferramenta de Conversão Automática (Recomendado)

A forma mais rápida de converter seu mapa.

### Passo a Passo:

1. **Baixe a ferramenta**
   👉 [OTLand — Converter qualquer mapa entre ServerID e ClientID](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)

2. **Coloque seu arquivo `.otbm`** na pasta `input_folder`

3. **Execute** o `autorun.bat` (Windows)

4. **Selecione** a opção para converter para **ClientID**

5. **Pegue o mapa convertido** na pasta `output_folder`

6. **Importe o mapa convertido** no RME-CLIENTID seguindo o [Tutorial de Importação](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60)

### ✅ Vantagens

- Processamento em lote — converta vários mapas de uma vez
- Rápido — mapas grandes em segundos
- Automatizado — sem trabalho manual

### ⚠️ Limitações

- ~1% dos tiles podem converter incorretamente
- Sempre revise após a conversão: spawns, baús de quest, teleportes, itens custom

---

## 🔧 Método 2 — RME-CLIENTID (Editor de Mapa)

Converta diretamente pelo editor de mapa.

### Passo a Passo:

1. **Baixe o RME-CLIENTID**
   👉 [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)

2. **Abra seu mapa** — inicie o RME-CLIENTID e abra seu arquivo `.otbm`

3. **Converta** — vá em **File → Convert to Client ID**

4. **Salve** com um novo nome (recomendado)

5. **Coloque no servidor** — copie o mapa convertido para `data/world/` do seu servidor

### ✅ Vantagens

- Verificação visual em tempo real
- Controle manual para ajustes finos
- Editar e converter na mesma ferramenta

---

## 📥 Após Converter — Importar para 8.60

Após converter ServerID → ClientID, você ainda precisa **importá-lo** em um novo mapa 8.60:

👉 **Siga o [Tutorial de Importação de Mapas para RME 8.60](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60)**

> 💡 **Lembre-se**: Quando você cria um mapa vazio em 8.60 e importa nele, a conversão de versão acontece automaticamente. Você só precisou deste tutorial para a conversão ServerID→ClientID — o downgrade de versão é feito automaticamente pela importação!

O fluxo completo:
1. Converter ServerID → ClientID (este tutorial)
2. Importar no mapa 8.60 (tutorial de importação — converte versão automaticamente!)
3. Salvar e usar

---

## 📦 Checklist Pós-Conversão

Após converter, verifique:

- [ ] Pontos de spawn — monstros spawnam corretamente
- [ ] Itens de quest — baús contêm os itens corretos
- [ ] Teleportes — todos os destinos funcionam
- [ ] Portas e chaves — IDs batem
- [ ] Itens custom — itens com script funcionam
- [ ] Conteúdo de containers — itens dentro de backpacks/baús
- [ ] Tiles do chão — sem falhas visuais
- [ ] ActionID/UniqueID — atribuições intactas

---

## 🛠️ Solução de Problemas

| Problema | Causa | Solução |
|:---|:---|:---|
| Itens aparecem como "?" | ID não existe no `.dat` do 8.60 | Substitua por item válido no RME-CLIENTID |
| Server crasheia ao carregar | Mapa ainda tem ServerID | Reconverta e use o arquivo convertido |
| Monstros não spawnam | XML de spawn com referências erradas | Verifique se nomes batem com `data/monsters/` |
| Itens de quest errados | Conteúdo de containers não convertido | Verifique manualmente no RME-CLIENTID |

---

## 📌 Recursos

- **RME-CLIENTID**: [github.com/Mateuzkl/RME-CLIENTID](https://github.com/Mateuzkl/RME-CLIENTID)
- **Ferramenta OTLand**: [Tópico no fórum](https://otland.net/threads/tool-convert-any-map-between-serverid-and-clientid.285392/)
- **Tutorial de Importação**: [Importar Mapas para RME 8.60](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60)
- **Reportar Problemas**: [GitHub Issues](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60/issues)

---

## 💡 Dicas

1. **Sempre faça backup** do mapa original antes de converter
2. **Teste no servidor local** antes de colocar em produção
3. **Mantenha ambas as versões** (ServerID e ClientID) em pastas separadas
4. **Documente itens custom** — anote qualquer ID custom que você adicionou
5. **Use Git** para rastrear mudanças no mapa

---

<div align="center">

**Feito com 💜 por [Mateuzkl](https://github.com/Mateuzkl)**

</div>
