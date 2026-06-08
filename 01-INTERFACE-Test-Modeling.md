# Modelagem de Teste Web — Tabela de Decisão
### Interface

Tela: Principal / Gestão de Registros de Memória

Funcionalidade: Categorização e Filtro de Itens 

### Tabela de Decisão

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Nome da categoria preenchido | S | N | S | S
R2 — Filtro acionado com termo existente | N | N | S | N
R3 — Filtro acionado com termo inexistente | N | N | N | S
Resultado esperado | Categoria cadastrada | Nome obrigatório | Itens filtrados | Nenhum item encontrado

Legenda: S = Sim | N = Não

### CT01 — Validação da Regra R1
Campo | Valor
-- | --
Categoria | Remédios
Filtro Busca | (vazio)

Resultado esperado: Categoria cadastrada com sucesso.

### CT02 — Validação da Regra R1
Campo | Valor
-- | --
Categoria | (vazio)
Filtro Busca | (vazio)

Resultado esperado: Nome obrigatório.

### CT03 — Validação da Regra R2
Campo | Valor
-- | --
Categoria | Chaves
Filtro Busca | Chaves

Resultado esperado: Itens filtrados com sucesso.

### CT04 — Validação da Regra R3
Campo | Valor
-- | --
Categoria | Chaves
Filtro Busca | Carteira

Resultado esperado: Nenhum item encontrado.
