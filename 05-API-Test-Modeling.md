# Modelagem de Testes - GET /memories/period

## Casos de Teste (Matriz)

Para garantir a qualidade do endpoint, a matriz de testes abaixo cobre o "Caminho Feliz" (Happy Path) e os cenários de exceção baseados no retorno padrão da API.

| ID | Cenário de Teste | Entradas (`start` / `end`) | Resultado Esperado | Status Code |
| :--- | :--- | :--- | :--- | :---: |
| **CT-01** | Busca com período válido contendo registros | `2026-01-01...` / `2026-12-31...` | Retorna lista populada de memórias. | `200 OK` |
| **CT-02** | Busca com período válido sem registros | Data futura sem dados / Data futura | Retorna uma lista vazia `[]`. | `200 OK` |
| **CT-03** | Erro de validação: Parâmetro `start` ausente | *(vazio)* / `2026-12-31...` | Retorna JSON padrão de erro informando `Bad Request`. | `400 Bad Request` |
| **CT-04** | Erro de validação: Parâmetro `end` ausente | `2026-01-01...` / *(vazio)* | Retorna JSON padrão de erro informando `Bad Request`. | `400 Bad Request` |
| **CT-05** | Erro de validação: Nenhum parâmetro enviado | *(vazio)* / *(vazio)* | Retorna JSON padrão de erro informando `Bad Request`. | `400 Bad Request` |

---