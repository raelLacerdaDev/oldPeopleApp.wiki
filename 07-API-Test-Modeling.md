# Modelagem de Teste de API — Análise de Valor de Borda
Endpoint: `GET /memories/desc`

### Cenário: Retorno do histórico de todas as memórias salvas no sistema, ordenado de forma decrescente pela data de criação (`creationDate`). A análise foca no limite do volume de dados retornados pela API e na ordenação correta dos registros.

### Análise de Valor de Borda — Quantidade de Itens Retornados

Índice | Limite Analisado | Descrição | Resultado Esperado
-- | -- | -- | --
L1 | Limite Inferior Absoluto | Banco de dados sem nenhum registro de memória | Código 200 OK — Retorna lista vazia []
L2 | Limite Mínimo de Dados | Banco de dados populado com os registros iniciais do sistema | Código 200 OK — Retorna array preenchido, ordenado do registro mais recente para o mais antigo

## Casos de Teste Derivados
### CT-01 — Limite L1: Banco Vazio

Resultado esperado: Lista vazia `[]` com status `200 OK`.

### CT-02 — Limite L2: Banco Populado (Cenário Real com 25 registros)

Resultado esperado: Lista contendo os 25 objetos de fotos mapeados com status `200 OK`, com o primeiro item da lista (`id = 25`) possuindo o `creationDate` mais recente e o último item (`id = 1`) o mais antigo.
