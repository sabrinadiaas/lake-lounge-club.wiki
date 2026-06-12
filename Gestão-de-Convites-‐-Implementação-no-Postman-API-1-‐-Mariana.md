# Implementação no Postman - Limite Mensal
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST http://localhost:8080/api/convites` 

## Configuração padrão da requisição 
### Headers
**Content-Type:** `application/json`

### Autenticação
Não aplicável (ou definir Bearer Token se exigido pela API)..


### Caso de Teste 01 — Quantidade abaixo do limite (3º Convite)

**Body (Request - JSON):**
```json
{ 
  "titularId": 12345,
  "nomeConvidado": "Carlos Silva",
  "cpfConvidado": "123.456.789-00",
  "quantidadeConvitesNoMes": 3 
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Convite emitido com sucesso");
});
```

### Caso de Teste 02 — Limite exato / Borda (4º Convite)

**Body (Request - JSON):**
```json
{ 
  "titularId": 12345,
  "nomeConvidado": "Ana Souza",
  "cpfConvidado": "987.654.321-11",
  "quantidadeConvitesNoMes": 4 
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso na borda", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Convite emitido com sucesso");
});
```

### Caso de Teste 03 — Quantidade acima do limite (5º Convite)

**Body (Request - JSON):**
```json
{ 
  "titularId": 12345,
  "nomeConvidado": "Mariana Costa",
  "cpfConvidado": "111.222.333-44",
  "quantidadeConvitesNoMes": 5 
}
```
**Testes (Tests - Postman):**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de limite excedido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Limite mensal de convites excedido");
});
```