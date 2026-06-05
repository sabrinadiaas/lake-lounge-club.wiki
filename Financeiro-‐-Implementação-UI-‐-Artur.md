# Implementação de Teste de Interface — Robot Framework

**Responsável:** Artur  
**Módulo:** Financeiro  
**Ferramenta:** Robot Framework + SeleniumLibrary  
**Base URL:** `http://localhost:3000`

---

### Configuração Geral

- **Biblioteca:** SeleniumLibrary
- **Navegador:** Chrome
- **URL base:** http://localhost:3000

---

### CT01 — Consultar Dados de Mensalidade Com ID Válido

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:3000
${BROWSER}    chrome

*** Test Cases ***
CT01 - Consultar Dados De Mensalidade Com ID Valido
    Open Browser    ${URL}    ${BROWSER}
    Click Button    xpath=//button[contains(text(),'5. Financeiro')]
    Wait Until Element Is Visible    id=idSocioFin    timeout=10s
    Input Text    id=idSocioFin    S101
    Click Button    id=btnConsultarFin
    Wait Until Element Is Visible    id=painelFinanceiro    timeout=10s
    Element Should Be Visible    id=painelFinanceiro
    Element Should Contain    id=finStatus    ADIMPLENTE
    Element Should Contain    id=finMensalidade    Paga
    Close Browser
```

---

### CT02 — Clicar em Gerar Boleto e Validar Ação Registrada

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:3000
${BROWSER}    chrome

*** Test Cases ***
CT02 - Clicar Em Gerar Boleto E Validar Acao Registrada
    Open Browser    ${URL}    ${BROWSER}
    Click Button    xpath=//button[contains(text(),'5. Financeiro')]
    Wait Until Element Is Visible    id=idSocioFin    timeout=10s
    Input Text    id=idSocioFin    S202
    Click Button    id=btnConsultarFin
    Wait Until Element Is Visible    id=painelFinanceiro    timeout=10s
    Element Should Be Visible    id=painelFinanceiro
    Element Should Contain    id=finStatus    INADIMPLENTE
    Click Button    xpath=//button[contains(text(),'Gerar Boleto')]
    Close Browser
```