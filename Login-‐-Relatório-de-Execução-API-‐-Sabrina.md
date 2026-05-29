# Relatório de Execução de Testes — API de Login

**Responsável:** Sabrina
**Endpoint testado:** `POST /api/login`

## Ambiente de testes
*   **Ferramenta:** Postman
*   **Ambiente:** Local (localhost)
*   **Base URL:** http://localhost:3000
*   **Data de execução:** 29/05/2026

---

## Casos de Teste e Evidências

### CT01 — Login com credenciais válidas
*   **Resultado esperado:** 200 OK — Login realizado com sucesso
*   **Resultado obtido:** 200 OK — Login realizado com sucesso
*   **Status:** Aprovado ✅
*   **Evidência (Response Body - Postman):**

<img width="742" height="233" alt="Captura de tela 2026-05-29 181038" src="https://github.com/user-attachments/assets/2eb68cd3-6b91-4afe-adeb-54ec6e0ddb08" />
<img width="735" height="185" alt="Captura de tela 2026-05-29 181045" src="https://github.com/user-attachments/assets/32e50172-c7da-4d6c-ad74-cf042401f499" />

### CT02 — E-mail em formato inválido
* **Resultado esperado:** 400 Bad Request — Email inválido
* **Resultado obtido:** 400 Bad Request — Email inválido
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**

<img width="742" height="212" alt="Captura de tela 2026-05-29 181115" src="https://github.com/user-attachments/assets/a53830e0-aac2-4d20-ac2f-1ad2419b7f70" />
<img width="747" height="171" alt="Captura de tela 2026-05-29 181122" src="https://github.com/user-attachments/assets/caec6eff-5e2a-4562-a3b7-d37256032a48" />


### CT03 — Senha com comprimento insuficiente
* **Resultado esperado:** 400 Bad Request — Senha inválida
* **Resultado obtido:** 400 Bad Request — Senha inválida
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**

<img width="743" height="172" alt="Captura de tela 2026-05-29 181150" src="https://github.com/user-attachments/assets/3de8e2e8-20f9-461d-ad16-1362fa6767d3" />
<img width="742" height="165" alt="Captura de tela 2026-05-29 181157" src="https://github.com/user-attachments/assets/a0475be8-6258-41e8-86a7-9aae8b0fdd16" />

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |