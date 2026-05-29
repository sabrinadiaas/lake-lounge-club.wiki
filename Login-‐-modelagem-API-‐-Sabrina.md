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

<img width="740" height="196" alt="Captura de tela 2026-05-29 170343" src="https://github.com/user-attachments/assets/3bfb689f-8d36-4399-a5a6-33ccbbbbe37f" />

**CT02 — Partição P2 (E-mail Inválido)**
* **Entrada:**

```json
{
  "email": "carlosemail.com",
  "senha": "123"
}
```

<img width="734" height="181" alt="Captura de tela 2026-05-29 170239" src="https://github.com/user-attachments/assets/f52a8d43-f03e-4730-a6a2-d8820b97b624" />

**CT03 — Partição P3 (Senha Curta)**

* **Entrada:**

```json
{
  "email": "carlos@email.com",
  "senha": "1"
}
```

<img width="738" height="170" alt="Captura de tela 2026-05-29 170308" src="https://github.com/user-attachments/assets/adc7e72d-9d1a-4aba-86fb-d69368de0e84" />


