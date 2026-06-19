# Implementação do Teste de API no Postman (Cadastro de Memória com `creationDate` Posterior ao `lastUpdate`)

## Configuração do Ambiente

1. **Variáveis da Collection**:
   - `baseUrl` = `http://localhost:8080`
2. **Headers**:
   - `Content-Type: application/json`

## Caso de Teste 02 — Cadastro com `creationDate` Posterior ao `lastUpdate`

### Requisição
- **Método**: `POST`
- **URL**: `{{baseUrl}}/memories`
- **Body (JSON)**:
```json
{
  "creationDate": "2026-06-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct06_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct06_test.jpg",
  "lastUpdate": "2026-01-01T00:00:00Z"
}
```

### Scripts de Validação (Aba "Tests" do Postman)

> Os testes abaixo foram escritos para validar o **comportamento correto esperado** (`422`).
> Eles **falharão** durante a execução, expondo o defeito de forma explícita — a mesma abordagem
> adotada no CT03 do documento 04 para o bug do `PUT /memories/{id}`.

```javascript
pm.test("FALHA ESPERADA — Status code deve ser 422 Unprocessable Entity", function () {
    // Resultado obtido: 201 Created — validação cruzada ausente no MemoryDto
    pm.response.to.have.status(422);
});

pm.test("FALHA ESPERADA — Corpo deve indicar erro de inconsistência temporal", function () {
    // Este teste só passará após implementação de validação cruzada entre as datas
    var json = pm.response.json();
    pm.expect(json.status).to.eql(422);
    pm.expect(json.error).to.eql("Invalid data");
    var fieldNames = json.errors.map(function (e) { return e.fieldName; });
    pm.expect(fieldNames).to.include("creationDate");
});
```

### Script complementar — documentação do comportamento obtido (defeito)
```javascript
pm.test("DEFEITO REGISTRADO — API aceita creationDate posterior ao lastUpdate", function () {
    // Remove este teste após corrigir o defeito.
    // Serve apenas para documentar o comportamento atual da API.
    pm.response.to.have.status(201);
    var json = pm.response.json();
    pm.expect(new Date(json.creationDate).getTime())
        .to.be.above(new Date(json.lastUpdate).getTime(),
        "creationDate deveria ser <= lastUpdate, mas a API persistiu o estado inválido");
});
```