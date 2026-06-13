# Modelagem de Teste Web 1 - Tabela de Decisão
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Ferramentas:** Robot Framework + SeleniumLibrary
**Interface:** Tela de Emissão de Convites

### Tabela de Decisão - Criar Novo Convite

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :---: | :---: | :---: |
| **R1 — Sócio possui saldo de convites?** | S | N | S |
| **R2 — Data do convite é futura/atual?** | S | S | N |
| **Resultado esperado** | Convite gerado com sucesso. | Mensagem: "Limite de convites atingido." | Mensagem: "Data inválida." | 

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Emissão de Convite com Sucesso (Regras: Saldo Disponível e Data Válida)**
| Campo | Valor |
| :--- | :--- |
| Nome do Convidado | Ana Júlia Ribeiro |
| Data do Evento | 25/11/2026 (Data futura) |
| Tipo de Ingresso/Acesso | Pista / Lounge Principal |
| Condição de Pré-requisito | Sócio autenticado possui saldo de 3 convites restantes no mês. |

**Resultado esperado:**
O sistema deve processar a requisição com sucesso, exibir uma mensagem em tela verde: "Convite gerado com sucesso! Código: LLC-9982" e diminuir o saldo do sócio para 2.

---

**CT02 — Bloqueio por Falta de Saldo (Regra: Saldo Excedido)**
| Campo | Valor |
| :--- | :--- |
| Nome do Convidado | Bruno Henrique Santos |
| Data do Evento | 25/11/2026 (Data futura) |
| Tipo de Ingresso/Acesso | Área VIP |
| Condição de Pré-requisito | Sócio autenticado já atingiu o limite máximo de convites emitidos para o mês corrente (Saldo = 0). |

**Resultado esperado:**
O sistema deve impedir o clique de salvamento ou retornar um alerta em tela vermelha informando: "Ação não permitida: Você já atingiu o limite máximo de convites deste mês." Nenhum convite deve ser salvo no banco de dados.

---

**CT03 — Bloqueio por Data no Passado (Regra: Data Inválida)**
| Campo | Valor |
| :--- | :--- |
| Nome do Convidado | Clara Mendonça |
| Data do Evento | 10/01/2024 (Data no passado) |
| Tipo de Ingresso/Acesso | Pista / Lounge Principal |
| Condição de Pré-requisito | Sócio possui saldo disponível. |

**Resultado esperado:**
O sistema deve validar o campo de data antes do envio ou exibir uma mensagem de erro na interface: "Data inválida. Não é possível emitir convites para datas passadas."