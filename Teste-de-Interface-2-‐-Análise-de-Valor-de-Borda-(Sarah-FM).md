## Modelagem de Teste Web — Análise de Valor de Borda

### Interface
<img width="1864" height="995" alt="INTERFACE" src="https://github.com/user-attachments/assets/e9b92994-1a2c-4b7a-aab1-3a2f15f1e581" />

### Valores de Borda

| Partição   | Faixa   | Válido?     | Valor mínimo | Valor mínimo +1 | Valor máximo -1 | Valor máximo           |
| ---------- | ------- | ----------- | ------------ | --------------- | --------------- | ---------------------- |
| P1 (1‑20)  | 1 a 20  | Sim       | 1            | 2               | 19              | 20                     |
| P2 (21‑24) | 21 a 24 | Condicional | 21           | 22              | 23              | 24                     |
| P3 (25‑∞)  | ≥ 25    | Não         | 25           | 26              | X               | 100 (valor arbitrário) |


### Casos de Teste Derivados dos Valores de Borda

| ID   | Idade | Comprovante | Resultado Esperado                                                         | Observação                                             |
| ---- | ----- | ----------- | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| BV01 | 1     | Não         | `201` — Dependente cadastrado com sucesso.                                 | Primeiro valor válido positivo                         |
| BV02 | 19    | Não         | `201` — Dependente cadastrado com sucesso.                                 | Último valor antes do limite 20                        |
| BV03 | 20    | Não         | `201` — Dependente cadastrado com sucesso.                                 | Limite superior da faixa 0‑20 (válido sem comprovante) |
| BV04 | 21    | Não         | `400` — Comprovante de ensino superior obrigatório para maiores de 21 anos | Limite inferior da faixa 21‑24 (exige comprovante)     |
| BV05 | 21    | Sim         | `201` — Dependente cadastrado com sucesso                                  | Mesmo limite, com comprovante                          |
| BV06 | 22    | Sim         | `201` — Dependente cadastrado com sucesso                                  | Valor interior da faixa com comprovante                |
| BV07 | 23    | Sim         | `201` — Dependente cadastrado com sucesso                                  | Valor interior da faixa com comprovante                |
| BV08 | 24    | Não         | `400` — Comprovante de ensino superior obrigatório para maiores de 21 anos | Limite superior da faixa 21‑24 sem comprovante         |
| BV09 | 24    | Sim         | `201` — Dependente cadastrado com sucesso                                  | Limite superior com comprovante                        |
| BV10 | 25    | Não         | `400` — Idade máxima permitida excedida (24 anos)                          | Limite inferior da faixa inválida (25)                 |
| BV11 | 25    | Sim         | `400` — Idade máxima permitida excedida (24 anos)                          | Mesmo valor com comprovante – ainda inválido           |
| BV12 | 26    | Não         | `400` — Idade máxima permitida excedida (24 anos)                          | Primeiro valor após o limite (off‑point superior)      |
| BV13 | 100   | Não         | `400` — Idade máxima permitida excedida (24 anos)                          | Valor alto arbitrário                                  |

## Implementação — Robot Framework (BVA)
### Suite de Teste — dependentes_bva.robot

