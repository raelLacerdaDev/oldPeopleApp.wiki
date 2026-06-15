# Descrição do Endpoint - DELETE /memories/{id}

## Descrição
Este endpoint é responsável por excluir permanentemente um registro de memória específico do sistema, identificado pelo seu identificador único (`id`).

* **Método:** `DELETE`
* **Caminho (Path):** `/memories/{id}`

## Parâmetros de Rota (Path Variables)

| Parâmetro | Tipo | Obrigatório | Regra de Negócio | Exemplo |
| :--- | :--- | :---: | :--- | :--- |
| `id` | Integer | Sim | O identificador único da memória que será deletada. | `1` |

