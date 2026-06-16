# Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint
- **Método**: `POST`
- **Caminho**: `/memories`

### Contexto do Teste
Esta modelagem aplica a técnica de **Particionamento de Equivalência** sobre o requisito RF01 (Cadastro de Memória). O objetivo é garantir que o sistema valide corretamente os dados de entrada, impedindo o cadastro de memórias com datas futuras (regras de validação do Spring Boot via annotations `@PastOrPresent`) ou caminhos de fotos vazios (via annotation `@NotBlank`).

---

### Partições de Equivalência

Índice | Campo | Partição | Descrição | Resultado Esperado
--- | --- | --- | --- | ---
**P1** | `creationDate` | Data Válida | Data no passado ou presente | Permite cadastro (se outros campos forem válidos)
**P2** | `creationDate` | Data Inválida | Data no futuro | Retorna erro (422 Unprocessable Entity)
**P3** | `lastUpdate` | Data Válida | Data no passado ou presente | Permite cadastro (se outros campos forem válidos)
**P4** | `lastUpdate` | Data Inválida | Data no futuro | Retorna erro (422 Unprocessable Entity)
**P5** | `objectPhotoPath` | Caminho Válido | String preenchida e não vazia | Permite cadastro
**P6** | `objectPhotoPath` | Caminho Inválido | String vazia, em branco ou nula | Retorna erro (400 Bad Request)
**P7** | `localPhotoPath` | Caminho Válido | String preenchida e não vazia | Permite cadastro
**P8** | `localPhotoPath` | Caminho Inválido | String vazia, em branco ou nula | Retorna erro (400 Bad Request)

---

### Casos de Teste Derivados (CT)

#### CT01 — Cadastro com dados válidos (Partições P1, P3, P5, P7)
- **Pré-condição**: Nenhuma.
- **Payload (Request Body)**:
```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_26_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```
- **Resultado esperado**: `201 Created` - Memória criada com sucesso, retornando o corpo preenchido e ID gerado.

#### CT02 — Cadastro com datas futuras (Partições P2, P4, P5, P7)
- **Pré-condição**: Enviar datas superiores ao horário atual do sistema.
- **Payload (Request Body)**:
```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_future_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_future_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```
- **Resultado esperado**: `422 Unprocessable Entity` - Retornar erro de validação para as datas futuras.

#### CT03 — Cadastro com foto de objeto em branco (Partições P1, P3, P6, P7)
- **Pré-condição**: Enviar campo `objectPhotoPath` como string vazia.
- **Payload (Request Body)**:
```json
{
  "creationDate": "2026-01-30T10:00:00Z",
  "objectPhotoPath": "",
  "localPhotoPath": "/data/local/memories/photo_26_real_test.jpg",
  "lastUpdate": "2026-01-30T10:00:00Z"
}
```
- **Resultado esperado**: `400 Bad Request` - Retornar erro de validação informando que o caminho da foto do objeto é obrigatório e não pode estar em branco.