``` robot
*** Settings ***
Documentation       Testes de Análise de Valor de Borda (BVA) para o campo idade
Library             SeleniumLibrary
Suite Setup         Abrir navegador e acessar tela de dependentes
Suite Teardown      Fechar navegador
Test Teardown       Limpar formulário

*** Variables ***
${URL}                      http://localhost:3000
${BROWSER}                  firefox
${DELAY}                    0.5s
${INPUT_ID_SOCIO}           id=idSocioDep
${INPUT_NOME_DEP}           id=nomeDep
${INPUT_IDADE_DEP}          id=idadeDep
${CHECK_COMPROVANTE}        id=comprovanteDep
${BOTAO_CADASTRAR}          id=btnCadastrarDep
${AREA_MENSAGEM}            id=msgDep
${MENU_DEPENDENTES}         xpath=//button[contains(text(),'4. Dependentes')]

*** Test Cases ***
BV01 - Idade 1
   [Documentation]    Primeiro valor positivo válido
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA03    idade=1    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV02 - Idade 19
   [Documentation]    Valor antes do limite 20
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA04    idade=19    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV03 - Idade 20 (limite da P1)
   [Documentation]    Limite superior da faixa 0‑20 (válido sem comprovante)
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA05    idade=20    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV04 - Idade 21 sem comprovante
   [Documentation]    Limite inferior da P2 – exige comprovante
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA06    idade=21    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Comprovante de ensino superior obrigatório para maiores de 21 anos

BV05 - Idade 21 com comprovante
   [Documentation]    Limite inferior da P2 – com comprovante (válido)
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA07    idade=21    comprovante=Sim
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV06 - Idade 22 com comprovante
   [Documentation]    Valor interior da P2
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA08    idade=22    comprovante=Sim
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV07 - Idade 23 com comprovante
   [Documentation]    Valor interior da P2
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA09    idade=23    comprovante=Sim
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV08 - Idade 24 sem comprovante
   [Documentation]    Limite superior da P2 – exige comprovante
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA10    idade=24    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Comprovante de ensino superior obrigatório para maiores de 21 anos

BV09 - Idade 24 com comprovante
   [Documentation]    Limite superior da P2 com comprovante (válido)
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA11    idade=24    comprovante=Sim
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Dependente cadastrado com sucesso

BV10 - Idade 25 sem comprovante
   [Documentation]    Limite inferior da faixa inválida (25 anos)
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA12    idade=25    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Idade máxima permitida excedida (24 anos)

BV11 - Idade 25 com comprovante
   [Documentation]    Mesmo valor com comprovante – ainda inválido
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA13    idade=25    comprovante=Sim
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Idade máxima permitida excedida (24 anos)

BV12 - Idade 26 sem comprovante
   [Documentation]    Primeiro valor após o limite (off‑point superior)
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA14    idade=26    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Idade máxima permitida excedida (24 anos)

BV13 - Idade 100 sem comprovante
   [Documentation]    Valor alto arbitrário
   Dado que o usuário preenche os dados do dependente
   ...    id_socio=S101    nome=BVA15    idade=100    comprovante=Não
   Quando solicitar o cadastro
   Então deve exibir a mensagem    Idade máxima permitida excedida (24 anos)

*** Keywords ***
Abrir navegador e acessar tela de dependentes
   Open Browser    ${URL}    ${BROWSER}
   Maximize Browser Window
   Set Selenium Speed    ${DELAY}
   Wait Until Page Contains Element    ${MENU_DEPENDENTES}    timeout=10s
   Click Element    ${MENU_DEPENDENTES}
   Wait Until Page Contains Element    ${INPUT_ID_SOCIO}    timeout=5s

Fechar navegador
   Close Browser

Limpar formulário
   Input Text    ${INPUT_ID_SOCIO}    ${EMPTY}
   Input Text    ${INPUT_NOME_DEP}    ${EMPTY}
   Input Text    ${INPUT_IDADE_DEP}    ${EMPTY}
   Unselect Checkbox    ${CHECK_COMPROVANTE}
   Run Keyword And Ignore Error    Wait Until Element Is Not Visible    ${AREA_MENSAGEM}    timeout=2s

Dado que o usuário preenche os dados do dependente
   [Arguments]    ${id_socio}    ${nome}    ${idade}    ${comprovante}
   Input Text    ${INPUT_ID_SOCIO}    ${id_socio}
   Input Text    ${INPUT_NOME_DEP}    ${nome}
   Input Text    ${INPUT_IDADE_DEP}    ${idade}
   Run Keyword If    '${comprovante}' == 'Sim'    Select Checkbox    ${CHECK_COMPROVANTE}
   ...    ELSE    Unselect Checkbox    ${CHECK_COMPROVANTE}

Quando solicitar o cadastro
   Click Button    ${BOTAO_CADASTRAR}
   Wait Until Element Is Visible    ${AREA_MENSAGEM}    timeout=5s

Então deve exibir a mensagem
   [Arguments]    ${mensagem_esperada}
   Element Text Should Be    ${AREA_MENSAGEM}    ${mensagem_esperada}

```
## Resultados da Execução

### Ambiente de Testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Robot Framework       |
| Biblioteca       | SeleniumLibrary       |
| Navegador        | Firefox               |
| Ambiente         | Localhost             |
| URL              | http://localhost:3000 |
| Data de execução | 03/06/2026            |

### Evidências dos Casos de Teste

| ID   | Resultado Esperado                                                         | Status Esperado | Observação |
| ---- | -------------------------------------------------------------------------- | --------------- | ---------- |
| BV01 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV02 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV03 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV04 | `400` — Comprovante de ensino superior obrigatório para maiores de 21 anos | ✅               |            |
| BV05 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV06 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV07 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV08 | `400` — Comprovante de ensino superior obrigatório para maiores de 21 anos | ✅               |            |
| BV09 | `201` — Dependente cadastrado com sucesso                                  | ✅               |            |
| BV10 | `400` — Idade máxima permitida excedida (24 anos)                          | ✅               |            |
| BV11 | `400` — Idade máxima permitida excedida (24 anos)                          | ✅               |            |
| BV12 | `400` — Idade máxima permitida excedida (24 anos)                          | ✅               |            |
| BV13 | `400` — Idade máxima permitida excedida (24 anos)                          | ✅               |            |

### Arquivos de Evidência da Execução
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo       | Descrição                               | Link                  |
| ------------- | --------------------------------------- | --------------------- |
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/user-attachments/files/28569264/report.html) |
| `log.html`    | Log detalhado da execução dos testes    | [Abrir log.html](https://github.com/user-attachments/files/28569459/log.html)    |
| `output.xml`  | Resultado bruto da execução dos testes  | [Abrir output.xml](https://github.com/user-attachments/files/28569574/output.xml)  |

Comando de execução utilizado

```bash
robot dependentes_bva.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 13              | 13        | 0          |

### Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro de dependentes, sem divergências entre os resultados esperados e os resultados obtidos.