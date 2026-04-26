# Test case modeling

> **Seção:** Qualidade e Testes | OldPeopleApp  
> Casos de teste de aceite e controle de falha modelados com técnicas de caixa preta: partição de equivalência (EP), análise de valor de borda (BVA) e tabela de decisão (DT).

---

## Resumo

| Métrica | Valor |
|---|---|
| Total de casos de teste | 30 |
| Integrantes | 5 |
| Casos por integrante | 6 (2 EP + 2 BVA + 2 DT) |
| Tipos | Teste de aceite e controle de falha |

---

## MARCOS ANDRÉ BARROS MENESES — TC-001 a TC-006

### Partição de equivalência — RF07 (Limite de armazenamento)

**Regra testada:** o app bloqueia novos registros ao atingir 100 pares salvos.

| Partição | Intervalo | Resultado esperado |
|---|---|---|
| P1 (válida) | 0 a 99 registros | Permite novo registro |
| P2 (inválida) | 100 registros | Bloqueia e exibe alerta |

---

#### TC-001 — Registrar objeto com limite de armazenamento não atingido

| Campo | Valor |
|---|---|
| **Requisito** | RF07 / BR-12 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Prioridade** | Alta |
| **Partição testada** | P1 (válida) — 50 registros |
| **Pré-condições** | App instalado e aberto. Dispositivo com 50 pares de fotos já salvos. |
| **Passos** | 1. Abrir o app na tela inicial / 2. Tocar no botão "Guardar objeto" / 3. Capturar foto do objeto / 4. Capturar foto do local |
| **Resultado esperado** | O app abre a câmera normalmente e salva o par de fotos com sucesso, exibindo a tela de confirmação |
| **Status** | Não executado |

---

#### TC-002 — Tentar registrar objeto com limite de armazenamento atingido

| Campo | Valor |
|---|---|
| **Requisito** | RF07 / BR-12 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Controle de falha |
| **Prioridade** | Alta |
| **Partição testada** | P2 (inválida) — 100 registros |
| **Pré-condições** | App instalado e aberto. Dispositivo com exatamente 100 pares de fotos já salvos. |
| **Passos** | 1. Abrir o app na tela inicial / 2. Tocar no botão "Guardar objeto" |
| **Resultado esperado** | O app bloqueia a abertura da câmera e exibe um alerta amigável sugerindo apagar registros antigos |
| **Status** | Não executado |

---

### Análise de valor de borda — RF07 (Limite de armazenamento)

| Borda | Valor | Situação | Resultado esperado |
|---|---|---|---|
| B1 | 0 registros | Mínimo | Permite primeiro cadastro |
| B2 | 1 registro | Mínimo + 1 | Permite normalmente |
| B3 | 99 registros | Limite − 1 | Ainda permite |
| B4 | 100 registros | Limite exato | Deve bloquear aqui |

---

#### TC-003 — Registrar objeto com 99 registros salvos (borda limite−1)

| Campo | Valor |
|---|---|
| **Requisito** | RF07 / BR-12 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Prioridade** | Alta |
| **Borda testada** | B3 — 99 registros (transição P1 → P2) |
| **Pré-condições** | App com exatamente 99 pares de fotos salvos. |
| **Passos** | 1. Abrir o app / 2. Tocar em "Guardar objeto" / 3. Capturar foto do objeto / 4. Capturar foto do local |
| **Resultado esperado** | O app ainda permite o registro. O 100º par é salvo com sucesso. |
| **Status** | Não executado |

---

#### TC-004 — Tentar registrar com exatamente 100 registros salvos (borda limite)

| Campo | Valor |
|---|---|
| **Requisito** | RF07 / BR-12 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Controle de falha |
| **Prioridade** | Alta |
| **Borda testada** | B4 — 100 registros (início do bloqueio) |
| **Pré-condições** | App com exatamente 100 pares de fotos salvos. |
| **Passos** | 1. Abrir o app / 2. Tocar em "Guardar objeto" |
| **Resultado esperado** | O app bloqueia exatamente nesse valor e exibe o alerta de espaço cheio |
| **Status** | Não executado |

