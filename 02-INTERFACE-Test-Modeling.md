# Interface
Tela: Janela de Diálogo / Fluxo de Exclusão

Funcionalidade: Exclusão com Dupla Confirmação (RF06)

## Partições de Equivalência
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Confirmação Direta | Clicar em "Sim" no diálogo de confirmação | Registro deletado com sucesso
P2 | Cancelamento | Clicar em "Não" no diálogo de confirmação | Operação cancelada e registro mantido

## Casos de Teste Derivados

### CT01 — Validação da Partição P1
Campo | Valor
-- | --
Botão Clicado | Confirmar (Sim)

Resultado esperado: Registro excluído com sucesso.

## CT02 — Validação da Partição P2
Campo | Valor
-- | --
Botão Clicado | Cancelar (Não)

Resultado esperado: Exclusão cancelada.
