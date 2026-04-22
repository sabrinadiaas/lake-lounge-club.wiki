# Modelo de Caso de Teste

Este documento define o template padrão e as instruções para a criação e documentação dos casos de teste do sistema do clube, utilizando técnicas de caixa preta (Partição de Equivalência, Análise de Valor de Borda e Tabela de Decisão).

### Template Padrão

| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | [Ex: T1 ou TF1] |
| **Nome do Teste** | [Título breve e descritivo, conforme tabela geral] |
| **Técnica Utilizada** | [Partição de Equivalência, Valor de Borda ou Tabela de Decisão] |
| **Requisito / Falha** | [Indique o Requisito (R) ou Falha (F) correspondente] |
| **Pré-condições** | [Estado necessário do sistema antes de iniciar o teste] |
| **Dados de Teste** | [Valores exatos utilizados na entrada do teste] |
| **Passos para Execução** | 1. [Ação 1] <br> 2. [Ação 2] <br> 3. [Ação 3] |
| **Resultado Esperado** | [O comportamento exato que o sistema deve apresentar] |

---

### Instruções de Preenchimento
* **ID do Caso de Teste:** Utilize obrigatoriamente os índices definidos na Matriz de Rastreabilidade. **T** para Testes de Aceite e **TF** para Testes de Controle de Falha.
* **Técnica Utilizada:** Especifique qual técnica estruturou o teste para garantir cobertura adequada.
* **Dados de Teste:** Informe variáveis exatas. Para "Valor de Borda", use os limites exatos (ex: 21 anos, 4 convites). Para "Tabela de Decisão", use a lógica Booleana (Verdadeiro/Falso).