```md
URL do Teste Local: `http://localhost:8080/registros?categoria=Remédios`

// Validar filtro com sucesso (200)
if (pm.response.code === 200) {
    pm.test("Status code deve ser 200 OK", function () {
        pm.response.to.have.status(200);
    });

    pm.test("A resposta deve conter uma lista de registros filtrados", function () {
        var json = pm.response.json();
        pm.expect(json.dados).to.be.an("array");
    });

    pm.test("Todos os registros retornados devem pertencer à categoria filtrada", function () {
        var json = pm.response.json();
        json.dados.forEach(function (registro) {
            pm.expect(registro.categoria).to.eql("Remédios");
        });
    });
}

// Validar categoria inválida (400)
if (pm.response.code === 400) {
    pm.test("Status code deve ser 400 Bad Request", function () {
        pm.response.to.have.status(400);
    });

    pm.test("Validar mensagem de erro de categoria inválida", function () {
        var json = pm.response.json();
        pm.expect(json.status).to.eql("erro");
    });
}