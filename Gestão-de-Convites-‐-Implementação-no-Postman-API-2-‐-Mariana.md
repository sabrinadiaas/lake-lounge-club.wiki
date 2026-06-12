# Implementação no Postman - Status Financeiro
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST http://localhost:8080/api/convites` 

## Configuração padrão da requisição 
### Headers
**Content-Type:** `application/json`

### Autenticação
Não aplicável (ou definir Bearer Token se exigido pela API)..


### Caso de Teste 01 — Titular Regularizado
**Body (Request - JSON):**
```json
{ 
  "titularId": 67890,
  "nomeConvidado": "Bruno Alves",
  "cpfConvidado": "222.333.444-55",
  "mensalidadeEmDia": true,
  "possuiPendenciaBilheteria": false 
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso para titular regular", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Convite emitido com sucesso");
});
```

### Caso de Teste 02 — Inadimplência de Plano

**Body (Request - JSON):**
```json
{ 
  "titularId": 67890,
  "nomeConvidado": "Juliana Lima",
  "cpfConvidado": "555.666.777-88",
  "mensalidadeEmDia": false,
  "possuiPendenciaBilheteria": false
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de erro de mensalidade", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Bloqueado: Mensalidade em atraso");
});
```

### Caso de Teste 03 — Pendência Interna
**Body (Request - JSON):**
```json
{ 
  "titularId": 67890,
  "nomeConvidado": "Ricardo Santos",
  "cpfConvidado": "999.888.777-66",
  "mensalidadeEmDia": true,
  "possuiPendenciaBilheteria": true 
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de erro de pendencia interna", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Bloqueado: Pendências financeiras no clube");
});
```