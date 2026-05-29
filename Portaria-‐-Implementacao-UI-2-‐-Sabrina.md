# Implementação de Teste de Interface 2 (Robot Framework)

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)

Abaixo encontra-se o script de automação construído com Robot Framework e SeleniumLibrary. Este script foi desenvolvido para executar os 4 cenários mapeados na Tabela de Decisão, validando as regras de negócio e o comportamento da interface do recepcionista.

### Código Fonte (`portaria2.robot`)

```robot
*** Settings ***
Documentation    Testes de Interface da Tela de Portaria (Tabela de Decisão 2)
Library          SeleniumLibrary

*** Variables ***
${URL}           http://localhost:3000/
${BROWSER}       chrome
${BTN_MENU}      id=menu-portaria
${INPUT_CODIGO}  id=codigo
${BTN_VALIDAR}   id=btn-validar
${MENSAGEM}      id=mensagem-retorno

*** Test Cases ***
CT01: Validacao de Acesso Liberado
    [Documentation]    Testa a liberacao de acesso com um codigo valido e socio adimplente.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BTN_MENU}    timeout=5s
    Click Element    ${BTN_MENU}
    Wait Until Element Is Visible    ${INPUT_CODIGO}    timeout=5s
    Input Text    ${INPUT_CODIGO}    S101
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Acesso liberado    timeout=5s
    Close Browser

CT02: Validacao de Campo Vazio
    [Documentation]    Testa o comportamento do sistema ao enviar o campo de codigo vazio.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BTN_MENU}    timeout=5s
    Click Element    ${BTN_MENU}
    Wait Until Element Is Visible    ${BTN_VALIDAR}    timeout=5s
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Código é obrigatório    timeout=5s
    Close Browser

CT03: Validacao de Codigo Inexistente
    [Documentation]    Testa a mensagem de erro ao inserir um codigo que nao existe no banco.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BTN_MENU}    timeout=5s
    Click Element    ${BTN_MENU}
    Wait Until Element Is Visible    ${INPUT_CODIGO}    timeout=5s
    Input Text    ${INPUT_CODIGO}    S999
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Código não encontrado    timeout=5s
    Close Browser

CT04: Validacao de Socio Inadimplente
    [Documentation]    Testa o bloqueio de acesso para um socio com mensalidade em atraso.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BTN_MENU}    timeout=5s
    Click Element    ${BTN_MENU}
    Wait Until Element Is Visible    ${INPUT_CODIGO}    timeout=5s
    Input Text    ${INPUT_CODIGO}    S202
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Acesso bloqueado    timeout=5s
    Close Browser
```