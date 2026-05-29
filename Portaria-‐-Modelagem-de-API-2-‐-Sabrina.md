# Modelagem de Teste de API 2 — Tabela de Decisão

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)
**Endpoint:** `POST /api/portaria/validar`  
**Técnica Aplicada:** Tabela de Decisão

Este documento modela os cenários de erro de leitura do código de barras da carteirinha na portaria, cruzando a validade do formato com a existência do cadastro no banco de dados.

### Tabela de Decisão — Validação de Leitura
| Condição / Regra | Regra 1 (CT01) | Regra 2 (CT02) | Regra 3 (CT03) |
| :--- | :---: | :---: | :---: |
| **Código preenchido?** | NÃO | SIM | SIM |
| **Código existe no banco?** | N/A | NÃO | SIM |
| **Ação do Sistema** | Erro 400 | Erro 404 | Processar status |
| **Mensagem Esperada** | "Código é obrigatório" | "Código não encontrado" | Retornar liberação/bloqueio |

---

### Casos de Teste Derivados

**CT01 — Validação da Regra 1 (Código Vazio/Falha do Leitor)**
* **Entrada (Body):**
```json
{
  "codigo": ""
}
```
Resultado Esperado: 400 Bad Request — Mensagem: "Código é obrigatório"

**CT02 — Validação da Regra 2 (Código Inexistente)**
* **Entrada (Body):**
```json
{
  "codigo": "S999"
}
```
Resultado Esperado: 404 Not Found — Mensagem: "Código não encontrado"

**CT03 — Validação da Regra 3 (Código Correto)**
* **Entrada (Body):**

```json
{
  "codigo": "S101"
}
```
Resultado Esperado: 200 OK — Acesso liberado