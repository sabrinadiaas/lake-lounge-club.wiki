# Tabela de Decisão
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` \
\
Partições de Equivalência - Status Financeiro do Titular
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Titular Regularizado | Mensalidade em dia e sem pendências na bilheteria | Convite emitido com sucesso |
| P2 | Inadimplência de Plano | Mensalidade em atraso e sem pendências na bilheteria | Bloqueado: Mensalidade em atraso |
| P3 | Pendência Interna | Mensalidade em dia e com débitos na bilheteria | Bloqueado: Pendências financeiras no clube |