# Endpoint
Método: `DELETE`

Caminho: `/registros/{id}`

### Contexto do Teste
Este teste valida as regras do RF06 (Exclusão com Dupla Confirmação), garantindo que um registro não seja apagado diretamente sem antes passar pelo estado de "Aguardando Confirmação" (Janela de Diálogo/Segunda Tela), protegendo ações críticas conforme as regras RN-03 e RN-15.

### Matriz de Transição de Estados
Estado Inicial | Evento (Ação do Usuário) | Estado Final | Resposta Esperada da API
-- | -- | -- | --
E1: Ativo (Salvo no dispositivo) | Solicitar Exclusão (1ª Tela) | E2: Retido (Aguardando Confirmação) | 200 OK (Solicitação aceita)
E2: Retido | Confirmar Exclusão (2ª Tela) | E3: Excluído (Apagado do banco) | 200 OK (Registro deletado)
E2: Retido | Cancelar Exclusão | E1: Ativo (Mantido no banco) | 200 OK (Operação cancelada)
E3: Excluído | Tentar Confirmar Novamente | E3: Excluído | 404 Not Found (Não encontrado)

### Casos de Teste (CT)
### CT05 — Solicitar Exclusão (Ir para Estado Retido)
Ação: Enviar requisição inicial de exclusão para o ID existente.

Resultado esperado: Código 200 OK com status "aguardando_confirmacao".

### CT06 — Confirmar Exclusão Definitiva (Ir para Estado Excluído)
Ação: Enviar o token/parâmetro de confirmação final para o ID retido.

Resultado esperado: Código 200 OK com mensagem de sucesso na exclusão definitiva.

### CT07 — Tentar Excluir Registro Inexistente ou Já Excluído
Ação: Enviar requisição para um ID que não consta na base de dados locais.

Resultado esperado: Código 404 Not Found com a mensagem "Registro não encontrado".