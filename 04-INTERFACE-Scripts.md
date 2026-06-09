```md
### Suíte de Teste — feedback_salvamento.robot
```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de captura
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                    http://localhost:3000/principal
${BROWSER}                chrome

${BOTAO_NOVO_REGISTRO}    id=btnNovoRegistro
${BOTAO_SALVAR}           id=btnSalvarRegistro
${CAMPO_CATEGORIA}        id=txtCategoria
${INPUT_FOTO_OBJETO}      id=inputFotoObjeto
${INPUT_FOTO_LOCAL}       id=inputFotoLocal
${TELA_CONFIRMACAO}       id=telaConfirmacao
${MENSAGEM_FEEDBACK}      id=lblMensagemFeedback
${BOTAO_VOLTAR}           id=btnVoltarPrincipal

*** Test Cases ***
CT01 - Deve exibir confirmação após salvamento com sucesso
    Dado que o usuário preenche a categoria    Remédios
    E envia a foto do objeto
    E envia a foto do local
    Quando solicitar o salvamento do registro
    Então a tela de confirmação deve estar visível

CT02 - Deve validar ausência da foto do local
    Dado que o usuário preenche a categoria    Remédios
    E envia a foto do objeto
    Quando solicitar o salvamento do registro
    Então o sistema deve apresentar a mensagem    A foto do local é obrigatória.

CT03 - Deve exibir mensagem amigável em falha de salvamento
    Dado que o usuário preenche a categoria    Chaves
    E envia a foto do objeto
    E envia a foto do local
    Quando ocorrer falha no salvamento
    Então o sistema deve apresentar a mensagem    Não foi possível salvar o registro.

CT04 - Deve permitir retorno à tela principal após confirmação
    Dado que o usuário preenche a categoria    Remédios
    E envia a foto do objeto
    E envia a foto do local
    Quando solicitar o salvamento do registro
    E retornar para a tela principal
    Então a tela principal deve estar visível

*** Keywords ***
Dado que o usuário acessa a tela de captura
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Click Button    ${BOTAO_NOVO_REGISTRO}

Dado que o usuário preenche a categoria
    [Arguments]    ${categoria}
    Input Text    ${CAMPO_CATEGORIA}    ${categoria}

E envia a foto do objeto
    Choose File    ${INPUT_FOTO_OBJETO}    C:/tmp/foto_objeto.jpg

E envia a foto do local
    Choose File    ${INPUT_FOTO_LOCAL}    C:/tmp/foto_local.jpg

Quando solicitar o salvamento do registro
    Click Button    ${BOTAO_SALVAR}

Quando ocorrer falha no salvamento
    Click Button    ${BOTAO_SALVAR}

Então a tela de confirmação deve estar visível
    Wait Until Element Is Visible    ${TELA_CONFIRMACAO}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_FEEDBACK}    ${mensagem}

E retornar para a tela principal
    Click Button    ${BOTAO_VOLTAR}

Então a tela principal deve estar visível
    Wait Until Element Is Visible    ${BOTAO_NOVO_REGISTRO}

E fecha o navegador
    Close Browser