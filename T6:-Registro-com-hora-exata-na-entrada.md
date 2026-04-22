| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T6 |
| **Nome do Teste** | Registro de log com hora exata na entrada da portaria |
| **Técnica Utilizada** | Partição de Equivalência |
| **Requisito / Falha** | Requisito de Registro de Log |
| **Pré-condições** | Leitura de acesso efetuada com sucesso. |
| **Dados de Teste** | Acesso às 14:35:10 (Hora válida do sistema local). |
| **Passos para Execução** | 1. Consultar banco de logs após uma entrada. |
| **Resultado Esperado** | Registro armazenado com o fuso horário correto da entrada. |