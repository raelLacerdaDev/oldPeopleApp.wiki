# Descrição da Feature - Fluxo de Criação de Memória (UI)

## Descrição
Esta seção cobre os testes End-to-End (E2E) da interface de usuário (UI) do aplicativo (desenvolvido em Kotlin Multiplatform / Jetpack Compose). O foco é validar a transição de estados e a navegação correta do usuário durante o fluxo de criação de uma nova memória.

* **Tecnologia de Teste:** Robot Framework + AppiumLibrary
* **Estados Analisados:** `CreationFlowStep.NONE` (Home) e `CreationFlowStep.OBJECT_PHOTO` (Passo 1)
* **Elementos Chave (Locators):** Textos literais da tela e descrições de acessibilidade (`contentDescription`).

# Modelagem de Testes - UI (Criação de Memória)

## Casos de Teste (Matriz)

A matriz de testes abaixo descreve os cenários de navegação "Caminho Feliz" para a inicialização e cancelamento do fluxo na interface.

| ID | Cenário de Teste | Pré-condição | Ação do Usuário (Navegação) | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Iniciar o fluxo de criação de memória | Aplicativo aberto na tela inicial, carregamento finalizado. | Clicar no botão (FAB) "Create New Memory". | A barra superior atualiza para "Step 1 of 2". O texto "What do you want to remember?" fica visível. |
| **CT-02** | Cancelar fluxo de criação e retornar para home | Usuário já se encontra na Etapa 1 do fluxo de criação. | Clicar no ícone de voltar (`contentDescription = "Go Back"`). | O estado da tela volta ao inicial. A barra superior exibe "Welcome!". |

