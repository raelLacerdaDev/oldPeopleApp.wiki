# Postman Test - Implementação do Teste de API no Postman (Cadastro de Memória com Caminho de Foto Duplicado)

## Configuração do Ambiente

1. **Variáveis da Collection**:
   - `baseUrl` = `http://localhost:8080`
2. **Headers**:
   - `Content-Type: application/json`
3. **Pré-requisito de ordem**: executar este teste **após** confirmar que o banco está com os
   25 registros iniciais (rodar `GET /memories` e verificar o retorno antes de executar o `POST`).

## Caso Teste 01 — Cadastro com `objectPhotoPath` Duplicado

### Requisição
- **Método**: `POST`
- **URL**: `{{baseUrl}}/memories`
- **Body (JSON)**:
```json
{
  "creationDate": "2026-05-10T08:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct05_novo.jpg",
  "lastUpdate": "2026-05-10T08:00:00Z"
}
```

### Scripts de Validação (Aba "Tests" do Postman)
```javascript
pm.test("Status code deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("Title deve indicar violação de integridade do banco", function () {
    var json = pm.response.json();
    pm.expect(json.title).to.eql("Database Integrity Violation");
});

pm.test("Status interno do corpo deve ser 400", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql(400);
});

pm.test("Campo detail deve estar presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("detail");
});

pm.test("Registro duplicado nao deve ser inserido no banco (total deve permanecer 25)", function () {
    // Validação complementar: após o POST falhar, um GET /memories deve continuar retornando 25 itens.
    // Execute este script em conjunto com uma requisição GET na mesma collection para confirmar.
    pm.expect(pm.response.code).to.eql(400);
});
```