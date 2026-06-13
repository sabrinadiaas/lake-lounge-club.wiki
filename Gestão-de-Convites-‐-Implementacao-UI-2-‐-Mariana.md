# Implementação de Teste de Interface 2 (Robot Framework)
**Responsável:** Mariana \
**Módulo:** Gestão de Convites

### Validar Convites
Este arquivo testa a interface da tela da recepção/portaria, onde o funcionário digita o código do convite apresentado pelo cliente.

### Código Fonte (`convites.robot`)

```robot
*** Settings ***
Documentation     Suite de Testes de UI: Validação de Convites na Portaria
Library           SeleniumLibrary

*** Variables ***
${URL_PORTARIA}       http://localhost:3000/portaria         # Ajuste para a URL local do projeto
${BROWSER}            chrome
${INPUT_CODIGO}       id=codigo-convite
${BOTAO_VALIDAR}      id=btn-validar-entrada
${MENSAGEM_STATUS}    id=status-mensagem-tela

*** Test Cases ***
CT03 — Validação de Convite Ativo (Sucesso)
    [Documentation]    Testa a liberação de entrada para um convite existente e ativo.
    Abrir Tela Da Portaria
    Inserir Código Do Convite       LLC-2026-9876
    Clicar No Botão Validar
    Wait Until Element Is Visible   ${MENSAGEM_STATUS}    timeout=5s
    Element Text Should Contain     ${MENSAGEM_STATUS}    Entrada liberada com sucesso
    [Teardown]    Close Browser

CT04 — Validação de Código Inexistente
    [Documentation]    Testa a tentativa de validar um código que não consta no banco de dados.
    Abrir Tela Da Portaria
    Inserir Código Do Convite       LLC-0000-0000
    Clicar No Botão Validar
    Wait Until Element Is Visible   ${MENSAGEM_STATUS}    timeout=5s
    Element Text Should Contain     ${MENSAGEM_STATUS}    Código de convite não encontrado
    [Teardown]    Close Browser

CT05 — Validação de Convite Expirado
    [Documentation]    Testa o bloqueio de entrada para um convite com data antiga.
    Abrir Tela Da Portaria
    Inserir Código Do Convite       LLC-2025-1122
    Clicar No Botão Validar
    Wait Until Element Is Visible   ${MENSAGEM_STATUS}    timeout=5s
    Element Text Should Contain     ${MENSAGEM_STATUS}    Este convite está expirado
    [Teardown]    Close Browser

*** Keywords ***
Abrir Tela Da Portaria
    Open Browser    ${URL_PORTARIA}    ${BROWSER}
    Maximize Browser Window

Inserir Código Do Convite
    [Arguments]    ${codigo}
    Input Text     ${INPUT_CODIGO}    ${codigo}

Clicar No Botão Validar
    Click Element    ${BOTAO_VALIDAR}
```