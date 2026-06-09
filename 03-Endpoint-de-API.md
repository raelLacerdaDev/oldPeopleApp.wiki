# Endpoint

Método: `GET`

Caminho: `/registros`

Descrição  
Responsável por recuperar todos os registros salvos no armazenamento local do dispositivo, exibindo os itens em ordem cronológica reversa na tela principal.

Requisição  
Headers: `Content-Type: application/json`

Exemplo de chamada:
```http
GET /registros
```JSON
{
  "status": "sucesso",
  "mensagem": "Registros listados com sucesso",
  "dados": [
    {
      "idRegistro": "reg_98765",
      "categoria": "Remédios",
      "timestamp": "2026-06-01T20:30:00Z",
      "fotoObjeto": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
      "fotoLocal": "data:image/jpeg;base64,/4Y2FhZ2N0..."
    },
    {
      "idRegistro": "reg_98764",
      "categoria": "Chaves",
      "timestamp": "2026-05-31T09:15:00Z",
      "fotoObjeto": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
      "fotoLocal": "data:image/jpeg;base64,/4Y2FhZ2N0..."
    }
  ]
}
```
200 OK — Registros listados com sucesso

{
  "status": "sucesso",
  "mensagem": "Nenhum registro encontrado",
  "dados": []
}

200 OK — Lista vazia

{
  "status": "erro",
  "mensagem": "Parâmetro de consulta inválido",
  "codigoErro": "PARAMETRO_INVALIDO"
}

400 Bad Request — Erro de validação de parâmetro