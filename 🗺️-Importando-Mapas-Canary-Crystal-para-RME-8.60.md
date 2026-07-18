# 🗺️ Importando Mapas Canary ou Crystal para TFS 1.8 / 8.60

> Use o **NexaMap Editor** para rebaixar o mapa e exportar o formato correto de spawn. Não é necessário usar o conversor externo do OTLand nem mesclar XML manualmente.

## O que o NexaMap Editor faz

| Formato de destino | Arquivos de spawn | Quando usar |
|---|---|---|
| **TFS 1.8 / protocolo 8.60** | Um único `*-spawn.xml` com monstros e NPCs | Este servidor |
| **Canary / Crystal 11.x** | Arquivos separados `*-monster.xml` e `*-npc.xml` | Projetos Canary ou Crystal |

A janela **Spawn format for Save As** mostra o formato de origem, formato de destino, pasta, nomes dos arquivos e um resumo com a quantidade de áreas de spawn, monstros e NPCs. O RME reabre e compara o XML gerado antes de aceitar a operação.

## Antes de começar

1. Faça backup do `.otbm` e dos arquivos de spawn originais.
2. Baixe o [Mateuzkl/NexaMap-Editor](https://github.com/Mateuzkl/NexaMap-Editor).
3. Separe os arquivos `.spr` e `.dat` usados pelo seu client 8.60.
4. Nas preferências do RME, selecione esses arquivos, desmarque **Check File Signatures** ao usar assets modificados e escolha a versão **8.60**.

## Passo 1 — Importar e rebaixar o mapa

1. Vá em **File → New** e crie um mapa vazio na versão **8.60**.
2. Vá em **File → Import → Import Map**.
3. Selecione o `.otbm` do Canary, Crystal ou outro servidor.
4. Aguarde a importação e revise itens ausentes ou substituídos.
5. Abra **Map Properties** e confirme que a versão de destino é **8.60**.

> Itens ou sprites que não existem nos assets 8.60 não podem ser convertidos automaticamente. Substitua por equivalentes 8.60 ou adicione os assets custom necessários.

## Passo 2 — Salvar no formato TFS 8.60

1. Vá em **File → Save As**.
2. Na janela **Spawn format for Save As**, escolha:
   - **Target format:** `TFS 1.8 / protocol 8.60 (one *-spawn.xml)`
   - **Destination:** a pasta onde os arquivos serão gerados
   - **TFS filename:** por exemplo, `world-spawn.xml`
3. Confira no resumo a quantidade de áreas, monstros e NPCs.
4. Confirme a operação.

Neste repositório, coloque os arquivos gerados em `data/world/` com nomes correspondentes:

```text
data/world/world.otbm
data/world/world-spawn.xml
```

O formato TFS já reúne monstros e NPCs no mesmo XML. Não renomeie apenas um arquivo do Canary/Crystal e não faça a mesclagem manual.

## Exportar de volta para Canary ou Crystal

Use **File → Save As** e escolha:

```text
Canary / Crystal 11.x (separate *-monster.xml and *-npc.xml)
```

Defina separadamente os nomes dos arquivos de monstros e NPCs. O campo do arquivo TFS fica desativado nesse formato.

## Checklist de verificação

- [ ] O mapa abre como versão 8.60.
- [ ] O resumo mostra as quantidades esperadas de monstros e NPCs.
- [ ] O `world-spawn.xml` contém entradas `<monster>` e `<npc>`.
- [ ] Os nomes das criaturas existem nos arquivos do servidor.
- [ ] Teleportes, portas, itens de quest, ActionIDs e UniqueIDs continuam corretos.
- [ ] O servidor carrega o mapa sem erros de item ou criatura ausente.

## Solução de problemas

| Problema | Solução |
|---|---|
| Itens aparecem como `?` | O item não existe nos assets 8.60; substitua ou adicione a sprite/definição custom |
| Foram gerados XMLs separados | Salve novamente escolhendo **TFS 1.8 / protocol 8.60** |
| Monstros ou NPCs não aparecem | Confira o resumo, destino, nomes dos arquivos e nomes das criaturas |
| O mapa continua em uma versão nova | Importe em um mapa vazio 8.60 antes de salvar |
| O XML gerado foi rejeitado | Corrija os dados de spawn informados e tente novamente; o RME valida o XML gerado |

## Resumo rápido

```text
Novo mapa 8.60 → Importar OTBM → Revisar mapa → Save As
→ Destino: TFS 1.8 / protocolo 8.60 → world-spawn.xml → Testar servidor
```

## Recursos

- [Baixar NexaMap Editor](https://github.com/Mateuzkl/NexaMap-Editor)
- [Código do TFS 1.8 Downgrade](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60)
- [Guia em inglês](Importing-Canary-Crystal-Maps-to-RME-8.60)
