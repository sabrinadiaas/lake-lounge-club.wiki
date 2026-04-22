| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TF1 |
| **Nome do Teste** | Controle - Falha por liberação sem resposta da API |
| **Técnica Utilizada** | Tabela de Decisão |
| **Requisito / Falha** | F (Validação pula por limite de tempo na API) |
| **Pré-condições** | Sócio escaneia carteirinha em momento de instabilidade de rede. |
| **Dados de Teste** | Leitura OK = V; Resposta da API de Adimplência = Timeout/F. |
| **Passos para Execução** | 1. Escanear código. <br> 2. Simular queda de rede (timeout na API). |
| **Resultado Esperado** | O sistema NÃO deve liberar a catraca por padrão. Deve exibir erro de segurança e bloquear o acesso. |