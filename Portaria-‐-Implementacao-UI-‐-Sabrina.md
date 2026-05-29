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
${URL}           http://localhost:3000/
${BROWSER}       chrome
${BTN_MENU}      xpath=//button[@onclick="mudarAba('tab-portaria')"]
${INPUT_CODIGO}  id=codigoPortaria
${BTN_VALIDAR}   id=btnValidarPortaria
${MENSAGEM}      id=msgPortaria

*** Test Cases ***
Cenario 01: Validacao visual de acesso liberado
    [Documentation]    Testa se o sistema libera o acesso ao digitar o codigo de um socio adimplente.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Click Element                   ${BTN_MENU}
    Wait Until Element Is Visible   ${INPUT_CODIGO}    timeout=5s
    Input Text      ${INPUT_CODIGO}    S101
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Acesso liberado    timeout=5s
    Close Browser

Cenario 02: Validacao visual de erro ao enviar campo vazio
    [Documentation]    Testa se o sistema exibe o alerta de erro quando o campo fica em branco.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Click Element                   ${BTN_MENU}
    Wait Until Element Is Visible   ${BTN_VALIDAR}     timeout=5s
    Click Button    ${BTN_VALIDAR}
    Wait Until Element Contains    ${MENSAGEM}    Código é obrigatório    timeout=5s
    Close Browser
```