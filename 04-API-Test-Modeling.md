# Modelagem de Teste de API — Tabela de Decisão

### Endpoint
- **Método**: `PUT`
- **Caminho**: `/memories/{id}`

### Contexto do Teste
Esta modelagem aplica a técnica de **Tabela de Decisão** sobre o requisito RF02 (Atualização de Memória). O objetivo principal é verificar a integridade da edição dos dados, garantindo que:
1. Memórias inexistentes retornem `404 Not Found`.
2. Dados inválidos retornem erros de validação apropriados.
3. Memórias existentes atualizem seus caminhos de fotos e datas de atualização, mantendo a data de criação (`creationDate`) original inalterada (Regra de Negócio de preservação de histórico).

---

### Tabela de Decisão — Fluxo de Atualização

Condição / Regra | R1 (Sucesso) | R2 (Dados Inválidos) | R3 (ID Inexistente)
--- | --- | --- | ---
**C1: O ID da memória existe no DB?** | Sim | Sim | Não
**C2: As datas enviadas são válidas?** | Sim | Não | Sim
**C3: As fotos estão preenchidas?** | Sim | Sim | Sim
**Resultado Esperado (HTTP)** | `200 OK` | `422 Unprocessable Entity` (ou `400`) | `404 Not Found`
**Resultado Esperado (Negócio)** | Preservar `creationDate` | Rejeitar atualização | Rejeitar atualização

---

### Casos de Teste Derivados (CT)

#### CT03 — Regra R1: Atualização de Memória Existente (Cenário de Sucesso Esperado)
- **Pré-condição**: A memória com `id = 1` existe no banco de dados com a `creationDate = 2026-01-01T10:00:00Z`.
- **Payload (Body)**:
```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```
- **Resultado esperado**: `200 OK` - Registro atualizado com sucesso. O campo `creationDate` retornado deve continuar sendo o original (`2026-01-01T10:00:00Z`).
- **Nota**: Este teste foi desenhado para verificar se a regra de preservação do `creationDate` é cumprida. Na execução real, identificou-se uma falha (bug), pois o sistema alterou a data de criação.

#### CT04 — Regra R2: Atualização com Dados Inválidos (Datas no Futuro)
- **Pré-condição**: A memória com `id = 1` existe no banco de dados.
- **Payload (Body)**:
```json
{
  "creationDate": "2027-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_01_updated_real_test.jpg",
  "localPhotoPath": "/data/local/memories/photo_01_updated_real_test.jpg",
  "lastUpdate": "2027-01-01T10:00:00Z"
}
```
- **Resultado esperado**: `422 Unprocessable Entity` - Retornar erro de validação informando que as datas de criação e última atualização não podem ser no futuro.

#### CT05 — Regra R3: Atualização de Memória Inexistente
- **Pré-condição**: O identificador `id = 999` não corresponde a nenhum registro de memória no banco de dados.
- **Payload (Body)**:
```json
{
  "creationDate": "2026-01-01T10:00:00Z",
  "objectPhotoPath": "s3://my-bucket/memories/photo_999_updated.jpg",
  "localPhotoPath": "/data/local/memories/photo_999_updated.jpg",
  "lastUpdate": "2026-02-01T12:00:00Z"
}
```
- **Resultado esperado**: `404 Not Found` - Mensagem amigável informando que a memória com ID 999 não foi encontrada.