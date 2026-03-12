# Critérios de Aceitação

### 1. BR-01 [Premissa]: Funcionamento sem internet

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