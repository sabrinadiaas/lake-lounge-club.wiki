| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TF2 |
| **Nome do Teste** | Controle - Acesso com titular cancelado/inadimplente |
| **Técnica Utilizada** | Tabela de Decisão |
| **Requisito / Falha** | F (Validação não verifica titular) |
| **Pré-condições** | Dependente tenta acesso, mas o sócio responsável perdeu os direitos. |
| **Dados de Teste** | Dependente OK = V; Titular OK = F. |
| **Passos para Execução** | 1. Escanear código do dependente. |
| **Resultado Esperado** | Catraca bloqueada devido à situação irregular do titular (mitigando falso positivo). |