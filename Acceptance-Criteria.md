# Requisitos e Critérios de Aceitação

## 1. Requisitos Funcionais

### RF01 - Captura Pareada
* **Descrição:** O sistema deve obrigar o registro fotográfico em duas etapas sequenciais: primeiro acionando a câmera para a foto do objeto e, imediatamente após a confirmação, acionando a câmera para a foto do local.
* **Justificativa:** Exigido pela **HU01** (necessidade do usuário de associar visualmente o objeto ao local sem digitar) e fundamentado na **RN-09** (restrição de fluxo que impede registros incompletos).
* **Critérios de Aceitação:**
  * **Dado** que o usuário inicia um novo registro,
  * **Quando** a interface da câmera é aberta com botões de captura expandidos,
  * **Então** o aplicativo deve obrigar a captura da Foto do Objeto (Passo 1),
  * **E** imediatamente após, solicitar a Foto do Local (Passo 2) de forma sequencial e intuitiva.

### RF02 - Armazenamento Local
* **Descrição:** O sistema deve salvar as duas fotografias no armazenamento interno do dispositivo e registrar data e hora em um banco de dados local.
* **Justificativa:** Exigido pela **HU04** (necessidade de carregar as fotos instantaneamente sem internet) e fundamentado nas **RN-01** (premissa de operação offline) e **RN-13** (uso de estruturas locais eficientes).
* **Critérios de Aceitação:**
  * **Dado** que o usuário finaliza o fluxo de captura de imagens,
  * **Quando** o sistema confirma o salvamento,
  * **Então** os arquivos das fotos e os metadados (como data e hora) devem ser gravados exclusivamente no banco de dados interno do dispositivo.

### RF03 - Listagem Inicial
* **Descrição:** O sistema deve exibir, na tela principal, uma lista de todos os registros salvos, ordenados de forma cronológica, mostrando a foto do objeto em destaque.
* **Justificativa:** Exigido pelas **HU04** e **HU06** (acesso rápido à lista de itens recentes pelo idoso e pelo cuidador) e fundamentado na **RN-14** (restrição de ordem cronológica reversa).
* **Critérios de Aceitação:**
  * **Dado** que o usuário abre o aplicativo e possui registros armazenados,
  * **Quando** a tela inicial é carregada,
  * **Então** deve exibir a lista de registros com a foto do objeto em destaque,
  * **E** a ordem dos itens deve ser obrigatoriamente do mais recente para o mais antigo.

### RF04 - Categorização Simplificada
* **Descrição:** O sistema deve permitir que o usuário atribua uma categoria visual, palavra ou áudio ao salvar um registro, e deve permitir filtrar a lista principal pelos itens de categoria ou palavra.
* **Justificativa:** Exigido pela **HU02** (necessidade de filtrar facilmente sem rolar listas longas) e fundamentado na **RN-10** (inclusão de metadados simples para organização).
* **Critérios de Aceitação:**
  * **Dado** que o usuário está na tela inicial com registros de diferentes tipos salvos,
  * **Quando** ele toca no filtro de uma categoria específica (ex: "Remédios"),
  * **Então** a lista deve ser atualizada imediatamente exibindo apenas os pares de fotos marcados com aquela categoria.

### RF05 - Feedback de Sucesso
* **Descrição:** O sistema deve exibir uma tela de confirmação em tela cheia e emitir um aviso sonoro/vibratório suave logo após a conclusão do salvamento do par de fotos.
* **Justificativa:** Exigido pela **HU03** (necessidade de tranquilizar o usuário sobre o salvamento) e fundamentado na **RN-05** (diretriz de feedback visual imediato por questões cognitivas).
* **Critérios de Aceitação:**
  * **Dado** que o usuário concluiu a captura da foto do local (Passo 2),
  * **Quando** o aplicativo finaliza o salvamento do par de fotos,
  * **Então** o sistema deve exibir um *Checkmark* verde gigante em tela cheia,
  * **E** emitir um som curto de "sucesso", exibindo o texto: "Tudo pronto! Guardamos para você".

### RF06 - Exclusão com Dupla Confirmação
* **Descrição:** O sistema deve permitir a exclusão de um registro, mas deve exigir que o usuário confirme a ação em uma segunda tela ou janela de diálogo antes de apagar os dados definitivamente.
* **Justificativa:** Exigido pela **HU03** (medo da usuária de apertar o botão errado e apagar tudo) e fundamentado nas **RN-03** e **RN-15** (proteção de ações críticas irreversíveis).
* **Critérios de Aceitação:**
  * **Dado** que o usuário está na tela de visualização de um objeto já salvo,
  * **Quando** ele toca no botão "Apagar",
  * **Então** o aplicativo não deve excluir o item imediatamente,
  * **E** deve exibir uma janela de confirmação, realizando a exclusão apenas se o usuário tocar explicitamente em "Sim, apagar".

### RF07 - Gestão de Limite de Espaço
* **Descrição:** O sistema deve monitorar a quantidade de registros. Ao atingir 100 pares de fotos, o sistema deve bloquear novos registros e exibir um alerta amigável sugerindo a exclusão de itens antigos.
* **Justificativa:** Fundamentado na **RN-12** (restrição de hardware para evitar sobrecarga de memória) e alinhado indiretamente à **HU04** para garantir o desempenho e evitar travamentos no dispositivo do idoso.
* **Critérios de Aceitação:**
  * **Dado** que o aplicativo já atingiu o limite máximo de 100 pares de fotos salvos,
  * **Quando** o usuário tenta iniciar um novo registro,
  * **Então** o aplicativo deve bloquear a abertura da câmera,
  * **E** exibir um alerta amigável sugerindo a exclusão de registros antigos para liberar espaço.

