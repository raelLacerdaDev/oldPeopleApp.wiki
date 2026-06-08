URL do Teste Local: `http://localhost:8080/registros`

Headers: `Content-Type: application/json`

### Script de Validação (Aba "Tests" do Postman)

```javascript
// Validar cenário de sucesso (201)
if (pm.response.code === 201) {
    pm.test("Status code deve ser 201 Created", function () {
        pm.response.to.have.status(201);
    });
    pm.test("Validar mensagem de sucesso", function () {
        var json = pm.response.json();
        pm.expect(json.mensagem).to.eql("Registro salvo com sucesso");
    });
}

// Validar cenários de erro (400)
if (pm.response.code === 400) {
    pm.test("Status code deve ser 400 Bad Request", function () {
        pm.response.to.have.status(400);
    });
}
```
