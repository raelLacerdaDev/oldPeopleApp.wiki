# Endpoint
Endpoint: `GET /memories/desc`

Descrição: Responsável por listar todas as memórias afetivas registradas no sistema em ordem decrescente de criação (da mais recente para a mais antiga).

### Requisição
Headers:

Content-Type: `application/json`

## Respostas
**200 OK — Lista de memórias retornada com sucesso, ordenada por `creationDate` decrescente**
```JSON
[
  {
    "id": 25,
    "creationDate": "2026-01-25T15:35:00Z",
    "objectPhotoPath": "s3://my-bucket/memories/photo_25.jpg",
    "localPhotoPath": "/data/local/memories/photo_25.jpg",
    "lastUpdate": "2026-01-25T15:35:00Z"
  },
  {
    "id": 24,
    "creationDate": "2026-01-24T12:25:00Z",
    "objectPhotoPath": "s3://my-bucket/memories/photo_24.jpg",
    "localPhotoPath": "/data/local/memories/photo_24.jpg",
    "lastUpdate": "2026-01-24T12:25:00Z"
  }
]
```
