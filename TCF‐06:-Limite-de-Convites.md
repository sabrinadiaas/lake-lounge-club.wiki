# Caso de Teste: TCF-06

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TCF-06 |
| **Nome do Teste** | Tentativa de emissão do 5º convite no mês |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Referência** | RF05 / RdN02 |
| **Pré-condições** | Sócio titular logado no aplicativo, adimplente, e com histórico de exatos 4 convites já emitidos no mês vigente. |
| **Dados de Teste** | Saldo atual de convites = 0; Tentativa de emissão = +1 convite. |
| **Passos para Execução** | 1. Acessar a aba de "Convites" no aplicativo. <br> 2. Preencher os dados de um 5º convidado. <br> 3. Clicar no botão "Gerar Convite". |
| **Resultado Esperado** | O sistema deve bloquear a ação e exibir a mensagem de erro: "Limite máximo de 4 convites mensais atingido", não gerando o novo convite. |