# Relatório de Execução de Testes — API Financeiro

**Responsável:** Artur  
**Endpoint testado:** `GET /api/financeiro/:idSocio`

---

## Ambiente de testes

- **Ferramenta:** Postman
- **Ambiente:** Local (localhost)
- **Base URL:** http://localhost:3000
- **Data de execução:** 05/06/2026

---

## Casos de Teste e Evidências

### CT01 — Consulta de sócio adimplente

- **Resultado esperado:** 200 OK — status: "ADIMPLENTE"
- **Resultado obtido:** 200 OK — status: "ADIMPLENTE"
- **Status:** Aprovado ✅

<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 51 41 PM" src="https://github.com/user-attachments/assets/bfed516f-e7bc-4f7d-99e0-01ef1488317c" />
<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 51 41 PM" src="https://github.com/user-attachments/assets/bfed516f-e7bc-4f7d-99e0-01ef1488317c" />

---

### CT02 — Consulta de sócio inadimplente

- **Resultado esperado:** 200 OK — status: "INADIMPLENTE"
- **Resultado obtido:** 200 OK — status: "INADIMPLENTE"
- **Status:** Aprovado ✅

<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 51 58 PM" src="https://github.com/user-attachments/assets/5939e614-3f3f-488d-a0db-bc631711d94e" />
<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 51 58 PM" src="https://github.com/user-attachments/assets/5939e614-3f3f-488d-a0db-bc631711d94e" />


---

### CT03 — ID inexistente

- **Resultado esperado:** 404 Not Found — Sócio não encontrado
- **Resultado obtido:** 404 Not Found — Sócio não encontrado
- **Status:** Aprovado ✅

<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 52 16 PM" src="https://github.com/user-attachments/assets/6f40aaaf-b5ff-472c-af0d-335f43a34db1" />
<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 52 16 PM" src="https://github.com/user-attachments/assets/6f40aaaf-b5ff-472c-af0d-335f43a34db1" />


---

### CT04 — ID com formato inválido

- **Resultado esperado:** 404 Not Found — Sócio não encontrado
- **Resultado obtido:** 404 Not Found — Sócio não encontrado
- **Status:** Aprovado ✅

<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 50 27 PM" src="https://github.com/user-attachments/assets/f99749cf-f803-47ec-b05c-7721d6f4478d" />
<img width="958" height="159" alt="Screenshot 2026-06-05 at 3 50 27 PM" src="https://github.com/user-attachments/assets/f99749cf-f803-47ec-b05c-7721d6f4478d" />


---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |