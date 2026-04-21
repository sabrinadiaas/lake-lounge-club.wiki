# Caso de Teste: T6 - Limite Máximo de Convites

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T6 |
| **Nome do Teste** | Validação do limite máximo de convites mensais |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | RF05 / RdN02 |
| **Pré-condições** | Sócio adimplente com 3 convites já emitidos no mês. |
| **Dados de Teste** | Emissão de +1 convite (Total = 4). |
| **Passos para Execução** | 1. Aceder à área de convites no app. <br> 2. Solicitar a geração do 4º convite. |
| **Resultado Esperado** | O sistema deve permitir a geração, atingindo o limite máximo permitido. |