# Amostras de Execução (Logs) - UI (Listagem Inicial)

## Resultados de Sucesso (Report/Console)

Diferente de requisições de API, os testes automatizados de Interface com Robot Framework geram *logs* de execução em tela e arquivos HTML (`report.html` e `log.html`).

Abaixo está a representação do terminal indicando que as validações de UI para a listagem inicial de registros passaram com sucesso (Status: `PASS`).

```text
==============================================================================
Test Suite UI Memories List Compose KMP                                                    
==============================================================================
CT01 - Deve exibir os registros em ordem cronológica reversa          | PASS |
------------------------------------------------------------------------------
CT02 - Deve exibir apenas um item quando houver um único registro     | PASS |
------------------------------------------------------------------------------
CT03 - Deve informar quando não houver registros salvos                | PASS |
------------------------------------------------------------------------------
CT04 - Deve exibir a foto do objeto em destaque                       | PASS |
------------------------------------------------------------------------------
Test Suite UI Memories List Compose KMP                               | PASS |
4 tests, 4 passed, 0 failed
==============================================================================
```
