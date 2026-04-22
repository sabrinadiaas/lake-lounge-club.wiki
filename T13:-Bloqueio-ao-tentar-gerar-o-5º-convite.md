| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T13 |
| **Nome do Teste** | Bloqueio automático ao tentar gerar o 5º convite |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | Requisito de Limite de Convites |
| **Pré-condições** | Sócio adimplente com 4 convites já emitidos. |
| **Dados de Teste** | Tentativa de emissão = +1 (Ultrapassando o limite da borda superior). |
| **Passos para Execução** | 1. Tentar gerar novo convite pelo app. |
| **Resultado Esperado** | Bloqueio da ação e mensagem: "Limite máximo atingido". |