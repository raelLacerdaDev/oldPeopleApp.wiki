# Documentação do Endpoint — Cadastro de Memória com `creationDate` Posterior ao `lastUpdate`


## Método e Caminho
- **Método**: `POST`
- **Caminho**: `/memories`

## Descrição
Endpoint responsável por salvar uma nova memória afetiva no banco de dados. O `MemoryDto`
valida individualmente cada campo de data (`@PastOrPresent`), mas não implementa nenhuma regra de
validação cruzada entre `creationDate` e `lastUpdate`. Esta lacuna permite que a API aceite registros
onde a data de criação é logicamente posterior à data da última atualização — um estado que não deveria
existir: um objeto não pode ter sido atualizado antes de ter sido criado.

## Requisição

#### Headers
- `Content-Type: application/json`

#### Body (Request) — Cenário CT-06 (creationDate posterior ao lastUpdate)

`creationDate` é **1º de junho de 2026** e `lastUpdate` é **1º de janeiro de 2026**: o registro
afirma que a memória foi *criada* cinco meses *depois* de ter sido *atualizada pela última vez* —
logicamente impossível.

```json
{
  "creationDate": "2026-06-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct06_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct06_test.jpg",
  "lastUpdate": "2026-01-01T00:00:00Z"
}
```

---

## Respostas

### 422 Unprocessable Entity — Resultado esperado (regra de negócio)
A API deveria rejeitar a requisição com uma mensagem de validação cruzada, informando que
`creationDate` não pode ser posterior a `lastUpdate`.

**Body (Response esperado):**
```json
{
  "timestamp": "2026-06-18T10:00:00.000000000Z",
  "status": 422,
  "error": "Invalid data",
  "path": "/memories",
  "errors": [
    {
      "fieldName": "creationDate",
      "message": "Creation date cannot be after last update date"
    }
  ]
}
```

### 201 Created — Resultado obtido (defeito confirmado)
A API **aceita** o cadastro e persiste o registro inconsistente no banco, pois nenhuma validação
cruzada existe no `MemoryDto` nem na camada de serviço. O corpo de resposta retorna os dados
exatamente como enviados, incluindo a inconsistência temporal.

**Body (Response obtido):**
```json
{
  "id": 26,
  "creationDate": "2026-06-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct06_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct06_test.jpg",
  "lastUpdate": "2026-01-01T00:00:00Z"
}
```