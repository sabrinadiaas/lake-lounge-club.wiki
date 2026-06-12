# Documentação da API - Status Financeiro
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` 

## Descrição
O objeto mapeia os sinalizadores booleanos de validação de crédito e adimplência interna para a execução lógica da árvore/tabela de decisão.

## Requisição
### Headers
**Content-Type:** `application/json`

### Query Params
Não se aplica (parâmetros enviados diretamente no corpo da requisição).

### Body da Requisição (JSON)
```json
{
  "titularId": "inteiro (ID único do membro titular)",
  "nomeConvidado": "string (Nome completo da pessoa convidada)",
  "cpfConvidado": "string (CPF formatado do convidado)",
  "mensalidadeEmDia": "booleano (Status de pagamento da mensalidade do clube)",
  "possuiPendenciaBilheteria": "booleano (Verificação de débitos em aberto no estabelecimento)"
}
```

### Respostas

**201 — Created**

**Descrição:** Retornado com sucesso quando as regras lógicas da tabela resultam em adimplência mútua (Mensalidade paga E nenhuma pendência na bilheteria).
```json
{
  "status": "sucesso",
  "mensagem": "Convite emitido com sucesso",
  "codigo": "CONVITE_CRIADO",
  "data": {
    "idConvite": 9873,
    "tokenAcesso": "Lounge-9f34-2026",
    "validade": "2026-06-30T23:59:59Z"
  }
}
```

**403 — Forbidden**

**Descrição:** Retornado quando há uma quebra nas políticas de concessão financeira do clube, resultando no bloqueio imediato da emissão devido a débitos ou atrasos do titular. 

**Response Body (JSON - Caso de Mensalidade em Atraso):**

```json
{
  "status": "erro",
  "mensagem": "Bloqueado: Mensalidade em atraso",
  "codigoErro": "MENSALIDADE_EM_ATRASO",
  "timestamp": "2026-06-12T12:15:00Z"
}
```

**Response Body (JSON - Caso de Débitos na Bilheteria):**

```json
{
  "status": "erro",
  "mensagem": "Bloqueado: Pendências financeiras no clube",
  "codigoErro": "PENDENCIA_FINANCEIRA_INTERNA",
  "timestamp": "2026-06-12T12:15:00Z"
}
```