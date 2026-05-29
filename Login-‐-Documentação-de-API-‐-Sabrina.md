# Documentação da API — Autenticação de Usuário

**Responsável:** Sabrina
**Módulo:** Login
**Endpoint:** `POST /api/login`

### Descrição
Este endpoint é responsável por autenticar os sócios no sistema do Lake Lounge Club, permitindo o acesso às funcionalidades exclusivas do aplicativo mobile e web.

---

### Requisição (Request)

**Método:** `POST`  
**URL:** `http://localhost:3000/api/login`

**Headers:**
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

**Corpo (Body - JSON):**
```json
{
  "email": "string",
  "senha": "string"
}
```

### Respostas (Responses)

**200 — OK (Sucesso)**

Retornado quando as credenciais estão corretas e o usuário é autenticado.

```json
{
  "mensagem": "Login realizado com sucesso",
  "idSocio": "S101"
}
```

**400 — Bad Request (Erro de Validação)**

Retornado quando o e-mail está em formato inválido ou a senha possui menos de 3 caracteres.

```json
{
  "mensagem": "Email inválido"
}
```
Ou:

```json
{
  "mensagem": "Senha inválida"
}
```

**401 — Unauthorized (Credenciais Incorretas)**

Retornado quando o e-mail ou a senha não coincidem com nenhum registro no banco de dados.

```json
{
  "mensagem": "Credenciais incorretas"
}
```

**500 — Internal Server Error**

Retornado em caso de falha inesperada no servidor.

```json
{
  "status": "erro",
  "mensagem": "Erro interno do servidor"
}
```