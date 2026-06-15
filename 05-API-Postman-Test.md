# Implementação dos Testes (Postman)

## Script de Validação: Sucesso (200 OK)
Utilize este script na aba **Tests** para as requisições de caminho feliz (CT-01 e CT-02).

```javascript
// 1. Valida o Status Code
pm.test("Status code is 200 OK", function () {
    pm.response.to.have.status(200);
});

// 2. Valida o tempo de resposta (Performance)
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// 3. Valida se o retorno é um Array e o Contrato (Schema)
pm.test("Response is an array and matches schema", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an("array");
    
    if (jsonData.length > 0) {
        let firstMemory = jsonData[0];
        pm.expect(firstMemory).to.have.property("id").that.is.a("number");
        pm.expect(firstMemory).to.have.property("creationDate").that.is.a("string");
        pm.expect(firstMemory).to.have.property("objectPhotoPath").that.is.a("string");
        pm.expect(firstMemory).to.have.property("localPhotoPath").that.is.a("string");
        pm.expect(firstMemory).to.have.property("lastUpdate").that.is.a("string");
    }
});