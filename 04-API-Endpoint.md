# Documentação do Endpoint — Atualização de Memória

## Método e Caminho
- **Método**: `PUT`
- **Caminho**: `/memories/{id}`

## Descrição
Responsável por atualizar os campos de uma memória existente identificada pelo parâmetro `id` na URL.
**Nota de Comportamento Inesperado (Defeito)**: Embora a requisição receba o corpo completo, o campo `creationDate` original do registro é atualizado incorretamente para a data atual da transação no banco de dados, falhando em preservar a data de criação original.

## Requisição

### Parâmetros de URL
- `id` (Long): Identificador exclusivo da memória a ser editada (ex: `1`).

### Headers
- `Content-Type: application/json`

### Body (Request)
```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```

---

## Respostas

### 200 OK — Memória atualizada com sucesso (com falha de negócio)
Retornado quando o ID existe e os campos enviados são válidos. O registro atualizado é retornado, porém, o campo `creationDate` exibe o timestamp da atualização em vez da data de criação original (`2026-01-01T10:00:00Z`).

**Body (Response):**
```json
{
  "id": 1,
  "creationDate": "2026-06-16T00:19:02.548576500Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```

### 404 Not Found — Identificador não encontrado
Retornado caso o ID fornecido na URL não corresponda a nenhum registro no banco de dados.

**Body (Response):**
```json
{
  "timestamp": "2026-06-16T00:22:15.654Z",
  "status": 404,
  "error": "Not Found",
  "message": "Memory with ID 999 not found",
  "path": "/memories/999"
}
```

### 422 Unprocessable Entity — Erro de validação de dados
Retornado caso as novas datas enviadas estejam no futuro ou as fotos estejam vazias.