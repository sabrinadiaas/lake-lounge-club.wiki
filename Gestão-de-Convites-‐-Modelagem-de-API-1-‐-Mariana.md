# Análise de Valor de Borda
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites` \
\
Partições de Equivalência - Limite Mensal de Convites 

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Quantidade abaixo do limite | Titular com 3 convites emitidos no mês corrente | Convite emitido com sucesso |
| P2 | Limite exato (Borda) | Titular solicitando a emissão do convite 4 (limite máximo) | Convite emitido com sucesso |
| P3 | Quantidade acima do limite | Titular tentando a emissão do convite 5 no mesmo mês | Limite mensal de convites excedido |