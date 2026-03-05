### 1. Entrada de Sócios:

 Como Sócio, eu quero apresentar minha carteirinha digital ou física com código de barras na recepção, para que minha entrada seja liberada.

**Critérios:**

* O sistema deve ler códigos de barras de carteirinhas físicas e digitais.

* O acesso deve ser negado automaticamente se houver mensalidades em atraso.

* O sistema deve registrar o horário exato da entrada.

### 2. Gestão de Convidados 

Como Convidado sem convite prévio, eu quero informar meus dados e o nome do sócio anfitrião na recepção, para que o sistema gere um convite físico e valide minha permanência no clube.

**Critérios:**

* O convite gerado deve conter: Nome, CPF, Data de Emissão, Data de Expiração e ID do Sócio.

* A emissão só é permitida se o sócio anfitrião estiver com o pagamento em dia.

### 3. Gestão de Dependentes: 

Como dependente de um sócio (ex: filho(a) ou cônjuge) eu quero utilizar a minha própria carteirinha (física ou digital) para entrar no clube. Assim posso ter a minha autônima. 

**Critérios:**

*O sistema deve verificar se o cadastro do dependente está vinculado a um sócio ativo.

*O acesso do dependente deve ser bloqueado automaticamente se o sócio titular estiver inadimplente.

*A carteirinha do dependente deve exibir o nome do titular responsável no sistema da recepção.

*O sistema deve permitir que o titular visualize no aplicativo o horário de entrada e saída de seus dependentes.



### 4. Controle de Saída

Como Recepcionista, eu quero escanear o código de barras dos sócios e dos convidados na hora da entrada e da saída para que o sistema registre e de passagem.

**Critérios:**

* O sistema deve validar se o código de barras pertence a um visitante que deu entrada no mesmo dia.

* O sistema deve salvar o log (registro) de hora de saída para fins de estatística de ocupação.



### 5. Aplicativo do Sócio 

 Como Sócio, eu quero acessar uma área no aplicativo, para que eu possa gerenciar meus dados, verificar meu saldo de convites e alugar espaços do clube de forma autônoma.

**Critérios:**

* O app deve exibir o status financeiro (mensalidades pagas/pendentes).

* O app deve permitir a geração de convites digitais.

* O app deve listar os espaços disponíveis (lounge, churrasqueira etc.) para aluguel.
