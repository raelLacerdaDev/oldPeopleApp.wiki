# Modelagem de Teste Web — Particionamento de Equivalência
### Interface

Tela: Principal / Lista de Registros

Funcionalidade: Listagem Inicial (RF03)

### Partições de Equivalência

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Lista com múltiplos registros | Existem dois ou mais registros salvos no dispositivo | Itens exibidos em ordem cronológica reversa
P2 | Lista com registro único | Existe apenas um registro salvo | Apenas um item exibido na tela
P3 | Lista vazia | Não existem registros salvos | Mensagem amigável informando que não há itens cadastrados
P4 | Registro com destaque visual | Existe ao menos um registro com foto do objeto válida | A foto do objeto deve aparecer em destaque na listagem

### Casos de Teste Derivados

### CT01 — Validação da Partição P1
Campo | Valor
-- | --
Quantidade de Registros | 3
Ordem Esperada | Mais recente primeiro

Resultado esperado: Os itens devem ser exibidos em ordem cronológica reversa.

### CT02 — Validação da Partição P2
Campo | Valor
-- | --
Quantidade de Registros | 1
Item Esperado | 1 item visível

Resultado esperado: A tela deve exibir exatamente um registro.

### CT03 — Validação da Partição P3
Campo | Valor
-- | --
Quantidade de Registros | 0
Mensagem Esperada | Nenhum registro encontrado.

Resultado esperado: O sistema deve informar que não há registros salvos.

### CT04 — Validação da Partição P4
Campo | Valor
-- | --
Registro com Foto do Objeto | Sim
Elemento Esperado | Miniatura em destaque

Resultado esperado: A foto do objeto deve ser apresentada em destaque na listagem.