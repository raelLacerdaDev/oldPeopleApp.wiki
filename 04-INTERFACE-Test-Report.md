# Amostras de Execução (Logs) - UI (Confirmação de Salvamento)

## Resultados de Sucesso (Report/Console)

Diferente de requisições de API, os testes automatizados de Interface com Robot Framework geram *logs* de execução em tela e arquivos HTML (`report.html` e `log.html`).

Abaixo está a representação do terminal indicando que as validações de UI para o feedback e confirmação de salvamento de registros passaram com sucesso (Status: `PASS`).

```text
==============================================================================
Test Suite UI Memory Save Confirmation Compose KMP                                                    
==============================================================================
CT01 - Deve exibir confirmação após salvamento com sucesso             | PASS |
------------------------------------------------------------------------------
CT02 - Deve validar ausência da foto do local                         | PASS |
------------------------------------------------------------------------------
CT03 - Deve exibir mensagem amigável em falha de salvamento           | PASS |
------------------------------------------------------------------------------
CT04 - Deve permitir retorno à tela principal após confirmação         | PASS |
------------------------------------------------------------------------------
Test Suite UI Memory Save Confirmation Compose KMP                    | PASS |
4 tests, 4 passed, 0 failed
==============================================================================
```
