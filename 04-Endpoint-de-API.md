```md
# Endpoint
Método: `GET`

`Caminho: /registros?categoria={categoria}`

Descrição
Responsável por filtrar os registros salvos no dispositivo com base na categoria informada pelo usuário, retornando apenas os itens correspondentes.

Requisição
Headers: `Content-Type: application/json`

Query Params: categoria (string) — Categoria usada para filtrar os registros salvos.

```JSON
{
  "status": "sucesso",
  "mensagem": "Registros filtrados com sucesso",
  "dados": [
    {
      "idRegistro": "reg_98765",
      "categoria": "Remédios",
      "timestamp": "2026-06-01T20:30:00Z",
      "fotoObjeto": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
      "fotoLocal": "data:image/jpeg;base64,/4Y2FhZ2N0..."
    }
  ]
}

200 OK — Registros filtrados com sucesso

{
  "status": "sucesso",
  "mensagem": "Nenhum registro encontrado para a categoria informada",
  "dados": []
}

200 OK — Filtro sem resultados

{
  "status": "erro",
  "mensagem": "Categoria inválida",
  "codigoErro": "CATEGORIA_INVALIDA"
}

400 Bad Request — Erro de validação de categoria

```