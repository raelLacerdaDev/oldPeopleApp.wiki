# 03 - Implementacao do teste de API no Postman

## Objetivo

Atualizar a wiki com requisicoes reais da `ErderlyAPI`, substituindo o exemplo generico por testes executaveis no projeto atual.

Nesta entrega eu fiquei com dois fluxos principais da API:

1. Criacao de memoria com `POST /memories`
2. Atualizacao de memoria com `PUT /memories/{id}`

Para o `POST`, foram usados dois cenarios derivados das validacoes reais do projeto:

- particao valida
- particao invalida com datas futuras

## Ambiente utilizado

- API: `ErderlyAPI`
- Framework: Spring Boot + Kotlin
- Banco de dados: H2 em memoria
- Base URL local: `http://localhost:8080`
- Collection Postman: [assets/postman/ErderlyAPI-real-tests.postman_collection.json](assets/postman/ErderlyAPI-real-tests.postman_collection.json)

## Como subir a API localmente

No diretorio da API:

```powershell
mvn clean package
java -jar target\ElderlyApi-0.0.1-SNAPSHOT.jar
```

Observacao: como o projeto usa H2 em memoria, reiniciar a API restaura a base inicial com 25 registros de `memory`. Isso ajuda a repetir os testes com os mesmos dados.

## Como importar no Postman

1. Abrir o Postman.
2. Clicar em `Import`.
3. Selecionar o arquivo [assets/postman/ErderlyAPI-real-tests.postman_collection.json](assets/postman/ErderlyAPI-real-tests.postman_collection.json).
4. Conferir as variaveis da collection:
   - `baseUrl = http://localhost:8080`
   - `memoryId = 1`
5. Executar primeiro a requisicao `GET /memories - verificar API`.

## Verificacao inicial da aplicacao

### Requisicao

- Metodo: `GET`
- URL: `{{baseUrl}}/memories`

### Test script

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve conter uma lista", function () {
    const json = pm.response.json();
    pm.expect(Array.isArray(json)).to.eql(true);
});
```

## CT01 - POST /memories com dados validos

### Requisicao

- Metodo: `POST`
- URL: `{{baseUrl}}/memories`
- Header:

```text
Content-Type: application/json
```

### Body

```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```

### Tests

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Resposta deve retornar o recurso criado", function () {
    const json = pm.response.json();
    pm.expect(json.id).to.be.a("number");
    pm.expect(json.creationDate).to.eql("2026-01-30T10:00:00Z");
    pm.expect(json.objectPhotoPath).to.eql("s3://my-bucket/memories/photo_26_real_test.jpg");
    pm.expect(json.localPhotoPath).to.eql("/data/local/memories/photo_26_real_test.jpg");
    pm.expect(json.lastUpdate).to.eql("2026-01-30T10:00:00Z");
});
```

## CT02 - POST /memories com datas futuras

### Requisicao

- Metodo: `POST`
- URL: `{{baseUrl}}/memories`
- Header:

```text
Content-Type: application/json
```

### Body

```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_future_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_future_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```

### Tests

```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});

pm.test("Resposta deve sinalizar erro de validacao", function () {
    const json = pm.response.json();
    const fieldNames = json.errors.map(item => item.fieldName);

    pm.expect(json.status).to.eql(422);
    pm.expect(json.error).to.eql("Invalid data");
    pm.expect(fieldNames).to.include("creationDate");
    pm.expect(fieldNames).to.include("lastUpdate");
});
```

## CT03 - PUT /memories/1 preservando creationDate

### Requisicao

- Metodo: `PUT`
- URL: `{{baseUrl}}/memories/{{memoryId}}`
- Header:

```text
Content-Type: application/json
```

### Body

```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("creationDate deve continuar igual a original", function () {
    const json = pm.response.json();
    pm.expect(json.creationDate).to.eql("2026-01-01T10:00:00Z");
});
```

Observacao: este ultimo teste foi mantido com a expectativa de preservar a `creationDate` porque esse e o comportamento esperado de negocio para uma atualizacao. Na execucao real, ele falhou e essa falha foi documentada na pagina [04-API-Test-Report.md](04-API-Test-Report.md).

## Ordem de execucao recomendada

1. `GET /memories - verificar API`
2. `CT01 - POST /memories com dados validos`
3. `CT02 - POST /memories com datas futuras`
4. `CT03 - PUT /memories/1 preservando creationDate`

## Arquivos de apoio

- Collection pronta para importacao: [assets/postman/ErderlyAPI-real-tests.postman_collection.json](assets/postman/ErderlyAPI-real-tests.postman_collection.json)
- Evidencias brutas em JSON:
  - [assets/api-tests/01-get-all.json](assets/api-tests/01-get-all.json)
  - [assets/api-tests/03-post-valid.json](assets/api-tests/03-post-valid.json)
  - [assets/api-tests/04-post-future-date-invalid.json](assets/api-tests/04-post-future-date-invalid.json)
  - [assets/api-tests/05-put-update.json](assets/api-tests/05-put-update.json)
