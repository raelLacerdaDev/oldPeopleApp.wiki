# Teste de sucesso 
pm.test("Status code is 204 No Content", function () {
    pm.response.to.have.status(204);
});

// 2. Valida o tempo de resposta (Performance)
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// 3. Valida se o corpo da resposta está realmente vazio
pm.test("Response body is empty", function () {
    pm.expect(pm.response.text()).to.be.empty;
});

# Teste de falha

pm.test("Status code is 404 Not Found", function () {
    pm.response.to.have.status(404);
});

// 2. Valida o contrato do erro retornado
pm.test("Error response matches schema", function () {
    var jsonData = pm.response.json();
    
    pm.expect(jsonData).to.have.property("detail").that.includes("not found");
    pm.expect(jsonData).to.have.property("instance").that.is.a("string");
    pm.expect(jsonData).to.have.property("status").that.equals(404);
    pm.expect(jsonData).to.have.property("title").that.equals("Resource Not Found");
    pm.expect(jsonData).to.have.property("timestamp").that.is.a("number");
});