# Modelagem de Teste — Particionamento de Equivalência

### Endpoint
- **Método**: `POST`
- **Caminho**: `/memories`

### Contexto do Teste
Este documento cobre a partição **P10** — inteiramente nova e não contemplada na
modelagem original do documento 03 —, que representa o envio de dados temporalmente inconsistentes:
uma `creationDate` posterior à `lastUpdate`. Ambas as datas passam individualmente nas anotações
`@PastOrPresent` do `MemoryDto`, mas violam a regra de negócio implícita de que a data de criação
deve ser anterior ou igual à data da última atualização. O objetivo é verificar se a API rejeita
esse estado inválido — e documentar o defeito caso não o faça.

---

### Partições de Equivalência

#### Extensão da Tabela Original (Modelagem do Teste de API 03)

A modelagem do `POST /memories` no documento 03 avaliou cada campo de forma isolada. Nenhuma
partição contemplou a relação entre campos de data distintos:

Índice | Campo(s) | Partição | Descrição | Resultado Esperado
--- | --- | --- | --- | ---
P1 | `creationDate` | Data Válida | Data no passado ou presente | Permite cadastro
P2 | `creationDate` | Data Inválida | Data no futuro | 422 Unprocessable Entity
P3 | `lastUpdate` | Data Válida | Data no passado ou presente | Permite cadastro
P4 | `lastUpdate` | Data Inválida | Data no futuro | 422 Unprocessable Entity
P5 | `objectPhotoPath` | Caminho Válido | String preenchida e inédita | Permite cadastro
P6 | `objectPhotoPath` | Caminho Inválido (branco) | String vazia ou nula | 422 Unprocessable Entity
P7 | `localPhotoPath` | Caminho Válido | String preenchida e inédita | Permite cadastro
P8 | `localPhotoPath` | Caminho Inválido (branco) | String vazia ou nula | 422 Unprocessable Entity
P9 | `objectPhotoPath` | Caminho Duplicado | String já existente no banco | 400 Bad Request
**P10** | **`creationDate` + `lastUpdate`** | **Inconsistência Temporal** | **`creationDate` > `lastUpdate` (ambas válidas individualmente)** | **422 Unprocessable Entity (esperado) / 201 Created (obtido — defeito)**

> **Observação técnica**: P10 é uma partição de **validação cruzada entre campos**, categoria não
> coberta pelas anotações simples do `MemoryDto`. A ausência de uma anotação composta (como
> `@AssertTrue` em um método da própria classe DTO ou um `Validator` customizado) é precisamente
> o que permite que este estado inválido passe despercebido.

### Caso de Teste Derivado

#### Caso de Teste 02 — Cadastro com `creationDate` Posterior ao `lastUpdate` (Partições P1\*, P3\*, P5, P7, **P10**)

P1 e P3 são satisfeitas individualmente: ambas as datas são passado/presente. A violação está
na relação entre elas, não em cada uma isoladamente.

- **Pré-condição**: Banco populado com os 25 registros iniciais. Caminhos `photo_ct06_test.jpg`
  não existem no banco (campos únicos garantidos).
- **Dados de entrada**:

Campo | Valor | Partição | Observação
--- | --- | --- | ---
`creationDate` | `"2026-06-01T10:00:00Z"` | P1 ✅ (individualmente válida) | Posterior ao `lastUpdate`
`objectPhotoPath` | `"s3://my-bucket/memories/photo_ct06_test.jpg"` | P5 ✅ | Inédito no banco
`localPhotoPath` | `"/data/local/memories/photo_ct06_test.jpg"` | P7 ✅ | Inédito no banco
`lastUpdate` | `"2026-01-01T00:00:00Z"` | P3 ✅ (individualmente válida) | Anterior à `creationDate`
*Relação* | `creationDate > lastUpdate` | **P10 ❌** | Inconsistência temporal não validada

- **Resultado esperado**: `422 Unprocessable Entity` — a regra de negócio deveria impedir que uma
  memória seja criada com `lastUpdate` anterior à sua própria `creationDate`.
- **Resultado obtido**: `201 Created` — **defeito confirmado**. A API persiste o registro sem
  qualquer erro, tornando possível consultar via `GET /memories/{id}` um objeto cuja data de
  "última atualização" é anterior à sua "data de criação".
