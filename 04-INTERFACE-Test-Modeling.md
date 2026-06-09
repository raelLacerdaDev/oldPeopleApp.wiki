# Modelagem de Teste Web — Tabela de Decisão
### Interface

Tela: Confirmação de Salvamento / Feedback Visual

Funcionalidade: Feedback de Sucesso (RF05)

### Tabela de Decisão

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Par de fotos enviado corretamente | S | N | S | S
R2 — Salvamento concluído com sucesso | S | N | N | S
R3 — Tela de confirmação disponível | S | N | N | S
Resultado esperado | Confirmação exibida | Validação de campos obrigatórios | Mensagem de falha no salvamento | Confirmação + retorno seguro à tela principal

Legenda: S = Sim | N = Não

### CT01 — Validação da Regra R1
Campo | Valor
-- | --
Foto do Objeto | Preenchida
Foto do Local | Preenchida

Resultado esperado: Tela de confirmação exibida com sucesso.

### CT02 — Validação da Regra R1
Campo | Valor
-- | --
Foto do Objeto | Preenchida
Foto do Local | Ausente

Resultado esperado: O sistema deve impedir o salvamento e exibir mensagem de validação.

### CT03 — Validação da Regra R2
Campo | Valor
-- | --
Par de Fotos | Completo
Resposta da Operação | Falha

Resultado esperado: O sistema deve exibir mensagem amigável de falha no salvamento.

### CT04 — Validação da Regra R3
Campo | Valor
-- | --
Par de Fotos | Completo
Resposta da Operação | Sucesso
Ação Posterior | Retornar à tela principal

Resultado esperado: O sistema deve mostrar a confirmação e permitir retorno seguro à tela principal.