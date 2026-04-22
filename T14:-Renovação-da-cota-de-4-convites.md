| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T14 |
| **Nome do Teste** | Verificação de renovação da cota de 4 convites no dia 01 |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | Requisito de Limite de Convites |
| **Pré-condições** | Sócio esgotou a cota de 4 convites no mês anterior. |
| **Dados de Teste** | Data do sistema = 01 do novo mês (Borda temporal). |
| **Passos para Execução** | 1. Acessar o perfil no dia 01. |
| **Resultado Esperado** | O saldo de convites disponíveis deve ser resetado para 4. |