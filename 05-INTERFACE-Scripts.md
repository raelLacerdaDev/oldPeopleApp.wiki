# Implementação dos Testes (Robot Framework)

Abaixo estão os scripts desenvolvidos em Robot Framework utilizando a AppiumLibrary. Eles validam os comportamentos de interface garantindo que os componentes visuais respondam corretamente às interações.

## Validação de Sucesso do Fluxo Inicial (CT-01)
Utilize este script para validar a abertura do fluxo de criação.

```robotframework
*** Settings ***
Library    AppiumLibrary

Suite Setup       Abrir Aplicativo
Suite Teardown    Close Application

*** Variables ***
${APPIUM_SERVER}    http://127.0.0.1:4723
${PLATFORM_NAME}    Android
${AUTOMATION_NAME}  UiAutomator2
${DEVICE_NAME}      emulator-5554
${APP_PACKAGE}      com.example.elderlyapp
${APP_ACTIVITY}     .MainActivity

*** Test Cases ***
CT-01: Iniciar o fluxo de criação de memória
    [Documentation]    Valida a transição da tela Home para o Passo 1 do fluxo.
    
    Wait Until Element Is Visible    xpath=//*[@text='Welcome!']    timeout=10s
    Wait Until Element Is Visible    xpath=//*[@text='Create New Memory']
    
    Click Element    xpath=//*[@text='Create New Memory']
    
    Wait Until Element Is Visible    xpath=//*[@text='Step 1 of 2']    timeout=5s
    Wait Until Element Is Visible    xpath=//*[@text='What do you want to remember?']    timeout=5s

CT-02: Cancelar fluxo de criação e retornar para home
    [Documentation]    Valida o cancelamento no Passo 1 utilizando o botão de voltar da TopBar.
    
    Wait Until Element Is Visible    xpath=//*[@text='Step 1 of 2']    timeout=5s
    
    Click Element    accessibility_id=Go Back
    
    Wait Until Element Is Visible    xpath=//*[@text='Welcome!']    timeout=5s
    Wait Until Element Is Visible    xpath=//*[@text='Create New Memory']    timeout=5s

*** Keywords ***
Abrir Aplicativo
    Open Application    ${APPIUM_SERVER}
    ...                 platformName=${PLATFORM_NAME}
    ...                 automationName=${AUTOMATION_NAME}
    ...                 deviceName=${DEVICE_NAME}
    ...                 appPackage=${APP_PACKAGE}
    ...                 appActivity=${APP_ACTIVITY}
    ...                 noReset=true