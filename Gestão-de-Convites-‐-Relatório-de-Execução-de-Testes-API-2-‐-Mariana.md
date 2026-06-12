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

IMAGEM

### CT02 - Inadimplência de Plano
*   **Resultado esperado:** 403 - Bloqueado: Mensalidade em atraso
*   **Resultado obtido:** 403 - Bloqueado: Mensalidade em atraso
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

IMAGEM

### CT03 - Pendência Interna
*   **Resultado esperado:** 403 - Bloqueado: Pendências financeiras no clube
*   **Resultado obtido:** 403 - Bloqueado: Pendências financeiras no clube
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

IMAGEM

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 0 | 0 | 0 |

## Conclusão
A conclusão é...