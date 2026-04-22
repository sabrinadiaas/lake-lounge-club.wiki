| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T19 |
| **Nome do Teste** | Bloqueio de cadastro para dependente com 25 anos ou mais |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | RF07 / RdN05 |
| **Pré-condições** | Sócio tenta cadastrar filho adulto. |
| **Dados de Teste** | Idade = 25 anos (Borda absoluta inválida, mesmo com comprovante). |
| **Passos para Execução** | 1. Inserir idade igual a 25. |
| **Resultado Esperado** | Sistema bloqueia o cadastro automaticamente, pois excede o limite máximo permitido. |