# Modelagem do Segundo Teste de Interface de Usuário (Validação de Campos)


## Partição de Equivalência: Campos Vazios 
A técnica foi aplicada para garantir que o sistema bloqueie o envio de dados incompletos para o servidor, validando se a interface gráfica exibe corretamente as mensagens de erro esperadas e impede o login sem as credenciais necessárias.


##  Casos de Teste de Interface (Comportamento de Campos Vazios)

###  Caso de Teste 2  — Ambos os Campos Vazios
* **Objetivo:** Garantir que clicar em entrar com o formulário totalmente limpo dispare a crítica visual de obrigatoriedade.

| Campo | Valor |
| :--- | :--- |
| E-mail | (vazio) |
| Senha | (vazio) |

* **Resultado esperado:**

Exibição da mensagem: "Email inválido".

###  Caso de Teste 3 - Apenas o campo de E-mail preenchido
* **Objetivo:** Garantir  com que o sistema identifique que a senha não foi fornecida.

| Campo | Valor |
| :--- | :--- |
| E-mail | carlos@email.com |
| Senha | (vazio) |

* **Resultado esperado:**

Exibição da mensagem: "Senha inválida"

###  Caso de Teste 4 - Apenas o campo de Senha preenchido
* **Objetivo:** Garantir  com que o sistema identifique que o e-mail não foi fornecido

| Campo | Valor |
| :--- | :--- |
| E-mail | (vazio)  |
| Senha | 123 |

* **Resultado esperado:**

Exibição da mensagem: "Email inválido"