# Modelagem de Casos de Teste

*AMORES LINKEM OS LINKS DESSA PAGINA PARA AS SUBPAGINAS CRIADAS PARA ESSES TESTES!!*

Nesta seção, estão documentados os casos de teste modelados utilizando técnicas de teste de caixa preta, visando garantir uma cobertura eficiente das Regras de Negócio (RdN) e Requisitos Funcionais (RF).

Para acessar o detalhamento de cada teste, clique nos links abaixo:

### 1. Análise de Valor de Borda
Focada em testar os limites exatos das regras do sistema (como limites de idade e quantidade máxima de convites).
* [TCF-06: Tentativa de emissão do 5º convite no mês](#)
* [TA-06: Cadastro de dependente no limite exato de idade (21 anos) sem comprovante](#)

### 2. Partição de Equivalência
Focada em dividir os dados de entrada em classes válidas e inválidas para reduzir o número de testes sem perder a qualidade.
* [TCF-07: Tentativa de cadastro de dependente em faixa etária inválida (> 24 anos)](#)
* [TCF-08: Acesso na portaria com convite de classe expirada (mês anterior)](#)

### 3. Tabela de Decisão
Focada em testar a combinação de múltiplas condições lógicas (ex: Status do dependente + Status financeiro do titular).
* [TA-07: Validação de acesso de dependente com titular adimplente (V-V)](#)
* [TCF-09: Bloqueio de acesso de dependente com titular inadimplente (V-F)](#)