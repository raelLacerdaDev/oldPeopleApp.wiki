# Endpoint
`Método: POST`

`Caminho: /registros`

Descrição
Responsável por salvar o par sequencial de fotos (Objeto + Local) no banco de dados local do dispositivo móvel do idoso/cuidador.

Requisição
Headers: Content-Type: application/json

```json
{
  "categoria": "string",
  "fotoObjeto": "string (base64)",
  "fotoLocal": "string (base64)"
}
```

```json
{
  "status": "sucesso",
  "mensagem": "Registro salvo com sucesso",
  "dados": {
    "idRegistro": "reg_98765",
    "timestamp": "2026-06-01T20:30:00Z"
  }
}
``` 
**201 Created — Registro salvo com sucesso**

```JSON
{
  "status": "erro",
  "mensagem": "A foto do objeto é obrigatória",
  "codigoErro": "FOTO_OBJETO_AUSENTE"
}
```
**400 Bad Request — Erro de validação (Foto do Objeto Ausente)**

```JSON
{
  "status": "erro", 
   "mensagem": "A foto do local é obrigatória",
  "codigoErro": "FOTO_LOCAL_AUSENTE"
}
```
**400 Bad Request — Erro de validação (Foto do Local Ausente)**