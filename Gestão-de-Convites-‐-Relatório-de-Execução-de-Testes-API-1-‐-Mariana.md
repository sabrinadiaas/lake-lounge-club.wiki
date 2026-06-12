# Relatório de Execução de Testes — Limite Mensal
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

### CT01 — Quantidade abaixo do limite (3º Convite)
*   **Resultado esperado:** 201 - Convite emitido com sucesso
*   **Resultado obtido:** 201 - Convite emitido com sucesso
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

IMAGEM

### CT02 - Limite exato / Borda (4º Convite)
*   **Resultado esperado:** 201 - Convite emitido com sucesso
*   **Resultado obtido:** 201 - Convite emitido com sucesso
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

IMAGEM

### CT03 - Quantidade acima do limite (5º Convite)
*   **Resultado esperado:** 400 - Limite mensal de convites excedido
*   **Resultado obtido:** 400 - Limite mensal de convites excedido
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

IMAGEM

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 0 | 0 | 0 |

## Conclusão
A conclusão é...