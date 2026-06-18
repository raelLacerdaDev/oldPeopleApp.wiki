# Implementação dos Testes (Robot Framework)

Abaixo está o script desenvolvido em Robot Framework utilizando a AppiumLibrary. Ele valida que a tela inicial não possui elementos de navegação ocultos ou complexos (menu hambúrguer, gaveta de navegação, abas ou carrossel de rolagem infinita), conforme **RNF04 - Simplicidade de Navegação** e **BR-06**.

## Validação de Navegação Simples na Tela Inicial (CT-08)
Utilize este script para validar a ausência de menus ocultos e elementos de navegação complexos na Home.

```robotframework
*** Settings ***
Library     AppiumLibrary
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
CT-08: Tela inicial sem menus ocultos ou rolagem infinita complexa
    [Documentation]    Valida RNF04 / BR-06: a navegacao deve ser simples, sem menu
    ...    hamburguer, gaveta de navegacao (drawer), abas ou carrosseis de rolagem infinita.

    Wait Until Element Is Visible    xpath=//*[@text='Welcome!']    timeout=10s

    # Nenhum icone/gaveta de menu hamburguer presente na tela inicial
    Page Should Not Contain Element    accessibility_id=Open navigation drawer
    Page Should Not Contain Element    xpath=//*[contains(@content-desc,'menu') or contains(@content-desc,'Menu')]
    Page Should Not Contain Element    xpath=//*[contains(@text,'Menu')]

    # Nenhum container de gaveta de navegacao, abas ou carrossel de rolagem infinita
    Page Should Not Contain Element    xpath=//*[contains(@class,'DrawerLayout')]
    Page Should Not Contain Element    xpath=//*[contains(@class,'NavigationView')]
    Page Should Not Contain Element    xpath=//*[contains(@class,'TabLayout')]
    Page Should Not Contain Element    xpath=//*[contains(@class,'ViewPager')]
    Page Should Not Contain Element    xpath=//*[contains(@class,'HorizontalScrollView')]

    # Como a tela inicial nao possui passos anteriores, nao deve haver icone de "voltar"
    Page Should Not Contain Element    accessibility_id=Go Back

    Capture Page Screenshot

*** Keywords ***
Abrir Aplicativo
    Open Application    ${APPIUM_SERVER}
    ...                 platformName=${PLATFORM_NAME}
    ...                 automationName=${AUTOMATION_NAME}
    ...                 deviceName=${DEVICE_NAME}
    ...                 appPackage=${APP_PACKAGE}
    ...                 appActivity=${APP_ACTIVITY}
    ...                 noReset=true
```
