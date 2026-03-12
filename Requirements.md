* Requirements

## 1. Requisitos Funcionais

**RF01** - Captura Pareada: O sistema deve obrigar o registro fotográfico em duas etapas sequenciais: primeiro acionando a câmera para a foto do objeto e, imediatamente após a confirmação, acionando a câmera para a foto do local. 

**RF02** - Armazenamento Local: O sistema deve salvar as duas fotografias no armazenamento interno do dispositivo e registrar data e hora em um banco de dados local.

**RF03** - Listagem Inicial: O sistema deve exibir, na tela principal, uma lista de todos os registros salvos, ordenados de forma cronológica, mostrando a foto do objeto em destaque.

**RF04** - Categorização Simplificada: O sistema deve permitir que o usuário atribua uma categoria visual, palavra ou audio ao salvar um registro, e deve permitir filtrar a lista principal pelos itens de categoria ou palavra.

RF05 - Feedback de Sucesso: O sistema deve exibir uma tela de confirmação em tela cheia e emitir um aviso sonoro/vibratório suave logo após a conclusão do salvamento do par de fotos.

**RF06** - Exclusão com Dupla Confirmação: O sistema deve permitir a exclusão de um registro, mas deve exigir que o usuário confirme a ação em uma segunda tela ou janela de diálogo antes de apagar os dados definitivamente.

**RF07** - Gestão de Limite de Espaço: O sistema deve monitorar a quantidade de registros. Ao atingir 100 pares de fotos, o sistema deve bloquear novos registros e exibir um alerta amigável sugerindo a exclusão de itens antigos.

## 2. Requisitos Não Funcionais

**RNF01** - Operação 100% Offline (Arquitetura): O sistema não deve realizar nenhuma requisição de rede para envio de fotos, dados pessoais ou backups em nuvem. Com toda a operação ocorrendo sem internet.

**RNF02** - Acessibilidade Visual (Interface): A interface gráfica deve possuir contraste mínimo de cores de 4.5:1, utilizar tipografia sem serifa com tamanho mínimo de 18pt e não deve conter textos sobrepostos a imagens complexas.

**RNF03** - Acessibilidade Motora (Interface): Todos os botões e áreas clicáveis do sistema devem ter um tamanho mínimo de 48x48dp. O sistema não deve exigir gestos complexos como "pinça" para dar zoom ou deslizar rapidamente.

**RNF04** - Simplicidade de Navegação (Usabilidade): O sistema não deve possuir menus ocultos, como menus "hambúrguer" ou abas de rolagem infinita. A navegação deve ser limitada a um máximo de 3 telas principais.

**RNF05** - Linguagem e Comunicação (Usabilidade): O sistema não deve apresentar palavras técnicas como: "Database", "Upload", "Sync". Mensagens de erro ou instrução devem ter no máximo 20 palavras.

**RNF06** - Desempenho de Carregamento (Performance): O sistema deve carregar a lista de registros na tela inicial e estar pronto para interação em menos de 2 segundos após a abertura do aplicativo.

**RNF07** - Qualidade Mínima de Captura (Validação): O sistema não deve aceitar fotos completamente escuras, devendo possuir uma validação básica de brilho que solicite ao usuário refazer a foto se necessário.