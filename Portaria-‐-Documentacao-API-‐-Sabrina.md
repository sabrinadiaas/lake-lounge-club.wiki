# Documentação da API — Validação de Portaria

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)
**Endpoint:** `POST /api/portaria/validar`

### Descrição
Endpoint responsável por receber a leitura do código de barras da carteirinha (física ou digital) e validar a entrada na catraca baseada no status financeiro do sócio ou dependente.

---

### Requisição (Request)

**Método:** `POST`  
**URL:** `http://localhost:3000/api/portaria/validar`

**Headers:**
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

**Corpo (Body - JSON):**
```json
{
  "codigo": "string (Ex: S101)"
}
```

### Respostas (Responses)

**200 — OK (Acesso Liberado)**

Retornado quando o sócio existe e está com a mensalidade em dia (Adimplente).

```json
{
  "mensagem": "Acesso liberado",
  "nome": "Carlos Silva"
}
```

**403 — Forbidden (Acesso Bloqueado)**

Retornado quando o sócio existe, mas possui mensalidade atrasada (Inadimplente).

```json
{
  "mensagem": "Acesso bloqueado: Mensalidade em atraso"
}
```

**404 — Not Found (Código Inexistente)**

Retornado quando o leitor escaneia um código que não pertence a nenhum registro no banco de dados.

```json
{
  "mensagem": "Código não encontrado"
}
```

**400 — Bad Request (Erro de Leitura)**

Retornado quando ocorre falha na leitora e o campo do código chega vazio.

```json
{
  "mensagem": "Código é obrigatório"
}
```