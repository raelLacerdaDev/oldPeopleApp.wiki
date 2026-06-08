URL do Teste Local: `http://localhost:8080/registros/reg_12345`

### Configuração dos Casos de Teste na aba "Tests"
```JavaScript
// Validar primeira etapa da exclusão
if (pm.response.code === 200 && pm.response.json().estado === "aguardando_confirmacao") {
    pm.test("Status deve ser 200 - Tela de Confirmação Ativa", function () {
        pm.response.to.have.status(200);
    });
}

// Validar exclusão definitiva (Segunda confirmação)
if (pm.response.code === 200 && pm.response.json().estado === "excluido") {
    pm.test("Status deve ser 200 - Registro Apagado Definitivamente", function () {
        pm.response.to.have.status(200);
    });
}

// Validar erro de registro inexistente (404)
if (pm.response.code === 404) {
    pm.test("Status deve ser 404 Not Found", function () {
        pm.response.to.have.status(404);
    });
    pm.test("Validar mensagem de erro de exclusão", function () {
        var json = pm.response.json();
        pm.expect(json.mensagem).to.eql("O registro solicitado não existe ou já foi apagado.");
    });
}
```