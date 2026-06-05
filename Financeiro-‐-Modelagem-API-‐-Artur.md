# Modelagem de Teste de API — Particionamento de Equivalência

**Responsável:** [SeuNome]  
**Módulo:** Financeiro do Sócio  
**Endpoint:** `GET /api/financeiro/:idSocio`

Este documento descreve o planejamento dos testes para o endpoint financeiro do Lake Lounge Club, utilizando a técnica de Particionamento de Equivalência para garantir cobertura das classes válidas e inválidas.

---

### Teste de API 1 — Consulta de Status Financeiro (Classes Válidas)

**Técnica:** Partição de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| **P1** | Sócio Adimplente | ID válido de sócio com todas as mensalidades pagas | 200 — status: "adimplente" |
| **P2** | Sócio Inadimplente | ID válido de sócio com mensalidade(s) em atraso | 200 — status: "inadimplente" |

**CT01 — Partição P1 (Adimplente)**

- **Entrada:** `GET /api/financeiro/S101`
- **Resultado esperado:** `200 OK` com `"status": "adimplente"`

**CT02 — Partição P2 (Inadimplente)**

- **Entrada:** `GET /api/financeiro/S202`
- **Resultado esperado:** `200 OK` com `"status": "inadimplente"`

---

### Teste de API 2 — Consulta com IDs Inválidos (Classes Inválidas)

**Técnica:** Partição de Equivalência (Classes Inválidas)

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| **P3** | ID Inexistente | ID com formato correto mas não cadastrado no sistema | 404 — Sócio não encontrado |
| **P4** | ID com Formato Inválido | ID com caracteres especiais ou em branco | 400 — ID inválido |

**CT03 — Partição P3 (ID Inexistente)**

- **Entrada:** `GET /api/financeiro/S999`
- **Resultado esperado:** `404 Not Found` com `"mensagem": "Sócio não encontrado"`

**CT04 — Partição P4 (Formato Inválido)**

- **Entrada:** `GET /api/financeiro/@@##`
- **Resultado esperado:** `400 Bad Request` com `"mensagem": "ID inválido"`