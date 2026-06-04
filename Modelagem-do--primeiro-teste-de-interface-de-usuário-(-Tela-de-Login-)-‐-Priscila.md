# Modelagem do testee de interface de usuário - Tela de Login 

##  Tabela de Decisão - Tela de Login

| Cenários | C01 | C02 |
| :--- | :---: | :---: |
| **C1** – E-mail preenchido corretamente | S | N |
| **C2** – Senha preenchida corretamente | S | N |
| **Resultado Esperado** | **Login bem-sucedido (Redirecionamento)** | **Campos obrigatórios vazios (Mensagem de erro)** |


##  Casos de Teste Derivados da Tabela de Decisão

Os cenários abaixo foram modelados para validar o comportamento dos elementos visuais da tela de login, mapeando tanto o fluxo de sucesso quanto a robustez das mensagens de obrigatoriedade do formulário.


## Cenário 1  — Validação da regra de login 
* **Objetivo:** Validar se o usuário consegue realizar o login com sucesso preenchendo as credenciais válidas e se a interface retorna um resposta positiva para ele. 

| Campo | Valor |
| :--- | :--- |
| E-mail | carlos@email.com |
| Senha | 123 |

* **Resultado esperado:**

 Exibição da mensagem de "Login Realizado com sucesso".

## Cenário 2 - Campos Obrigatórios Vazios
* **Objetivo:** Validar se a interface exibe alertas visuais caso o usuário clique em "Entrar" com um dos campos, ou os dois campos totalmente vazios. 

| Campo | Valor |
| :--- | :--- |
| E-mail | (vazio |
| Senha | (vazio) |	

* **Resultado esperado:**

Exibição das mensagens de alerta de campos obrigatórios na tela (ex: "E-mail obrigatório" / "Senha obrigatória").