| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T18 |
| **Nome do Teste** | Bloqueio de dependente > 21 anos sem comprovante |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Falha** | RF07 / RdN05 |
| **Pré-condições** | Cadastro de dependente na plataforma. |
| **Dados de Teste** | Idade = 22 anos (Borda inválida sem documento); Comprovante = Ausente. |
| **Passos para Execução** | 1. Inserir dados de idade > 21. <br> 2. Tentar salvar sem anexo. |
| **Resultado Esperado** | O sistema deve impedir a submissão e exigir anexo universitário. |