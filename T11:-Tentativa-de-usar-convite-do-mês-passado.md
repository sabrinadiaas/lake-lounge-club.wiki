| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T11 |
| **Nome do Teste** | Tentativa de usar convite do mês passado (Bloqueio) |
| **Técnica Utilizada** | Partição de Equivalência |
| **Requisito / Falha** | Requisito de Validade de Convites |
| **Pré-condições** | Convidado apresenta código de acesso na portaria. |
| **Dados de Teste** | Data de validade = Mês anterior ao atual (Classe Inválida). |
| **Passos para Execução** | 1. Escanear o convite. |
| **Resultado Esperado** | Sistema exibe "Convite Expirado" e bloqueia a catraca. |