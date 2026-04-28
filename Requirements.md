## 1. Requisitos Funcionais

**RF01 - Captura Pareada:** O sistema deve obrigar o registro fotográfico em duas etapas sequenciais: primeiro acionando a câmera para a foto do objeto e, imediatamente após a confirmação, acionando a câmera para a foto do local.
* **Justificativa:** Exigido pela **HU01** (necessidade do usuário de associar visualmente o objeto ao local sem digitar) e fundamentado na **RN-09** (restrição de fluxo que impede registros incompletos).

**RF02 - Armazenamento Local:** O sistema deve salvar as duas fotografias no armazenamento interno do dispositivo e registrar data e hora em um banco de dados local.
* **Justificativa:** Exigido pela **HU04** (necessidade de carregar as fotos instantaneamente sem internet) e fundamentado nas **RN-01** (premissa de operação offline) e **RN-13** (uso de estruturas locais eficientes).

**RF03 - Listagem Inicial:** O sistema deve exibir, na tela principal, uma lista de todos os registros salvos, ordenados de forma cronológica, mostrando a foto do objeto em destaque.
* **Justificativa:** Exigido pelas **HU04** e **HU06** (acesso rápido à lista de itens recentes pelo idoso e pelo cuidador) e fundamentado na **RN-14** (restrição de ordem cronológica reversa).

**RF04 - Categorização Simplificada:** O sistema deve permitir que o usuário atribua uma categoria visual, palavra ou áudio ao salvar um registro, e deve permitir filtrar a lista principal pelos itens de categoria ou palavra.
* **Justificativa:** Exigido pela **HU02** (necessidade de filtrar facilmente sem rolar listas longas) e fundamentado na **RN-10** (inclusão de metadados simples para organização).

**RF05 - Feedback de Sucesso:** O sistema deve exibir uma tela de confirmação em tela cheia e emitir um aviso sonoro/vibratório suave logo após a conclusão do salvamento do par de fotos.
* **Justificativa:** Exigido pela **HU03** (necessidade de tranquilizar o usuário sobre o salvamento) e fundamentado na **RN-05** (diretriz de feedback visual imediato por questões cognitivas).

**RF06 - Exclusão com Dupla Confirmação:** O sistema deve permitir a exclusão de um registro, mas deve exigir que o usuário confirme a ação em uma segunda tela ou janela de diálogo antes de apagar os dados definitivamente.
* **Justificativa:** Exigido pela **HU03** (medo da usuária de apertar o botão errado e apagar tudo) e fundamentado nas **RN-03** e **RN-15** (proteção de ações críticas irreversíveis).

**RF07 - Gestão de Limite de Espaço:** O sistema deve monitorar a quantidade de registros. Ao atingir 100 pares de fotos, o sistema deve bloquear novos registros e exibir um alerta amigável sugerindo a exclusão de itens antigos.
* **Justificativa:** Fundamentado na **RN-12** (restrição de hardware para evitar sobrecarga de memória) e alinhado indiretamente à **HU04** para garantir o desempenho e evitar travamentos no dispositivo do idoso.

---

## 2. Requisitos Não Funcionais

**RNF01 - Operação 100% Offline (Arquitetura):** O sistema não deve realizar nenhuma requisição de rede para envio de fotos, dados pessoais ou backups em nuvem, com toda a operação ocorrendo sem internet.
* **Justificativa:** Exigido pela **HU04** (necessidade de uso rápido e sem dependência de conexão) e fundamentado nas **RN-01** e **RN-16** (premissa de funcionamento offline e leis de privacidade/LGPD).

**RNF02 - Acessibilidade Visual (Interface):** A interface gráfica deve possuir contraste mínimo de cores de 4.5:1, utilizar tipografia sem serifa com tamanho mínimo de 18pt e não deve conter textos sobrepostos a imagens complexas.
* **Justificativa:** Exigido pela **HU05** (necessidade de uma interface legível para usuários com presbiopia) e fundamentado na **RN-05** (restrição baseada nas normas WCAG AA e eMAG).

**RNF03 - Acessibilidade Motora (Interface):** Todos os botões e áreas clicáveis do sistema devem ter um tamanho mínimo de 48x48dp. O sistema não deve exigir gestos complexos como "pinça" para dar zoom ou deslizar rapidamente.
* **Justificativa:** Exigido pela **HU01** (necessidade de botões de captura expandidos) e fundamentado na **RN-06** (tamanho mínimo de toque padrão Android/iOS).

**RNF04 - Simplicidade de Navegação (Usabilidade):** O sistema não deve possuir menus ocultos, como menus "hambúrguer" ou abas de rolagem infinita. A navegação deve ser limitada a um máximo de 3 telas principais.
* **Justificativa:** Exigido pela **HU05** (necessidade de interface minimalista para evitar desorientação) e fundamentado na **RN-06** (limite de complexidade cognitiva).

**RNF05 - Linguagem e Comunicação (Usabilidade):** O sistema não deve apresentar palavras técnicas como: "Database", "Upload", "Sync". Mensagens de erro ou instrução devem ter no máximo 20 palavras.
* **Justificativa:** Exigido pelas **HU03** e **HU05** (necessidade de clareza nas mensagens do sistema) e fundamentado na **RN-08** (restrição contra jargões técnicos para facilitar a compreensão).

**RNF06 - Desempenho de Carregamento (Performance):** O sistema deve carregar a lista de registros na tela inicial e estar pronto para interação em menos de 2 segundos após a abertura do aplicativo.
* **Justificativa:** Exigido pela **HU04** (urgência e ansiedade na busca pelo objeto) e fundamentado na **RN-13** (desempenho da estrutura de dados local).

**RNF07 - Qualidade Mínima de Captura (Validação):** O sistema não deve aceitar fotos completamente escuras, devendo possuir uma validação básica de brilho que solicite ao usuário refazer a foto se necessário.
* **Justificativa:** Exigido pela **HU01** (necessidade de ter uma foto clara para efetivamente lembrar do local) e fundamentado na **RN-11** (rejeitar fotos inúteis para o propósito do app).