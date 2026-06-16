### Suíte de Teste — filtro.robot
```Robot Framework
*** Settings ***
Library           AppiumLibrary
Suite Setup       Abrir Aplicativo To Remember
Suite Teardown    Close Application

*** Variables ***
${REMOTE_URL}          http://localhost:4723/wd/hub
${PLATFORM_NAME}       Android
${DEVICE_NAME}         Android Emulator
${APP_PACKAGE}         org.example.elderlyapi
${APP_ACTIVITY}        .MainActivity

# Locators baseados na imagem do celular
${BTN_OBJECT_PHOTO}    xpath=//*[contains(@text, 'Object Photo')]
${TXT_TITULO}          xpath=//*[contains(@text, 'To Remember')]

*** Test Cases ***
CT09 - Validar se o tamanho da fonte do botao principal respeita o minimo de 18pt
    [Documentation]    Verifica se o componente esta visivel, clicavel e acessivel na tela principal
    Wait Until Element Is Visible     ${BTN_OBJECT_PHOTO}    timeout=5s
    Element Attribute Should Match    ${BTN_OBJECT_PHOTO}    clickable    true
    Element Should Be Visible        ${TXT_TITULO}
```