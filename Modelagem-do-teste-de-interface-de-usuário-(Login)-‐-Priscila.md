# Casos de Teste de Interface

* ## Caso de Teste 1 - Login Efetuado com Sucesso via Interface

**Objetivo: Validar se o usuário consegue preencher os campos visuais corretamente, clicar no botão e ser redirecionado para o painel principal (Dashboard).**

**Ações do Usuário:**

1. Navegar até a URL da página de login.

2. Digitar carlos@email.com no campo de texto "E-mail".

3. Digitar 123 no campo de texto "Senha".

4. Clicar no botão "Entrar" (ou "Login").

**Resultado Esperado:**
Os campos devem aceitar a digitação, a tela deve processar a requisição e redirecionar o usuário para a página interna do clube, exibindo uma mensagem de boas-vindas.

* ## Caso de Teste 2 - Tentativa de Login com E-mail Inválido

**Objetivo: Validar se a interface exibe corretamente o alerta visual de erro quando o e-mail não atende às regras de formatação.**

**Ações do Usuário:**

1. Navegar até a URL da página de login
2. Digitar priscila.barreto.com (sem o caractere @) no campo "E-mail".
3. Digitar 123 no campo "Senha".
4. Clicar no botão "Entrar".

**Resultado Esperado:**

A página não deve recarregar ou deslogar sem avisar. Um alerta textual ou um pop-up deve aparecer na tela com a mensagem clara: "Email inválido"

* ## Caso de Teste 3 - Tentativa de Login com Senha Curta

**Objetivo: Validar se a interface exibe um  alerta visual de erro se o comprimento mínimo da senha não for respeitado.**

**Ações do Usuário:**

1.Navegar até a URL da página de login.

2.Digitar carlos@email.com no campo "E-mail".

3.Digitar 12 (apenas dois caracteres) no campo "Senha".

4.Clicar no botão "Entrar".

**Resultado Esperado**

O sistema deve manter o usuário na mesma página de login e destacar visualmente o erro através de um alerta com a mensagem: "Senha inválida".

* ## Caso de Teste 4 - Campos Obrigatórios Vazios

**Objetivo: Validar se a interface impede o envio do formulário em branco.**

**Ações do Usuário:**

1. Navegar até a URL da página de login.
2. Deixar os campos "E-mail" e/ou "Senha" totalmente em branco.
3. Clicar no botão "Entrar".

**Resultado Esperado**

O formulário deve retornar uma mensagem dizendo que os campos estão errados. 