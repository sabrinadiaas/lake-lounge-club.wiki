# Caso de Teste: TA-06

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | TA-06 |
| **Nome do Teste** | Cadastro de dependente no limite exato de idade (21 anos) sem comprovante |
| **Técnica Utilizada** | Análise de Valor de Borda |
| **Requisito / Referência** | RF07 / RdN05 |
| **Pré-condições** | Sócio titular adimplente logado, acessando a área de adição de dependentes. |
| **Dados de Teste** | Idade calculada do dependente = 21 anos; Arquivo de Comprovante = Ausente. |
| **Passos para Execução** | 1. Inserir os dados do dependente (Nome, CPF). <br> 2. Inserir a data de nascimento resultando em 21 anos exatos. <br> 3. Deixar o campo de anexo universitário vazio. <br> 4. Salvar cadastro. |
| **Resultado Esperado** | O sistema deve aceitar o cadastro com sucesso, pois 21 anos é o limite válido sem necessidade de comprovação. |