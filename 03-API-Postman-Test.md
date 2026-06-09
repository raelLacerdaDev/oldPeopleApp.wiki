URL do Teste Local: `http://localhost:8080/registros`

### Configuração dos Casos de Teste na aba "Tests"
```JavaScript
// Validar listagem com sucesso (200)
if (pm.response.code === 200) {
    pm.test("Status code deve ser 200 OK", function () {
        pm.response.to.have.status(200);
    });

    pm.test("A resposta deve conter uma lista de registros", function () {
        var json = pm.response.json();
        pm.expect(json.dados).to.be.an("array");
    });

    pm.test("Os registros devem estar em ordem cronológica reversa", function () {
        var json = pm.response.json();
        var registros = json.dados;

        for (let i = 0; i < registros.length - 1; i++) {
            let atual = new Date(registros[i].timestamp);
            let proximo = new Date(registros[i + 1].timestamp);
            pm.expect(atual.getTime()).to.be.at.least(proximo.getTime());
        }
    });
}

// Validar erro de parâmetro inválido (400)
if (pm.response.code === 400) {
    pm.test("Status code deve ser 400 Bad Request", function () {
        pm.response.to.have.status(400);
    });

    pm.test("A resposta deve conter mensagem de erro amigável", function () {
        var json = pm.response.json();
        pm.expect(json.status).to.eql("erro");
    });
}