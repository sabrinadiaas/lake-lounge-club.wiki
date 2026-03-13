# 1. Índice de Atributos de Qualidade Relevantes

1. Segurança;
2. Confiabilidade (Integridade da RdN);
3. Usabilidade;
4. Desempenho (eficiência);
5. Disponibilidade.

## Identificação e Justificativa dos Atributos Relevantes

1. **Segurança**
    - **Justificativa:** É o atributo central do projeto. O sistema deve impedir entradas indevidas e assegurar que apenas pessoas autorizadas (adimplentes e cadastradas) acessem o clube e seus serviços. O registro obrigatório de entrada e saída visa garantir a rastreabilidade e a segurança física dos frequentadores.
    - **Metas:** O sistema deve controlar o acesso validando a carteirinha e o convite em um período adequado de tempo (máximo de 2 segundos) contra a base de dados de membros a fim de garantir a integridade do sistema de adimplentes. Ademais, o acesso deve ser controlado de forma a garantir que todas as entradas e saídas sejam registradas com uma baixa taxa de falha no registro (máximo de 0,5%).
    
2. **Confiabilidade (Integridade da RdN)**
    - **Justificativa:** O software precisa aplicar rigorosamente as Regras de Negócio (RdN) sem falhas manuais. Contendo a validação automática do status financeiro antes da liberação, o controle do limite de 4 convites mensais e a expiração automática de convites não utilizados.
    - **Metas:** O sistema não deve apresentar falhas no sistema (0% de falhas) ao verificar o status financeiros dos membros, recebendo atualizações constantes e bloqueando automaticamente o acesso a todos os usuários que não atendem os requisitos de verificação (status financeiro irregular e convite expirado ou inválido). Ademais, não deve liberar convites quando o máximo de 4 convites mensais for atingido.
    
3. **Usabilidade**
    - **Justificativa:** O sistema possui interfaces distintas para perfis variados. Para o recepcionista, o sistema deve ser rápido para escanear os códigos e exibir os dados dos titulares. Para o sócio, o aplicativo deve ser intuitivo o suficiente para que ele possa gerenciar os convites, fazer a consulta financeira e a reserva de espaços sem auxílio técnico.
    - **Metas:** A validação do acesso e saída deve possuir um tempo aceitável de cerca de 3 segundos e uma taxa de erro baixa (máximo de 1%). Os termos usados no aplicativo devem ser padronizados e simplificados, e os ícones usados para as funcionalidades devem ser visualmente marcantes e de fácil reconhecimento. Ademais, o aplicativo deve possuir uma pontuação mínima de 80 na Escala de Usabilidade do Sistema (EUS ou SUS, System Usability Scale) e estar conforme as normas de acessibilidade WCAG.
    
4. **Desempenho (eficiência)**
    - **Justificativa:** A validação do acesso ocorre na portaria, local que contém grande fluxo de pessoas. O processamento da leitura do código de barras e a verificação da adimplência devem ser realizados o mais rápido possível, evitando filas e garantindo a eficiência operacional.
    - **Metas:** O tempo de resposta para a validação do código de acesso não pode exceder 1 segundo em 95% das requisições durante os horários de pico do atendimento. A quantidade máxima de erros deve ser apenas 5% das tentativas de acesso em horários de pico (caso ocorra uma sobrecarga no sistema). O sistema deve ser capaz de processar no mínimo 20 validações simultâneas por segundo e no máximo 1 por segundo sem que haja degradação no tempo de resposta conforme a quantidade de requisições aumenta.
    
5. **Disponibilidade**
    - **Justificativa:** Como o acesso físico ao clube depende totalmente da validação digital das carteirinhas e convites, o sistema precisa estar disponível integralmente durante os horários de funcionamento do clube. Uma falha ou queda no sistema impediria a entrada dos sócios, acarretando um problema.
    - **Metas:** O sistema deve manter sua disponibilidade durante 95,5% do horário de funcionamento do clube com tolerância mínima de 0,5% de indisponibilidade. O tempo máximo de indisponibilidade não deve ultrapassar 30 minutos contínuos. 

# 2. Metodologia para validação do índice obtido

## Descrição das métricas utilizadas.


#### 1. Segurança:
O foco da métrica de segurança é garantir que o controle de acesso seja rápido e seguro, impedindo as entradas não autorizadas e mantendo o histórico de logs íntegro.

_Métricas utilizadas:_

 Tempo de Resposta de Validação de Acesso (TRVA):
 Mede o tempo gasto entre a leitura da carteirinha/convite e a resposta do sistema (autorizado/negado).