---

### Tabela de decisão — RF01 (Captura pareada obrigatória)

| Condição | R1 | R2 | R3 | R4 |
|---|:---:|:---:|:---:|:---:|
| Foto do objeto capturada? | Sim | Sim | Não | Não |
| Foto do local capturada? | Sim | Não | Sim | Não |
| **Resultado esperado** | **Salva** | **Bloqueia** | **Bloqueia** | **Bloqueia** |
| **Caso de teste** | TC-005 | TC-006 | — | — |

---

#### TC-005 — Salvar registro com as duas fotos capturadas (R1)

| Campo | Valor |
|---|---|
| **Requisito** | RF01 / BR-09 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Teste de aceite |
| **Prioridade** | Alta |
| **Regra** | R1: objeto=Sim, local=Sim → salvar |
| **Pré-condições** | App aberto, câmera disponível, menos de 100 registros salvos. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Capturar foto do objeto / 3. Capturar foto do local / 4. Confirmar salvamento |
| **Resultado esperado** | Checkmark verde em tela cheia, som de sucesso e texto "Tudo pronto! Guardamos para você" |
| **Status** | Não executado |

---

#### TC-006 — Tentar salvar registro sem capturar a foto do local (R2)

| Campo | Valor |
|---|---|
| **Requisito** | RF01 / BR-09 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Controle de falha |
| **Prioridade** | Alta |
| **Regra** | R2: objeto=Sim, local=Não → bloquear |
| **Pré-condições** | App aberto, câmera disponível. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Capturar foto do objeto / 3. Tentar pular a etapa da foto do local |
| **Resultado esperado** | O app não deixa avançar sem a foto do local. Botão de confirmação desabilitado ou mensagem exibida |
| **Status** | Não executado |

---

## ARTHUR FERREIRA MENDES — TC-007 a TC-012

### Partição de equivalência — RF03 e RNF06 (Listagem e desempenho)

| Partição | Descrição | Resultado esperado |
|---|---|---|
| P1 (válida) | Lista carrega em até 2s | Aceito |
| P2 (válida) | Ordem cronológica reversa | Aceito |
| P3 (inválida) | Lista demora mais de 2s | Fora do critério |

---

#### TC-007 — Carregar lista de registros em menos de 2 segundos

| Campo | Valor |
|---|---|
| **Requisito** | RNF06 / BR-13 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Prioridade** | Alta |
| **Pré-condições** | App com 50 registros salvos, pronto para abrir. |
| **Passos** | 1. Fechar o app completamente / 2. Abrir o app e iniciar o cronômetro / 3. Aguardar a lista aparecer / 4. Parar o cronômetro |
| **Resultado esperado** | A lista carrega em menos de 2 segundos, pronta para interação |
| **Status** | Não executado |

---

#### TC-008 — Verificar que a lista exibe registros do mais recente ao mais antigo

| Campo | Valor |
|---|---|
| **Requisito** | RF03 / BR-14 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Prioridade** | Alta |
| **Pré-condições** | App com pelo menos 3 registros salvos em momentos diferentes. |
| **Passos** | 1. Abrir o app / 2. Observar a ordem dos cards / 3. Comparar data/hora com a ordem exibida |
| **Resultado esperado** | O registro mais recente aparece primeiro. Os demais seguem em ordem decrescente de data |
| **Status** | Não executado |

---

### Análise de valor de borda — RF03 e RF07 (Quantidade de registros na lista)

| Borda | Valor | Situação |
|---|---|---|
| B1 | 0 registros | App sem dados (recém instalado) |
| B2 | 1 registro | Primeiro registro real |

---

#### TC-009 — Carregar lista com 0 registros salvos (borda mínima)

