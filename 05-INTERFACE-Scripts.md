# Implementação dos Testes (Robot Framework)

Abaixo estão os scripts desenvolvidos em Robot Framework utilizando a AppiumLibrary. Eles validam os comportamentos de interface garantindo que os componentes visuais respondam corretamente às interações.

## Validação de Sucesso do Fluxo Inicial (CT-01)
Utilize este script para validar a abertura do fluxo de criação.

```robotframework
*** Settings ***
Library    AppiumLibrary

*** Test Cases ***
CT_01: Iniciar o fluxo de criacao de memoria
    [Documentation]    Valida a transicao da tela inicial (Welcome) para o Passo 1 da criacao.
    [Tags]             smoke    navigation
    
    # 1. Valida estado inicial da Home
    Wait Until Page Contains    Welcome!                         timeout=10s
    Wait Until Page Contains    Create New Memory                timeout=5s
    
    # 2. Ação: Clica no botão Flutuante (FAB)
    Click Text                  Create New Memory
    
    # 3. Valida mudança de estado da UI para OBJECT_PHOTO
    Wait Until Page Contains    Step 1 of 2                      timeout=5s
    Wait Until Page Contains    What do you want to remember?    timeout=5s

CT_02: Cancelar fluxo de criacao e retornar para home
    [Documentation]    Valida a acao da seta de "Go Back" na TopAppBar.
    [Tags]             navigation    regression
    
    # 1. Pré-condição: Iniciar o fluxo
    Click Text                  Create New Memory
    Wait Until Page Contains    Step 1 of 2                      timeout=5s
    
    # 2. Ação: Clica no botão de voltar mapeado pelo contentDescription
    Click Element               accessibility_id=Go Back
    
    # 3. Valida retorno limpo para a tela inicial
    Wait Until Page Contains    Welcome!                         timeout=5s
    Wait Until Page Contains    Create New Memory                timeout=5s