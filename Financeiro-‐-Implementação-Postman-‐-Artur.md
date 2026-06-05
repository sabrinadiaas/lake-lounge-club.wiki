# Implementação de Teste de API no Postman

**Responsável:** Artur  
**Módulo:** Financeiro  
**Base URL:** `http://localhost:3000`

---

### Configuração Geral da Requisição

- **Método:** `GET`
- **Endpoint:** `/api/financeiro/:idSocio`
- **Headers:**
  - `Content-Type: application/json`

---

### Caso de Teste 01 — Sócio Adimplente (P1)

**URL da Requisição:** `GET http://localhost:3000/api/financeiro/S101`

**Scripts de Teste (Aba "Tests" do Postman):**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Status financeiro deve ser ADIMPLENTE", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("ADIMPLENTE");
});

pm.test("Resposta deve conter mensalidadeAtual", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("mensalidadeAtual");
});
```

---

### Caso de Teste 02 — Sócio Inadimplente (P2)

**URL da Requisição:** `GET http://localhost:3000/api/financeiro/S202`

**Scripts de Teste:**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Status financeiro deve ser INADIMPLENTE", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("INADIMPLENTE");
});

pm.test("Mensalidade atual deve indicar Vencida", function () {
    var json = pm.response.json();
    pm.expect(json.mensalidadeAtual).to.eql("Vencida");
});
```

---

### Caso de Teste 03 — ID Inexistente (P3)

**URL da Requisição:** `GET http://localhost:3000/api/financeiro/S999`

**Scripts de Teste:**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro para sócio não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Sócio não encontrado");
});
```

---

### Caso de Teste 04 — ID com Formato Inválido (P4)

**URL da Requisição:** `GET http://localhost:3000/api/financeiro/@@##`

**Scripts de Teste:**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro para ID não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Sócio não encontrado");
});
```