| Campo | Valor |
|---|---|
| **Requisito** | RF03 / RF07 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B1 — 0 registros |
| **Pré-condições** | App instalado sem nenhum registro salvo. |
| **Passos** | 1. Abrir o app pela primeira vez / 2. Observar a tela inicial |
| **Resultado esperado** | Tela inicial carrega sem erros, exibindo estado vazio com orientação ao usuário |
| **Status** | Não executado |

---

#### TC-010 — Carregar lista com 1 registro salvo (borda mínima + 1)

| Campo | Valor |
|---|---|
| **Requisito** | RF03 / BR-13 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B2 — 1 registro |
| **Pré-condições** | App com exatamente 1 par de fotos salvo. |
| **Passos** | 1. Abrir o app / 2. Observar se o card aparece corretamente |
| **Resultado esperado** | O único registro aparece na lista com foto do objeto em destaque e data correta |
| **Status** | Não executado |

---

### Tabela de decisão — RF06 (Exclusão com dupla confirmação)

| Condição | R1 | R2 |
|---|:---:|:---:|
| Usuário tocou em "Apagar"? | Sim | Sim |
| Confirmou na segunda tela? | Sim | Não |
| **Resultado esperado** | **Apaga** | **Cancela** |
| **Caso de teste** | TC-011 | TC-012 |

---

#### TC-011 — Excluir registro confirmando nas duas etapas (R1)

| Campo | Valor |
|---|---|
| **Requisito** | RF06 / BR-03 / BR-15 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Teste de aceite |
| **Regra** | R1: apagar=Sim, confirmar=Sim |
| **Pré-condições** | App com pelo menos 1 registro salvo. |
| **Passos** | 1. Abrir um registro / 2. Tocar em "Apagar" / 3. Tocar em "Sim, apagar" |
| **Resultado esperado** | Registro removido da lista. Fotos e metadados apagados do dispositivo |
| **Status** | Não executado |

---

#### TC-012 — Cancelar exclusão de registro na segunda tela (R2)

| Campo | Valor |
|---|---|
| **Requisito** | RF06 / BR-03 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Controle de falha |
| **Regra** | R2: apagar=Sim, confirmar=Não |
| **Pré-condições** | App com pelo menos 1 registro salvo. |
| **Passos** | 1. Abrir um registro / 2. Tocar em "Apagar" / 3. Tocar em "Cancelar" |
| **Resultado esperado** | Registro permanece salvo. App volta para tela de detalhes sem apagar nada |
| **Status** | Não executado |

---

## DANIELA SILVA VALADARES CARVALHO — TC-013 a TC-018

### Partição de equivalência — RNF07 (Qualidade mínima de foto)

| Partição | Descrição | Resultado esperado |
|---|---|---|
| P1 (válida) | Foto com brilho suficiente | Aceita, avança para próxima etapa |
| P2 (inválida) | Foto completamente escura | Rejeitada, solicita refazer |

---

#### TC-013 — Tirar foto com boa iluminação

| Campo | Valor |
|---|---|
| **Requisito** | RNF07 / BR-11 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Partição testada** | P1 (válida) |
| **Pré-condições** | App no fluxo de captura. Ambiente bem iluminado. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Apontar câmera para objeto iluminado / 3. Capturar a foto |
| **Resultado esperado** | Foto aceita. App avança para a etapa da foto do local |
| **Status** | Não executado |

---

#### TC-014 — Tirar foto completamente escura e receber pedido de refazer

| Campo | Valor |
|---|---|
| **Requisito** | RNF07 / BR-11 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Controle de falha |
| **Partição testada** | P2 (inválida) |
| **Pré-condições** | App no fluxo de captura. Câmera tampada ou ambiente sem luz. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Tampar a câmera / 3. Capturar a foto |
| **Resultado esperado** | App detecta foto escura e exibe mensagem pedindo para refazer. Não avança |
| **Status** | Não executado |

---

### Análise de valor de borda — RF04 / BR-10 (Limite de caracteres da descrição)

| Borda | Valor | Situação |
|---|---|---|
| B1 | 0 caracteres | Campo vazio (opcional) |
| B2 | 50 caracteres | Limite máximo |
| B3 | 51 caracteres | Um além do limite |

