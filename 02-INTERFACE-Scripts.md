### Suíte de Teste
```Robot Framework
*** Settings ***
Library           AppiumLibrary

*** Variables ***
${REMOTE_URL}          http://localhost:4723/wd/hub
${PLATFORM_NAME}       Android
${DEVICE_NAME}         Android Emulator
${APP_PACKAGE}         org.example.elderlyapi
${APP_ACTIVITY}        .MainActivity

*** Test Cases ***
Validar se as instrucoes de tela usam linguagem simples e sem termos tecnicos
    [Setup]       Abrir Aplicativo To Remember
    
    # O Robot garante que a tela inicial não possui jargões de engenharia de software (RNF05)
    Page Should Not Contain Text      Database
    Page Should Not Contain Text      Syncing
    Page Should Not Contain Text      NullPointerException
    
    [Teardown]    Fechar Aplicativo

*** Keywords ***
Abrir Aplicativo To Remember
    Open Application    ${REMOTE_URL}    platformName=${PLATFORM_NAME}    deviceName=${DEVICE_NAME}    appPackage=${APP_PACKAGE}    appActivity=${APP_ACTIVITY}

Fechar Aplicativo
    Close Application
```