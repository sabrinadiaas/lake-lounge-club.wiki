# Documentação da API — Financeiro do Sócio

**Responsável:** Artur 
**Módulo:** Financeiro  
**Endpoint:** `GET /api/financeiro/:idSocio`

### Descrição

Este endpoint é responsável por consultar o status financeiro de um sócio do Lake Lounge Club, retornando informações sobre mensalidades, situação de adimplência e dados para geração de boleto.

---

### Requisição (Request)

**Método:** `GET`  
**URL:** `http://localhost:3000/api/financeiro/:idSocio`

**Headers:**

| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Parâmetro de rota:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| idSocio | string | ID único do sócio (ex: S101) |

---

### Respostas (Responses)

**200 — OK (Sócio Adimplente)**

Retornado quando o sócio existe e está com pagamentos em dia.

```json
{
  "idSocio": "S101",
  "nome": "Carlos Souza",
  "status": "adimplente",
  "mensalidade": {
    "valor": 350.00,
    "vencimento": "2026-06-10",
    "situacao": "pago"
  }
}
```

**200 — OK (Sócio Inadimplente)**

Retornado quando o sócio existe mas possui mensalidades em atraso.

```json
{
  "idSocio": "S202",
  "nome": "Ana Lima",
  "status": "inadimplente",
  "mensalidade": {
    "valor": 350.00,
    "vencimento": "2026-05-10",
    "situacao": "em atraso"
  }
}
```

**404 — Not Found (ID Inexistente)**

Retornado quando o ID informado não corresponde a nenhum sócio cadastrado.

```json
{
  "mensagem": "Sócio não encontrado"
}
```

**400 — Bad Request (Formato Inválido)**

Retornado quando o ID informado está em formato inválido.

```json
{
  "mensagem": "ID inválido"
}
```

**500 — Internal Server Error**

```json
{
  "status": "erro",
  "mensagem": "Erro interno do servidor"
}
```