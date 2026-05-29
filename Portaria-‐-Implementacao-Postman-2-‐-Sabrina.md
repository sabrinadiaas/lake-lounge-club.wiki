# Implementação de Teste no Postman (Tabela de Decisão)

**Responsável:** Sabrina

**Módulo:** Portaria

**Endpoint:** `POST http://localhost:3000/api/portaria/validar`

Este documento descreve a configuração das requisições e os scripts de automação de testes criados no Postman para o endpoint de validação da portaria, com foco em falhas de leitura.

---

### Configuração Geral da Requisição
*   **Método:** `POST`
*   **Headers:**
    *   `Content-Type: application/json`

---

### Caso de Teste 01 — Leitura com Código Vazio (Falha do Leitor)

**Corpo da Requisição (Body - JSON):**
```json
{ 
  "codigo": "" 
}
```
**Scripts de Teste (Aba "Tests" do Postman):**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Validar mensagem de campo obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Código é obrigatório");
});
```

### Caso de Teste 02 — Leitura de Código Inexistente
**Corpo da Requisição (Body - JSON):**
```json
{ 
  "codigo": "S999" 
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Validar mensagem de não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Código não encontrado");
});
```