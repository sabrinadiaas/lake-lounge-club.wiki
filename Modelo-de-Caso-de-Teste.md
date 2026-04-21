# Modelo de Caso de Teste

Este documento define o template padrão e as instruções para a criação e documentação dos casos de teste do sistema do clube, utilizando técnicas de caixa preta (Partição de Equivalência, Análise de Valor de Borda e Tabela de Decisão).

### Template Padrão

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | [Ex: T1 ou TF1] |
| **Nome do Teste** | [Título breve e descritivo] |
| **Técnica Utilizada** | [Partição de Equivalência, Valor de Borda ou Tabela de Decisão] |
| **Requisito / Falha** | [Ex: R1, R2... ou F1, F2...] |
| **Pré-condições** | [Estado necessário do sistema antes de iniciar o teste] |
| **Dados de Teste** | [Valores exatos utilizados na entrada do teste] |
| **Passos para Execução** | 1. [Ação 1] <br> 2. [Ação 2] <br> 3. [Ação 3] |
| **Resultado Esperado** | [O comportamento exato que o sistema deve apresentar] |

---

### Instruções de Preenchimento

* **ID do Caso de Teste:** Utilize obrigatoriamente os índices únicos definidos no projeto. Use **T** para Testes de Aceite (ex: T1, T2) e **TF** para Testes de Controle de Falha (ex: TF1, TF2).
* **Nome do Teste:** Seja claro e direto, descrevendo a ação ou funcionalidade a ser testada.
* **Técnica Utilizada:** Especifique obrigatoriamente qual técnica de caixa preta estruturou o raciocínio dos dados do teste.
* **Requisito / Falha:** Indique o ID do Requisito (ex: R1, R2) ou o ID do Modo de Falha (ex: F1, F2) para garantir o cruzamento correto na Matriz de Rastreabilidade.
* **Pré-condições:** Descreva o estado inicial do banco de dados ou do aplicativo.
* **Dados de Teste:** Informe as variáveis exatas de entrada. Esses dados são fundamentais para embasar as técnicas aplicadas.
* **Passos para Execução:** Liste cronologicamente as ações práticas.
* **Resultado Esperado:** Descreva a saída correta e esperada do sistema.