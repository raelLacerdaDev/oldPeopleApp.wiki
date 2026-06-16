# 03 - Relatório de Teste de API (Cadastro de Memória)

## Contexto da Execução
- **Projeto Testado**: `ErderlyAPI`
- **Data da Execução**: `15/06/2026`
- **Ambiente**: Local (`localhost:8080`)
- **Banco de Dados**: H2 em memória (semeado inicialmente com 25 registros)
- **Ferramenta**: Postman

---

## Resumo dos Resultados

Dentro do fluxo de criação de memórias (`POST /memories`), foram executados os casos de teste reais a seguir:

| Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status |
| --- | --- | --- | --- | --- | --- |
| **CT00** | `GET /memories` | Nenhuma | API responder `200 OK` e listar os 25 registros iniciais | `200 OK` com a lista inicial de registros | **Aprovado** |
| **CT01** | `POST /memories` | Dados de memória válidos | `201 Created` e retorno do corpo do recurso criado com ID | `201 Created`, recurso criado com `id = 26` | **Aprovado** |
| **CT02** | `POST /memories` | Datas no futuro | `422 Unprocessable Entity` com detalhes dos campos inválidos | `422 Unprocessable Entity`, acusando erros em `creationDate` e `lastUpdate` | **Aprovado** |

---

## Evidências de Execução

### Verificação Inicial da API (GET /memories - CT00)
- **Resultado esperado**: `200 OK`
- **Evidência**:
![Aplicação rodando e listando registros](assets/api-tests/00-api-running-get-memories.png)
- **Log Bruto**: [01-get-all.json](assets/api-tests/01-get-all.json)

---

### CT01 — Cadastro de Memória com Dados Válidos
- **Resultado esperado**: `201 Created`
- **Payload enviado**:
```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```
- **Evidência**:
![CT01 Aprovado](assets/api-tests/01-ct01-post-valid.png)
- **Log Bruto**: [03-post-valid.json](assets/api-tests/03-post-valid.json)

---

### CT02 — Cadastro de Memória com Datas no Futuro
- **Resultado esperado**: `422 Unprocessable Entity`
- **Payload enviado**:
```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_future_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_future_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```
- **Evidência**:
![CT02 Aprovado](assets/api-tests/02-ct02-post-future-invalid.png)
- **Log Bruto**: [04-post-future-date-invalid.json](assets/api-tests/04-post-future-date-invalid.json)

---

## Conclusão
Os testes para o fluxo de cadastro de memória (`POST /memories`) foram executados com sucesso no ambiente local. Os resultados obtidos coincidiram exatamente com as expectativas de negócio definidas nas validações da API.
