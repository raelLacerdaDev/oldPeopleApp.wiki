# Resultados de Teste e Amostra de Resposta: DELETE /memories/{id}

## 1. Relatório de Execução dos Testes Automatizados

Com base na execução da suíte de testes configurada no Postman, os scripts de validação apresentaram **100% de aprovação** tanto para o cenário de sucesso quanto para o cenário de falha mapeado. Abaixo está o detalhamento dos testes executados.

### 1.1. Cenário de Sucesso (`204 No Content`)
Testes executados ao deletar um ID válido existente na base.

| Nome do Teste | Critério de Aceite Validado | Status da Execução |
| :--- | :--- | :---: |
| **Status code is 204 No Content** | A API deve retornar o status HTTP `204` indicando sucesso na exclusão. | ✅ **PASSED** |
| **Response time is less than 500ms** | O tempo de resposta da API deve ser inferior a 500 milissegundos. | ✅ **PASSED** |
| **Response body is empty** | O corpo da resposta não deve conter nenhum dado (deve ser totalmente vazio). | ✅ **PASSED** |

### 1.2. Cenário de Erro (`404 Not Found`)
Testes executados ao tentar deletar um ID inexistente (ex: `10000`).

| Nome do Teste | Critério de Aceite Validado | Status da Execução |
| :--- | :--- | :---: |
| **Status code is 404 Not Found** | A API deve retornar o status HTTP `404` informando que o recurso não existe. | ✅ **PASSED** |
| **Error response matches schema** | O corpo do erro deve conter as propriedades obrigatórias (`detail`, `instance`, `status`, `title`, `timestamp`). | ✅ **PASSED** |

---

## 2. Amostras Completas de Payload

Abaixo estão os registros reais de como a API se comporta ao receber as requisições, conforme validado nos testes.

### 2.1. Amostra de Sucesso (`204 No Content`)
Conforme a especificação do HTTP para este código de status, a requisição é processada com sucesso no servidor e nenhum dado é trafegado no corpo da resposta.

* **Response Body:** *(Totalmente Vazio / Empty)*

### 2.2. Amostra de Erro (`404 Not Found`)
Corpo da resposta retornado pela API informando que o ID solicitado para exclusão (`10000`) não foi localizado.

```json
{
  "detail": "Memory with ID 10000 not found",
  "instance": "/memories/10000",
  "status": 404,
  "title": "Resource Not Found",
  "timestamp": 1781531720450
}
````
<img width="1000" height="500" alt="teste_06" src="https://github.com/user-attachments/assets/1d668ea4-761f-4f7f-bae4-86cfbe6d59d3" />
