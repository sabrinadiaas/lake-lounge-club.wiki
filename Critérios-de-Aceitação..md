## **Formato de Gherkin:**

**Recurso: Entrada de Sócios.**
* Cenário: Dado que o usuário está com a carteirinha física ou digital, quando ele escaneia o código de barras válido com mensalidade em dia, então deve ter seu acesso liberado e registrado com data e hora no sistema.


**Recurso: Gestão de Convidados.**
* Cenário: Dado que o convidado esteja sem convite prévio, quando informar seus dados (Nome, CPF, Data de Emissão, Data de Expiração) e os dados do sócio anfitrião adimplente (nome e ID de associado), então o sistema irá gerar um convite físico, validar a permanência temporária no clube e registrar a data e hora no sistema.


**Recurso: Entrada de Dependentes.**
* Cenário: Dado que um dependente de um sócio esteja com sua carteirinha física ou digital, quando ele escanear seus dados o sistema irá verificar se está vinculado a um sócio ativo e adimplente, então deve ter seu acesso liberado e registrado com data e hora no sistema.


**Recurso: Gestão de Dependentes.**
* Cenário: Dado que um dependente possua cadastro vinculado a um sócio ativo, então o sistema deve verificar se o sócio titular possui seus pagamentos em dia, então o cadastro será regularizado.


**Recurso: Controle de Entrada.**
* Cenário: Dado que o recepcionista mantenha o controle adequado da passagem de clientes, quando escanear o código de barras da carteirinha de sócios e do convite de convidados para o registro de entrada, então o sistema válida o código e salva o registro da data e horário de entrada.

**Recurso: Controle de Saída.**
* Cenário: Dado que o recepcionista mantenha o controle adequado da passagem de clientes, quando escanear o código de barras da carteirinha de sócios e do convite de convidados para o registro de saída, então o sistema válida se o código pertence a um visitante que deu entrada no mesmo dia e salva o registro da data e horário de saída.

**Recurso: Login no Aplicativo do Sócio.**
* Cenário: Dado que o sócio esteja na página de login, quando inserir um email válido e a senha, então será redirecionado à página inicial.

**Recurso: Status Financeiro no Aplicativo do Sócio.**
* Cenário: Dado que o sócio tenha feito login, quando acessar a página de status financeiro no aplicativo, então o app deve exibir as mensalidades pagas e pendentes.


**Recurso: Gestão de Dependentes no Aplicativo do Sócio.**
* Cenário: Dado que o sócio tenha feito login, quando acessar a página de gestão de dependentes, então o app deve exibir seus dependentes e o registro de entrada e saída deles.


**Recurso: Convites Digitais no Aplicativo do Sócio.**
* Cenário: Dado que o sócio tenha feito login, quando acessar a página de convites digitais, então o app deve permitir a geração de convites digitais e mostrar o registro de convites prévios.


**Recurso: Espaços Disponíveis no Aplicativo do Sócio.**
* Cenário: Dado que o sócio tenha feito login, quando acessar a página de espaços disponíveis, então o app deve listar os espaços disponíveis para aluguel.


