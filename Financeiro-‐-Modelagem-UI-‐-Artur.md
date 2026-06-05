# Modelagem de Teste de Interface — Tela Financeira

**Responsável:** Artur  
**Módulo:** Financeiro do Sócio  
**Ferramentas:** Robot Framework + SeleniumLibrary  
**Interface:** Tela Financeira (http://localhost:3000)

---

### Teste UI 1 — Consulta de Mensalidade por ID Válido

**Técnica:** Partição de Equivalência

| Condição / Regra | CT01 |
|-----------------|------|
| **R1 — Aba Financeiro acessada** | S |
| **R2 — ID válido preenchido (S101)** | S |
| **R3 — Botão Consultar clicado** | S |
| **Resultado esperado** | Painel exibe status ADIMPLENTE e mensalidade Paga |

**CT01 — Visualização de dados financeiros com ID válido**

| Campo | Valor |
|-------|-------|
| ID do Sócio | S101 |
| Ação | Clicar em "Consultar" |

**Resultado esperado:** O painel financeiro deve ficar visível exibindo o status "ADIMPLENTE" e a mensalidade "Paga".

---

### Teste UI 2 — Geração de Boleto

**Técnica:** Partição de Equivalência

| Condição / Regra | CT02 |
|-----------------|------|
| **R1 — Aba Financeiro acessada** | S |
| **R2 — ID válido preenchido (S202)** | S |
| **R3 — Botão Consultar clicado** | S |
| **R4 — Botão "Gerar Boleto" clicado** | S |
| **Resultado esperado** | Ação de geração de boleto registrada com sucesso |

**CT02 — Clicar em "Gerar Boleto" e validar ação registrada**

| Campo | Valor |
|-------|-------|
| ID do Sócio | S202 |
| Ação | Clicar em "Consultar" e depois em "Gerar Boleto" |

**Resultado esperado:** O sistema deve processar o clique no botão "Gerar Boleto" sem erros, confirmando que a ação foi registrada.