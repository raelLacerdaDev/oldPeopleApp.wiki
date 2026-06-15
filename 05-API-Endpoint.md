# Descrição do Endpoint - GET /memories/period

## Descrição
Este endpoint é responsável por consultar e retornar uma lista de memórias cadastradas no sistema, filtradas por um intervalo de tempo específico (data inicial e data final).

* **Método:** `GET`
* **Caminho (Path):** `/memories/period`
* **Headers:** `Accept: application/json`

## Parâmetros de Consulta (Query Parameters)

| Parâmetro | Tipo | Obrigatório | Regra de Negócio | Exemplo |
| :--- | :--- | :---: | :--- | :--- |
| `start` | DateTime (ISO 8601) | Sim | Define o início do período de busca. | `2026-01-01T00:00:00Z` |
| `end` | DateTime (ISO 8601) | Sim | Define o fim do período de busca. Deve ser maior ou igual a `start`. | `2026-12-31T23:59:59Z` |

---