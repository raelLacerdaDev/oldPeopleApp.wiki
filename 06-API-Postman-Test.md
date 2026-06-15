# Implementação dos Testes (Postman) - DELETE /memories/{id}

Abaixo estão os scripts automatizados que devem ser inseridos na aba **Tests** (ou *Post-response*) no Postman para garantir a validação comportamental e de contrato do endpoint.



## 1. Implementação do CT-01: Exclusão com Sucesso (Caminho Feliz)

Este script valida o comportamento esperado quando um registro existente é deletado. Ele garante que a API responda com o status correto de performance e sem conteúdo no corpo.

```javascript
// 1. Validação do Status Code de Sucesso
pm.test("Status code is 204 No Content", function () {
    pm.response.to.have.status(204);
});

// 2. Validação de Performance (Tempo de Resposta)
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// 3. Validação de Integridade do Corpo (Deve ser vazio)
pm.test("Response body is empty", function () {
    pm.expect(pm.response.text()).to.be.empty;
});
```

## 2. Implementação do CT-02: Recurso não encontrado (Caso de falha)

Este script valida o comportamento esperado quando um registro não existe. Ele garante que a API responda com o status de erro

```javascript
// 1. Validação do Status Code de Erro
pm.test("Status code is 404 Not Found", function () {
    pm.response.to.have.status(404);
});

// 2. Validação de Contrato e Tipagem do Payload de Erro
pm.test("Error response matches schema", function () {
    var jsonData = pm.response.json();
    
    // Validação das propriedades e regras de negócio do erro
    pm.expect(jsonData).to.have.property("detail").that.includes("not found");
    pm.expect(jsonData).to.have.property("instance").that.is.a("string");
    pm.expect(jsonData).to.have.property("status").that.equals(404);
    pm.expect(jsonData).to.have.property("title").that.equals("Resource Not Found");
    pm.expect(jsonData).to.have.property("timestamp").that.is.a("number");
});
```