# Implementação de Teste de API no Postman

**Responsável:** Sabrina
**Módulo:** Login
**Base URL:** `http://localhost:3000`

Este documento descreve a configuração das requisições e os scripts de automação de testes criados no Postman para o endpoint de autenticação.

---

### Configuração Geral da Requisição
*   **Método:** `POST`
*   **Endpoint:** `/api/login`
*   **Headers:**
    *   `Content-Type: application/json`

---

### Caso de Teste 01 — Autenticação com Sucesso (P1)

**Corpo da Requisição (Body - JSON):**
```json
{
  "email": "carlos@email.com",
  "senha": "123"
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar mensagem de sucesso no login", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

pm.test("Validar presença do idSocio no retorno", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("idSocio");
});
```

### Caso de Teste 02 — Validação de E-mail Inválido (P2)
**Corpo da Requisição (Body - JSON):**

```jason
{
  "email": "carlosemail.com",
  "senha": "123"
}
````
**Scripts de Teste (Aba "Tests" do Postman):**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para e-mail inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
```

### Caso de Teste 03 — Validação de Senha Curta (P3)
**Corpo da Requisição (Body - JSON):**

```json
{
  "email": "carlos@email.com",
  "senha": "1"
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para senha curta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
```