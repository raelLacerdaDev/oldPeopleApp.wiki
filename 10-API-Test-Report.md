# Relatório de Teste de API (Cadastro de Memória com `creationDate` Posterior ao `lastUpdate`)

## Contexto da Execução
- **Projeto Testado**: `ErderlyAPI` (oldPeopleApp)
- **Data da Execução**: `18/06/2026`
- **Ambiente**: Local (`localhost:8080`)
- **Banco de Dados**: H2 em memória (semeado com 25 registros iniciais — `import.sql`)
- **Ferramenta**: Postman

---

## Resumo dos Resultados

Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status
--- | --- | --- | --- | --- | ---
**CT-06** | `POST /memories` | `creationDate: "2026-06-01"` e `lastUpdate: "2026-01-01"` (creationDate posterior ao lastUpdate) | `422 Unprocessable Entity` com erro de inconsistência temporal | `201 Created` — registro inconsistente persistido no banco sem nenhum erro | **Falhou**

## Evidências de Execução

#### Caso de Teste 02 — Cadastro com `creationDate` Posterior ao `lastUpdate`

**Resultado esperado**: `422 Unprocessable Entity`
**URL executada**: `POST http://localhost:8080/memories`

<img width="1091" height="734" alt="IMG02" src="https://github.com/user-attachments/assets/0153cfde-9bc4-4e3b-9cda-57e0eb08587c" />
<img width="1090" height="720" alt="IMG03" src="https://github.com/user-attachments/assets/8b7a3a17-daad-4029-a98f-d515f2c2ef3e" />

**Payload enviado**:
```json
{
  "creationDate": "2026-06-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct06_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct06_test.jpg",
  "lastUpdate": "2026-01-01T00:00:00Z"
}
```

**Response Body obtido no Postman** (defeito):
```json
{
  "id": 26,
  "creationDate": "2026-06-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct06_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct06_test.jpg",
  "lastUpdate": "2026-01-01T00:00:00Z"
}
```

## Análise Técnica do Defeito

Ao inspecionar o `MemoryDto.kt`, observa-se que as anotações de validação de data são independentes:

```kotlin
@field:PastOrPresent(message = "Creation date cannot be in the future")
val creationDate: Instant = Instant.now(),

@field:PastOrPresent(message = "Last update date cannot be in the future")
val lastUpdate: Instant = Instant.now()
```

Cada campo é validado isoladamente pelo Bean Validation do Spring. Não existe nenhuma anotação ou
mecanismo que verifique a **relação entre os dois valores**. O `MemoryService.kt` também não realiza
essa checagem antes de chamar `memoryRepository.save(item)`.

A correção mais direta seria adicionar um método de validação cruzada ao próprio `MemoryDto` com a
anotação `@AssertTrue`:

```kotlin
// Exemplo de correção sugerida (não implementada na versão testada)
@AssertTrue(message = "Creation date cannot be after last update date")
fun isCreationDateBeforeOrEqualLastUpdate(): Boolean {
    return !creationDate.isAfter(lastUpdate)
}
```

Alternativamente, a validação pode ser inserida no `MemoryService`, lançando uma exceção de negócio
antes da chamada ao repositório.

## Comparativo com Defeito Encontrado no Teste de API 04

Este defeito tem natureza semelhante ao bug identificado no `PUT /memories/{id}` (documento 04):
ambos revelam que a camada de validação da API não cobre integralmente os invariantes de negócio
relacionados a datas. Enquanto o bug do `PUT` causava **perda de dado existente** (sobreescrita do
`creationDate` original), este bug no `POST` causa **persistência de dado inválido** (registro com
`lastUpdate` anterior à `creationDate`).

## Conclusão

O CT-06 falhou conforme esperado, expondo uma lacuna de validação no endpoint `POST /memories`:
a ausência de regra cruzada entre `creationDate` e `lastUpdate` permite que a API persista registros
temporalmente inconsistentes. O defeito é reproduzível no ambiente local e impacta diretamente a
integridade dos dados exibidos ao usuário do aplicativo — que poderia visualizar uma memória cuja
"última atualização" teria ocorrido antes mesmo de o registro existir. A correção é simples e
localizada no `MemoryDto`, sem necessidade de alterar a camada de serviço ou repositório.
