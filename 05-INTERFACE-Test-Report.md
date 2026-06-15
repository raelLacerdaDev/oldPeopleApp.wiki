# Amostras de Execução (Logs)

## Resultados de Sucesso (Report/Console)

Diferente de requisições de API (que retornam um Payload JSON), os testes automatizados de Interface com Robot Framework geram *logs* de execução em tela e arquivos HTML (`report.html` e `log.html`). 

Abaixo está a representação padrão do terminal indicando que as validações de UI encontraram os elementos esperados no tempo correto (Status: `PASS`).

```text
==============================================================================
Test Suite UI Navigation Compose KMP                                                    
==============================================================================
CT_01: Iniciar o fluxo de criacao de memoria                          | PASS |
------------------------------------------------------------------------------
CT_02: Cancelar fluxo de criacao e retornar para home                 | PASS |
------------------------------------------------------------------------------
Test Suite UI Navigation Compose KMP                                  | PASS |
2 tests, 2 passed, 0 failed
==============================================================================