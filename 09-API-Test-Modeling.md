# CT-05 — Cadastro de Memória com Caminho de Foto Duplicado (Violação de Unicidade)

---

## 1. Endpoint

- **Método**: `POST`
- **Caminho**: `/memories`

---

### Contexto do Teste

Endpoint responsável por salvar uma nova memória afetiva no banco de dados. Os
campos `objectPhotoPath` e `localPhotoPath` possuem restrição de unicidade a nível de banco de
dados (`@Column(unique = true)` na entidade `Memory`). Quando uma requisição tenta inserir um
caminho que já existe, o banco rejeita a operação com uma exceção de integridade
(`DataIntegrityViolationException`), que é capturada pelo `ControllerExceptionHandler` e
transformada em uma resposta `400 Bad Request`.

> A técnica de **Tabela de Decisão** é adequada aqui porque o resultado do `POST /memories` depende
> da combinação de duas condições independentes de unicidade no banco de dados: se `objectPhotoPath`
> já existe e se `localPhotoPath` já existe. Cada combinação produz um resultado distinto.

### Tabela de Decisão — Fluxo de Cadastro com Restrição de Unicidade

Condição / Regra | R1 (Sucesso) | R2 (`objectPhotoPath` duplicado) | R3 (`localPhotoPath` duplicado)
--- | --- | --- | ---
**C1: `objectPhotoPath` já existe no banco?** | Não | **Sim** | Não
**C2: `localPhotoPath` já existe no banco?** | Não | Não | **Sim**
**C3: Campos `@NotBlank` preenchidos?** | Sim | Sim | Sim
**C4: Datas válidas (`@PastOrPresent`)?** | Sim | Sim | Sim
**Resultado Esperado (HTTP)** | `201 Created` | `400 Bad Request` | `400 Bad Request`
**Handler acionado** | `MemoryService.createMemory` | `DataIntegrityViolationException` | `DataIntegrityViolationException`

> **Nota**: Já que o banco rejeita a constraint na primeira coluna duplicada encontrada durante
> o `INSERT`, as regras R2 e R3 produzem o mesmo status code e estrutura de resposta. Para este
> documento, o caso de teste executável cobre a R2 (duplicação de `objectPhotoPath`), que é
> suficiente para exercitar e validar o handler, uma vez que ambas as colunas compartilham a
> mesma anotação (`@Column(unique = true)`) e o mesmo mecanismo de rejeição.

### Caso de Teste Derivado

#### CT-05 — Cadastro com `objectPhotoPath` Duplicado (Regra R2)

- **Pré-condição**: O banco contém o registro `id = 1` com
  `objectPhotoPath = "s3://my-bucket/memories/photo_01.jpg"`, semeado pelo `import.sql`.
- **Dados de entrada**:

Campo | Valor | Observação
--- | --- | ---
`creationDate` | `"2026-05-10T08:00:00Z"` (passado) | Válido — não aciona `@PastOrPresent`
`objectPhotoPath` | `"s3://my-bucket/memories/photo_01.jpg"` | **Duplicado** — já existe no banco (id = 1)
`localPhotoPath` | `"/data/local/memories/photo_ct05_novo.jpg"` | Novo caminho, sem conflito
`lastUpdate` | `"2026-05-10T08:00:00Z"` (passado) | Válido — não aciona `@PastOrPresent`

- **Resultado esperado**: `400 Bad Request`, com corpo `ProblemDetail` contendo `title =
  "Database Integrity Violation"` e `status = 400`. O registro **não deve ser inserido** no banco.

---