| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TF5 |
| **Nome do Teste** | Controle - Limite de tolerância de falha de leitura (Alta demanda) |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | F (Leitor apresenta falha em alta demanda) |
| **Pré-condições** | Fila na portaria, horário de pico. |
| **Dados de Teste** | 50 requisições simultâneas/rápidas. |
| **Passos para Execução** | 1. Simular leitura de 50 códigos em menos de 1 minuto. |
| **Resultado Esperado** | O tempo médio de resposta por requisição deve manter-se < 2 segundos sem congelamento da API. |