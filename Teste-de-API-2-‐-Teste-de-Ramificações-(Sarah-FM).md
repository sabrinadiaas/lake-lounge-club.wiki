# Modelagem de Teste de API — Teste de Ramificações

**Responsável:** Sarah FM  
**Módulo:** Registro de dependentes  
**Endpoint:** `POST /api/dependentes`

Este documento descreve o planejamento dos testes para o endpoint de registro de dependentes do Lake Lounge Club, utilizando a técnica de Particionamento de Equivalência e análise de ramificações para garantir a cobertura das regras de negócio.

### Ramificações — Registro de Dependentes
```mermaid
graph LR
    A([Recebe os dados de registro]) --> B{Dados completos?<br>idSocio, nome, idade}
    
    %% Validação de Dados Incompletos
    B -- Não --> C[Retorna 400<br>Dados incompletos]
    
    %% Validação de Maioridade de 25 anos
    B -- Sim --> D{Idade >= 25?}
    D -- Sim --> E[Retorna 400<br>Idade máxima excedida]
    
    %% Validação de Estudante (21 a 24 anos)
    D -- Não --> F{Idade entre 21 e 24?}
    F -- Sim --> G{Possui<br>comprovanteEstudo?}
    
    G -- Não --> H[Retorna 400<br>Comprovante obrigatório]
    G -- Sim --> I[Retorna 201<br>Cadastrado com sucesso]
    
    %% Fluxo para menores de 21 anos
    F -- Não <br> Menor que 21 --> I

    %% Estilos visuais para facilitar a leitura
    style C fill:#9C2007,stroke:#333,stroke-width:2px
    style E fill:#9C2007,stroke:#333,stroke-width:2px
    style H fill:#9C2007,stroke:#333,stroke-width:2px
    style I fill:#079D68,stroke:#333,stroke-width:2px
```

---

### Casos de Teste Derivados

**CT01 — Ramificação R1 (Dados incompletos – falta `idSocio`)**  
* **Entrada:**  
```json
{
  "nome": "Ana",
  "idade": 20
}
```  
* **Resultado esperado:** 400 Bad Request – Dados incompletos

**CT02 — Ramificação R2 (Dados incompletos – falta `nome`)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "idade": 20
}
```  
* **Resultado esperado:** 400 Bad Request – Dados incompletos

**CT03 — Ramificação R3 (Dados incompletos – falta `idade`)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana"
}
```  
* **Resultado esperado:** 400 Bad Request – Dados incompletos 

**CT04 — Ramificação R4 (Idade igual ao limite máximo – 25 anos)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 25
}
```  
* **Resultado esperado:** 400 Bad Request – Idade máxima permitida excedida (24 anos)

**CT05 — Ramificação R5 (Idade acima do limite – 30 anos)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 30
}
```  
* **Resultado esperado:** 400 Bad Request – Idade máxima permitida excedida (24 anos)

**CT06 — Ramificação R6 (Idade entre 21 e 24 sem comprovante – limite inferior)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 21
}
```  
* **Resultado esperado:** 400 Bad Request – Comprovante de ensino superior obrigatório para maiores de 21 anos

**CT07 — Ramificação R7 (Idade entre 21 e 24 sem comprovante – limite superior)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 24
}
```  
* **Resultado esperado:** 400 Bad Request – Comprovante de ensino superior obrigatório para maiores de 21 anos

**CT08 — Ramificação R8 (Sucesso – idade menor que 21 anos)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 20
}
```  
* **Resultado esperado:** 201 Created – Dependente cadastrado com sucesso

**CT09 — Ramificação R9 (Sucesso – idade entre 21 e 24 com comprovante)**  
* **Entrada:**  
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 22,
  "comprovanteEstudo": true
}
```  
* **Resultado esperado:** 201 Created – Dependente cadastrado com sucesso

---

# Documentação da API — Registro de Dependentes

**Responsável:** Sarah FM  
**Módulo:** Registro de dependentes  
**Endpoint:** `POST /api/dependentes`

### Descrição
Este endpoint é responsável por cadastrar os dependentes no sistema do Lake Lounge Club, verificando se as informações do registro estão em conformidade com as regras de negócio.

---

### Requisição (Request)

**Método:** `POST`  
**URL:** `http://localhost:3000/api/dependentes`

**Headers:**
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

**Corpo (Body - JSON):**
```json
{
  "idSocio": "string",
  "nome": "string",
  "idade": int,
  "comprovanteEstudo": boolean (opcional, mas obrigatório para idade ≥ 21 e ≤ 24)
}
```

### Respostas (Responses)

**200 — OK (Sucesso)**

Retornado quando as credenciais estão corretas e o dependente é validado.

```json
{
  "mensagem": "Dependente cadastrado com sucesso"
}
```

**400 — Bad Request (Erro de Validação)**

Retornado quando um dos campos não foi preenchido, a idade exceder 24 anos ou um comprovante não foi enviado para um dependente maior de 21 anos.

```json
{
  "mensagem": "Dados incompletos"
}
```

Ou:

```json
{
  "mensagem": "Idade máxima permitida excedida (24 anos)"
}
```

Ou:

```json
{
  "mensagem": "Comprovante de ensino superior obrigatório para maiores de 21 anos"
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

---

# Implementação de Teste de API no Postman

**Responsável:** Sarah FM  
**Módulo:** Registro de dependentes  
**Base URL:** `http://localhost:3000`

Este documento descreve a configuração das requisições e os scripts de automação de testes criados no Postman para o endpoint de registro de dependentes.

---

### Configuração Geral da Requisição
*   **Método:** `POST`
*   **Endpoint:** `/api/dependentes`
*   **Headers:**
    *   `Content-Type: application/json`

