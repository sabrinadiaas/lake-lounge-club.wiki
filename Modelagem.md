# Modelagem de Casos de Teste

Nesta página, os casos de teste estão organizados de acordo com as técnicas de teste de caixa preta aplicadas (Análise de Valor de Borda, Partição de Equivalência e Tabela de Decisão). Cada link abaixo direciona para a documentação individual do caso de teste, seguindo o modelo padrão do projeto.

---

## 1. Análise de Valor de Borda
Técnica focada nos limites das regras de negócio (limites de idade, prazos e quantidades máximas).

* [[T2: Bloqueio do sócio com 1 dia de atraso]]
* [[T12: Emissão do 1º ao 4º convite]]
* [[T13: Bloqueio ao tentar gerar o 5º convite]]
* [[T14: Renovação da cota de 4 convites]]
* [[T16: Cadastro de dependente < 21 anos]]
* [[T17: Cadastro de dependente 21 a 24 anos]]
* [[T18: Bloqueio dependente > 21 anos sem comprovante]]
* [[T19: Bloqueio dependente >= 25 anos]]
* [[TF4: Controle ‐ Limite de geração de convite no último dia do mês]]
* [[TF5: Controle ‐ Limite de tolerância de falha de leitura]]

---

## 2. Partição de Equivalência
Técnica utilizada para dividir as entradas em classes válidas e inválidas, garantindo a cobertura dos fluxos principais e de erro.

* [[T6: Registro com hora exata na entrada]]
* [[T7: Registro com hora exata na saída]]
* [[T8: Identificação do nome no log]]
* [[T9: Verificação de log para convidados]]
* [[T10: Exportação de relatório]]
* [[T11: Tentativa de usar convite do mês passado]]
* [[T15: Invalidar convite não utilizado no mês]]
* [[T21: Visão status financeiro no App]]
* [[T22: Geração boleto PDF]]
* [[T23: Atualização perfil no App]]

---

## 3. Tabela de Decisão
Técnica aplicada para validar combinações complexas de condições lógicas (ex: status do dependente vinculado ao status financeiro do titular).

* [[T1: Acesso de sócio com mensalidade em dia]]
* [[T3: Bloqueio de dependente com titular devedor]]
* [[T4: Bloqueio de convidado com titular devedor]]
* [[T5: Bloqueio para sócio inadimplente]]
* [[T20: Validação de parentesco]]
* [[T24: Sincronização App/Portaria]]
* [[T25: Consulta histórico pagamentos]]
* [[TF1: Controle ‐ Falha por liberação sem resposta da API]]
* [[TF2: Controle ‐ Acesso com titular cancelado]]
* [[TF3: Controle ‐ Emissão de convite inadimplente]]