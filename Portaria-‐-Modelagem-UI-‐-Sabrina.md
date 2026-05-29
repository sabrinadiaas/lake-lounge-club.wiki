# Modelagem de Teste Web — Tabela de Decisão

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)
**Ferramentas:** Robot Framework + SeleniumLibrary
**Interface:** Tela do Recepcionista (Validação de Acesso)

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 |
| :--- | :---: | :---: |
| **R1 — Código preenchido** | S | N |
| **R2 — Código válido (Sócio Adimplente)** | S | - |
| **Resultado esperado** | Acesso liberado | Código obrigatório |

---

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação visual de acesso liberado (Regras R1 e R2)**
| Campo | Valor |
| :--- | :--- |
| Código | S101 |

**Resultado esperado:**
O sistema deve exibir a mensagem "Acesso liberado" na tela e a cor da caixa de aviso deve ficar verde.

---

**CT02 — Validação visual de erro ao enviar campo vazio (Faha na Regra R1)**
| Campo | Valor |
| :--- | :--- |
| Código | (vazio) |

**Resultado esperado:**
O sistema deve exibir um alerta na tela com a mensagem "Código é obrigatório".