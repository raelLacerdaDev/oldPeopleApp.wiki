# Modelagem de Teste de API — Tabela de Decisão
### Endpoint

Método: `GET`

Caminho: `/registros?categoria={categoria}`

### Contexto do Teste
Esta modelagem aplica a técnica de Tabela de Decisão sobre o requisito RF04 (Categorização Simplificada). O objetivo é garantir que o sistema permita filtrar a lista principal por categoria de forma simples e consistente, conforme determinado pelas regras BR-10 e BR-14.

### Tabela de Decisão — Filtro por Categoria

Condição / Regra | R1 | R2 | R3 | R4
-- | -- | -- | -- | --
Categoria informada é válida | Sim | Sim | Não | Não
Existem registros para a categoria | Sim | Não | - | -
Formato do parâmetro é válido | Sim | Sim | Sim | Não
Resultado esperado | 200 OK com resultados | 200 OK com lista vazia | 400 Bad Request | 400 Bad Request

### Interpretação das Regras
- R1: Categoria válida com registros encontrados.
- R2: Categoria válida, mas sem registros associados.
- R3: Categoria fora da lista permitida pelo sistema.
- R4: Parâmetro de categoria enviado em formato inválido.

### Casos de Teste Derivados (CT)
CT13 — Regra R1: Categoria válida com resultados
Pré-condição: Existem registros salvos com a categoria "Remédios".

Payload/Parâmetros: `GET /registros?categoria=Remédios`

Resultado esperado: _200 OK_ - A API deve retornar apenas registros da categoria "Remédios".

CT14 — Regra R2: Categoria válida sem resultados
Pré-condição: Não existem registros salvos com a categoria "Documentos".

Payload/Parâmetros: `GET /registros?categoria=Documentos`

Resultado esperado: _200 OK_ - A API deve retornar lista vazia.

CT15 — Regra R3: Categoria inválida
Cenário: O cliente informa uma categoria fora das opções reconhecidas pelo sistema.

Payload/Parâmetros: `GET /registros?categoria=Animais`

Resultado esperado: _400 Bad Request_ - Mensagem amigável informando que a categoria é inválida.

CT16 — Regra R4: Formato inválido do parâmetro
Cenário: O cliente envia a categoria em formato incompatível com o endpoint.

Payload/Parâmetros: `GET /registros?categoria[]=Remédios`

Resultado esperado: _400 Bad Request_ - Mensagem amigável informando que o parâmetro de categoria está malformado.