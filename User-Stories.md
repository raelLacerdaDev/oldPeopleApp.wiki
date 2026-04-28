# Personas 

## Antônio (74 anos, Aposentado)
* **Perfil:** Mora com a esposa, é independente para a maioria das tarefas diárias, mas tem apresentado lapsos de memória recente frequentes (esquece onde colocou os óculos, chaves de casa e a carteira).
* **Limitações Físicas/Cognitivas:** Presbiopia (vista cansada).
* **Relação com Tecnologia:** Usa o smartphone apenas para o básico (WhatsApp e ligações). Fica rapidamente frustrado com aplicativos que possuem menus complexos, textos pequenos ou que exigem muita digitação.
* **Objetivo:** Quer encontrar seus objetos rapidamente sem precisar da ajuda da esposa, preservando sua sensação de autonomia e reduzindo o estresse.

## Roberta (68 anos, Viúva)
* **Perfil:** Mora sozinha e tem uma rotina ativa. Toma diversos medicamentos em horários específicos. Frequentemente guarda as caixas de remédios ou receitas médicas em gavetas diferentes e esquece onde as colocou.
* **Limitações Físicas/Cognitivas:** A sobrecarga de lembrar onde estão os itens essenciais gera picos de ansiedade e medo da dependência.
* **Relação com Tecnologia:** Consegue usar aplicativos, mas tem medo de "apertar o botão errado e apagar tudo".
* **Objetivo:** Precisa de um sistema que funcione como uma extensão da sua memória, oferecendo confiança e clareza de que a informação está salva de forma segura.

## Mariana (42 anos, Professora - Familiar/Cuidadora)
* **Perfil:** Filha do Antônio. Mora próximo aos pais e os visita frequentemente. Ajuda a organizar a casa e a gerenciar idas a médicos.
* **Limitações Físicas/Cognitivas:** Nenhuma. Porém, tem pouco tempo livre e lida com o cansaço da própria rotina.
* **Relação com Tecnologia:** Usuária avançada, resolve a maioria dos seus problemas pelo celular.
* **Objetivo:** Quer que o pai mantenha sua autonomia sem se colocar em risco. Precisa de uma ferramenta que seja fácil não só para ele, mas que permita a ela ajudá-lo a encontrar algo rapidamente no celular dele quando ele estiver muito nervoso ou confuso para usar o app sozinho.

---

# Histórias de Usuário

**HU01 - Captura Pareada**
Como **Antônio**, eu quero tirar uma foto do objeto que estou guardando e também do lugar onde eu o deixei, para que com as duas imagens ligadas eu possa lembrar visualmente onde guardei sem precisar digitar nada.
* **Critérios de Aceite:**
  * O fluxo deve ser sequencial e intuitivo (Passo 1: Foto do objeto; Passo 2: Foto do Local).
  * O aplicativo deve abrir a câmera na interface, contendo botões de captura expandidos.

**HU02 - Categorização Visual**
Como **Roberta**, eu quero ver uma lista de categorias visuais (ex: Chaves, Remédios, Documentos) ao salvar ou buscar, para que eu encontre a foto do local sem ter que rolar por dezenas de fotos antigas.
* **Critérios de Aceite:**
  * Ao salvar, o app deve oferecer 3 ou 4 botões grandes de categorias (ícones de Chave, Remédio, Óculos, etc).
  * Na tela inicial, deve haver um filtro rápido por essas categorias.
  * A foto do Objeto deve ser o destaque principal na lista para identificação imediata.

**HU03 - Feedback de Sucesso**
Como **Roberta**, eu quero receber um feedback visual claro de que a foto foi guardada, para que eu tenha tranquilidade e não fique com medo de ter perdido os dados ou precise tirar a foto várias vezes.
* **Critérios de Aceite:**
  * Após a segunda foto (local), exibir um Checkmark verde grande em tela cheia.
  * Emitir um som curto e agradável de "sucesso" e/ou vibração.
  * Exibir o texto: "Tudo pronto! Guardamos para você".

**HU04 - Acesso Rápido Offline**
Como **Antônio**, eu quero abrir o aplicativo e ver imediatamente uma lista simples das minhas fotos, mesmo sem internet, para que eu não perca meu tempo e minha paciência esperando as imagens carregarem.
* **Critérios de Aceite:**
  * Os pares de fotos devem ser salvos no armazenamento local do dispositivo.
  * A tela inicial deve carregar em menos de 2 segundos, listando os registros do mais recente para o mais antigo em grandes "cards".

**HU05 - Interface Minimalista**
Como **Antônio**, eu quero ter uma tela inicial com apenas as funções essenciais, para que eu não me perca em menus complicados ou cometa erros.
* **Critérios de Aceite:**
  * A interface principal não deve possuir menus "hambúrguer" ou abas ocultas.
  * Todas as ações primárias devem estar visíveis e explícitas por grandes ícones com texto de apoio.

**HU06 - Auxílio do Cuidador**
Como **Mariana (Cuidadora)**, eu quero pegar o celular do meu pai e conseguir navegar pela lista e pelos filtros do aplicativo instantaneamente, para que eu possa ajudá-lo a encontrar um remédio ou chave perdida quando ele estiver em crise de ansiedade.
* **Critérios de Aceite:**
  * O sistema não deve exigir senhas extras ou bloqueios complexos para acessar a listagem inicial, permitindo que a filha acesse rapidamente ao desbloquear o celular do pai.
  * O padrão de navegação e as categorias devem ser universais e legíveis o suficiente para que um terceiro sem treinamento prévio entenda o que cada card significa.