---

#### TC-015 — Adicionar descrição com exatamente 50 caracteres (borda máxima)

| Campo | Valor |
|---|---|
| **Requisito** | RF04 / BR-10 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B2 — 50 caracteres |
| **Pré-condições** | App no fluxo de salvamento, após as duas fotos. |
| **Passos** | 1. Acessar campo de descrição / 2. Digitar exatamente 50 caracteres / 3. Salvar |
| **Resultado esperado** | App aceita os 50 caracteres e salva normalmente |
| **Status** | Não executado |

---

#### TC-016 — Tentar adicionar descrição com 51 caracteres (borda máxima + 1)

| Campo | Valor |
|---|---|
| **Requisito** | RF04 / BR-10 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Controle de falha |
| **Borda testada** | B3 — 51 caracteres |
| **Pré-condições** | App no fluxo de salvamento, após as duas fotos. |
| **Passos** | 1. Acessar campo de descrição / 2. Tentar digitar 51 caracteres |
| **Resultado esperado** | App impede o 51º caractere ou exibe aviso de limite atingido |
| **Status** | Não executado |

---

### Tabela de decisão — RF04 / BR-14 (Filtro por categoria)

| Condição | R1 | R2 |
|---|:---:|:---:|
| Filtro de categoria selecionado? | Sim | Sim |
| Existem registros nessa categoria? | Sim | Não |
| **Resultado esperado** | **Exibe filtrado** | **Lista vazia** |
| **Caso de teste** | TC-017 | TC-018 |

---

#### TC-017 — Filtrar por categoria com registros existentes (R1)

| Campo | Valor |
|---|---|
| **Requisito** | RF04 / BR-14 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Teste de aceite |
| **Regra** | R1: filtro=Sim, registros=Sim |
| **Pré-condições** | App com ao menos 2 registros na categoria "Chaves". |
| **Passos** | 1. Abrir o app / 2. Tocar no filtro "Chaves" / 3. Observar a lista |
| **Resultado esperado** | Lista exibe somente registros da categoria "Chaves" |
| **Status** | Não executado |

---

#### TC-018 — Filtrar por categoria sem registros nessa categoria (R2)

| Campo | Valor |
|---|---|
| **Requisito** | RF04 / BR-14 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Controle de falha |
| **Regra** | R2: filtro=Sim, registros=Não |
| **Pré-condições** | App sem nenhum registro na categoria "Óculos". |
| **Passos** | 1. Abrir o app / 2. Tocar no filtro "Óculos" |
| **Resultado esperado** | App exibe lista vazia com mensagem amigável |
| **Status** | Não executado |

---

## GUSTAVO JESUS DE SOUZA — TC-019 a TC-024

### Partição de equivalência — RNF01 / BR-01 (Operação offline)

| Partição | Descrição | Resultado esperado |
|---|---|---|
| P1 (válida) | App offline — modo avião | Funciona normalmente |
| P2 (inválida) | App faz requisição de rede | Violação de requisito |

---

#### TC-019 — Usar o app completamente sem conexão com internet

| Campo | Valor |
|---|---|
| **Requisito** | RNF01 / BR-01 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Pré-condições** | Dispositivo em modo avião. App com registros. |
| **Passos** | 1. Ativar modo avião / 2. Abrir o app / 3. Navegar pelos registros / 4. Salvar novo par de fotos |
| **Resultado esperado** | Todas as funcionalidades operam sem erro de conexão |
| **Status** | Não executado |

---

#### TC-020 — Verificar que nenhum dado é enviado para servidores externos

| Campo | Valor |
|---|---|
| **Requisito** | RNF01 / BR-16 (LGPD) |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Pré-condições** | Android Studio Network Profiler ativo. App conectado à internet. |
| **Passos** | 1. Iniciar monitoramento de rede / 2. Usar o app por 5 minutos / 3. Verificar log de requisições |
| **Resultado esperado** | Nenhuma requisição de saída registrada. Todos os dados ficam no dispositivo |
| **Status** | Não executado |

