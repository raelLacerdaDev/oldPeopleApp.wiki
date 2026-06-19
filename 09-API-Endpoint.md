# Documentação do Endpoint — Cadastro de Memória com `creationDate` Posterior ao `lastUpdate`


## Método e Caminho
- **Método**: `POST`
- **Caminho**: `/memories`

## Descrição
Endpoint responsável por salvar uma nova memória afetiva no banco de dados. O `MemoryDto`
valida individualmente cada campo de data (`@PastOrPresent`), mas não implementa nenhuma regra de
validação cruzada entre `creationDate` e `lastUpdate`. Esta lacuna permite que a API aceite registros
onde a data de criação é logicamente posterior à data da última atualização — um estado que não deveria
existir: um objeto não pode ter sido atualizado antes de ter sido criado.

## Requisição

#### Headers
- `Content-Type: application/json`

#### Body (Request) — Cenário CT-05 (`objectPhotoPath` já cadastrado no banco)
```json
{
  "creationDate": "2026-05-10T08:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct05_novo.jpg",
  "lastUpdate": "2026-05-10T08:00:00Z"
}
```

> `s3://my-bucket/memories/photo_01.jpg` é o `objectPhotoPath` do registro de `id = 1`,
> semeado pelo `import.sql`. Qualquer tentativa de reutilizá-lo viola a constraint `UNIQUE`.

## Respostas

#### 201 Created — Cadastro bem-sucedido (cenário de referência, não aplicável a este CT)
```json
{
  "id": 27,
  "creationDate": "2026-05-10T08:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_ct05_novo.jpg",
  "localPhotoPath": "/data/local/memories/photo_ct05_novo.jpg",
  "lastUpdate": "2026-05-10T08:00:00Z"
}
```

#### 400 Bad Request — Violação de unicidade (caminho de foto já cadastrado)
Retornado quando `objectPhotoPath` ou `localPhotoPath` já existe no banco de dados.
A exceção `DataIntegrityViolationException` do Spring Data JPA é interceptada pelo
`ControllerExceptionHandler`, que retorna um `ProblemDetail` com status 400.

**Body (Response):**
```json
{
  "type": "about:blank",
  "title": "Database Integrity Violation",
  "status": 400,
  "detail": "Database Integrity Violation: This resource cannot be deleted because it is in use.",
  "instance": "/memories",
  "timestamp": 1750247612000
}
```

> **Defeito identificado — mensagem de erro incorreta**: O corpo de resposta retorna a mensagem
> `"This resource cannot be deleted because it is in use."`, que descreve um cenário de
> **exclusão**, não de **criação**. O handler `dataIntegrityViolationHandler` foi escrito com
> foco no contexto de `DELETE` e reutilizado sem adaptação para violações de `INSERT`. A
> mensagem correta deveria ser algo como `"A memory with this photo path already exists."`.
> Esse comportamento é um defeito de mensageria, análogo ao bug de `creationDate` documentado
> no relatório 04.
