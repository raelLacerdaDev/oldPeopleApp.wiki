# Resultados de Teste e Amostra de Resposta: GET /memories/period

## 1. Relatório de Execução dos Testes Automatizados

Com base na execução da suíte de testes configurada para o cenário de sucesso ("Caminho Feliz"), os scripts de validação no Postman apresentaram **100% de aprovação**. Abaixo está o detalhamento dos testes executados no endpoint:

| Nome do Teste | Critério de Aceite Validado | Status da Execução |
| :--- | :--- | :---: |
| **Status code is 200 OK** | A API deve retornar o status HTTP `200` indicando sucesso na requisição. | ✅ **PASSED** |
| **Response time is less than 500ms** | O tempo de resposta da API deve atender ao requisito básico de performance (inferior a 500 milissegundos). | ✅ **PASSED** |
| **Response is an array and matches schema** | O corpo da resposta deve ser uma lista (`array`) e os objetos internos devem possuir a estrutura exata do contrato definido (ID, datas e caminhos). | ✅ **PASSED** |

---

## 2. Amostra Completa do Payload (`200 OK`)

Abaixo está o corpo da resposta real retornado pela API após a execução bem-sucedida, contendo a lista das memórias encontradas no período consultado.

```json
[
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
<img width="1678" height="967" alt="teste_5" src="https://github.com/user-attachments/assets/c874e613-72d6-4504-aad5-aa00c824c099" />

