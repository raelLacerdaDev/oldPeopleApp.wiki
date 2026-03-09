# Business Rules

Regras de Negócio do projeto **oldPeopleApp** – Aplicativo para registro visual de localização de objetos cotidianos, **voltado** a idosos com declínio de memória recente.

As regras estão classificadas em **Premissas** (hipóteses/fatos fundamentais que guiam o design) e **Restrições** (limites obrigatórios, baseados em leis, normas de acessibilidade ou usabilidade).

## 1. Regras Gerais do Aplicativo

- **BR-01 [Premissa]**: O aplicativo é exclusivo para uso móvel (smartphones ou tablets), operando inteiramente **offline** após a instalação, sem dependência de internet para funcionalidades principais, assumindo que usuários idosos podem ter acesso limitado ou instável à rede.

- **BR-02 [Premissa]**: O público-alvo principal é indivíduos idosos (**acima de 60 anos**, conforme Estatuto do Idoso – Lei nº 10.741/2003) com declínio **leve a moderado** de memória recente, priorizando a promoção de autonomia no ambiente doméstico diário; o app assume uso estritamente pessoal e offline, excluindo quaisquer funcionalidades sociais, de compartilhamento externo ou integração com redes, para minimizar dependências e riscos de privacidade, com possibilidade de assistência inicial por familiares ou cuidadores durante a configuração.

- **BR-03 [Restrição]**: Todas as operações críticas (ex.: exclusão de registros, remoção de fotos) devem ser reversíveis ou protegidas por confirmações simples e claras (duas etapas se necessário), para evitar erros acidentais e frustração, restringindo ações irreversíveis sem consentimento explícito do usuário.

- **BR-04 [Restrição]**: O app deve restringir o registro a objetos cotidianos do ambiente doméstico (ex.: chaves, remédios, receitas, óculos), exibindo alertas ou orientações amigáveis em caso de tentativa de registro irrelevante (ex.: fotos de pessoas ou exteriores), para manter o foco no problema de esquecimento doméstico e evitar sobrecarga cognitiva.

## 2. Regras de Interface e Acessibilidade

- **BR-05 [Restrição]**: A interface deve seguir diretrizes de acessibilidade cognitiva e motora: tipografia mínima de **18pt** (fonte sans-serif legível como Arial ou similar), contraste de cores mínimo de **4.5:1** (nível WCAG AA), e feedback visual imediato (ex.: animações suaves, vibração), restringindo designs que violem normas de acessibilidade (incluindo eMAG e WCAG para inclusão digital no Brasil).

- **BR-06 [Restrição]**: A navegação deve ser simplificada a no máximo **3 telas principais**, com botões de toque expandidos (mínimo **48x48dp** conforme guidelines Android/iOS) e ícones intuitivos, limitando complexidade para alinhar com expectativas de simplicidade para idosos.

- **BR-07 [Premissa]**: O app assume a detecção automática de configurações de acessibilidade do dispositivo (ex.: modo alto contraste, texto grande), permitindo ajustes manuais limitados para não sobrecarregar o usuário.

- **BR-08 [Restrição]**: Mensagens de erro ou instruções devem ser curtas (máximo 20 palavras), em linguagem simples e clara, acompanhadas de ícones visuais; restringe o uso de jargões técnicos para garantir compreensão cultural e cognitiva.

## 3. Regras de Captura e Registro de Imagens

- **BR-09 [Restrição]**: O registro de um objeto deve ser sempre pareado: obrigatoriamente uma foto do objeto seguida de uma foto do local; o fluxo não pode prosseguir sem ambas as fotos, restringindo registros incompletos.

- **BR-10 [Premissa]**: Cada par de fotos assume a inclusão de metadados automáticos (data/hora da captura, descrição opcional curta – máx. 50 caracteres, categoria pré-definida), baseando-se na necessidade de organização simples para idosos.

- **BR-11 [Restrição]**: A captura deve usar a câmera nativa do dispositivo, com pré-visualização em tela cheia e botão de "refazer" imediato; rejeita fotos borradas ou escuras via validação básica (ex.: detecção de brilho mínimo), limitando qualidade mínima aceitável.

- **BR-12 [Restrição]**: Limite de registros por usuário: máximo de **100 pares ativos** para evitar sobrecarga de memória no dispositivo; ao atingir o limite, exibir alerta e sugerir exclusão de registros antigos, restringindo excesso de dados.

## 4. Regras de Armazenamento e Recuperação

- **BR-13 [Premissa]**: Todos os dados (pares de fotos e metadados) assumem armazenamento local no dispositivo usando estruturas eficientes (ex.: SQLite ou arquivos indexados), garantindo acesso rápido (menos de 2 segundos para listar registros), baseado na premissa de operação offline.

- **BR-14 [Restrição]**: A lista de registros deve ser exibida em ordem cronológica reversa (mais recente primeiro), com filtros simples por categoria ou data; busca por texto deve ser case-insensitive e tolerante a erros comuns, restringindo complexidade de buscas.

- **BR-15 [Restrição]**: A exclusão de um registro deve remover permanentemente fotos e metadados, com confirmação dupla; o app deve alertar sobre perda de dados em caso de desinstalação, alinhando com leis de proteção de dados (ex.: LGPD no Brasil).

- **BR-16 [Restrição]**: Nenhum dado pode ser enviado para servidores externos; o app deve informar na primeira execução que todos os dados permanecem no dispositivo, restringindo violações de privacidade (lei).

## 5. Regras de Validação e Usabilidade

- **BR-17 [Premissa]**: Testes de usabilidade assumem envolvimento de pelo menos **5 usuários idosos (>60 anos)**, medindo métricas como tempo para registrar um objeto (máximo 1 minuto) e taxa de erros, baseando-se na premissa de iteração para melhoria contínua.

- **BR-18 [Restrição]**: O app deve registrar logs internos de uso (ex.: frequência de capturas) apenas para análise durante testes, sem coleta de dados pessoais; logs devem ser apagáveis pelo usuário, restringindo retenção desnecessária.

- **BR-19 [Restrição]**: Atualizações futuras devem manter compatibilidade retroativa, garantindo que registros antigos permaneçam acessíveis; novas features só podem ser adicionadas se não complicarem a interface existente, limitando mudanças disruptivas.

- **BR-20 [Premissa]**: Métricas de sucesso assumem redução de pelo menos **50%** no tempo de busca por objetos (medido via testes práticos e questionários pós-uso), como premissa de eficácia para promoção de autonomia.

Essas regras são derivadas do escopo do projeto e diretrizes de acessibilidade (WCAG 2.2, eMAG), priorizando simplicidade, privacidade e usabilidade para o público idoso.