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

<img width="740" height="196" alt="Captura de tela 2026-05-29 170343" src="https://github.com/user-attachments/assets/943d682e-21e4-433a-9a32-f78c8e8d881e" />

### CT02 — E-mail em formato inválido
* **Resultado esperado:** 400 Bad Request — Email inválido
* **Resultado obtido:** 400 Bad Request — Email inválido
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**

<img width="734" height="181" alt="Captura de tela 2026-05-29 170239" src="https://github.com/user-attachments/assets/a3252761-961a-4eff-8f4d-87c2da6ea46b" />

### CT03 — Senha com comprimento insuficiente
* **Resultado esperado:** 400 Bad Request — Senha inválida
* **Resultado obtido:** 400 Bad Request — Senha inválida
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**

<img width="738" height="170" alt="Captura de tela 2026-05-29 170308" src="https://github.com/user-attachments/assets/f30f2350-b024-4c72-bf5e-9328392b8ded" />

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |