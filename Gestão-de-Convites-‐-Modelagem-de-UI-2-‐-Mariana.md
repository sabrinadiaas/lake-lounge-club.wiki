# Modelagem de Teste Web 2 - Tabela de Decisão
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Ferramentas:** Robot Framework + SeleniumLibrary
**Interface:** Tela de Emissão de Convites

### Tabela de Decisão - Validação de Convites

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :---: | :---: | :---: |
| **R1 — Código existe no sistema** | S | N | S |
| **R2 — Convite está dentro do prazo de validade** | S | - | N |
| **R3 — Status do convite é "Ativo" (Não utilizado)** | S | - | S |
| **Resultado esperado** | Entrada liberada | Convite inexistente | Convite expirado | 

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação da Regra R1, R2 e R3 (Sucesso)**
| Campo | Valor |
| :--- | :--- |
| Código do Convite | LLC-2026-9876 |
| Status Atual no Banco | Ativo |
| Data do Convite | 15/06/2026 (Futura) |

**Resultado esperado:**
Entrada liberada com sucesso. Status alterado para 'Utilizado'.

---

**CT02 — Validação da Regra R1 (Código Inexistente)**
| Campo | Valor |
| :--- | :--- |
| Código do Convite | LLC-0000-0000 |
| Status Atual no Banco | Não encontrado |
| Data do Convite | - |

**Resultado esperado:**
Código de convite não encontrado no sistema.

---

**CT03 — Validação da Regra R2 (Convite Expirado)**
| Campo | Valor |
| :--- | :--- |
| Código do Convite | LLC-2025-1122 |
| Status Atual no Banco | Ativo |
| Data do Convite | 10/05/2025 (Passada) |

**Resultado esperado:**
Acesso negado: Este convite está expirado.