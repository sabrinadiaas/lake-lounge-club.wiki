# Implementação de Teste de Interface (Robot Framework)

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)

Abaixo está o script de automação construído com Robot Framework e SeleniumLibrary para validar a tela de liberação de acesso da portaria.

### Código Fonte (`portaria.robot`)

```robot
*** Settings ***
Documentation    Testes de Interface da Tela de Portaria do Lake Lounge Club
Library          SeleniumLibrary

*** Variables ***
${URL}           http://localhost:3000/portaria.html
${BROWSER}       chrome
${INPUT_CODIGO}  id=codigo
${BTN_VALIDAR}   id=btn-validar
${MENSAGEM}      id=mensagem-retorno

*** Test Cases ***
Cenario 01: Validacao visual de acesso liberado
    [Documentation]    Testa se o sistema libera o acesso ao digitar o codigo de um socio adimplente.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Input Text      ${INPUT_CODIGO}    S101
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Acesso liberado    timeout=5s
    Close Browser

Cenario 02: Validacao visual de erro ao enviar campo vazio
    [Documentation]    Testa se o sistema exibe o alerta de erro quando o campo fica em branco.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Código é obrigatório    timeout=5s
    Close Browser