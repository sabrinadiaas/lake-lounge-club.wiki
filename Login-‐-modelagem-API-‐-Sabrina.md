# Modelagem de Teste de API — Particionamento de Equivalência

**Responsável:** Sabrina
**Módulo:** Login (App do Sócio)
**Endpoint:** `POST /api/login`

Este documento descreve o planejamento dos testes para o endpoint de autenticação do Lake Lounge Club, utilizando a técnica de Particionamento de Equivalência para garantir a cobertura das regras de negócio.

### Partições de Equivalência — Autenticação
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Credenciais Válidas | E-mail cadastrado e senha correta (mínimo 3 caracteres) | 200 — Login realizado com sucesso |
| **P2** | E-mail Inválido | E-mail sem o caractere '@' ou campo vazio | 400 — Email inválido |
| **P3** | Senha Inválida | Senha com menos de 3 caracteres | 400 — Senha inválida |

---

### Casos de Teste Derivados

**CT01 — Partição P1 (Sucesso)**
* **Entrada:**
```json
{
  "email": "carlos@email.com",
  "senha": "123"
}
```

Resultado esperado: 200 OK - Login realizado com sucesso

**CT02 — Partição P2 (E-mail Inválido)**
* **Entrada:**

```json
{
  "email": "carlosemail.com",
  "senha": "123"
}
```

Resultado esperado: 400 Bad Request - Email inválido

**CT03 — Partição P3 (Senha Curta)**

* **Entrada:**

```json
{
  "email": "carlos@email.com",
  "senha": "1"
}
```

Resultado esperado: 400 Bad Request - Senha inválida

