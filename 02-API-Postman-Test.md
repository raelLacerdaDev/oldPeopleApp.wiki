URL do Teste Local: `GET http://localhost:8080/memories`

## Scripts de Validação (Aba Tests do Postman)
```JavaScript
pm.test("Status code deve ser 200 OK", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar se o retorno eh um array de objetos", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an('array');
});

pm.test("Validar se a lista contem registros populados", function () {
    var json = pm.response.json();
    pm.expect(json.length).to.be.above(0);
});
```