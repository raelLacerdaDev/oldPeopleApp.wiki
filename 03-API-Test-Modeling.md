# Modelagem de Teste de API — Particionamento de Equivalência
### Endpoint

Método: `GET`

Caminho: `/registros`

### Contexto do Teste
Esta modelagem aplica a técnica de Particionamento de Equivalência sobre o requisito RF03 (Listagem Inicial). O objetivo é garantir que o sistema exiba corretamente a lista de registros salvos na tela principal, respeitando a recuperação local dos dados e a ordenação cronológica reversa, conforme determinado pelas regras BR-13 e BR-14.

### Partições de Equivalência — Listagem de Registros

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Lista com Múltiplos Registros | Existem dois ou mais registros salvos no dispositivo | Retorno 200 OK com lista ordenada do mais recente para o mais antigo
P2 | Lista com Registro Único | Existe apenas um registro salvo no dispositivo | Retorno 200 OK com lista contendo um único item
P3 | Lista Vazia | Não existem registros salvos no dispositivo | Retorno 200 OK com lista vazia
P4 | Requisição Malformada | A consulta contém parâmetro incompatível com a listagem padrão | Erro de validação (400 Bad Request)

### Casos de Teste (CT)
CT09 — Partição P1: Lista com Múltiplos Registros
Pré-condição: O dispositivo possui ao menos 3 registros válidos salvos em horários diferentes.

Payload/Parâmetros: `GET /registros`

Resultado esperado: _200 OK_ - A API deve retornar os registros em ordem cronológica reversa, com o mais recente na primeira posição da lista.

CT10 — Partição P2: Lista com Registro Único
Pré-condição: O dispositivo possui apenas 1 registro salvo.

Payload/Parâmetros: `GET /registros`

Resultado esperado: _200 OK_ - A API deve retornar uma lista com exatamente 1 item.

CT11 — Partição P3: Lista Vazia
Pré-condição: O dispositivo não possui registros salvos.

Payload/Parâmetros: `GET /registros`

Resultado esperado: _200 OK_ - A API deve retornar lista vazia, sem falha de execução.

CT12 — Partição P4: Requisição Malformada
Cenário: O cliente envia um parâmetro incompatível com a listagem padrão.

Payload/Parâmetros: `GET /registros?ordem=123`

Resultado esperado: _400 Bad Request_ - Mensagem amigável informando que o parâmetro de consulta é inválido.