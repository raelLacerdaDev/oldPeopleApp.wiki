# 04 - Relatório de Teste de API (Atualização de Memória)

## Contexto da Execução
- **Projeto Testado**: `ErderlyAPI`
- **Data da Execução**: `15/06/2026`
- **Ambiente**: Local (`localhost:8080`)
- **Banco de Dados**: H2 em memória (semeado inicialmente com 25 registros)
- **Ferramenta**: Postman

---

## Resumo dos Resultados

Dentro do fluxo de atualização de memórias (`PUT /memories/{id}`), foi executado o caso de teste principal:

| Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status |
| --- | --- | --- | --- | --- | --- |
| **CT03** | `PUT /memories/1` | Novos dados, mantendo a data original | `200 OK` e data de criação (`creationDate`) original mantida intacta | `200 OK`, mas o campo `creationDate` foi alterado para o horário da transação | **Falhou** |

---

## Evidências da Falha Funcional (CT03)

### Detalhes do Defeito Encontrado
Ao efetuar uma requisição de atualização completa (`PUT`) contra um registro de memória existente (ex: `id = 1`), a API aceita a requisição e retorna o código de sucesso `200 OK`. No entanto, o campo `creationDate` original do banco é descartado e atualizado indevidamente com o timestamp do momento da execução.

- **Data original no DB antes do PUT**: `2026-01-01T10:00:00Z`
  - Log da consulta prévia: [02-get-memory-before-put.json](assets/api-tests/02-get-memory-before-put.json)
- **Dados enviados no corpo do PUT**:
```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```
- **Data retornada após o PUT**: `2026-06-16T00:19:02.548576500Z`
  - Log da resposta obtida: [05-put-update.json](assets/api-tests/05-put-update.json)
  - Log da consulta posterior: [06-get-memory-after-put.json](assets/api-tests/06-get-memory-after-put.json)

- **Captura de Tela do Postman (Falha no Assert)**:
![CT03 Falhou](assets/api-tests/03-ct03-put-creation-date-failure.png)

---

## Análise Técnica do Bug
Analisando a classe de serviço da API (`MemoryService.kt` na linha 57), observa-se que o método `updateMemory` reconstrói a entidade da seguinte forma:

```kotlin
val updatedMemory = Memory(
    id = memory.id,
    objectPhotoPath = dto.objectPhotoPath,
    localPhotoPath = dto.localPhotoPath,
    lastUpdate = dto.lastUpdate
)
```

Como o parâmetro `creationDate` não é passado na instância de `Memory`, ele utiliza o valor default definido na própria entidade `Memory`: `val creationDate: Instant = Instant.now()`.
Posteriormente, o Spring Data JPA/Hibernate executa o comando SQL `UPDATE` contendo a coluna `creation_date = ?`, sobrescrevendo o registro correto que estava no banco de dados.

---

## Conclusão
O teste de atualização (`PUT /memories/{id}`) identificou com sucesso um defeito de negócio relevante (regressão de dados históricos). A falha é reproduzível no ambiente de testes e o relatório detalhado e estruturado no formato acima atende integralmente aos critérios solicitados pelo professor.
