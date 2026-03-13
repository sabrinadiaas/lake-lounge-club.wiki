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

### Ferramentas e Procedimentos de Medição

Para garantir o alcance das metas estabelecidas, os atributos de qualidade serão avaliados por meio dos seguintes procedimentos e ferramentas, categorizados conforme sua aplicabilidade no escopo acadêmico da disciplina e em um cenário profissional.

#### 1. Segurança

* **No escopo do projeto:** Os testes de validação de acesso, com tempo máximo de 2 segundos e taxa de falha de 0,5%, serão realizados manualmente e por inspeção visual da resposta do sistema a cenários de usuários adimplentes, inadimplentes e não cadastrados.

* **Em um cenário real (Profissional):** Seriam empregadas ferramentas de automação de testes de segurança da informação, como OWASP ZAP ou SonarQube, para identificar vulnerabilidades na validação do banco de dados.  Além disso, a contratação de testes de invasão (PenTest) seria fundamental para garantir a integridade do banco de adimplentes contra manipulações externas.

#### 2. Confiabilidade (Integridade das RdN)

* **No escopo do projeto:**  Serão desenvolvidos testes de unidade e testes de integração, manualmente ou com frameworks básicos como JUnit ou Jest, dependendo da linguagem de programação adotada.  Esses testes forçarão o sistema a barrar a emissão do 5º convite e validarão a negação de acesso para CPFs com status “inadimplente”.
* **Em um cenário real (Profissional):**  Pipelines de CI/CD (Integração e Entrega Contínuas) executariam testes End-to-End (E2E) com ferramentas como Cypress ou Selenium. Esses testes simulariam automaticamente a virada do mês no banco de dados para validar a expiração automática de convites em massa, garantindo 0% de falhas.

#### 3. Usabilidade
* **No escopo do projeto:** Para alcançar a meta de 80 pontos na escala EUS/SUS, um formulário (via Google Forms) com o questionário padrão SUS será aplicado a um grupo de controle (colegas de outras equipes) após interagirem com o protótipo do sistema. A acessibilidade (WCAG) será avaliada com extensões gratuitas de navegador, como Lighthouse ou WAVE.
* **Em um cenário real (Profissional):** Testes de usabilidade em laboratório seriam conduzidos com sócios reais do clube, utilizando softwares de *eye-tracking* (rastreamento ocular) e mapas de calor (como Hotjar) para analisar a navegação no aplicativo.  Auditorias profissionais focadas em acessibilidade garantiriam conformidade legal com a WCAG.

#### 4. Desempenho (Eficiência)
* **No escopo do projeto:** O tempo de resposta para validação (meta de < 1 segundo) será medido com as ferramentas de desenvolvedor do navegador (DevTools - aba Network) e ferramentas de teste de API (como Postman ou Insomnia), simulando requisições locais.
* **Em um cenário real (Profissional):** Para garantir que a meta de 20 validações simultâneas por segundo seja atingida sem degradação e simular os horários de pico da portaria, ferramentas robustas de teste de carga e estresse, como Apache JMeter ou K6, seriam utilizadas. Essas ferramentas bombardeariam o servidor com requisições simultâneas para assegurar que a taxa de erro permaneça abaixo dos 5% estipulados, mesmo sob alta demanda.

#### 5. Disponibilidade
* **No escopo do projeto:** A avaliação será realizada de forma procedural. O grupo simulará manualmente quedas do servidor local para validar se a interface do aplicativo exibe as mensagens de erro apropriadas quando o sistema fica indisponível.
* **Em um cenário real (Profissional):** O monitoramento da meta de 95,5% de *uptime* e a tolerância de no máximo 30 minutos de queda contínua serão feitos em tempo real por ferramentas de observabilidade em nuvem, como AWS CloudWatch, Datadog ou UptimeRobot. Essas ferramentas emitiriam alertas automatizados (via SMS ou Slack) para a equipe de infraestrutura assim que o sistema da portaria parasse de responder.