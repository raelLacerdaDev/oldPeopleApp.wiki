# Endpoint
Endpoint: `GET /memories``

Descrição: Responsável por listar todas as memórias afetivas registradas no sistema em ordem crescente de criação.

### Requisição
Headers:

Content-Type: `application/json`

## Respostas
**200 OK — Lista de memórias retornada com sucesso**
```JSON
[
  {
    "id": 1,
    "creationDate": "2026-01-01T10:00:00Z",
    "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
    "localPhotoPath": "/data/local/memories/photo_01.jpg",
    "lastUpdate": "2026-01-01T10:00:00Z"
  }
]
```