---

## 2. Requisitos Não Funcionais

### RNF01 - Operação 100% Offline (Arquitetura)
* **Descrição:** O sistema não deve realizar nenhuma requisição de rede para envio de fotos, dados pessoais ou backups em nuvem, com toda a operação ocorrendo sem internet.
* **Justificativa:** Exigido pela **HU04** (necessidade de uso rápido e sem dependência de conexão) e fundamentado nas **RN-01** e **RN-16** (premissa de funcionamento offline e leis de privacidade/LGPD).
* **Critérios de Aceitação:**
  * **Dado** que o dispositivo do usuário está em modo avião e/ou sem conexão Wi-Fi/4G,
  * **Quando** ele navega pelas fotos salvas e/ou tenta registrar novas fotos,
  * **Então** o aplicativo deve funcionar perfeitamente, sem apresentar erros de rede ou conexão.

### RNF02 - Acessibilidade Visual (Interface)
* **Descrição:** A interface gráfica deve possuir contraste mínimo de cores de 4.5:1, utilizar tipografia sem serifa com tamanho mínimo de 18pt e não deve conter textos sobrepostos a imagens complexas.
* **Justificativa:** Exigido pela **HU05** (necessidade de uma interface legível para usuários com presbiopia) e fundamentado na **RN-05** (restrição baseada nas normas WCAG AA e eMAG).
* **Critérios de Aceitação:**
  * **Dado** que o usuário navega por qualquer tela do aplicativo,
  * **Quando** ele lê as instruções, botões ou textos da interface,
  * **Então** todos os textos devem possuir tamanho mínimo de 18pt (fonte sem serifa) e contraste mínimo de 4.5:1 com o fundo.

### RNF03 - Acessibilidade Motora (Interface)
* **Descrição:** Todos os botões e áreas clicáveis do sistema devem ter um tamanho mínimo de 48x48dp. O sistema não deve exigir gestos complexos como "pinça" para dar zoom ou deslizar rapidamente.
* **Justificativa:** Exigido pela **HU01** (necessidade de botões de captura expandidos) e fundamentado na **RN-06** (tamanho mínimo de toque padrão Android/iOS).
* **Critérios de Aceitação:**
  * **Dado** que o usuário interage com a interface do aplicativo,
  * **Quando** ele precisa tocar em um botão ou interagir com uma imagem,
  * **Então** a área clicável deve ter no mínimo 48x48dp,
  * **E** a ação não deve exigir gestos de "pinça" ou arrastos rápidos.

### RNF04 - Simplicidade de Navegação (Usabilidade)
* **Descrição:** O sistema não deve possuir menus ocultos, como menus "hambúrguer" ou abas de rolagem infinita. A navegação deve ser limitada a um máximo de 3 telas principais.
* **Justificativa:** Exigido pela **HU05** (necessidade de interface minimalista para evitar desorientação) e fundamentado na **RN-06** (limite de complexidade cognitiva).
* **Critérios de Aceitação:**
  * **Dado** que o usuário utiliza o aplicativo para buscar ou salvar fotos,
  * **Quando** ele explora a interface,
  * **Então** todas as funções devem ser alcançáveis navegando por, no máximo, 3 telas principais, sem a presença de menus hambúrguer.

### RNF05 - Linguagem e Comunicação (Usabilidade)
* **Descrição:** O sistema não deve apresentar palavras técnicas como: "Database", "Upload", "Sync". Mensagens de erro ou instrução devem ter no máximo 20 palavras.
* **Justificativa:** Exigido pelas **HU03** e **HU05** (necessidade de clareza nas mensagens do sistema) e fundamentado na **RN-08** (restrição contra jargões técnicos para facilitar a compreensão).
* **Critérios de Aceitação:**
  * **Dado** que o aplicativo precisa comunicar um erro ou fornecer uma instrução,
  * **Quando** o sistema exibe o alerta na tela,
  * **Então** a mensagem deve conter no máximo 20 palavras e ser totalmente isenta de jargões técnicos de TI.

### RNF06 - Desempenho de Carregamento (Performance)
* **Descrição:** O sistema deve carregar a lista de registros na tela inicial e estar pronto para interação em menos de 2 segundos após a abertura do aplicativo.
* **Justificativa:** Exigido pela **HU04** (urgência e ansiedade na busca pelo objeto) e fundamentado na **RN-13** (desempenho da estrutura de dados local).
* **Critérios de Aceitação:**
  * **Dado** que o usuário abre o aplicativo,
  * **Quando** a tela inicial inicia o seu carregamento,
  * **Então** a lista de registros e os botões devem estar visíveis e prontos para interação em menos de 2 segundos.

### RNF07 - Qualidade Mínima de Captura (Validação)
* **Descrição:** O sistema não deve aceitar fotos completamente escuras, devendo possuir uma validação básica de brilho que solicite ao usuário refazer a foto se necessário.
* **Justificativa:** Exigido pela **HU01** (necessidade de ter uma foto clara para efetivamente lembrar do local) e fundamentado na **RN-11** (rejeitar fotos inúteis para o propósito do app).
* **Critérios de Aceitação:**
  * **Dado** que o usuário está no fluxo de registrar um objeto ou local,
  * **Quando** ele tenta capturar uma foto com a câmera tampada ou em um ambiente sem luz,
  * **Então** o sistema deve rejeitar a foto imediatamente, solicitando que a captura seja refeita em um local iluminado.


