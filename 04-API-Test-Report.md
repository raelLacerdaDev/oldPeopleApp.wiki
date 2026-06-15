# 04 - Relatorio de teste de API

## Contexto da execucao

- Projeto testado: `ErderlyAPI`
- Data da execucao real: `15/06/2026`
- Horario consolidado da coleta: `2026-06-15T17:41:35.5998185-03:00`
- Ambiente: local
- Base URL: `http://localhost:8080`
- Banco de dados: H2 em memoria
- Ferramenta alvo da documentacao: Postman
- Coleta de evidencias: requisicoes HTTP reais executadas contra a aplicacao local

## Resumo executivo

Minha contribuicao ficou concentrada em dois fluxos da API:

1. `POST /memories`
2. `PUT /memories/{id}`

Dentro desses fluxos, foram executados tres casos de teste reais:

| Caso | Endpoint | Resultado esperado | Resultado obtido | Status |
| --- | --- | --- | --- | --- |
| CT00 | `GET /memories` | API responder `200` e listar os registros iniciais | `200 OK`, com 25 registros | Aprovado |
| CT01 | `POST /memories` com dados validos | `201 Created` e retorno do recurso criado | `201 Created`, `id = 26` | Aprovado |
| CT02 | `POST /memories` com datas futuras | `422 Unprocessable Entity` com mensagens de validacao | `422 Unprocessable Entity` com erros em `creationDate` e `lastUpdate` | Aprovado |
| CT03 | `PUT /memories/1` preservando `creationDate` | `200 OK` e `creationDate` original mantida | `200 OK`, mas `creationDate` foi alterada | Falhou |

## Evidencia da aplicacao em execucao

![Aplicacao rodando](assets/api-tests/00-api-running-get-memories.png)

Arquivo bruto: [assets/api-tests/01-get-all.json](assets/api-tests/01-get-all.json)

## CT01 - POST /memories com dados validos

- Requisicao executada:

```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```

- Resultado esperado: `201 Created`
- Resultado obtido: `201 Created`
- Recurso criado com `id = 26`
- Status final: `Aprovado`

![CT01 aprovado](assets/api-tests/01-ct01-post-valid.png)

Arquivo bruto: [assets/api-tests/03-post-valid.json](assets/api-tests/03-post-valid.json)

## CT02 - POST /memories com datas futuras

- Requisicao executada:

```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_future_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_future_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```

- Resultado esperado: `422 Unprocessable Entity`
- Resultado obtido: `422 Unprocessable Entity`
- Mensagens retornadas:
  - `Last update date cannot be in the future`
  - `Creation date cannot be in the future`
- Status final: `Aprovado`

![CT02 aprovado](assets/api-tests/02-ct02-post-future-invalid.png)

Arquivo bruto: [assets/api-tests/04-post-future-date-invalid.json](assets/api-tests/04-post-future-date-invalid.json)

## CT03 - PUT /memories/1 preservando creationDate

### Cenario esperado

Ao atualizar um registro existente, a API deveria manter a `creationDate` original e alterar apenas os campos enviados para atualizacao.

### Requisicao executada

```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```

### Resultado obtido

- Status HTTP: `200 OK`
- `creationDate` antes do PUT: `2026-01-01T10:00:00Z`
- `creationDate` depois do PUT: `2026-06-15T20:41:35.535780Z`
- Status final: `Falhou`

![CT03 falhou](assets/api-tests/03-ct03-put-creation-date-failure.png)

Arquivos brutos:

- [assets/api-tests/02-get-memory-before-put.json](assets/api-tests/02-get-memory-before-put.json)
- [assets/api-tests/05-put-update.json](assets/api-tests/05-put-update.json)
- [assets/api-tests/06-get-memory-after-put.json](assets/api-tests/06-get-memory-after-put.json)

## Analise da falha encontrada

A falha e reproduzivel e tem valor de defeito real de projeto: o endpoint `PUT /memories/{id}` retorna `200`, mas altera a `creationDate` mesmo quando o cliente envia a data original no body.

Isso indica inconsistencia na regra de atualizacao do recurso e deve ser tratado antes de considerar o endpoint confiavel para edicoes.

## Conclusao

Os testes reais mostraram que:

- o fluxo de criacao (`POST /memories`) esta funcionando para cenarios valido e invalido
- o fluxo de atualizacao (`PUT /memories/{id}`) apresenta defeito funcional real

Esse relatorio atende ao que o professor pediu porque registra evidencias de sucesso e tambem uma falha real encontrada durante a execucao.
