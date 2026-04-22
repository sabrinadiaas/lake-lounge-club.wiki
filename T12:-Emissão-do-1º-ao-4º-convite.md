| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T12 |
| **Nome do Teste** | Emissão do 1º ao 4º convite dentro do mesmo mês |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | Requisito de Limite de Convites |
| **Pré-condições** | Sócio adimplente logado no aplicativo com 3 convites já emitidos. |
| **Dados de Teste** | Saldo atual = 3. Emissão desejada = +1 (Atingindo a borda exata de 4). |
| **Passos para Execução** | 1. Acessar área de convites. <br> 2. Gerar convite. |
| **Resultado Esperado** | Sistema deve permitir a emissão do 4º convite com sucesso. |