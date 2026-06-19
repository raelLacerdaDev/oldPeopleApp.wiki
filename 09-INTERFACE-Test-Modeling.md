# Modelagem de Teste — Particionamento de Equivalência

## Contexto
Os cinco conjuntos de teste de interface já existentes cobrem: acessibilidade visual (tamanho de fonte), acessibilidade cognitiva (ausência de jargões), listagem de registros, feedback de salvamento e a transição inicial do fluxo de criação de memória (abrir e cancelar o Passo 1). Nenhum deles valida, porém, **o estado interno da tela de captura de foto** (`CreationStepScreen`) nem **o diálogo de confirmação de exclusão** (`MemoryCard`). Os dois casos abaixo cobrem exatamente essas lacunas, mantendo o mesmo nível de simplicidade dos exemplos anteriores.

---

## Caso de Teste 01 — Particionamento de Equivalência: Bloqueio de Avanço sem Foto Capturada

**Componente Analisado:** Tela de Captura (Passo 1 — `OBJECT_PHOTO`).

**Foco do Teste:** Garantir que o idoso não consiga avançar para a próxima etapa antes de capturar a foto, evitando confusão com um botão que ainda não deveria existir na tela (alinhado ao requisito de clareza cognitiva, mesma motivação da RNF05 já tratada no CT da Decisão 02).

### Partições de Equivalência

Índice | Partição Analisada | Estado da Interface | Comportamento Esperado
-- | -- | -- | --
P1 | Nenhuma foto capturada (estado inicial) | `bitmap == null` | Placeholder "There's not photo yet" visível; botão "Take photo" visível; botão "Look like good, next!" **ausente** da árvore de elementos
P2 | Foto já capturada | `bitmap != null` | Botão de captura passa a exibir "Take other"; botão "Look like good, next!" **passa a existir** na tela

### Caso de Teste Derivado

** Caso de Teste 02 — Validação do Estado Inicial da Tela de Captura**

Ação: Abrir o fluxo de criação de memória e observar a tela do Passo 1 antes de qualquer captura.

**Resultado esperado: O botão de avanço não deve estar presente na tela enquanto nenhuma foto tiver sido tirada (Partição P1).**

---

## Caso de Teste 03 — Tabela de Decisão: Confirmação de Exclusão de Memória

**Componente Analisado:** Diálogo de confirmação (`AlertDialog`) do componente `MemoryCard`.

**Foco do Teste:** Validar que a exclusão de um registro é protegida por uma etapa de confirmação, e que a opção "Cancel" preserva o dado — prevenindo exclusões acidentais, um risco crítico de usabilidade para o público idoso.

### Tabela de Decisão

Condição / Regra | Regra 1 (Abrir diálogo) | Regra 2 (Cancelar exclusão)
-- | -- | --
C1: Usuário toca no ícone "Delete Memory Button"? | Sim | Sim
C2: Diálogo "Delete Memory?" é exibido? | Sim | Sim
C3: Usuário toca em "Cancel"? | — | Sim
Ação Esperada: | Exibir diálogo com opções "Cancel" e "Delete" | Fechar diálogo e manter o registro na listagem

### Caso de Teste Derivado

**Caso de Teste 04 — Cancelamento da Exclusão Preserva o Registro**

Ação: Tocar no ícone de exclusão de um card de memória existente e, em seguida, tocar em "Cancel" no diálogo de confirmação.

**Resultado esperado: O diálogo deve ser fechado e o card da memória deve permanecer visível na listagem, sem disparar a exclusão.**