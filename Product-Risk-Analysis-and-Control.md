
## Tabela FMEA

A análise FMEA foi elaborada com o objetivo de identificar, avaliar e priorizar os possíveis modos de falha do produto, considerando exclusivamente aspectos técnicos do aplicativo.

Para cada modo de falha, foram definidos:

- **Função:** parte do sistema onde a falha ocorre  
- **Modo de falha:** descrição do problema  
- **Efeito:** impacto para o usuário  
- **Causa:** origem provável da falha  
- **Severidade (S):** impacto do efeito (1–10)  
- **Ocorrência (O):** frequência estimada (1–10)  
- **Detecção (D):** capacidade de identificar a falha antes do usuário (1–10)  
- **RPN (Risk Priority Number):** S × O × D  
- **Ação:** estratégia de mitigação baseada em testes  

| **Função** | **Modo de Falha** | **Efeito** | **Causas** | **S** | **O** | **D** | **RPN** | **Ação** |
|---|---|---|---|---|---|---|---|---|
| Captura de fotos | Falha no link entre fotos | Registro incompleto | Exceção na API CameraX, falha no fluxo de estado | 8 | 4 | 3 | **96** | Validar fluxo + testes de integração |
| Armazenamento local | Dados não salvam/corrompem | Perda total de registros | Falha de I/O, falta de espaço, erro SQLite | 9 | 3 | 4 | **108** | Implementar validação + retry + testes de persistência |
| Listagem inicial | Lista não carrega ou crasha | Frustração do usuário | Query lenta no Room, null pointer | 7 | 5 | 2 | 70 | Otimizar queries + tratamento de erro |
| Feedback de sucesso | Feedback ausente | Usuário repete ação | Evento UI não disparado | 6 | 4 | 3 | 72 | Garantir trigger + testes de UI |
| Filtragem | Filtro incorreto | Usuário não encontra item | Lógica incorreta no adapter | 7 | 3 | 4 | **84** | Testes unitários no filtro |
| Inicialização | Tela branca/crash | App inutilizável | Falha de dependência, erro lifecycle | 9 | 3 | 2 | 54 | Testes de inicialização + fallback |
| Preview de foto | Preview não exibe | Erro de captura | Bitmap overload, erro ImageView | 7 | 5 | 2 | 70 | Otimizar render + fallback imagem |
| Detalhes do card | Tela não abre | Usuário perde acesso | Erro Intent ou ID inválido | 8 | 3 | 3 | 72 | Validação de dados + testes navegação |
| Busca | Resultados errados | Informação incorreta | Query mal estruturada | 7 | 4 | 3 | **84** | Testes de busca + validação |
| Exclusão | Registro não deletado | Dados inconsistentes | Falha SQLite/delete | 8 | 3 | 3 | 72 | Testes de exclusão |
| Exclusão parcial | Remove DB mas não imagem | Lixo no sistema | Falta de sincronização | 7 | 4 | 4 | **112** | Sincronizar delete + testes |
| Limite de armazenamento | Não bloqueia em 100 | Overflow de dados | Validação ausente | 7 | 3 | 4 | **84** | Teste de limite |
| Duplicação | Registro duplicado | Confusão do usuário | Falta de verificação | 6 | 4 | 4 | 96 | Validação de duplicidade |
| Performance | Lentidão geral | Má experiência | Falta de otimização | 7 | 5 | 3 | **105** | Profiling + otimização |
| Memória | Memory leak | Crash do app | Bitmap não liberado | 9 | 3 | 4 | **108** | Monitoramento + GC otimizado |
| Rotação de tela | Perda de estado | Usuário perde dados | Falha no onSaveInstance | 7 | 4 | 3 | **84** | Persistência de estado |
| Permissões | Permissão negada | Funcionalidade bloqueada | Falha runtime permission | 8 | 4 | 2 | 64 | Solicitação + fallback |
| Navegação | Fluxo confuso | Usuário se perde | UX mal definida | 6 | 5 | 3 | 90 | Testes de usabilidade |
| Botões pequenos | Difícil interação | Erros de toque | Não segue guideline | 7 | 4 | 3 | **84** | Ajustar layout |
| Contraste baixo | Dificuldade visual | Acessibilidade ruim | Falha WCAG | 7 | 4 | 3 | **84** | Ajustar cores |
| Tempo de resposta | Ação demora | Usuário acha que falhou | Thread bloqueada | 7 | 5 | 3 | **105** | Async processing |
| Salvamento parcial | Só uma foto salva | Registro inválido | Falha fluxo | 8 | 3 | 4 | **96** | Validação obrigatória |
| Dados inconsistentes | DB e imagens divergentes | Erros na visualização | Falta de integridade | 8 | 3 | 4 | **96** | Testes de consistência |
| Crash pós-captura | App fecha após foto | Perda de fluxo | Erro processamento imagem | 9 | 3 | 3 | **81** | Testes de estabilidade |
| Inicialização lenta | App demora abrir | Frustração | Carregamento pesado | 6 | 5 | 3 | 90 | Lazy loading |

## Matriz FMEA

A matriz FMEA foi construída a partir dos valores de Severidade (S), Ocorrência (O) e RPN obtidos na tabela, com o objetivo de visualizar a distribuição e criticidade dos modos de falha identificados.

O gráfico utiliza:

- **Eixo X:** Ocorrência (frequência da falha)  
- **Eixo Y:** RPN (Risk Priority Number)  
- **Cores:** classificação do nível de risco  

Classificação adotada:

- Verde **Baixo risco:** RPN < 70  
- Amarelo **Médio risco:** 70 ≤ RPN ≤ 100  
- Vermelho **Alto risco:** RPN > 100  


<img width="638" height="371" alt="Distribuição dos Modos de Falha por Ocorrência e RPN" src="https://github.com/user-attachments/assets/a3566dab-6101-4563-ba64-a1a01ba3726c" />
