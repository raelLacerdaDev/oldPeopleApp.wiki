### Suíte de Teste — exclusao.robot
```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário possui um registro cadastrado
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/principal
${BROWSER}             chrome

${BOTAO_EXCLUIR}       id=btnExcluirItem
${MODAL_CONFIRMA}      id=modalConfirmacao
${BOTAO_SIM}           id=btnConfirmarSim
${BOTAO_NAO}           id=btnConfirmarNao
${MENSAGEM_SISTEMA}    id=lblMensagemAlerta

*** Test Cases ***
CT01 - Deve excluir o registro após dupla confirmação
    Dado que o usuário aciona a primeira etapa de exclusão
    Quando confirmar a ação na janela de diálogo
    Então o sistema deve apresentar a mensagem    Registro excluído com sucesso.

CT02 - Deve manter o registro se o usuário cancelar
    Dado que o usuário aciona a primeira etapa de exclusão
    Quando cancelar a ação na janela de diálogo
    Então o sistema deve apresentar a mensagem    Exclusão cancelada.

*** Keywords ***
Dado que o usuário possui um registro cadastrado
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário aciona a primeira etapa de exclusão
    Click Button    ${BOTAO_EXCLUIR}
    Wait Until Element Is Visible    ${MODAL_CONFIRMA}

Quando confirmar a ação na janela de diálogo
    Click Button    ${BOTAO_SIM}

Quando cancelar a ação na janela de diálogo
    Click Button    ${BOTAO_NAO}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_SISTEMA}    ${mensagem}

E fecha o navegador
    Close Browser
```