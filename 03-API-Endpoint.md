# Documentação do Endpoint — Cadastro de Memória

## Método e Caminho
- **Método**: `POST`
- **Caminho**: `/memories`

## Descrição
Responsável por salvar uma nova memória (registro de localização de objetos) no banco de dados da aplicação. Este endpoint exige que todos os caminhos de foto sejam fornecidos e que as datas de criação e última atualização estejam no passado ou presente.

## Requisição

### Headers
- `Content-Type: application/json`

### Body (Request)
```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```

---

## Respostas

### 201 Created — Memória cadastrada com sucesso
Retornado quando os dados passam pelas validações e o registro é inserido no banco de dados local. A resposta inclui o ID gerado automaticamente.

**Body (Response):**
```json
{
  "id": 26,
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```

### 422 Unprocessable Entity — Dados de data inválidos (futuro)
Retornado caso as datas de criação (`creationDate`) ou última atualização (`lastUpdate`) estejam no futuro.

**Body (Response):**
```json
{
  "timestamp": "2026-06-16T00:19:02.483869600Z",
  "status": 422,
  "error": "Invalid data",
  "path": "/memories",
  "errors": [
    {
      "fieldName": "creationDate",
      "message": "Creation date cannot be in the future"
    },
    {
      "fieldName": "lastUpdate",
      "message": "Last update date cannot be in the future"
    }
  ]
}
```

### 400 Bad Request — Validação de campos em branco
Retornado caso algum dos caminhos para as fotos do objeto (`objectPhotoPath`) ou local (`localPhotoPath`) seja omitido ou enviado em branco.

**Body (Response):**
```json
{
  "timestamp": "2026-06-16T00:20:10.123456Z",
  "status": 400,
  "error": "Bad Request",
  "path": "/memories",
  "errors": [
    {
      "fieldName": "objectPhotoPath",
      "message": "Object photo path cannot be empty or null"
    }
  ]
}
```