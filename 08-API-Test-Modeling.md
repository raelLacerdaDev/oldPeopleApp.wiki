# Modelagem de Teste de API — Análise de Valor de Borda
Endpoint: `GET /memories/last-update`

### Cenário: Retorno do histórico de todas as memórias salvas no sistema, ordenado de forma decrescente pela data da última atualização (`lastUpdate`). A análise foca no limite do volume de dados retornados pela API e na ordenação correta dos registros pelo campo de atualização (e não pelo de criação).

### Análise de Valor de Borda — Quantidade de Itens Retornados

Índice | Limite Analisado | Descrição | Resultado Esperado
-- | -- | -- | --
L1 | Limite Inferior Absoluto | Banco de dados sem nenhum registro de memória | Código 200 OK — Retorna lista vazia []
L2 | Limite Mínimo de Dados | Banco de dados populado com os registros iniciais do sistema | Código 200 OK — Retorna array preenchido, ordenado do registro com `lastUpdate` mais recente para o mais antigo

## Casos de Teste Derivados
### CT-01 — Limite L1: Banco Vazio

Resultado esperado: Lista vazia `[]` com status `200 OK`.

### CT-02 — Limite L2: Banco Populado (Cenário Real com 25 registros)

Resultado esperado: Lista contendo os 25 objetos de fotos mapeados com status `200 OK`, ordenada pelo campo `lastUpdate` (e não `creationDate`) do mais recente para o mais antigo.

> Nota: Como os dados de seed possuem `creationDate` e `lastUpdate` iguais em todos os registros, este cenário também cobre o caso em que um único registro é atualizado (via `PUT /memories/{id}`) e passa a aparecer no topo da lista, mesmo possuindo uma `creationDate` mais antiga que outros registros.
