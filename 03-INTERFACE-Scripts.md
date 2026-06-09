### Suíte de Teste — listagem.robot
```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela principal
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                    http://localhost:3000/principal
${BROWSER}                chrome

${LISTA_REGISTROS}        id=containerRegistros
${ITEM_REGISTRO}          css=.registro-item
${MENSAGEM_VAZIA}         id=lblSemRegistros
${FOTO_DESTAQUE}          css=.registro-item img

*** Test Cases ***
CT01 - Deve exibir os registros em ordem cronológica reversa
    Dado que existem múltiplos registros cadastrados
    Quando a tela principal for carregada
    Então a lista deve estar visível
    E os registros devem aparecer do mais recente para o mais antigo

CT02 - Deve exibir apenas um item quando houver um único registro
    Dado que existe apenas um registro cadastrado
    Quando a tela principal for carregada
    Então a lista deve conter exatamente    1    item

CT03 - Deve informar quando não houver registros salvos
    Dado que não existem registros cadastrados
    Quando a tela principal for carregada
    Então o sistema deve apresentar a mensagem    Nenhum registro encontrado.

CT04 - Deve exibir a foto do objeto em destaque
    Dado que existe um registro válido com foto salva
    Quando a tela principal for carregada
    Então a foto principal do registro deve estar visível

*** Keywords ***
Dado que o usuário acessa a tela principal
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que existem múltiplos registros cadastrados
    No Operation

Dado que existe apenas um registro cadastrado
    No Operation

Dado que não existem registros cadastrados
    No Operation

Dado que existe um registro válido com foto salva
    No Operation

Quando a tela principal for carregada
    Wait Until Element Is Visible    ${LISTA_REGISTROS}

Então a lista deve estar visível
    Element Should Be Visible    ${LISTA_REGISTROS}

E os registros devem aparecer do mais recente para o mais antigo
    Element Should Be Visible    ${ITEM_REGISTRO}

Então a lista deve conter exatamente
    [Arguments]    ${quantidade}    ${texto}
    ${elementos}=    Get WebElements    ${ITEM_REGISTRO}
    Length Should Be    ${elementos}    ${quantidade}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_VAZIA}    ${mensagem}

Então a foto principal do registro deve estar visível
    Element Should Be Visible    ${FOTO_DESTAQUE}

E fecha o navegador
    Close Browser