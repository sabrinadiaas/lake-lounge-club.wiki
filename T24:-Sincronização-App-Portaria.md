| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T24 |
| **Nome do Teste** | Sincronização de dados do App com o sistema da portaria |
| **Técnica Utilizada** | Tabela de Decisão |
| **Requisito / Falha** | RF01 (Validação em tempo real) |
| **Pré-condições** | Sócio inadimplente quita a dívida via aplicativo e tenta acessar a portaria na sequência. |
| **Dados de Teste** | Boleto Pago no App = V; Sincronização BD = V. |
| **Passos para Execução** | 1. Pagar boleto. <br> 2. Passar na portaria. |
| **Resultado Esperado** | Liberação imediata, comprovando sincronização entre o módulo financeiro e a recepção. |