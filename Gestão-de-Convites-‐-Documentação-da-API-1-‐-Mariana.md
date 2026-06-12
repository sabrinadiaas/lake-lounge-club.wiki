# Documentação da API - Limite Mensal
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` 

## Descrição
O objeto enviado deve mapear o identificador do titular associado à quantidade atual de convites emitidos no respectivo mês para a análise das fronteiras de valor de borda.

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
  "quantidadeConvitesNoMes": "inteiro (Histórico de emissões no mês corrente)"
}
```

### Respostas

**201 — Created**

**Descrição:** Retornado com sucesso quando a quantidade de convites no mês ainda não estourou o limite máximo estipulado (válido para os cenários abaixo ou igual a 4 convites).

```json
{
  "status": "sucesso",
  "mensagem": "Convite emitido com sucesso",
  "codigo": "CONVITE_CRIADO",
  "data": {
    "idConvite": 9871,
    "tokenAcesso": "Lounge-7c89-2026",
    "validade": "2026-06-30T23:59:59Z"
}
```

**400 — Bad Request**

**Descrição:** Retornado quando o sistema identifica que o titular atingiu o teto da regra de negócio e tenta forçar a emissão do convite 5 dentro do mesmo período mensal.

```json
{
  "status": "erro",
  "mensagem": "Limite mensal de convites excedido",
  "codigoErro": "LIMITE_CONVITES_EXCEDIDO",
  "timestamp": "2026-06-12T12:15:00Z"
}
```