# Modelo de caso de teste

Template que o grupo vai usar para documentar os casos de teste de aceite e de controle de falha.

> Os casos de teste precisam ser criados usando pelo menos uma das três técnicas de caixa preta que estão abaixo. Então antes de preencher o template, escolha qual técnica faz mais sentido para o requisito que você está testando.

---

## Técnicas utilizadas

**Partição de equivalência**
Divide os valores de entrada em grupos válidos e inválidos. Testa um valor de cada grupo — se um falha, o grupo todo falha.

**Análise de valor de borda**
Testa os valores nos limites das partições, que é onde costumam aparecer os erros. Por exemplo: o valor mínimo, o máximo e os valores logo ao redor.

**Tabela de decisão**
Mapeia as combinações de condições e o que o sistema deve fazer em cada uma. Útil quando uma regra de negócio tem várias condições ao mesmo tempo.

---

## Template

> Campos com `*` são obrigatórios.

### Identificação

| Campo | Descrição |
|---|---|
| **ID*** | Sequencial com 3 dígitos — ex: `TC-001`, `TC-002` |
| **Título*** | O que está sendo testado e em qual condição — ex: *"Salvar registro com as duas fotos preenchidas"* |
| **Requisito*** | RF ou RNF do projeto — ex: `RF01`, `RNF03` |
| **User Story** | US-1 até US-5, se tiver relação |
| **Técnica*** | `Partição de equivalência` / `Valor de borda` / `Tabela de decisão` |
| **Tipo*** | `Teste de aceite` / `Teste de controle de falha` |
| **Prioridade** | `Alta` / `Média` / `Baixa` |

### Antes de executar

| Campo | Descrição |
|---|---|
| **Pré-condições*** | Como o app deve estar antes de começar o teste — ex: *"App aberto, nenhum registro salvo ainda"* |
| **Dados de entrada** | Quais valores vão ser usados e se são válidos ou inválidos |

### Passos de Execução

### Resultado e status

| Campo | Descrição |
|---|---|
| **Resultado esperado*** | O que o app deve mostrar ou fazer ao final |
| **Resultado obtido** | Preencher depois de rodar o teste |
| **Status*** | `Passou` / `Falhou` / `Bloqueado` / `Não executado` |
| **Evidência** | Screenshot ou gravação — ex: `/docs/evidencias/TC-001.png` |
| **Observações** | Qualquer detalhe útil pra quem for corrigir ou revisar |

---

## Exemplos práticos por técnica

### Partição de equivalência — RF07 (Limite de 100 registros)

**Regra testada:** o app bloqueia quando chega em 100 pares de fotos salvos.

| Classe | Valor usado no teste | O que deve acontecer |
|---|---|---|
| ✅ Válida | 50 registros | O app ainda deixa salvar mais um |
| ❌ Inválida | 100 registros | O app bloqueia e mostra aviso para apagar itens antigos |

> Essa regra gera 2 casos: um com 50 registros (válido) e um com 100 (inválido).

---

### Análise de valor de borda — RF07 (Limite de 100 registros)

**Regra testada:** mesma regra acima, mas testando os valores exatos do limite.

| Valor | Situação | O que deve acontecer |
|---|---|---|
| 0 registros | Mínimo | Deve deixar salvar normalmente |
| 99 registros | Um antes do limite | Ainda deve permitir |
| 100 registros | No limite | Deve bloquear aqui |
| 101 registros* | Depois do limite | Não deve ser possível chegar aqui |

> Essa técnica complementa a partição — gera 4 casos focados nos extremos.

---

### Tabela de decisão — RF01 (Captura pareada)

**Regra testada:** o registro só pode ser salvo se as duas fotos foram tiradas.

| Condição | R1 | R2 | R3 | R4 |
|---|:---:|:---:|:---:|:---:|
| Foto do objeto tirada? | ✅ | ✅ | ❌ | ❌ |
| Foto do local tirada? | ✅ | ❌ | ✅ | ❌ |
| **O que deve acontecer** | **Salva** | **Bloqueia** | **Bloqueia** | **Bloqueia** |

> Cada coluna vira um caso de teste separado — total de 4 casos.

---

## Como preencher

1. **Escolha a técnica primeiro.** Olhe o requisito e veja se ele tem faixas de valores (use partição + borda) ou várias condições ao mesmo tempo (use tabela de decisão).
2. **Coloque o ID do requisito.** Todo caso precisa referenciar um RF ou RNF da documentação do projeto.
3. **Um caso por comportamento.** Não misture o fluxo válido e o inválido no mesmo TC. Se der para separar, separe.
4. **Passos bem detalhados.** Quem for executar não pode ter dúvida do que fazer. Escreva o que clicar, o que digitar e o que observar.
5. **Resultado esperado claro.** Tem que estar claro o suficiente para alguém de fora do grupo saber se o teste passou ou falhou.
6. **Salve a evidência.** Tire print ou grave a tela. Coloque em `/docs/evidencias/` com o ID do caso no nome.