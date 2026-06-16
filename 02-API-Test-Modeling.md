# Modelagem de Teste de API — Análise do Valor Limite (AVL)
Endpoint: `GET /memories`

### Cenário: Retorno do histórico de todas as memórias salvas no sistema. A análise foca no limite do volume de dados retornados pela API (Banco populado vs. Limite mínimo).

### Análise de Limites — Quantidade de Itens Retornados

Índice | Limite Analisado | Descrição | Resultado Esperado
-- | -- | -- | --
L1 | Limite Inferior Absoluto | Banco de dados sem nenhum registro de memória | Código 200 OK — Retorna lista vazia []
L2 | Limite Mínimo de Dados | Banco de dados populado com os registros iniciais do sistema | Código 200 OK — Retorna array preenchido com as memórias existentes

## Casos de teste derivados
### CT04 — Limite L1: Banco Vazio

**Resultado esperado: Lista vazia [] com status 200 OK.**

### CT05 — Limite L2: Banco Populado (Cenário Real com 25 registros)

**Resultado esperado: Lista contendo todos os 25 objetos de fotos mapeados com status 200 OK.**
