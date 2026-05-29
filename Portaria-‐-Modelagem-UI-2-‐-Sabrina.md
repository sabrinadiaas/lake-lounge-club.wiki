# Modelagem de Teste Web 2 — Tabela de Decisão

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)
**Interface:** Ecrã de Validação de Acesso

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
| :--- | :---: | :---: | :---: | :---: |
| **R1 — Código preenchido** | S | N | S | S |
| **R2 — Código existe no banco** | S | - | N | S |
| **R3 — Mensalidade em dia** | S | - | - | N |
| **Resultado esperado** | Acesso liberado | Código obrigatório | Código não encontrado | Acesso bloqueado |

---

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação de Acesso Liberado**
| Campo | Valor |
| :--- | :--- |
| Código | S101 |

**Resultado esperado:**
Acesso realizado com sucesso (Acesso liberado).

---

**CT02 — Validação da Regra R1 (Campo Vazio)**
| Campo | Valor |
| :--- | :--- |
| Código | (vazio) |

**Resultado esperado:**
Código é obrigatório.

---

**CT03 — Validação da Regra R2 (Código Inexistente)**
| Campo | Valor |
| :--- | :--- |
| Código | S999 |

**Resultado esperado:**
Código não encontrado.

---

**CT04 — Validação da Regra R3 (Sócio Inadimplente)**
| Campo | Valor |
| :--- | :--- |
| Código | S202 |

**Resultado esperado:**
Acesso bloqueado: Mensalidade em atraso.