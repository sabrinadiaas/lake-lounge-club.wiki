| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TF3 |
| **Nome do Teste** | Controle - Emissão de convite por titular inadimplente |
| **Técnica Utilizada** | Tabela de Decisão |
| **Requisito / Falha** | RF04 / F (Permite emissão de convite inadimplente) |
| **Pré-condições** | Sócio com pendência financeira logado no app. |
| **Dados de Teste** | Saldo Convites OK = V; Titular Adimplente = F. |
| **Passos para Execução** | 1. Tentar gerar novo convite no aplicativo. |
| **Resultado Esperado** | A funcionalidade deve estar bloqueada e exibir alerta de inadimplência. |