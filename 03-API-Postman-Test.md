# 03 - Implementação do Teste de API no Postman (Cadastro de Memória)

Este documento descreve como configurar e rodar os testes automatizados para o endpoint `POST /memories` utilizando o Postman.

---

## Configuração do Ambiente no Postman

1. **Importação da Collection**:
   - Faça o download e importe o arquivo da collection: [ErderlyAPI-real-tests.postman_collection.json](assets/postman/ErderlyAPI-real-tests.postman_collection.json).
2. **Definição de Variáveis da Collection**:
   - Vá na aba **Variables** da collection importada e configure:
     - `baseUrl` = `http://localhost:8080`
3. **Cabeçalhos Comuns**:
   - Para todas as requisições, certifique-se de usar o Header:
     - `Content-Type: application/json`

---

## Caso de Teste 01 — Cadastro de Memória Válida (CT01)

### Requisição
- **Método**: `POST`
- **URL**: `{{baseUrl}}/memories`
- **Body (JSON)**:
```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```

### Scripts de Validação (Aba "Tests" do Postman)
```javascript
pm.test("Status code deve ser 201 Created", function () {
    pm.response.to.have.status(201);
});

pm.test("Resposta deve retornar o recurso criado com ID válido", function () {
    const json = pm.response.json();
    pm.expect(json.id).to.be.a("number");
    pm.expect(json.creationDate).to.eql("2026-01-30T10:00:00Z");
    pm.expect(json.objectPhotoPath).to.eql("s3://my-bucket/memories/photo_26_real_test.jpg");
    pm.expect(json.localPhotoPath).to.eql("/data/local/memories/photo_26_real_test.jpg");
    pm.expect(json.lastUpdate).to.eql("2026-01-30T10:00:00Z");
});
```

---

## Caso de Teste 02 — Cadastro com Datas Futuras (CT02)

### Requisição
- **Método**: `POST`
- **URL**: `{{baseUrl}}/memories`
- **Body (JSON)**:
```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_future_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_future_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```

### Scripts de Validação (Aba "Tests" do Postman)
```javascript
pm.test("Status code deve ser 422 Unprocessable Entity", function () {
    pm.response.to.have.status(422);
});

pm.test("Resposta deve conter a lista com os erros de data no futuro", function () {
    const json = pm.response.json();
    const fieldNames = json.errors.map(item => item.fieldName);

    pm.expect(json.status).to.eql(422);
    pm.expect(json.error).to.eql("Invalid data");
    pm.expect(fieldNames).to.include("creationDate");
    pm.expect(fieldNames).to.include("lastUpdate");
});
```
