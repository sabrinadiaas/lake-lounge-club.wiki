# Modelagem de Teste Web — Tabela de Decisão

## Interface
<img width="1864" height="995" alt="INTERFACE" src="https://github.com/user-attachments/assets/e9b92994-1a2c-4b7a-aab1-3a2f15f1e581" />


## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | **Total testado** |
| ---------------- | ---- | ---- | ---- | ---- | ---- | ----------------- |
| R1 — ID de sócio preenchido | X | X | X | X | | X |
| R2 — Nome preenchido | X | X | X | X | X | X |
| R3 — Idade preenchida | X | X | X | X | | X |
| R3 — Idade maior ou igual a 25 | | X | | | | X |
| R4 — Idade entre 21 e 24 | | | X | X | | X |
| R5 — Possui comprovante de ensino superior | | | | X | | X |
| **Resultado esperado** | `201` — Dependente cadastrado com sucesso. | `400` — Idade máxima permitida excedida (24 anos). | `400` — Comprovante de ensino superior obrigatório para maiores de 21 anos. | `201` — Dependente cadastrado com sucesso. | `400` — Dados incompletos. | 5/5 |

## Casos de Teste Derivados da Tabela de Decisão

### CT01
| Campo | Valor |
| ----- | ----- |
| ID de Sócio | S101 |
| Nome | Jorge |
| Idade | 17 |
| Comprovante | |
**Resultado esperado:**
```
Dependente cadastrado com sucesso.
```

### CT02
| Campo | Valor |
| ----- | ----- |
| ID de Sócio | S202 |
| Nome | Jorge |
| Idade | 26 |
| Comprovante | Não |
**Resultado esperado:**
```
Idade máxima permitida excedida (24 anos).
```

### CT03
| Campo | Valor |
| ----- | ----- |
| ID de Sócio | S101 |
| Nome | Maria |
| Idade | 22 |
| Comprovante | Não |
**Resultado esperado:**
```
Comprovante de ensino superior obrigatório para maiores de 21 anos.
```

### CT04
| Campo | Valor |
| ----- | ----- |
| ID de Sócio | S101 |
| Nome | Bruce |
| Idade | 22 |
| Comprovante | Sim |
**Resultado esperado:**
```
Dependente cadastrado com sucesso.
```

### CT05
| Campo | Valor |
| ----- | ----- |
| ID de Sócio | |
| Nome | Noah |
| Idade | |
| Comprovante | |
**Resultado esperado:**
```
Dados incompletos.
```

---

# Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — `dependentes.robot`

