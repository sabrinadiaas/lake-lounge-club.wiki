| Campo | Descrição / Preenchimento |
| :--- | :--- |
| **ID do Caso de Teste** | T11 |
| **Nome do Teste** | Tentativa de usar convite do mês passado |
| **Técnica Utilizada** | Partição de Equivalência |
| **Requisito / Falha** | RF06 |
| **Pré-condições** | Convidado chega à portaria com um convite (físico ou digital) impresso/gerado no mês anterior. |
| **Dados de Teste** | Classe Inválida: Convite com Data de Emissão fora do mês corrente. |
| **Passos para Execução** | 1. Recepcionista escaneia o código de barras do convite antigo. |
| **Resultado Esperado** | Acesso negado. O sistema reconhece a classe inválida e exibe a mensagem: "Convite Expirado". |