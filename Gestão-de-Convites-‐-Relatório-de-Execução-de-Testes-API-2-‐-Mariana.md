# Relatório de Execução de Testes — Status Financeiro
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites`

## Ambiente de testes
*   **Ferramenta:** Postman
*   **Ambiente:** Local (localhost)
*   **Base URL:** http://localhost:3000
*   **Data de execução:** 12/06/2026

---

## Casos de Teste e Evidências

### CT01 — Titular Regularizado
*   **Resultado esperado:** 201 - Convite emitido com sucesso
*   **Resultado obtido:** 201 - Convite emitido com sucesso
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/770bcce7-7127-43a6-83c4-454469d4aad1" />

### CT02 - Inadimplência de Plano
*   **Resultado esperado:** 403 - Bloqueado: Mensalidade em atraso
*   **Resultado obtido:** 403 - Bloqueado: Mensalidade em atraso
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/a208f3e0-4ea9-4370-881f-baf79fb759a1" />

### CT03 - Pendência Interna
*   **Resultado esperado:** 403 - Bloqueado: Pendências financeiras no clube
*   **Resultado obtido:** 403 - Bloqueado: Pendências financeiras no clube
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/442feb18-ecb8-465c-abb3-d49b2519e0fe" />

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

## Conclusão
A conclusão mudou positivamente, porque os testes agora estão passando (Passed) com sucesso.
O problema anterior (onde tudo retornava 400 com "Dados incompletos") foi resolvido. A API agora está processando os dados corretamente e respondendo com os códigos de estado e mensagens de erro de negócio esperadas para cada cenário.