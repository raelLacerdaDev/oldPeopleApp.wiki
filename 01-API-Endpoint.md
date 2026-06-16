# Endpoint
`GET /memories/{id}`

Descrição: Retorna o registro de imagem e metadados de tempo de uma memória específica utilizando o ID.

### Requisição
Path Variables:
id (Long): Identificador único da memória.

### Respostas Esperadas
**200 OK (Sucesso):**
```JSON
{
  "id": 1,
  "photoUrl": "https://storage.googleapis.com/elderlyapi/photo_01.jpg",
  "creationDate": "2026-06-05T14:42:44.160Z",
  "lastUpdate": "2026-06-05T14:42:44.160Z"
}
```
**400 Bad Request — Formato de ID inválido**
```JSON
{
  "status": "erro",
  "mensagem": "Formato de ID inválido",
  "codigoErro": "ID_INVALIDO",
  "timestamp": "2026-06-16T14:00:00Z"
}
```
**404 Not Found — Memória não encontrada**
```JSON
{
  "status": "erro",
  "mensagem": "Memória não encontrada",
  "codigoErro": "MEMORIA_NAO_ENCONTRADA",
  "timestamp": "2026-06-16T14:00:00Z"
}
```