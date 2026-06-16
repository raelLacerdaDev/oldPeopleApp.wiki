Base URL: http://localhost:8080

### Caso de Teste 01 — Formato de ID inválido
URL: `GET http://localhost:8080/memories/abc`

Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de formato", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Formato de ID inválido");
});
```

### Caso de Teste 02 — Memória não encontrada
URL: `GET http://localhost:8080/memories/9999`

Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de registro nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Memória não encontrada");
});
```

### Caso de Teste 03 — Sucesso
URL: `GET http://localhost:8080/memories/1`

Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar se objeto contem campos obrigatorios", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property('photoUrl');
    pm.expect(json).to.have.property('creationDate');
});
```