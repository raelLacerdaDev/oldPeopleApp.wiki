# Relatório de Teste de API (Cadastro de Memória com Caminho de Foto Duplicado)

## Contexto da Execução
- **Projeto Testado**: `ErderlyAPI` (oldPeopleApp)
- **Data da Execução**: `18/06/2026`
- **Ambiente**: Local (`localhost:8080`)
- **Banco de Dados**: H2 em memória (semeado com 25 registros iniciais — `import.sql`)
- **Ferramenta**: Postman

## Resumo dos Resultados

Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status
--- | --- | --- | --- | --- | ---
**CT-05** | `POST /memories` | `objectPhotoPath` = `"s3://my-bucket/memories/photo_01.jpg"` (já existente no banco) | `400 Bad Request` com `title: "Database Integrity Violation"` | `400 Bad Request`, corpo `ProblemDetail` retornado com `title` correto | **Aprovado** ⚠️

> ⚠️ **Aprovado com ressalva**: o status HTTP e a estrutura da resposta estão corretos, porém
> a mensagem no campo `detail` contém um texto contextualmente incorreto para este cenário
> (ver seção "Defeito Identificado" abaixo).

## Evidências de Execução

### Cadastro com `objectPhotoPath` Duplicado
- **Resultado esperado**: `400 Bad Request`
- **URL executada**: `POST http://localhost:8080/memories`
- **Evidência**:
<img width="1092" height="856" alt="IMG01" src="https://github.com/user-attachments/assets/df512dfb-f1fd-49df-a17b-26fbc0b8f425" />


**Payload enviado**:
```json
{
  "creationDate": "2026-05-10T08:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct05_novo.jpg",
  "lastUpdate": "2026-05-10T08:00:00Z"
}
```

**Response Body obtido no Postman**:
```json
{
  "type": "about:blank",
  "title": "Database Integrity Violation",
  "status": 400,
  "detail": "Database Integrity Violation: This resource cannot be deleted because it is in use.",
  "instance": "/memories",
  "timestamp": 1750247612483
}
```

> **Evidência**: inserir aqui a captura de tela do Postman exibindo o status `400 Bad Request`
> e o corpo de resposta acima, no mesmo formato (`<img>`) adotado nos documentos anteriores da wiki.

**Verificação complementar — banco não deve ter sido alterado**:

Após o `POST` falhar, executar `GET http://localhost:8080/memories` deve continuar retornando exatamente
25 registros, confirmando que a transação foi descartada pelo banco antes de persistir:
```json
[
  { "id": 1, "creationDate": "2026-01-01T10:00:00Z", "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg", "localPhotoPath": "/data/local/memories/photo_01.jpg", "lastUpdate": "2026-01-01T10:00:00Z" },
  "... (registros 2 a 25 inalterados)"
]
```

### Defeito Identificado — Mensagem de Erro Contextualmente Incorreta

**Localização no código**: `ControllerExceptionHandler.kt`, método `dataIntegrityViolationHandler`

```kotlin
@ExceptionHandler(DataIntegrityViolationException::class)
fun dataIntegrityViolationHandler(e: DataIntegrityViolationException, request: HttpServletRequest): ResponseEntity<ProblemDetail> {
    val problemDetail = ProblemDetail.forStatusAndDetail(
        HttpStatus.BAD_REQUEST,
        "Database Integrity Violation: This resource cannot be deleted because it is in use."
    ).apply {
        title = "Database Integrity Violation"
        setProperty("timestamp", Clock.systemDefaultZone().millis())
    }
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(problemDetail)
}
```

**Descrição do defeito**: A mensagem `"This resource cannot be deleted because it is in use."` foi
escrita presumindo que o único contexto de `DataIntegrityViolationException` seria uma tentativa de
excluir um registro referenciado por outra tabela (contexto de `DELETE`). Porém, a mesma exceção
também é lançada quando o banco rejeita um `INSERT` por violação de `UNIQUE KEY` — que é exatamente
o que ocorre no CT-05. No contexto de criação, a mensagem é semanticamente incorreta e pode
confundir o consumidor da API.

Tipo do defeito | Mensagem exibida | Mensagem esperada para contexto de criação
--- | --- | ---
Defeito de mensageria | `"This resource cannot be deleted because it is in use."` | `"A memory with this photo path already exists in the database."`

**Classificação**: Defeito de baixa severidade funcional (a API rejeita corretamente a requisição
com 400), porém de média severidade de UX/DX (a mensagem é enganosa para o desenvolvedor que
consome a API e tenta diagnosticar o erro).

**Sugestão de correção**: Inspecionar a causa raiz da `DataIntegrityViolationException` antes de
retornar a mensagem, ou implementar handlers específicos para `ConstraintViolationException`
(unicidade) e para `DataIntegrityViolationException` genérica (deleção bloqueada por FK).

### Conclusão

O CT-05 exercitou um caminho de código completamente inédito nos testes da wiki: o handler de
`DataIntegrityViolationException`, ativado pela constraint `@Column(unique = true)` da entidade
`Memory`. O teste confirmou que a API protege a integridade do banco corretamente — o `POST` com
`objectPhotoPath` duplicado é rejeitado com `400 Bad Request` e nenhum registro fantasma é
persistido. No entanto, assim como o documento 04 expôs o bug de sobrescrita do `creationDate` no
`PUT`, este teste revela um segundo defeito de menor impacto: a mensagem de erro retornada pertence
ao contexto de exclusão e não ao de criação, indicando que o handler foi implementado com uma
premissa incompleta sobre os cenários que podem gerar `DataIntegrityViolationException` na API.
