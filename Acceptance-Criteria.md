# Critérios de Aceitação

### 1. Captura Pareada [Ref: RF01]
* **Dado** que o usuário inicia um novo registro,
* **Quando** a interface da câmera é aberta com botões de captura expandidos,
* **Então** o aplicativo deve obrigar a captura da Foto do Objeto (Passo 1),
* **E** imediatamente após, solicitar a Foto do Local (Passo 2) de forma sequencial e intuitiva.

### 2. Armazenamento Local [Ref: RF02]
* **Dado** que o usuário finaliza o fluxo de captura de imagens,
* **Quando** o sistema confirma o salvamento,
* **Então** os arquivos das fotos e os metadados (como data e hora) devem ser gravados exclusivamente no banco de dados interno do dispositivo.

### 3. Listagem Inicial [Ref: RF03]
* **Dado** que o usuário abre o aplicativo e possui registros armazenados,
* **Quando** a tela inicial é carregada,
* **Então** deve exibir a lista de registros com a foto do objeto em destaque,
* **E** a ordem dos itens deve ser obrigatoriamente do mais recente para o mais antigo.

### 4. Categorização Simplificada [Ref: RF04]
* **Dado** que o usuário está na tela inicial com registros de diferentes tipos salvos,
* **Quando** ele toca no filtro de uma categoria específica (ex: "Remédios"),
* **Então** a lista deve ser atualizada imediatamente exibindo apenas os pares de fotos marcados com aquela categoria.

### 5. Feedback de Sucesso [Ref: RF05]
* **Dado** que o usuário concluiu a captura da foto do local (Passo 2),
* **Quando** o aplicativo finaliza o salvamento do par de fotos,
* **Então** o sistema deve exibir um *Checkmark* verde gigante em tela cheia,
* **E** emitir um som curto de "sucesso", exibindo o texto: "Tudo pronto! Guardamos para você".

### 6. Exclusão com Dupla Confirmação [Ref: RF06]
* **Dado** que o usuário está na tela de visualização de um objeto já salvo,
* **Quando** ele toca no botão "Apagar",
* **Então** o aplicativo não deve excluir o item imediatamente,
* **E** deve exibir uma janela de confirmação, realizando a exclusão apenas se o usuário tocar explicitamente em "Sim, apagar".

### 7. Gestão de Limite de Espaço [Ref: RF07]
* **Dado** que o aplicativo já atingiu o limite máximo de 100 pares de fotos salvos,
* **Quando** o usuário tenta iniciar um novo registro,
* **Então** o aplicativo deve bloquear a abertura da câmera,
* **E** exibir um alerta amigável sugerindo a exclusão de registros antigos para liberar espaço.

### 8. Operação 100% Offline (Arquitetura) [Ref: RNF01]
* **Dado** que o dispositivo do usuário está em modo avião e/ou sem conexão Wi-Fi/4G,
* **Quando** ele navega pelas fotos salvas e/ou tenta registrar novas fotos,
* **Então** o aplicativo deve funcionar perfeitamente, sem apresentar erros de rede ou conexão.

### 9. Acessibilidade Visual (Interface) [Ref: RNF02]
* **Dado** que o usuário navega por qualquer tela do aplicativo,
* **Quando** ele lê as instruções, botões ou textos da interface,
* **Então** todos os textos devem possuir tamanho mínimo de 18pt (fonte sem serifa) e contraste mínimo de 4.5:1 com o fundo.

### 10. Acessibilidade Motora (Interface) [Ref: RNF03]
* **Dado** que o usuário interage com a interface do aplicativo,
* **Quando** ele precisa tocar em um botão ou interagir com uma imagem,
* **Então** a área clicável deve ter no mínimo 48x48dp,
* **E** a ação não deve exigir gestos de "pinça" ou arrastos rápidos.

### 11. Simplicidade de Navegação (Usabilidade) [Ref: RNF04]
* **Dado** que o usuário utiliza o aplicativo para buscar ou salvar fotos,
* **Quando** ele explora a interface,
* **Então** todas as funções devem ser alcançáveis navegando por, no máximo, 3 telas principais, sem a presença de menus hambúrguer.

### 12. Linguagem e Comunicação (Usabilidade) [Ref: RNF05]
* **Dado** que o aplicativo precisa comunicar um erro ou fornecer uma instrução,
* **Quando** o sistema exibe o alerta na tela,
* **Então** a mensagem deve conter no máximo 20 palavras e ser totalmente isenta de jargões técnicos de TI.

### 13. Desempenho de Carregamento (Performance) [Ref: RNF06]
* **Dado** que o usuário abre o aplicativo,
* **Quando** a tela inicial inicia o seu carregamento,
* **Então** a lista de registros e os botões devem estar visíveis e prontos para interação em menos de 2 segundos.

### 14. Qualidade Mínima de Captura (Validação) [Ref: RNF07]
* **Dado** que o usuário está no fluxo de registrar um objeto ou local,
* **Quando** ele tenta capturar uma foto com a câmera tampada ou em um ambiente sem luz,
* **Então** o sistema deve rejeitar a foto imediatamente, solicitando que a captura seja refeita em um local iluminado.


