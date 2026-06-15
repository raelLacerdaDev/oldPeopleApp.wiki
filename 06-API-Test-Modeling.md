# Modelagem de Testes - DELETE /memories/{id}

## Casos de Teste (Matriz)

Para garantir a qualidade e resiliência do endpoint, a matriz de testes abaixo cobre o "Caminho Feliz" (Happy Path) e os cenários de exceção mais comuns.

| ID | Cenário de Teste | Entrada (`id`) | Resultado Esperado | Status Code |
| :--- | :--- | :--- | :--- | :---: |
| **CT-01** | Deletar um registro existente com sucesso | `1` | Exclui a memória do sistema e não retorna corpo na resposta. | `204 No Content` |
| **CT-02** | Tentar deletar um registro que não existe | `9999` | Retorna erro padrão informando que o recurso não foi encontrado. | `404 Not Found` |
| **CT-03** | Erro de validação: Tipo de dado do ID inválido | `abc` | Retorna erro padrão informando requisição inválida. | `400 Bad Request` |

