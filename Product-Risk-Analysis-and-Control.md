Elaborar uma análise FMEA identificando possíveis modos de falha de produto, desconsiderando aspectos de processo, gestão ou operação.

### Tabela FMEA: planilha com o detalhamento da análise (funções, modos de falha, efeitos, causas, Severidade, Ocorrência, Detecção, RPN e ações)
### Matriz FMEA: representação gráfica dos riscos (ex: Severidade × Ocorrência), construída a partir da tabela
Pelo menos 5 modos de falha por integrante do grupo. 

| **Função** | **Modo de Falha** | **Efeito** | **Causas** | **S** | **O** | **D** | **RPN** |
|---|---|---|---|---|---|---|---|
| Captura de muitas fotos em sequência| Falha no link entre as fotos ou câmera não abre para fotos posteriores | Usuário perde registro e tem que retomar manualmente | Permissão de câmera negada, erro de câmera | 8 | 4 | 3 | **96** |
| Armazenamento local | Fotos e Banco de Dados não salvam ou corrompem | Perda total de registros resultando em dados irrecuperáveis | Falha de permissão de armazenamento, erro de I/O, falta de espaço | 9 | 3 | 4 | **108** |
| Listagem inicial (cards) | Lista não carrega em até 2 segundos ou '_crasha_' | Usuário idoso desiste gerando assim uma frustração imediata | Query lenta no Room, dados vazios | 7 | 5 | 2 | 70 |
| Feedback de sucesso | Feedback ausente ou confuso | Usuário tira fotos repetidas e fica em dúvida sobre o salvamento | Toast/Som não disparado, Confusão se a foto foi tirada | 6 | 4 | 3 | 72 |
| Filtragem por categoria | Filtro falha ou categorias não aplicam | Busca lenta e/ou usuário não encontra item que procura| Lógica de filtro incorreta, erro no adapter | 7 | 3 | 4 | **84** |
| Inicialização do app | App crasha ou aparece apenas tela branca no launch | Usuário não consegue abrir o app | Erro de inicialização de dependências ou compatibilidade de versão Android | 9 | 3 | 2 | 54
Pré-visualização da foto | Preview não exibe ou trava a tela | Usuário tira foto sem confirmar gerando assim erros de captura | Erro no ImageView ou processamento de bitmap | 7 | 5 | 2 | 70
Visualização de detalhes do card | Detalhes do registro não abrem ou '_crasham_' | Usuário não acessa memória completa | Erro no Intent ou RecyclerView click handler | 8 | 3 | 3 | 72
Busca por palavra-chave/data | Busca retorna resultados errados ou vazios | Usuário não encontra registro desejado | Lógica de pesquisa incorreta | 7 | 4 | 3 | **84**