# Implementação dos Testes (Robot Framework)

Abaixo está o script desenvolvido em Robot Framework utilizando a AppiumLibrary. Ele valida que a tela inicial exibe os registros salvos em ordem cronológica reversa (mais recente primeiro), conforme **RF03 - Listagem Inicial** e **BR-14**.

## Validação da Ordenação Cronológica Reversa da Lista (CT-07)
Utilize este script para validar a ordem de exibição dos registros na tela inicial. Ele lê o texto de data de cada card (`"MM/DD/YYYY at HH:MM"`), normaliza para um formato ordenável (`"YYYY-MM-DD HH:MM"`) e garante que cada item é mais recente ou igual ao item seguinte na lista.

```robotframework
*** Settings ***
Library     AppiumLibrary
Library     Collections
Library     String
Suite Setup       Abrir Aplicativo
Suite Teardown    Close Application

*** Variables ***
${APPIUM_SERVER}    http://127.0.0.1:4723
${PLATFORM_NAME}    Android
${AUTOMATION_NAME}  UiAutomator2
${DEVICE_NAME}      emulator-5554
${APP_PACKAGE}      com.example.elderlyapp
${APP_ACTIVITY}     .MainActivity
${DATE_XPATH}       //android.widget.TextView[contains(@text,' at ')]
${DATE_LOCATOR}     xpath=${DATE_XPATH}

*** Test Cases ***
CT-07: Listar registros em ordem cronologica reversa (mais recente primeiro)
    [Documentation]    Valida RF03 / BR-14: a tela inicial deve exibir os pares de fotos
    ...    salvos ordenados do mais recente para o mais antigo.

    Wait Until Page Contains Element    ${DATE_LOCATOR}    timeout=10s
    Wait Until Keyword Succeeds    10s    1s    Pelo Menos Dois Registros Devem Estar Visiveis

    ${count}=    Get Matching Xpath Count    ${DATE_XPATH}
    ${count}=    Convert To Integer    ${count}

    @{raw_dates}=    Create List
    FOR    ${index}    IN RANGE    1    ${{$count + 1}}
        ${text}=    Get Text    xpath=(//android.widget.TextView[contains(@text,' at ')])[${index}]
        Append To List    ${raw_dates}    ${text}
    END

    @{sortable_dates}=    Create List
    FOR    ${raw}    IN    @{raw_dates}
        @{date_and_time}=    Split String    ${raw}    ${SPACE}at${SPACE}
        @{date_parts}=    Split String    ${date_and_time}[0]    /
        ${sortable}=    Catenate    SEPARATOR=    ${date_parts}[2]    -    ${date_parts}[0]    -    ${date_parts}[1]    ${SPACE}    ${date_and_time}[1]
        Append To List    ${sortable_dates}    ${sortable}
    END

    Log    Datas exibidas na tela (ordem da UI): @{raw_dates}
    Log    Datas normalizadas para comparacao: @{sortable_dates}

    ${last_index}=    Evaluate    len($sortable_dates) - 2
    FOR    ${i}    IN RANGE    0    ${{$last_index + 1}}
        ${current}=    Get From List    ${sortable_dates}    ${i}
        ${next}=    Evaluate    ${i} + 1
        ${next_value}=    Get From List    ${sortable_dates}    ${next}
        Should Be True    "${current}" >= "${next_value}"    O registro na posicao ${i} (${current}) deveria ser mais recente ou igual ao da posicao ${next} (${next_value})
    END

    Capture Page Screenshot

*** Keywords ***
Pelo Menos Dois Registros Devem Estar Visiveis
    ${current_count}=    Get Matching Xpath Count    ${DATE_XPATH}
    Should Be True    ${current_count} >= 2    Massa de teste insuficiente: eh necessario mais de 1 registro salvo para validar ordenacao

Abrir Aplicativo
    Open Application    ${APPIUM_SERVER}
    ...                 platformName=${PLATFORM_NAME}
    ...                 automationName=${AUTOMATION_NAME}
    ...                 deviceName=${DEVICE_NAME}
    ...                 appPackage=${APP_PACKAGE}
    ...                 appActivity=${APP_ACTIVITY}
    ...                 noReset=true
```

**Nota de massa de teste:** o teste exige pelo menos 2 registros salvos no banco local (`tb_memory`) com `creationDate` distintos para validar a ordenação. Em ambiente de execução, isso pode ser obtido completando o fluxo de criação de memória (CT-01) mais de uma vez antes de rodar esta suíte.
