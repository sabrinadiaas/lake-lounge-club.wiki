| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T15 |
| **Nome do Teste** | Invalidar convite impresso mas não utilizado no mês |
| **Técnica Utilizada** | Partição de Equivalência |
| **Requisito / Falha** | Requisito de Validade Não Cumulativa |
| **Pré-condições** | Virada de mês no sistema. |
| **Dados de Teste** | Convites ativos do mês X transitando para o mês Y. |
| **Passos para Execução** | 1. Verificar banco de dados no dia 01 do novo mês. |
| **Resultado Esperado** | Status dos convites do mês anterior atualizados para "Expirado/Inválido". |