Cálculo (TRVA): Hórario da Resposta - Hórario da Leitura(em milissegundos).

Falha de Registro de Logs (FRL): Mede a eficácia do sistema em gravar todas as tentativas de entrada e saída
Cálculo: (acessos não registrados / total de acessos detectados pelos sensores) x 100

#### 2.Confiabilidade(Integridade da RdN):
O foco da métrica da Confiabilidade é garantir que as regras de negócio automáticas sejam aplicadas sem erros, fazendo com que o sistema repita o trabalho certo todas as vezes. 

_Métricas utilizadas:_
Índice de Confirmidade de Regra(ICR): Mede o percentual de acessos aprovados ou negados que respeitem as regras de negócio configuradas. 
.Cálculo: (ações de acordo com a RdN/total de verificação) x 100

Taxa de Erro em Limite de Convites(TELC): 
   Mede quando tiver um caso onde o quinto convite for emitido para o mesmo sócio no mesmo mês.  
	(Convites emitidos além do limite/total de solicitações) x 100


#### 3. Usabilidade: 
O foco dessa métrica é garantir que a interface seja intuitiva para o sócio e eficiente.Permitindo que o funcionamento do sistema seja usado sem o auxílo de tecnicos. 

_Métricas utilizadas:_
	Tempo por Tarefa: Mede o tempo médio que o recepcionista leva para validar um convite e mede tambem o tempo em que o sócio leva para gerar um convite. 
	Cálculo: Média de Tempo: (Tempo de cada tarefa/total de tarefasv realizadas)

System Usability Scale (SUS): Índice obtido através de um questionário de 10 perguntas, aplicado aos usuários aoóes o uso do sistema

	Cálculo: Converter a resposta da escala Likert(1 a 5) para uma pontuação de 0 a 100
Taxa de Erro do Usuário(TEU): Mostra o porcentual de vezes que o usuário clica em ícones errados ou preenche campos de forma incorreta.
	Cálculo: (Ações incorretas/total de ações realizadas)x 100

#### 4. Desempenho(eficiência):
O foco da métrica do desempenho é garantir que o sistema mantenha a rapidez mesmo sob grande fluxo de pessas na portaria , efitando então a formação de filas.
_Métricas utilizadas:_
	Latência em Pico: Mede o tempo de resposta das requisições focando naquelas que demoram mais. Garantindo então que 95% das validações ocorram em menos de 1 segundo. 
	Vazã0(Throughput): Mede a capacidade do sistema em processar múltiplas tarefas simultâneamente. 
Cálculo: Vazão = Total de Validações/tempo em segundos

Taxa de Erro por Sobrecarga: 
Mede o percentual de falhas de procesos quando o sistema atinge o limite de requisições.
Cálculo:Falhas por Sobrecarga/total de tentativas em Pico)x100 

#### 5. Disponibilidade: 
O foco dessa métrica é garantir que o sistema de acesso esteja funcionando durante todo o hóraio de funcionamento do clube. Minimizando problemas que possam impedir a entrada dos sócios e convidados. 
_Métricas utilizadas:_
	 Índice de Disponibilidade (Uptime):
 Mede o percentual de tempo em que o sistema esteve em funcionamento em relação ao total de tempo em que o clube esteve funcionando.
 
Cálculo: (Tempo em Operação/Tempo total de Funcionamento) x100

	Tempo de indisponibilidade Contínua:
 Mede a duração de cada interrupção do sistema para assim garantir que nenhuma queda ultrapasse o tempo limite.
 
Cálculo: Horário de Recuperação - Hórario de Queda ( tempo limite:30 min).  

## Ferramentas e Procedimentos de Medição

Para garantir o alcance das metas estabelecidas, os atributos de qualidade serão avaliados por meio dos seguintes procedimentos e ferramentas, categorizados conforme sua aplicabilidade no escopo acadêmico da disciplina e em um cenário profissional.

#### 1. Segurança

* **No escopo do projeto:** Os testes de validação de acesso, com tempo máximo de 2 segundos e taxa de falha de 0,5%, serão realizados manualmente e por inspeção visual da resposta do sistema a cenários de usuários adimplentes, inadimplentes e não cadastrados.

* **Em um cenário real (Profissional):** Seriam empregadas ferramentas de automação de testes de segurança da informação, como OWASP ZAP ou SonarQube, para identificar vulnerabilidades na validação do banco de dados.  Além disso, a contratação de testes de invasão (PenTest) seria fundamental para garantir a integridade do banco de adimplentes contra manipulações externas.

