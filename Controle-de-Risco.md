# Controle de Risco: Ações Baseadas em Teste

Abaixo estão listadas as ações de controle estabelecidas para mitigar os riscos identificados na análise FMEA. Cada ação é validada através de testes de software direcionados.

**Ação de Controle 01: Validação de Bloqueio Financeiro**
* **Descrição sucinta do teste:** Simular a passagem na catraca utilizando a carteirinha de um sócio com o status financeiro "Inadimplente" ou "Atrasado". O sistema deve manter a catraca bloqueada e alertar a recepção.
* **Referência ao modo de falha controlado:** RF01 - Validação não ocorre (Falso positivo) / Entrada indevida.

**Ação de Controle 02: Validação de Resiliência da API**
* **Descrição sucinta do teste:** Simular uma queda de rede ou *timeout* na comunicação com o banco de dados exatamente no momento da leitura da carteirinha. O sistema deve negar a entrada por padrão (fail-safe) e não liberar a catraca sem resposta da API.
* **Referência ao modo de falha controlado:** RF01 - Validação pula por limite de tempo na API / Sistema libera acesso mesmo sem resposta do servidor.

**Ação de Controle 03: Teste de Qualidade de Leitura**
* **Descrição sucinta do teste:** Tentar escanear códigos de barras com baixa qualidade de impressão (arranhados/borrados) e carteirinhas digitais em telas com brilho reduzido ou reflexo intenso. A leitura deve ocorrer em no mínimo 90% das tentativas válidas, ou falhar com segurança.
* **Referência ao modo de falha controlado:** RF02 - Leitor não lê código danificado e Leitor não lê código em tela brilhante.

**Ação de Controle 04: Validação de Bloqueio de Dependentes Irregulares**
* **Descrição sucinta do teste:** Tentar registrar a entrada de um dependente cujo sócio titular responsável encontra-se com mensalidades em atraso. O sistema deve consultar o vínculo e bloquear o acesso.
* **Referência ao modo de falha controlado:** RF01 / RF04 - Validação não verifica titular para dependentes / Sistema permite acesso de dependente mesmo com titular inadimplente.

**Ação de Controle 05: Teste de Estresse de Registro (Logs)**
* **Descrição sucinta do teste:** Disparar requisições múltiplas e simultâneas simulando 50 leituras de entrada em menos de 1 minuto na portaria. Verificar no banco de dados se todas as entradas foram persistidas sem perda de pacotes ou duplicação.
* **Referência ao modo de falha controlado:** RF03 - Registro de entrada não é salvo / Leitor apresenta falha em alta demanda.

**Ação de Controle 06: Bloqueio do 5º Convite Mensal**
* **Descrição sucinta do teste:** Utilizar um usuário de teste para emitir 4 convites com sucesso no mesmo mês. Em seguida, tentar gerar um 5º convite. O sistema deve barrar a ação e exibir a mensagem de limite atingido.
* **Referência ao modo de falha controlado:** RF05 - Sistema permite 5º convite no mesmo mês / Abuso de benefício.

**Ação de Controle 07: Teste de Lógica de Expiração de Convites**
* **Descrição sucinta do teste:** Gerar um convite no último dia útil do mês e tentar utilizá-lo na portaria no dia 1º do mês seguinte. O sistema deve acusar convite expirado e barrar a entrada.
* **Referência ao modo de falha controlado:** RF06 - Convite não usado permanece válido no próximo mês / Lógica de expiração falha.

**Ação de Controle 08: Validação de Regra de Idade para Dependentes**
* **Descrição sucinta do teste:** Tentar cadastrar um filho com idade igual ou superior a 22 anos sem anexar no sistema o documento comprobatório de matrícula no ensino superior. O sistema deve impedir a conclusão do cadastro.
* **Referência ao modo de falha controlado:** RF07 - Permite dependente maior de 21 anos sem comprovante / Dependente irregular.

**Ação de Controle 09: Teste de Prevenção de Dupla Reserva de Espaços**
* **Descrição sucinta do teste:** Utilizar dois dispositivos diferentes logados em contas distintas tentando reservar o mesmo espaço (ex: Churrasqueira) exatamente na mesma data e horário. O sistema deve conceder a reserva apenas ao primeiro e exibir erro de indisponibilidade para o segundo.
* **Referência ao modo de falha controlado:** RF12 - Sistema lista espaço ocupado como disponível / Condição de corrida em reservas.

**Ação de Controle 10: Auditoria de Log de Saída Isolada**
* **Descrição sucinta do teste:** Tentar registrar a saída de um convidado que não possui registro de entrada no mesmo dia. O sistema deve gerar um alerta de inconsistência de log.
* **Referência ao modo de falha controlado:** RF03 - Registro de saída não encontra entrada correspondente.