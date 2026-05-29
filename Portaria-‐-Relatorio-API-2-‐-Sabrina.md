# Relatório de Execução de Testes — API de Portaria

**Responsável:** Sabrina
**Endpoint testado:** `POST /api/portaria/validar`

## Ambiente de testes
*   **Ferramenta:** Postman
*   **Ambiente:** Local (localhost)
*   **Base URL:** http://localhost:3000
*   **Data de execução:** 29/05/2026

---

## Casos de Teste e Evidências

### CT01 — Leitura com Código Vazio
*   **Resultado esperado:** 400 Bad Request — Mensagem informando que o código é obrigatório.
*   **Resultado obtido:** 400 Bad Request — O sistema barrou a requisição corretamente.
*   **Status:** Aprovado ✅
*   **Evidência (Response Body - Postman):**

<img width="738" height="211" alt="Captura de tela 2026-05-29 180026" src="https://github.com/user-attachments/assets/2b012d3e-06c0-4abd-9116-40466807ad7f" />
<img width="731" height="180" alt="Captura de tela 2026-05-29 180801" src="https://github.com/user-attachments/assets/7e1c3837-4011-492f-b777-c27a68b74ccd" />


### CT02 — Leitura de Código Inexistente
* **Resultado esperado:** 404 Not Found — Mensagem informando que o código não foi encontrado.
* **Resultado obtido:** 404 Not Found — O sistema não localizou o código e respondeu corretamente.
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**

<img width="736" height="178" alt="Captura de tela 2026-05-29 180100" src="https://github.com/user-attachments/assets/f50597b0-400c-4510-ba78-e822cdec086e" />
<img width="732" height="188" alt="Captura de tela 2026-05-29 180717" src="https://github.com/user-attachments/assets/818a30ee-b4f5-427d-ab12-85e0f47777e2" />

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

