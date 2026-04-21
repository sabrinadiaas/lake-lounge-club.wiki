# Caso de Teste: T7 - Dependente no Limite de Idade

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T7 |
| **Nome do Teste** | Cadastro de dependente no limite de idade sem comprovante |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | RF07 / RdN05 |
| **Pré-condições** | Sócio titular a realizar o cadastro de um filho. |
| **Dados de Teste** | Idade do dependente = 21 anos; Comprovante = Ausente. |
| **Passos para Execução** | 1. Introduzir data de nascimento que resulte em 21 anos. <br> 2. Finalizar sem anexo. |
| **Resultado Esperado** | O sistema deve aceitar o cadastro, pois 21 anos é o limite inclusivo sem comprovante. |