# Modelo de Caso de Teste

> **Seção:** Qualidade e Testes | OldPeopleApp

Esta página define o padrão do grupo para documentar casos de teste de **aceite** e **controle de falha**. Todos os casos devem ser modelados utilizando pelo menos uma das três técnicas de caixa preta abaixo antes de serem registrados.

---

## Técnicas de Caixa Preta Utilizadas

| Técnica | Quando usar | Como funciona |
|---|---|---|
| **Partição de equivalência** | Entradas com faixas de valores | Divide os dados em classes válidas e inválidas. Basta testar um valor de cada classe. |
| **Análise de valor de borda** | Limites entre partições | Testa os valores nos extremos — mínimo, máximo e imediatamente acima/abaixo. |
| **Tabela de decisão** | Múltiplas condições simultâneas | Mapeia todas as combinações de condições e o resultado esperado para cada uma. |

---

## Template do Caso de Teste

> Campos marcados com `*` são obrigatórios.

### Identificação e Contexto

| Campo | Descrição |
|---|---|
| **ID*** | `TC-[número sequencial com 3 dígitos]` — ex: `TC-001` |
| **Título*** | Ação + objeto + condição testada — ex: *"Salvar registro com foto escura (inválida)"* |
| **Requisito relacionado*** | RF ou RNF rastreável — ex: `RF01`, `RNF03` |
| **User Story relacionada** | US-1 a US-5 (quando aplicável) |
| **Técnica aplicada*** | `Partição de equivalência` / `Análise de valor de borda` / `Tabela de decisão` |
| **Tipo de teste*** | `Teste de aceite` / `Teste de controle de falha` |
| **Prioridade** | `Alta` / `Média` / `Baixa` |

### Pré-condições e Dados de Entrada

| Campo | Descrição |
|---|---|
| **Pré-condições*** | Estado obrigatório do sistema antes da execução — ex: *"App instalado, 0 registros salvos, câmera disponível"* |
| **Dados de entrada** | Valores específicos com a classe (válida/inválida) quando aplicável |

### Passos de Execução