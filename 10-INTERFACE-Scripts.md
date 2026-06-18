```robotframework
*** Settings ***
Library           AppiumLibrary

Suite Setup       Abrir Aplicativo
Suite Teardown    Close Application

*** Variables ***
${APPIUM_SERVER}              http://127.0.0.1:4723
${PLATFORM_NAME}               Android
${AUTOMATION_NAME}             UiAutomator2
${DEVICE_NAME}                  emulator-5554
${APP_PACKAGE}                  com.example.elderlyapp
${APP_ACTIVITY}                 .MainActivity

# Locators - Tela de Captura (Passo 1)
${BTN_FAB_CREATE}               xpath=//*[@text='Create New Memory']
${TXT_STEP1_TITLE}              xpath=//*[@text='What do you want to remember?']
${TXT_SEM_FOTO}                 xpath=//*[@text="There's not photo yet"]
${BTN_TIRAR_FOTO}               xpath=//*[@text='Take photo']
${BTN_AVANCAR}                  xpath=//*[@text='Look like good, next!']
${BTN_VOLTAR_TOPBAR}            accessibility_id=Go Back

# Locators - Card de Memória / Diálogo de Exclusão
${ICONE_EXCLUIR_MEMORIA}        accessibility_id=Delete Memory Button
${DIALOGO_TITULO}               xpath=//*[@text='Delete Memory?']
${DIALOGO_TEXTO_CONFIRMACAO}    xpath=//*[contains(@text,'Are you sure you want to delete')]
${BTN_DIALOGO_CANCELAR}         xpath=//*[@text='Cancel']
${BTN_DIALOGO_EXCLUIR}          xpath=//*[@text='Delete']

*** Test Cases ***
CT06 - Nao deve permitir avancar para o Passo 2 sem uma foto capturada
    [Documentation]    Garante que o botao de avanco so aparece apos a captura da foto,
    ...                evitando que o idoso fique confuso tentando avancar sem completar a etapa.
    Click Element                      ${BTN_FAB_CREATE}
    Wait Until Element Is Visible      ${TXT_STEP1_TITLE}    timeout=5s
    Element Should Be Visible          ${TXT_SEM_FOTO}
    Element Should Be Visible          ${BTN_TIRAR_FOTO}
    Page Should Not Contain Element    ${BTN_AVANCAR}
    Click Element                      ${BTN_VOLTAR_TOPBAR}
    Wait Until Element Is Visible      ${BTN_FAB_CREATE}    timeout=5s

CT07 - Cancelar exclusao deve manter a memoria na listagem
    [Documentation]    Garante que o dialogo de confirmacao impede a exclusao acidental
    ...                quando o usuario toca em "Cancel".
    [Setup]    Dado que existe ao menos uma memoria salva
    Wait Until Element Is Visible      ${ICONE_EXCLUIR_MEMORIA}    timeout=5s
    Click Element                      ${ICONE_EXCLUIR_MEMORIA}
    Wait Until Element Is Visible      ${DIALOGO_TITULO}    timeout=5s
    Element Should Be Visible          ${DIALOGO_TEXTO_CONFIRMACAO}
    Element Should Be Visible          ${BTN_DIALOGO_EXCLUIR}
    Click Element                      ${BTN_DIALOGO_CANCELAR}
    Page Should Not Contain Element    ${DIALOGO_TITULO}
    Element Should Be Visible          ${ICONE_EXCLUIR_MEMORIA}

*** Keywords ***
Abrir Aplicativo
    Open Application    ${APPIUM_SERVER}
    ...                 platformName=${PLATFORM_NAME}
    ...                 automationName=${AUTOMATION_NAME}
    ...                 deviceName=${DEVICE_NAME}
    ...                 appPackage=${APP_PACKAGE}
    ...                 appActivity=${APP_ACTIVITY}
    ...                 noReset=true

Dado que existe ao menos uma memoria salva
    # Pre-condicao de massa de dados: o dispositivo de teste deve possuir
    # ao menos um registro previamente cadastrado antes da execucao da suite.
    No Operation
```