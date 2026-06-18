URL do Teste Local: `GET http://localhost:8080/memories/last-update`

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

pm.test("Validar se a lista esta ordenada por lastUpdate de forma decrescente", function () {
    var json = pm.response.json();
    for (var i = 0; i < json.length - 1; i++) {
        var atual = new Date(json[i].lastUpdate).getTime();
        var proximo = new Date(json[i + 1].lastUpdate).getTime();
        pm.expect(atual).to.be.at.least(proximo);
    }
});
```
