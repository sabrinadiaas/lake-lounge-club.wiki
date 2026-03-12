# 1. Índice de Atributos de Qualidade Relevantes

1. Segurança;
2. Confiabilidade (Integridade da RdN);
3. Usabilidade;
4. Desempenho (eficiência);
5. Disponibilidade.

## Identificação e Justificativa dos Atributos Relevantes

1. **Segurança**
    - **Justificativa:** É o atributo central do projeto. O sistema deve impedir entradas indevidas e assegurar que apenas pessoas autorizadas (adimplentes e cadastradas) acessem o clube e seus serviços. O registro obrigatório de entrada e saída visa garantir a rastreabilidade e a segurança física dos frequentadores.
    
2. **Confiabilidade (Integridade da RdN)**
    - **Justificativa:** O software precisa aplicar rigorosamente as Regras de Negócio (RdN) sem falhas manuais. Contendo a validação automática do status financeiro antes da liberação, o controle do limite de 4 convites mensais e a expiração automática de convites não utilizados.
    
3. **Usabilidade**
    - **Justificativa:** O sistema possui interfaces distintas para perfis variados. Para o recepcionista, o sistema deve ser rápido para escanear os códigos e exibir os dados dos titulares. Para o sócio, o aplicativo deve ser intuitivo o suficiente para que ele possa gerenciar os convites, fazer a consulta financeira e a reserva de espaços sem auxílio técnico.
    
4. **Desempenho (eficiência)**
    - **Justificativa:** A validação do acesso ocorre na portaria, local que contém grande fluxo de pessoas. O processamento da leitura do código de barras e a verificação da adimplência devem ser realizados o mais rápido possível, evitando filas e garantindo a eficiência operacional.
    
5. **Disponibilidade**
    - **Justificativa:** Como o acesso físico ao clube depende totalmente da validação digital das carteirinhas e convites, o sistema precisa estar disponível integralmente durante os horários de funcionamento do clube. Uma falha ou queda no sistema impediria a entrada dos sócios, acarretando um problema.