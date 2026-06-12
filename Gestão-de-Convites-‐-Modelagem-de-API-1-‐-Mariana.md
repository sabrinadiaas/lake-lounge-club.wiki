# Análise de Valor de Borda
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` \
\
### Partições de Equivalência - Limite Mensal de Convites 

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Quantidade abaixo do limite | Titular com 3 convites emitidos no mês corrente | Convite emitido com sucesso |
| P2 | Limite exato (Borda) | Titular solicitando a emissão do convite 4 (limite máximo) | Convite emitido com sucesso |
| P3 | Quantidade acima do limite | Titular tentando a emissão do convite 5 no mesmo mês | Limite mensal de convites excedido |
***
### Casos de Teste 
**CT01 - Partição P1: Quantidade abaixo do limite**

```json
{
  "titularId": 12345,
  "nomeConvidado": "Carlos Silva",
  "cpfConvidado": "123.456.789-00",
  "quantidadeConvitesNoMes": 3
}
```
**Resultado esperado:** Convite emitido com sucesso

**CT02 - Partição P2: Limite exato (Borda)**

```json
{
  "titularId": 12345,
  "nomeConvidado": "Ana Souza",
  "cpfConvidado": "987.654.321-11",
  "quantidadeConvitesNoMes": 4
}
```
**Resultado esperado:** Convite emitido com sucesso

**CT03 - Partição P3: Quantidade acima do limite**

```json
{
  "titularId": 12345,
  "nomeConvidado": "Mariana Costa",
  "cpfConvidado": "111.222.333-44",
  "quantidadeConvitesNoMes": 5
}
```
**Resultado esperado:** Limite mensal de convites excedido