| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TF4 |
| **Nome do Teste** | Controle - Limite de geração de convite no último dia do mês |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | RF06 / F (Convite não usado permanece válido) |
| **Pré-condições** | Sócio emite convite na borda do mês atual (ex: 31 de Março). |
| **Dados de Teste** | Data de Uso = 01 de Abril (Borda temporal ultrapassada). |
| **Passos para Execução** | 1. Emitir convite no último dia. <br> 2. Convidado tenta usar no 1º dia do mês seguinte. |
| **Resultado Esperado** | O sistema deve negar a entrada (expiração automática na virada do mês). |