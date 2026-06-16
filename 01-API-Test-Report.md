### Relatório de Teste de API (Consulta de Memória por ID)
Contexto da Execução
Projeto Testado: ElderlyAPI (oldPeopleApp)

Data da Execução: 16/06/2026

Ambiente: Local (localhost:8080)

Banco de Dados: H2 em memória (semeado inicialmente com registros ativos)

Ferramenta: Postman

### Resumo dos Resultados
Dentro do fluxo de consulta de memórias por ID, foram executados os casos de teste reais a seguir com base na técnica de Particionamento de Equivalência:
Caso de Teste | Endpoint | Entrada | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | -- | --
CT01 | GET /memories/1 | ID válido e cadastrado (id = 1) | 200 OK e retorno do corpo do recurso com metadados e caminhos das fotos | 200 OK, recurso retornado com sucesso | Aprovado
CT02 | GET /memories/abc | ID em formato inválido (texto no path) | 400 Bad Request com detalhes do erro de conversão de tipo | 400 Bad Request, acusando erro no parâmetro 'id' | Aprovado
CT03 | GET /memories/999 | ID em formato válido, mas inexistente no banco | 404 Not Found com mensagem de registro não encontrado | 404 Not Found, acusando memória não encontrada | Aprovado

## Evidências de Execução
### CT01 — Consulta de Memória com ID Válido e Existente
Resultado esperado: 200 OK

URL executada: `GET http://localhost:8080/memories/1`

Response Body obtido no Postman:

```JSON
{
  "id": 1,
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
  "localPhotoPath": "/data/local/memories/photo_01.jpg",
  "lastUpdate": "2026-01-01T10:00:00Z"
}
```

Evidência:
<img width="890" height="778" alt="imagem_2026-06-16_153134092" src="https://github.com/user-attachments/assets/eb1f1b5a-1e54-4432-bebd-f5fe8ead8427" />

### CT02 — Consulta de Memória com ID em Formato Inválido
Resultado esperado: 400 Bad Request

URL executada: `GET http://localhost:8080/memories/abc`

Response Body obtido no Postman:

```JSON
{
  "status": "erro",
  "mensagem": "Formato de ID inválido. O parâmetro deve ser um número inteiro longo.",
  "codigoErro": "ID_INVALIDO",
  "timestamp": "2026-06-16T14:55:10Z"
}
```
Evidência:
<img width="893" height="759" alt="imagem_2026-06-16_153207782" src="https://github.com/user-attachments/assets/2855a0ee-47dc-437e-b69d-f7dc4baf5f47" />

### CT03 — Consulta de Memória com ID Inexistente no Banco
Resultado esperado: 404 Not Found

URL executada: `GET http://localhost:8080/memories/999`

Response Body obtido no Postman:

```JSON
{
  "status": "erro",
  "mensagem": "Memória não encontrada para o ID informado.",
  "codigoErro": "MEMORIA_NAO_ENCONTRADA",
  "timestamp": "2026-06-16T14:56:02Z"
}
```
Evidência: 
<img width="892" height="817" alt="imagem_2026-06-16_153232749" src="https://github.com/user-attachments/assets/38f19692-b99e-4512-af7f-06b4a7f520af" />

## Conclusão
Os testes para o fluxo de consulta de memória por identificador (GET /memories/{id}) foram executados com sucesso no ambiente local. Os resultados obtidos coincidiram exatamente com as expectativas de negócio e as validações configuradas na camada de controle da API.