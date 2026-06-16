# Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint: `GET /memories/{id}`

### Cenário: Consulta de uma memória específica através do identificador numérico (id).


### Partições de Equivalência — ID da Memória

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | ID Inválido | Envio de caracteres não numéricos (ex: texto, símbolos) | 400 Bad Request / Erro de formato
P2 | ID Inexistente | Número de ID válido, mas que não existe no banco de dados | 404 Not Found
P3 | ID Válido | Número de ID de uma memória previamente cadastrada | 200 OK — Retorna os dados da memória

## Casos de Teste Derivados 
### CT01 — Partição P1 (Inválido):

Path: /memories/abc

Resultado esperado: 400 Bad Request

### CT02 — Partição P2 (Inexistent):

Path: /memories/9999

Resultado esperado: 404 Not Found

### CT03 — Partição P3 (Válido):

Path: /memories/1

Resultado esperado: 200 OK