```robot
*** Settings ***
Documentation       Testes automatizados para cadastro de dependentes - Lake Lounge Club
Library             SeleniumLibrary
Suite Setup         Abrir navegador e acessar tela de dependentes
Suite Teardown      Fechar navegador
Test Teardown       Limpar formulário

*** Variables ***
${URL}                      http://localhost:3000
${BROWSER}                  firefox
${DELAY}                    0.5s
${INPUT_ID_SOCIO}           id=idSocioDep
${INPUT_NOME_DEP}           id=nomeDep
${INPUT_IDADE_DEP}          id=idadeDep
${CHECK_COMPROVANTE}        id=comprovanteDep
${BOTAO_CADASTRAR}          id=btnCadastrarDep
${AREA_MENSAGEM}            id=msgDep
${MENU_DEPENDENTES}         xpath=//button[contains(text(),'4. Dependentes')]

*** Test Cases ***
CT01 - Cadastrar dependente menor de idade (sem comprovante)
    [Documentation]    Sócio S101, Jorge, 17 anos → sucesso
    Dado que o usuário preenche os dados do dependente
    ...    id_socio=S101    nome=Jorge    idade=17    comprovante=Não
    Quando solicitar o cadastro
    Então deve exibir a mensagem    Dependente cadastrado com sucesso

CT02 - Idade superior a 24 anos (inválida)
    [Documentation]    Sócio S202, Jorge, 26 anos → erro de idade máxima
    Dado que o usuário preenche os dados do dependente
    ...    id_socio=S202    nome=Jorge    idade=26    comprovante=Não
    Quando solicitar o cadastro
    Então deve exibir a mensagem    Idade máxima permitida excedida (24 anos)

CT03 - Idade entre 21 e 24 sem comprovante universitário
    [Documentation]    Sócio S101, Maria, 22 anos, sem comprovante → erro obrigatório
    Dado que o usuário preenche os dados do dependente
    ...    id_socio=S101    nome=Maria    idade=22    comprovante=Não
    Quando solicitar o cadastro
    Então deve exibir a mensagem    Comprovante de ensino superior obrigatório para maiores de 21 anos

CT04 - Idade entre 21 e 24 com comprovante universitário
    [Documentation]    Sócio S101, Bruce, 22 anos, com comprovante → sucesso
    Dado que o usuário preenche os dados do dependente
    ...    id_socio=S101    nome=Bruce    idade=22    comprovante=Sim
    Quando solicitar o cadastro
    Então deve exibir a mensagem    Dependente cadastrado com sucesso

CT05 - Dados obrigatórios ausentes (ID e idade vazios)
    [Documentation]    ID vazio, nome Noah, idade vazia → erro dados incompletos
    Dado que o usuário preenche os dados do dependente
    ...    id_socio=${EMPTY}    nome=Noah    idade=${EMPTY}    comprovante=Não
    Quando solicitar o cadastro
    Então deve exibir a mensagem    Dados incompletos

*** Keywords ***
Abrir navegador e acessar tela de dependentes
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Set Selenium Speed    ${DELAY}
    Wait Until Page Contains Element    ${MENU_DEPENDENTES}    timeout=10s
    Click Element    ${MENU_DEPENDENTES}
    Wait Until Page Contains Element    ${INPUT_ID_SOCIO}    timeout=5s

Fechar navegador
    Close Browser

Limpar formulário
    Input Text    ${INPUT_ID_SOCIO}    ${EMPTY}
    Input Text    ${INPUT_NOME_DEP}    ${EMPTY}
    Input Text    ${INPUT_IDADE_DEP}    ${EMPTY}
    Unselect Checkbox    ${CHECK_COMPROVANTE}
    Run Keyword And Ignore Error    Wait Until Element Is Not Visible    ${AREA_MENSAGEM}    timeout=2s

Dado que o usuário preenche os dados do dependente
    [Arguments]    ${id_socio}    ${nome}    ${idade}    ${comprovante}
    Input Text    ${INPUT_ID_SOCIO}    ${id_socio}
    Input Text    ${INPUT_NOME_DEP}    ${nome}
    Input Text    ${INPUT_IDADE_DEP}    ${idade}
    Run Keyword If    '${comprovante}' == 'Sim'    Select Checkbox    ${CHECK_COMPROVANTE}
    ...    ELSE    Unselect Checkbox    ${CHECK_COMPROVANTE}

Quando solicitar o cadastro
    Click Button    ${BOTAO_CADASTRAR}
    Wait Until Element Is Visible    ${AREA_MENSAGEM}    timeout=5s

Então deve exibir a mensagem
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${AREA_MENSAGEM}    ${mensagem_esperada}
```

## Execução dos Testes

```bash
robot dependentes.robot
```

---

# Resultados da Execução

## Ambiente de Testes

| Item | Valor |
| ---- | ----- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Firefox |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 03/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| ------------- | ------------------ | ---------------- | ------ |
| CT01 | Dependente cadastrado com sucesso. | Dependente cadastrado com sucesso | Aprovado |
| CT02 | Idade máxima permitida excedida (24 anos). | Idade máxima permitida excedida (24 anos) | Aprovado |
| CT03 | Comprovante de ensino superior obrigatório para maiores de 21 anos. | Comprovante de ensino superior obrigatório para maiores de 21 anos | Aprovado |
| CT04 | Dependente cadastrado com sucesso. | Dependente cadastrado com sucesso | Aprovado |
| CT05 | Dados incompletos. | Dados incompletos | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| ------- | --------- | ---- |
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/user-attachments/files/28565831/report.html) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/user-attachments/files/28565847/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/user-attachments/files/28565863/output.xml) |

**Comando de execução utilizado**
```bash
robot dependentes.robot
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5 | 5 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro de dependentes, sem divergências entre os resultados esperados e os resultados obtidos.
