# 04 - Implementação do Teste de API no Postman (Atualização de Memória)

Este documento descreve como configurar e rodar os testes automatizados para o endpoint `PUT /memories/{id}` utilizando o Postman.

---

## Configuração do Ambiente no Postman

1. **Importação da Collection**:
   - Faça o download e importe o arquivo da collection: [ErderlyAPI-real-tests.postman_collection.json](assets/postman/ErderlyAPI-real-tests.postman_collection.json).
2. **Definição de Variáveis da Collection**:
   - Vá na aba **Variables** da collection importada e configure:
     - `baseUrl` = `http://localhost:8080`
     - `memoryId` = `1` (ID da memória existente que será editada)
3. **Cabeçalhos Comuns**:
   - Para todas as requisições, certifique-se de usar o Header:
     - `Content-Type: application/json`

---

## Caso de Teste 03 — Atualização Preservando a Data de Criação (CT03)

### Requisição
- **Método**: `PUT`
- **URL**: `{{baseUrl}}/memories/{{memoryId}}`
- **Body (JSON)**:
```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```

### Scripts de Validação (Aba "Tests" do Postman)
```javascript
pm.test("Status code deve ser 200 OK", function () {
    pm.response.to.have.status(200);
});

pm.test("A data de criação (creationDate) original deve ser mantida intacta", function () {
    const json = pm.response.json();
    // A data original que está no banco de dados (e enviada no body) é "2026-01-01T10:00:00Z"
    pm.expect(json.creationDate).to.eql("2026-01-01T10:00:00Z");
});
```

> [!WARNING]
> **Nota de Falha Funcional**: O segundo teste (`A data de criação original deve ser mantida intacta`) falhará durante a execução. A API atualiza indevidamente a data de criação no banco para o momento em que a atualização ocorre, o que é um comportamento incorreto. Esse defeito foi intencionalmente exposto no relatório de testes.