# Tabela de Decisão
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` 

### Partições de Equivalência - Status Financeiro do Titular
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Titular Regularizado | Mensalidade em dia e sem pendências na bilheteria | Convite emitido com sucesso |
| P2 | Inadimplência de Plano | Mensalidade em atraso e sem pendências na bilheteria | Bloqueado: Mensalidade em atraso |
| P3 | Pendência Interna | Mensalidade em dia e com débitos na bilheteria | Bloqueado: Pendências financeiras no clube |
***
### Casos de Teste 
**CT01 - Partição P1: Titular Regularizado**

```json
{
  "titularId": 67890,
  "nomeConvidado": "Bruno Alves",
  "cpfConvidado": "222.333.444-55",
  "mensalidadeEmDia": true,
  "possuiPendenciaBilheteria": false
}
```
**Resultado esperado:** Convite emitido com sucesso

**CT02 - Partição P2: Inadimplência de Plano**

```json
{
  "titularId": 67890,
  "nomeConvidado": "Juliana Lima",
  "cpfConvidado": "555.666.777-88",
  "mensalidadeEmDia": false,
  "possuiPendenciaBilheteria": false
}
```
**Resultado esperado:** Bloqueado: Mensalidade em atraso

**CT03 - Partição P3: Pendência Interna**

```json
{
  "titularId": 67890,
  "nomeConvidado": "Ricardo Santos",
  "cpfConvidado": "999.888.777-66",
  "mensalidadeEmDia": true,
  "possuiPendenciaBilheteria": true
}
```
**Resultado esperado:** Bloqueado: Pendências financeiras no clube