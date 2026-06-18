### Relatório de Teste de API (Listagem de Memórias por Última Atualização)
Contexto da Execução
Projeto Testado: ElderlyAPI (oldPeopleApp)

Data da Execução: 18/06/2026

Ambiente: Local (localhost:8080)

Banco de Dados: H2 em memória (semeado inicialmente com 25 registros ativos)

Ferramenta: Postman

### Resumo dos Resultados
Dentro do fluxo de listagem de memórias por data de última atualização, foi executado o caso de teste real a seguir com base na técnica de Análise de Valor de Borda:
Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | -- | --
CT-02 | GET /memories/last-update | Nenhuma (Requisição simples) | 200 OK e listagem de todos os registros ordenados pelo `lastUpdate` mais recente para o mais antigo | 200 OK, lista retornada com o `id 25` na primeira posição e `id 1` na última | Aprovado

## Evidências de Execução
### CT-02 — Consulta de Memórias Ordenada por Última Atualização
Resultado esperado: 200 OK

URL executada: `GET http://localhost:8080/memories/last-update`

Response Body obtido no Postman (amostra dos 3 primeiros itens):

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
    },
    {
        "id": 23,
        "creationDate": "2026-01-23T10:05:00Z",
        "objectPhotoPath": "s3://my-bucket/memories/photo_23.jpg",
        "localPhotoPath": "/data/local/memories/photo_23.jpg",
        "lastUpdate": "2026-01-23T10:05:00Z"
    }
]
```

Evidência: 
<img width="1086" height="793" alt="WhatsApp Image 2026-06-18 at 4 06 31 PM" src="https://github.com/user-attachments/assets/f3595418-893f-43fb-8c31-bfed6a3381e6" />


## Conclusão
Os testes para o fluxo de listagem de memórias por última atualização (GET /memories/last-update) foram executados com sucesso no ambiente local. A ordenação retornada pela API coincidiu exatamente com a regra de negócio esperada (lastUpdate decrescente).