---

### Análise de valor de borda — RF05 (Feedback de sucesso)

| Borda | Valor | Situação |
|---|---|---|
| B1 | 1º salvamento | Primeira vez que o feedback aparece |
| B2 | 100º salvamento | Último salvamento possível |

---

#### TC-021 — Feedback de sucesso no 1º registro (borda mínima)

| Campo | Valor |
|---|---|
| **Requisito** | RF05 / CA-3 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B1 — 1º salvamento |
| **Pré-condições** | App recém instalado sem nenhum registro. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Capturar as duas fotos / 3. Confirmar salvamento |
| **Resultado esperado** | Check verde, som de sucesso e texto "Tudo pronto! Guardamos para você" já no primeiro uso |
| **Status** | Não executado |

---

#### TC-022 — Feedback de sucesso no 100º registro (borda máxima)

| Campo | Valor |
|---|---|
| **Requisito** | RF05 / RF07 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B2 — 100º registro |
| **Pré-condições** | App com exatamente 99 registros salvos. |
| **Passos** | 1. Tocar em "Guardar objeto" / 2. Capturar as duas fotos / 3. Confirmar |
| **Resultado esperado** | 100º registro salvo com sucesso e feedback de confirmação exibido normalmente |
| **Status** | Não executado |

---

### Tabela de decisão — RF02 / BR-13 (Recuperação após fechamento forçado)

| Condição | R1 | R2 |
|---|:---:|:---:|
| Havia registros salvos antes do crash? | Sim | Não |
| **Resultado esperado** | **Recupera todos os dados** | **Abre sem erros, lista vazia** |
| **Caso de teste** | TC-023 | TC-024 |

---

#### TC-023 — Recuperar registros após fechamento forçado (R1)

| Campo | Valor |
|---|---|
| **Requisito** | RF02 / BR-13 / BR-15 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Teste de aceite |
| **Regra** | R1: tinha registros=Sim → recupera tudo |
| **Pré-condições** | App aberto com 5 registros salvos. |
| **Passos** | 1. Forçar fechamento pelo gerenciador de tarefas / 2. Reabrir o app / 3. Verificar a lista |
| **Resultado esperado** | Todos os 5 registros aparecem sem nenhuma perda |
| **Status** | Não executado |

---

#### TC-024 — Abrir app após fechamento forçado sem registros (R2)

| Campo | Valor |
|---|---|
| **Requisito** | RF03 / BR-13 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Controle de falha |
| **Regra** | R2: tinha registros=Não → abre sem erros |
| **Pré-condições** | App aberto sem nenhum registro. |
| **Passos** | 1. Forçar fechamento / 2. Reabrir o app |
| **Resultado esperado** | App abre normalmente mostrando tela inicial vazia, sem crash |
| **Status** | Não executado |

---

## ISRAEL LACERDA GOMES SANTOS — TC-025 a TC-030

### Partição de equivalência — RNF02 e RNF03 (Acessibilidade visual e motora)

| Partição | Descrição | Resultado esperado |
|---|---|---|
| P1 (válida) | Botões ≥ 48x48dp | Conforme acessibilidade |
| P2 (válida) | Contraste ≥ 4.5:1 | WCAG AA atingido |
| P3 (inválida) | Botão abaixo de 48x48dp | Violação BR-06 |
| P4 (inválida) | Contraste abaixo de 4.5:1 | Violação BR-05 |

---

#### TC-025 — Verificar que todos os botões têm tamanho mínimo de 48x48dp

| Campo | Valor |
|---|---|
| **Requisito** | RNF03 / BR-06 |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Pré-condições** | App instalado. Google Accessibility Scanner disponível. |
| **Passos** | 1. Abrir o Accessibility Scanner / 2. Navegar pelas 3 telas principais / 3. Verificar alertas de toque |
| **Resultado esperado** | Nenhum alerta de área de toque pequena. Todos os elementos clicáveis têm ao menos 48x48dp |
| **Status** | Não executado |

