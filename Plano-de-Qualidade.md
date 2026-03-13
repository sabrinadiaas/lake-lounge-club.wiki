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