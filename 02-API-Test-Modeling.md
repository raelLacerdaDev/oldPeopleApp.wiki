# Modelagem de Teste de API — Transição de Estados
### Endpoint
Método: `DELETE`

Caminho: `/registros/{id}`

### Contexto do Teste
Esta modelagem aplica a técnica de Transição de Estados sobre o requisito RF06 (Exclusão com Dupla Confirmação). O objetivo é garantir que o sistema respeite o fluxo crítico de segurança (determinado pelas regras RN-03 e RN-15), impedindo que um registro seja apagado do banco de dados local sem passar pelo estado intermediário de confirmação pelo usuário (cuidador ou idoso).

### Diagrama de Estados do Fluxo
[E1] Ativo: Registro salvo normalmente e listado na tela principal.

[E2] Retido (Aguardando Confirmação): Janela de diálogo/segunda tela ativa na interface. O dado está congelado aguardando a decisão.

[E3] Excluído: Registro apagado permanentemente do armazenamento interno do dispositivo.


### Matriz de Transição de Estados
Estado Inicial | Evento / Ação do Usuário | Estado Final | Resposta Esperada da API
-- | -- | -- | --
[E1] Ativo | Solicitar exclusão (Apertar botão na 1ª tela) | [E2] Retido | 200 OK (Aguardando confirmação)
[E2] Retido | Confirmar ação (Apertar "Sim" na 2ª tela) | [E3] Excluído | 200 OK (Apagado com sucesso)
[E2] Retido | Cancelar ação (Apertar "Não" na 2ª tela) | [E1] Ativo | 200 OK (Operação abortada)
[E3] Excluído | Tentar interagir/deletar o mesmo ID novamente | [E3] Excluído | 404 Not Found (Inexistente)

### Casos de Teste Derivados (CT)
CT05 — Transição E1 -> E2: Início do Fluxo de Exclusão
Cenário: Usuário solicita a exclusão de um item existente enviando apenas o ID do registro.

Payload/Parâmetros: `DELETE /registros/reg_12345 (sem parâmetro de confirmação)`

Resultado Esperado: _Código 200 OK_. A API deve responder que o registro entrou em estado de espera (aguardando_confirmacao) e disparar o fluxo de tela.

CT06 — Transição E2 -> E3: Dupla Confirmação Positiva (Exclusão Definitiva)
Cenário: Com o registro já retido em espera, o usuário confirma que realmente deseja apagar os dados na segunda tela.

Payload/Parâmetros: `DELETE /registros/reg_12345?confirmar=true`

Resultado Esperado: _Código 200 OK_. Os dados devem ser apagados definitivamente do banco local e do armazenamento.

CT07 — Transição E2 -> E1: Dupla Confirmação Negativa (Desistência)
Cenário: Com o registro retido em espera, o usuário desiste e clica em cancelar.

Payload/Parâmetros: `DELETE /registros/reg_12345?confirmar=false`

Resultado Esperado: _Código 200 OK_. O estado do registro volta para ativo e nenhuma alteração destrutiva é feita na base de dados.

CT08 — Estado E3 estável: Tentativa de Exclusão Órfã
Cenário: O usuário tenta interagir ou deletar um ID que já passou pelo processo de exclusão ou que nunca existiu.

Payload/Parâmetros: `DELETE /registros/reg_id_inexistente`

Resultado Esperado: _Código 404 Not Found_. Mensagem amigável informando que o registro não foi localizado no dispositivo.