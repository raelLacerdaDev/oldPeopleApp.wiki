Contexto da Execução
Projeto Testado: ElderlyAPI (oldPeopleApp)

Data da Execução: 16/06/2026

Ambiente: Local (localhost:8080)

Ferramenta: Postman

## Resumo dos Resultados
Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | -- | --
CT05 | GET /memories | Nenhuma (Requisição simples) | 200 OK e listagem de todos os registros iniciais do banco | 200 OK, contendo a lista com os 25 registros cadastrados | Aprovado

### Evidências de Execução
**Resultado esperado: 200 OK**

URL executada: `GET http://localhost:8080/memories`

```JSON
[
    {
        "id": 1,
        "creationDate": "2026-01-01T10:00:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
        "localPhotoPath": "/data/local/memories/photo_01.jpg",
        "lastUpdate": "2026-01-01T10:00:00Z"
    },
    {
        "id": 2,
        "creationDate": "2026-01-02T11:15:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_02.jpg",
        "localPhotoPath": "/data/local/memories/photo_02.jpg",
        "lastUpdate": "2026-01-02T11:15:00Z"
    },
    {
        "id": 3,
        "creationDate": "2026-01-03T09:30:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_03.jpg",
        "localPhotoPath": "/data/local/memories/photo_03.jpg",
        "lastUpdate": "2026-01-03T09:30:00Z"
    },
    {
        "id": 4,
        "creationDate": "2026-01-04T14:45:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_04.jpg",
        "localPhotoPath": "/data/local/memories/photo_04.jpg",
        "lastUpdate": "2026-01-04T14:45:00Z"
    },
    {
        "id": 5,
        "creationDate": "2026-01-05T16:20:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_05.jpg",
        "localPhotoPath": "/data/local/memories/photo_05.jpg",
        "lastUpdate": "2026-01-05T16:20:00Z"
    },
    {
        "id": 6,
        "creationDate": "2026-01-06T08:10:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_06.jpg",
        "localPhotoPath": "/data/local/memories/photo_06.jpg",
        "lastUpdate": "2026-01-06T08:10:00Z"
    },
    {
        "id": 7,
        "creationDate": "2026-01-07T12:05:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_07.jpg",
        "localPhotoPath": "/data/local/memories/photo_07.jpg",
        "lastUpdate": "2026-01-07T12:05:00Z"
    },
    {
        "id": 8,
        "creationDate": "2026-01-08T15:55:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_08.jpg",
        "localPhotoPath": "/data/local/memories/photo_08.jpg",
        "lastUpdate": "2026-01-08T15:55:00Z"
    },
    {
        "id": 9,
        "creationDate": "2026-01-09T18:30:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_09.jpg",
        "localPhotoPath": "/data/local/memories/photo_09.jpg",
        "lastUpdate": "2026-01-09T18:30:00Z"
    },
    {
        "id": 10,
        "creationDate": "2026-01-10T20:40:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_10.jpg",
        "localPhotoPath": "/data/local/memories/photo_10.jpg",
        "lastUpdate": "2026-01-10T20:40:00Z"
    },
    {
        "id": 11,
        "creationDate": "2026-01-11T07:15:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_11.jpg",
        "localPhotoPath": "/data/local/memories/photo_11.jpg",
        "lastUpdate": "2026-01-11T07:15:00Z"
    },
    {
        "id": 12,
        "creationDate": "2026-01-12T10:25:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_12.jpg",
        "localPhotoPath": "/data/local/memories/photo_12.jpg",
        "lastUpdate": "2026-01-12T10:25:00Z"
    },
    {
        "id": 13,
        "creationDate": "2026-01-13T13:45:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_13.jpg",
        "localPhotoPath": "/data/local/memories/photo_13.jpg",
        "lastUpdate": "2026-01-13T13:45:00Z"
    },
    {
        "id": 14,
        "creationDate": "2026-01-14T17:05:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_14.jpg",
        "localPhotoPath": "/data/local/memories/photo_14.jpg",
        "lastUpdate": "2026-01-14T17:05:00Z"
    },
    {
        "id": 15,
        "creationDate": "2026-01-15T19:50:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_15.jpg",
        "localPhotoPath": "/data/local/memories/photo_15.jpg",
        "lastUpdate": "2026-01-15T19:50:00Z"
    },
    {
        "id": 16,
        "creationDate": "2026-01-16T06:10:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_16.jpg",
        "localPhotoPath": "/data/local/memories/photo_16.jpg",
        "lastUpdate": "2026-01-16T06:10:00Z"
    },
    {
        "id": 17,
        "creationDate": "2026-01-17T09:20:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_17.jpg",
        "localPhotoPath": "/data/local/memories/photo_17.jpg",
        "lastUpdate": "2026-01-17T09:20:00Z"
    },
    {
        "id": 18,
        "creationDate": "2026-01-18T11:40:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_18.jpg",
        "localPhotoPath": "/data/local/memories/photo_18.jpg",
        "lastUpdate": "2026-01-18T11:40:00Z"
    },
    {
        "id": 19,
        "creationDate": "2026-01-19T14:15:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_19.jpg",
        "localPhotoPath": "/data/local/memories/photo_19.jpg",
        "lastUpdate": "2026-01-19T14:15:00Z"
    },
    {
        "id": 20,
        "creationDate": "2026-01-20T16:55:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_20.jpg",
        "localPhotoPath": "/data/local/memories/photo_20.jpg",
        "lastUpdate": "2026-01-20T16:55:00Z"
    },
    {
        "id": 21,
        "creationDate": "2026-01-21T21:30:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_21.jpg",
        "localPhotoPath": "/data/local/memories/photo_21.jpg",
        "lastUpdate": "2026-01-21T21:30:00Z"
    },
    {
        "id": 22,
        "creationDate": "2026-01-22T08:45:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_22.jpg",
        "localPhotoPath": "/data/local/memories/photo_22.jpg",
        "lastUpdate": "2026-01-22T08:45:00Z"
    },
    {
        "id": 23,
        "creationDate": "2026-01-23T10:05:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_23.jpg",
        "localPhotoPath": "/data/local/memories/photo_23.jpg",
        "lastUpdate": "2026-01-23T10:05:00Z"
    },
    {
        "id": 24,
        "creationDate": "2026-01-24T12:25:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_24.jpg",
        "localPhotoPath": "/data/local/memories/photo_24.jpg",
        "lastUpdate": "2026-01-24T12:25:00Z"
    },
    {
        "id": 25,
        "creationDate": "2026-01-25T15:35:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_25.jpg",
        "localPhotoPath": "/data/local/memories/photo_25.jpg",
        "lastUpdate": "2026-01-25T15:35:00Z"
    }
]
```
Evidência:

<img width="1091" height="907" alt="imagem_2026-06-16_154347068" src="https://github.com/user-attachments/assets/3e4c1350-b30e-4d47-adc3-7e09107a4188" />