2.Confiabilidade(Integridade da RdN):
O foco da métrica da Confiabilidade é garantir que as regras de negócio automáticas sejam aplicadas sem erros, fazendo com que o sistema repita o trabalho certo todas as vezes. 

Métricas utilizadas:
Índice de Confirmidade de Regra(ICR): Mede o percentual de acessos aprovados ou negados que respeitem as regras de negócio configuradas. 
.Cálculo: (ações de acordo com a RdN/total de verificação) x 100

Taxa de Erro em Limite de Convites(TELC): 
   Mede quando tiver um caso onde o quinto convite for emitido para o mesmo sócio no mesmo mês.  
	(Convites emitidos além do limite/total de solicitações) x 100


#### 3. Usabilidade
* **No escopo do projeto:** Para alcançar a meta de 80 pontos na escala EUS/SUS, um formulário (via Google Forms) com o questionário padrão SUS será aplicado a um grupo de controle (colegas de outras equipes) após interagirem com o protótipo do sistema. A acessibilidade (WCAG) será avaliada com extensões gratuitas de navegador, como Lighthouse ou WAVE.
* **Em um cenário real (Profissional):** Testes de usabilidade em laboratório seriam conduzidos com sócios reais do clube, utilizando softwares de *eye-tracking* (rastreamento ocular) e mapas de calor (como Hotjar) para analisar a navegação no aplicativo.  Auditorias profissionais focadas em acessibilidade garantiriam conformidade legal com a WCAG.

#### 4. Desempenho (Eficiência)
* **No escopo do projeto:** O tempo de resposta para validação (meta de < 1 segundo) será medido com as ferramentas de desenvolvedor do navegador (DevTools - aba Network) e ferramentas de teste de API (como Postman ou Insomnia), simulando requisições locais.
* **Em um cenário real (Profissional):** Para garantir que a meta de 20 validações simultâneas por segundo seja atingida sem degradação e simular os horários de pico da portaria, ferramentas robustas de teste de carga e estresse, como Apache JMeter ou K6, seriam utilizadas. Essas ferramentas bombardeariam o servidor com requisições simultâneas para assegurar que a taxa de erro permaneça abaixo dos 5% estipulados, mesmo sob alta demanda.

#### 5. Disponibilidade
* **No escopo do projeto:** A avaliação será realizada de forma procedural. O grupo simulará manualmente quedas do servidor local para validar se a interface do aplicativo exibe as mensagens de erro apropriadas quando o sistema fica indisponível.
* **Em um cenário real (Profissional):** O monitoramento da meta de 95,5% de *uptime* e a tolerância de no máximo 30 minutos de queda contínua serão feitos em tempo real por ferramentas de observabilidade em nuvem, como AWS CloudWatch, Datadog ou UptimeRobot. Essas ferramentas emitiriam alertas automatizados (via SMS ou Slack) para a equipe de infraestrutura assim que o sistema da portaria parasse de responder.

# 3. Métodos de validação profissionais (cenário real)
Embora o projeto do curso valide os requisitos de forma funcional e manual, métodos automatizados e em larga escala seriam utilizados em ambientes profissionais, mas esses métodos não são viáveis ​​atualmente devido a restrições de custo e tempo.

#### 1. Testes de carga automatizados
* Utilizaríamos ferramentas como JMeter ou K6 para simular a entrada simultânea de diversas pessoas. Isso serve para validar se o servidor aguentaria a sobrecarga de acessos sem travar.

#### 2. Auditoria de Segurança e LGPD (PenTest)
* Uma auditoria realizaria um PenTest agressivo para tentar burlar o sistema e verificaria se o armazenamento de informações sobre os sócios e dependentes está seguro e em conformidade com a LGPD.

#### 3. Monitoramento de disponibilidade em tempo real
* Para garantir que o tempo de queda nunca passe dos 30 minutos previstos, utilizaríamos ferramentas como UptimeRobot ou DataLog, que monitoram o sistema e avisam a equipe técnica no segundo em que o sistema para de responder.

#### 4. Análise de usabilidade com mapas de calor
* O aplicativo usaria ferramentas que rastreiam anonimamente onde as pessoas mais clicam e onde travam. Isso mostra na prática se o sistema está realmente intuitivo ou se algo precisa ser mudado.

#### 5. Automação total de testes
* Cada vez que um programador alterasse ou adicionasse algo ao sistema, robôs fariam automaticamente centenas de testes em poucos segundos. Isso garante com que o aplicativo não pare de funcionar com novas atualizações.