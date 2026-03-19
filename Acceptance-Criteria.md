# Critérios de Aceitação

### 1. Funcionamento sem internet

* **Dado** que o dispositivo do usuário está em modo avião e/ou sem conexão Wi-Fi/4G,
* **Quando** ele navega pelas fotos salvas e/ou tenta registrar novas fotos,
* **Então** o aplicativo deve funcionar perfeitamente, sem apresentar erros de conexão.


### 2. Fluxo sequencial e intuitivo. 

* **Dado** que o usuário inicia um novo registro,
* **Quando** a interface da câmera é aberta com botões de captura expandidos e com uma instrução breve
* **Então** o aplicativo deve obrigar a captura da Foto do Objeto (Passo 1)
* **E** imediatamente após, solicitar a Foto do Local (Passo 2) de forma sequencial e intuitiva.


### 3. Confirmação de salvamento

* **Dado** que o usuário concluiu a captura da foto do local (Passo 2),
* **Quando** o aplicativo finaliza o salvamento do par de fotos,
* **Então** o sistema deve exibir um *Checkmark* verde gigante em tela cheia,
* **E** emitir um som curto e agradável de "sucesso",
* **E** exibir o texto em fonte grande: "Tudo pronto! Guardamos para você".

### 4. Exclusão de registro existente

* **Dado** que o usuário está na tela de visualização de um objeto já salvo,
* **Quando** ele toca no botão "Apagar",
* **Então** o aplicativo não deve excluir o item imediatamente,
* **E** deve exibir uma janela de confirmação com a pergunta: "Tem certeza que deseja apagar esta lembrança?",
* **E** a exclusão só deve ocorrer se o usuário tocar explicitamente em "Sim, apagar".

### 5. Controle do Limite de Armazenamento. 

* **Dado** que o aplicativo já atingiu o limite máximo de 100 pares de fotos salvos no dispositivo,
* **Quando** o usuário tenta iniciar um novo registro,
* **Então** o aplicativo deve bloquear a abertura da câmera,
* **E** exibir um alerta amigável sugerindo a exclusão de registros antigos para liberar espaço.


