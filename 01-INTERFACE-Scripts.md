### Suíte de Teste — filtro.robot
```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela principal
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/principal
${BROWSER}             chrome

${INPUT_CATEGORIA}     id=txtCategoria
${BOTAO_SALVAR}        id=btnSalvarCategoria
${INPUT_FILTRO}        id=txtFiltroBusca
${BOTAO_FILTRAR}       id=btnFiltrar
${MENSAGEM_ALERTA}     id=lblMensagemAlerta
${LISTA_REGISTROS}     id=containerRegistros

*** Test Cases ***
CT01 - Deve cadastrar categoria com sucesso
    Dado que o usuário informa a categoria    Remédios
    Quando solicitar o salvamento da categoria
    Então o sistema deve apresentar a mensagem    Categoria cadastrada com sucesso.

CT02 - Deve validar nome da categoria obrigatório
    Dado que o usuário informa a categoria    ${EMPTY}
    Quando solicitar o salvamento da categoria
    Então o sistema deve apresentar a mensagem    Nome obrigatório.

CT03 - Deve filtrar itens por categoria existente
    Dado que o usuário informa a categoria    Chaves
    Quando solicitar o salvamento da categoria
    E preenche o campo de filtro com    Chaves
    E aciona a busca por filtro
    Então a tela deve exibir os itens correspondentes

CT04 - Deve exibir mensagem para filtro sem resultados
    Dado que o usuário informa a categoria    Chaves
    Quando solicitar o salvamento da categoria
    E preenche o campo de filtro com    Carteira
    E aciona a busca por filtro
    Então o sistema deve apresentar a mensagem    Nenhum item encontrado.

*** Keywords ***
Dado que o usuário acessa a tela principal
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa a categoria
    [Arguments]    ${categoria}
    Input Text    ${INPUT_CATEGORIA}    ${categoria}

Quando solicitar o salvamento da categoria
    Click Button    ${BOTAO_SAVAR}

E preenche o campo de filtro com
    [Arguments]    ${termo_busca}
    Input Text    ${INPUT_FILTRO}    ${termo_busca}

E aciona a busca por filtro
    Click Button    ${BOTAO_FILTRAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM_ALERTA}    ${mensagem_esperada}

Então a tela deve exibir os itens correspondentes
    Element Should Be Visible    ${LISTA_REGISTROS}

E fecha o navegador
    Close Browser
```