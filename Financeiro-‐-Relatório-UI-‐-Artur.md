# Relatório de Execução de Testes de Interface — Tela Financeira

**Responsável:** [SeuNome]  
**Módulo:** Financeiro  
**Ferramenta:** Robot Framework + SeleniumLibrary

---

## Ambiente de testes

- **Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary
- **Navegador:** Chrome
- **Ambiente:** Local (localhost)
- **Base URL:** http://localhost:3000
- **Data de execução:** 05/06/2026

---

## Casos de Teste e Evidências

### CT01 — Consultar dados de mensalidade com ID válido

- **Resultado esperado:** Painel financeiro visível com status ADIMPLENTE e mensalidade Paga
- **Resultado obtido:** Painel financeiro visível com status ADIMPLENTE e mensalidade Paga
- **Status:** Aprovado ✅

<img width="1411" height="322" alt="Screenshot 2026-06-05 at 4 07 51 PM" src="https://github.com/user-attachments/assets/9be87dcb-43ef-4f23-a3e0-f0246416bb79" />


---

### CT02 — Clicar em "Gerar Boleto" e validar ação registrada

- **Resultado esperado:** Botão "Gerar Boleto" clicado com sucesso sem erros
- **Resultado obtido:** Botão "Gerar Boleto" clicado com sucesso sem erros
- **Status:** Aprovado ✅

<img width="1411" height="322" alt="Screenshot 2026-06-05 at 4 08 03 PM" src="https://github.com/user-attachments/assets/9b94541b-ccd0-4318-a170-0f0c1b569143" />


---

## Resumo geral da execução

<img width="880" height="685" alt="Screenshot 2026-06-05 at 4 06 48 PM" src="https://github.com/user-attachments/assets/6fdb9a9d-8147-41bc-aad7-17a6e05fdef9" />


---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |