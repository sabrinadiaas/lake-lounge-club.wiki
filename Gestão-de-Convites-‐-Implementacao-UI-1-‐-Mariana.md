# Implementação de Teste de Interface 1 (Robot Framework)
**Responsável:** Mariana \
**Módulo:** Gestão de Convites

### Criar Convites
Este arquivo testa a interface da tela onde o sócio preenche o formulário para gerar um novo convite.

### Código Fonte (`convites.robot`)

```robot
*** Settings ***
Documentation     Suite de Testes de UI: Emissão de Novos Convites
Library           SeleniumLibrary

*** Variables ***
${URL_CRIAR}         http://localhost:3000/convites/novo    # Ajuste para a URL local do projeto
${BROWSER}           chrome
${INPUT_NOME}        id=nome-convidado
${INPUT_DATA}        id=data-evento
${SELECT_TIPO}       id=tipo-ingresso
${BOTAO_GERAR}       id=btn-gerar-convite
${ALERTA_SUCESSO}    class=alert-success
${ALERTA_ERRO}       class=alert-danger

*** Test Cases ***
CT01 — Emissão de Convite com Sucesso
    [Documentation]    Testa a criação de um convite válido com saldo disponível.
    Abrir Tela De Cadastro De Convite
    Preencher Nome Do Convidado    Ana Júlia Ribeiro
    Preencher Data Do Evento       25/11/2026
    Selecionar Tipo De Ingresso    Pista
    Clicar No Botão Gerar Convite
    Wait Until Element Is Visible  ${ALERTA_SUCESSO}    timeout=5s
    Element Text Should Contain    ${ALERTA_SUCESSO}    Convite gerado com sucesso!
    [Teardown]    Close Browser

CT02 — Bloqueio por Falta de Saldo
    [Documentation]    Testa o bloqueio quando o usuário não possui mais saldo de convites.
    # Nota: Para este teste rodar na UI, o ambiente de teste deve simular um usuário sem saldo
    Abrir Tela De Cadastro De Convite
    Preencher Nome Do Convidado    Bruno Henrique Santos
    Preencher Data Do Evento       25/11/2026
    Clicar No Botão Gerar Convite
    Wait Until Element Is Visible  ${ALERTA_ERRO}       timeout=5s
    Element Text Should Contain    ${ALERTA_ERRO}       limite máximo de convites deste mês
    [Teardown]    Close Browser

CT03 — Bloqueio por Data no Passado
    [Documentation]    Testa a validação de erro ao inserir uma data retroativa.
    Abrir Tela De Cadastro De Convite
    Preencher Nome Do Convidado    Clara Mendonça
    Preencher Data Do Evento       10/01/2024
    Clicar No Botão Gerar Convite
    Wait Until Element Is Visible  ${ALERTA_ERRO}       timeout=5s
    Element Text Should Contain    ${ALERTA_ERRO}       Não é possível emitir convites para datas passadas
    [Teardown]    Close Browser

*** Keywords ***
Abrir Tela De Cadastro De Convite
    Open Browser    ${URL_CRIAR}    ${BROWSER}
    Maximize Browser Window

Preencher Nome Do Convidado
    [Arguments]    ${nome}
    Input Text     ${INPUT_NOME}    ${nome}

Preencher Data Do Evento
    [Arguments]    ${data}
    Input Text     ${INPUT_DATA}    ${data}

Selecionar Tipo De Ingresso
    [Arguments]    ${opcao}
    Select From List By Label    ${SELECT_TIPO}    ${opcao}

Clicar No Botão Gerar Convite
    Click Element    ${BOTAO_GERAR}
```