---

#### TC-026 — Verificar contraste de cores mínimo de 4.5:1

| Campo | Valor |
|---|---|
| **Requisito** | RNF02 / BR-05 (WCAG AA) |
| **Técnica** | Partição de equivalência |
| **Tipo** | Teste de aceite |
| **Pré-condições** | App instalado. Ferramenta WAVE ou WebAIM Contrast Checker disponível. |
| **Passos** | 1. Abrir o app / 2. Usar o Accessibility Scanner nas telas principais / 3. Verificar razão de contraste |
| **Resultado esperado** | 100% dos textos e botões têm contraste igual ou superior a 4.5:1 |
| **Status** | Não executado |

---

### Análise de valor de borda — RNF05 e RNF04 (Usabilidade e linguagem)

| Borda | Valor | Situação |
|---|---|---|
| B1 | 20 palavras | Limite máximo de mensagem de erro |
| B2 | 3 telas | Limite máximo de navegação |

---

#### TC-027 — Verificar mensagem de erro com no máximo 20 palavras (borda máxima)

| Campo | Valor |
|---|---|
| **Requisito** | RNF05 / BR-08 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B1 — 20 palavras |
| **Pré-condições** | App aberto em qualquer tela com mensagens ao usuário. |
| **Passos** | 1. Provocar um erro (ex: tentar avançar sem foto) / 2. Contar as palavras da mensagem |
| **Resultado esperado** | Mensagem tem no máximo 20 palavras, sem jargões técnicos, com ícone visual |
| **Status** | Não executado |

---

#### TC-028 — Verificar que a navegação usa no máximo 3 telas principais (borda máxima)

| Campo | Valor |
|---|---|
| **Requisito** | RNF04 / BR-06 |
| **Técnica** | Análise de valor de borda |
| **Tipo** | Teste de aceite |
| **Borda testada** | B2 — 3 telas |
| **Pré-condições** | App instalado e aberto. |
| **Passos** | 1. Abrir o app / 2. Mapear todas as telas acessíveis / 3. Contar as telas principais |
| **Resultado esperado** | App possui no máximo 3 telas principais. Sem menu hambúrguer ou abas ocultas |
| **Status** | Não executado |

---

### Tabela de decisão — BR-16 / RNF04 (Primeiro acesso e onboarding)

| Condição | R1 | R2 |
|---|:---:|:---:|
| App aberto pela 1ª vez? | Sim | Sim |
| Usuário concluiu o onboarding? | Sim | Não |
| **Resultado esperado** | **Vai para tela inicial** | **Permanece no onboarding** |
| **Caso de teste** | TC-029 | TC-030 |

---

#### TC-029 — Avançar para tela inicial após concluir onboarding no 1º acesso (R1)

| Campo | Valor |
|---|---|
| **Requisito** | BR-16 / RNF04 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Teste de aceite |
| **Regra** | R1: 1º acesso=Sim, onboarding=Sim |
| **Pré-condições** | App instalado e aberto pela primeira vez. |
| **Passos** | 1. Abrir o app pela 1ª vez / 2. Ler e avançar pelo onboarding / 3. Tocar em "Entendi" |
| **Resultado esperado** | App navega para a tela inicial com lista vazia e botão principal visível |
| **Status** | Não executado |

---

#### TC-030 — Permanecer no onboarding ao não concluí-lo no 1º acesso (R2)

| Campo | Valor |
|---|---|
| **Requisito** | BR-16 / RNF04 |
| **Técnica** | Tabela de decisão |
| **Tipo** | Controle de falha |
| **Regra** | R2: 1º acesso=Sim, onboarding=Não |
| **Pré-condições** | App instalado e aberto pela primeira vez. |
| **Passos** | 1. Abrir o app pela 1ª vez / 2. Fechar antes de concluir o onboarding / 3. Reabrir o app |
| **Resultado esperado** | App exibe o onboarding novamente, pois o usuário ainda não o concluiu |
| **Status** | Não executado |