---

### Caso de Teste CT-01 — Dados incompletos (falta `idSocio`)

**Corpo da Requisição:**
```json
{
  "nome": "Ana",
  "idade": 20
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para dados incompletos", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dados incompletos");
});
```

---

### Caso de Teste CT-02 — Dados incompletos (falta `nome`)

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "idade": 20
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para dados incompletos", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dados incompletos");
});
```

---

### Caso de Teste CT-03 — Dados incompletos (falta `idade`)

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana"
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para dados incompletos", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dados incompletos");
});
```

---

### Caso de Teste CT-04 — Idade igual ao limite máximo 

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 25
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para idade excedida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade máxima permitida excedida (24 anos)");
});
```

---

### Caso de Teste CT-05 — Idade acima do limite máximo 

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 30
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para idade excedida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade máxima permitida excedida (24 anos)");
});
```

---

### Caso de Teste CT-06 — Idade entre 21 e 24 sem comprovante 

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 21
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para maior de 21 sem comprovante", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Comprovante de ensino superior obrigatório para maiores de 21 anos");
});
```

---

### Caso de Teste CT-07 — Idade entre 21 e 24 sem comprovante 

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 24
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para maior de 21 sem comprovante", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Comprovante de ensino superior obrigatório para maiores de 21 anos");
});
```

---

### Caso de Teste CT-08 — Sucesso: idade menor que 21 anos

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 20
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso no cadastro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dependente cadastrado com sucesso");
});
```

---

### Caso de Teste CT-09 — Sucesso: idade entre 21 e 24 com comprovante

**Corpo da Requisição:**
```json
{
  "idSocio": 1,
  "nome": "Ana",
  "idade": 22,
  "comprovanteEstudo": true
}
```

**Script de Teste (Postman):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso no cadastro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dependente cadastrado com sucesso");
});
```

---

# Resultados de Execução de Testes

**Responsável:** Sarah FM  
**Módulo:** Registro de dependentes  
**Endpoint:** `POST /api/dependentes`

## Ambiente de testes
*   **Ferramenta:** Postman
*   **Ambiente:** Local (localhost)
*   **Base URL:** http://localhost:3000
*   **Data de execução:** 01/06/2026

---

### CT01 — Dados incompletos (falta `idSocio`)
* **Resultado esperado:** 400 Bad Request — Dados incompletos
* **Resultado obtido:** 400 Bad Request — Dados incompletos
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="803" height="276" alt="CT1" src="https://github.com/user-attachments/assets/4dae8b7c-727a-486d-935d-317736ce5cbe" />


### CT02 — Dados incompletos (falta `nome`)
* **Resultado esperado:** 400 Bad Request — Dados incompletos
* **Resultado obtido:** 400 Bad Request — Dados incompletos
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="793" height="269" alt="CT2" src="https://github.com/user-attachments/assets/812d7e28-6732-4bff-96af-e148c0b805bb" />



### CT03 — Dados incompletos (falta `idade`)
* **Resultado esperado:** 400 Bad Request — Dados incompletos
* **Resultado obtido:** 400 Bad Request — Dados incompletos
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="796" height="271" alt="CT3" src="https://github.com/user-attachments/assets/08f39114-85bd-41a4-89aa-6ce66cfaec9e" />



### CT04 — Idade igual ao limite máximo 
* **Resultado esperado:** 400 Bad Request — Idade máxima permitida excedida (24 anos)
* **Resultado obtido:** 400 Bad Request — Idade máxima permitida excedida (24 anos)
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="793" height="275" alt="CT4" src="https://github.com/user-attachments/assets/7552d2a7-0a9a-48d5-bb19-37cda724ae95" />


### CT05 — Idade acima do limite máximo 
* **Resultado esperado:** 400 Bad Request — Idade máxima permitida excedida (24 anos)
* **Resultado obtido:** 400 Bad Request — Idade máxima permitida excedida (24 anos)
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):** 
<img width="797" height="252" alt="CT5" src="https://github.com/user-attachments/assets/64288bcd-1820-46e3-93d7-6478f8d5cfbb" />


### CT06 — Idade 21 anos sem comprovante de estudo
* **Resultado esperado:** 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos
* **Resultado obtido:** 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):** 
<img width="791" height="267" alt="CT6" src="https://github.com/user-attachments/assets/a611e6cd-8bbd-445f-965e-9152ef2b7c1a" /> 


### CT07 — Idade 24 anos sem comprovante de estudo
* **Resultado esperado:** 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos
* **Resultado obtido:** 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):** 
<img width="791" height="269" alt="CT7" src="https://github.com/user-attachments/assets/9950fc6f-afea-4fbe-a0b2-0aa294ec6d27" />
 


### CT08 — Sucesso: idade menor que 21 anos 
* **Resultado esperado:** 201 Created — Dependente cadastrado com sucesso
* **Resultado obtido:** 201 Created — Dependente cadastrado com sucesso
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="794" height="259" alt="CT8" src="https://github.com/user-attachments/assets/91a449f3-30bb-475f-b410-6e35a640bd32" />

### CT09 — Sucesso: idade entre 21 e 24 anos com comprovante 
* **Resultado esperado:** 201 Created — Dependente cadastrado com sucesso
* **Resultado obtido:** 201 Created — Dependente cadastrado com sucesso
* **Status:** Aprovado ✅
* **Evidência (Response Body - Postman):**  
<img width="789" height="266" alt="CT9" src="https://github.com/user-attachments/assets/43ce1fcb-8c68-4648-abb2-d1f086adf223" />


## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :-------------- | :-------- | :--------- |
| 9               | 9         | 0          |
