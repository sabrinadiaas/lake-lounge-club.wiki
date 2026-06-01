<h1 data-heading="Modelagem de Teste de API — Particionamento de Equivalência">Modelagem de Teste de API — Particionamento de Equivalência</h1>
<p><strong>Responsável:</strong> Sarah FM<br>
<strong>Módulo:</strong> Registro de dependentes<br>
<strong>Endpoint:</strong> <code>POST /api/dependentes</code></p>
<p>Este documento descreve o planejamento dos testes para o endpoint de registro de dependentes do Lake Lounge Club, utilizando a técnica de Particionamento de Equivalência para garantir a cobertura das regras de negócio.</p>
<h3 data-heading="Partições de Equivalência — Registro de Dependentes">Partições de Equivalência — Registro de Dependentes</h3>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Credenciais válidas | Dados preenchidos e idade abaixo de 21 anos. | 201 — Dependente cadastrado com sucesso.
P2 | Dados incompletos | Campo de nome não preenchido. | 400 — Dados incompletos.
P3 | Idade excedida | Idade acima de 24 anos. | 400 — Idade máxima permitida excedida (24 anos).
P4 | Maior de 21 anos | Dependente acima de 21 anos sem comprovante de ensino. | 400 — Comprovante de ensino superior obrigatório para maiores de 21 anos.

### Casos de Teste Derivados

**CT01 — Partição P1 (Credenciais válidas)**
* **Entrada:**
```json
{
  "idSocio": "S101",
  "nome": "João Silva",
  "idade": 13
}
```

Resultado esperado: 200 OK - Dependente cadastrado com sucesso

**CT02 — Partição P2 (Dados incompletos)**
* **Entrada:**

```json
{
  "idSocio": "S101",
  "idade": 16
}
```

Resultado esperado: 400 Bad Request - Dados incompletos

**CT03 — Partição P3 (Idade excedida)**

* **Entrada:**

```json
{
  "idSocio": "S202",
  "nome": "João Silva",
  "idade": 27
}
```

Resultado esperado: 400 Bad Request - Idade excedida

**CT04 — Partição P4 (Maior de 21 anos)**

* **Entrada:**

```json
{
  "idSocio": "S101",
  "nome": "João Silva",
  "idade": 22
}
```

Resultado esperado: 400 Bad Request - Comprovante de ensino superior obrigatório para maiores de 21 anos

---

# Documentação da API — Registro de Dependentes

**Responsável:** Sarah FM
**Módulo:** Registro de dependentes
**Endpoint:** `POST /api/dependentes`

### Descrição
Este endpoint é responsável por cadastrar os dependentes no sistema do Lake Lounge Club, verificando se as informações do registro estão em conformidade com as regras de negócio.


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

### Caso de Teste 01 — Credenciais Válidas (P1)

**Corpo da Requisição (Body - JSON):**
```json
{
  "idSocio": "S101",
  "nome": "João Silva",
  "idade": 13
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 201", function () {
	pm.response.to.have.status(201);
});

pm.test("Validar mensagem de sucesso no registro de dependente", function () {
	var json = pm.response.json();
	pm.expect(json.mensagem).to.eql("Dependente cadastrado com sucesso");
});
```

### Caso de Teste 02 — Dados Incompletos (P2)
**Corpo da Requisição (Body - JSON):**

```json
{
  "idSocio": "S101",
  "idade": 16
}
````
**Scripts de Teste (Aba "Tests" do Postman):**
```JavaScript
pm.test("Status code deve ser 400", function () {
	pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para dados incompletos", function () {
	var json = pm.response.json();
	pm.expect(json.mensagem).to.eql("Dados incompletos");
});
```

### Caso de Teste 03 — Idade Excedida (P3)
**Corpo da Requisição (Body - JSON):**

```json
{
  "idSocio": "S202",
  "nome": "João Silva",
  "idade": 27
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 400", function () {
	pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para idade excedida", function () {
	var json = pm.response.json();
	pm.expect(json.mensagem).to.eql("Idade máxima permitida excedida (24 anos)");
});
```

### Caso de Teste 04 — Maior de 21 anos (P4)
**Corpo da Requisição (Body - JSON):**

```json
{
  "idSocio": "S101",
  "nome": "João Silva",
  "idade": 22
}
```
**Scripts de Teste (Aba "Tests" do Postman):**

```JavaScript
pm.test("Status code deve ser 400", function () {
	pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para maior de 21 sem comprovante", function () {
	var json = pm.response.json();
	pm.expect(json.mensagem).to.eql("Comprovante de ensino superior obrigatório para maiores de 21 anos");
});
```

---

<h1 data-heading="Resultados de Execução de Testes">Resultados de Execução de Testes</h1>
<p><strong>Responsável:</strong> Sarah FM<br>
<strong>Módulo:</strong> Registro de dependentes<br>
<strong>Endpoint:</strong> <code>POST /api/dependentes</code></p>
<h2 data-heading="Ambiente de testes">Ambiente de testes</h2>
<ul>
<li><strong>Ferramenta:</strong> Postman</li>
<li><strong>Ambiente:</strong> Local (localhost)</li>
<li><strong>Base URL:</strong> http://localhost:3000</li>
<li><strong>Data de execução:</strong> 01/06/2026</li>
</ul>
<hr>
<h2 data-heading="Casos de Teste e Evidências">Casos de Teste e Evidências</h2>
<h3 data-heading="CT01 —  Credenciais Válidas">CT01 —  Credenciais Válidas</h3>
<ul>
<li><strong>Resultado esperado:</strong> 201 Created — Dependente cadastrado com sucesso</li>
<li><strong>Resultado obtido:</strong> 201 Created — Dependente cadastrado com sucesso</li>
<li><strong>Status:</strong> Aprovado ✅</li>
<li><strong>Evidência (Response Body - Postman):</strong></li>
</ul>
<img width="796" height="290" alt="CT1P1" src="https://github.com/user-attachments/assets/df393b25-5d11-4e69-a643-fd79c5e9dcd7" />
<img width="793" height="266" alt="CT1P2" src="https://github.com/user-attachments/assets/08467cfd-f003-4baa-b154-666b72e14b74" />

<h3 data-heading="CT02 — Dados Incompletos">CT02 — Dados Incompletos</h3>
<ul>
<li><strong>Resultado esperado:</strong> 400 Bad Request — Dados incompletos</li>
<li><strong>Resultado obtido:</strong> 400 Bad Request — Dados incompletos</li>
<li><strong>Status:</strong> Aprovado ✅</li>
<li><strong>Evidência (Response Body - Postman):</strong></li>
</ul
<img width="804" height="228" alt="CT2P1" src="https://github.com/user-attachments/assets/2c764012-dfd0-4c81-8d04-eff752a66369" />
<img width="793" height="246" alt="CT2P2" src="https://github.com/user-attachments/assets/2e215441-3b72-4591-8cc3-2eda67881da9" />

<h3 data-heading="CT03 — Idade Excedida">CT03 — Idade Excedida</h3>
<ul>
<li><strong>Resultado esperado:</strong> 400 Bad Request — Idade máxima permitida excedida (24 anos)</li>
<li><strong>Resultado obtido:</strong> 400 Bad Request — Idade máxima permitida excedida (24 anos)</li>
<li><strong>Status:</strong> Aprovado ✅</li>
<li><strong>Evidência (Response Body - Postman):</strong></li>
</ul>
<img width="789" height="264" alt="CT3P1" src="https://github.com/user-attachments/assets/7ab458cc-d045-4fc6-9920-ac25074ef879" />
<img width="795" height="276" alt="CT3P2" src="https://github.com/user-attachments/assets/361713d3-94b7-4529-8cb1-54dc7a3f1cda" />

<h3 data-heading="CT04 — Maior de 21 anos">CT04 — Maior de 21 anos</h3>
<ul>
<li><strong>Resultado esperado:</strong> 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos</li>
<li><strong>Resultado obtido:</strong> 400 Bad Request — Comprovante de ensino superior obrigatório para maiores de 21 anos</li>
<li><strong>Status:</strong> Aprovado ✅</li>
<li><strong>Evidência (Response Body - Postman):</strong></li>
</ul>
<img width="790" height="259" alt="CT4P1" src="https://github.com/user-attachments/assets/1fdf9de7-6f8f-4108-a819-2b6bfb40f5f2" />
<img width="791" height="262" alt="CT4P2" src="https://github.com/user-attachments/assets/de20d105-d36e-46df-bea0-2db2511c8d04" />

<h2 data-heading="Resumo dos resultados">Resumo dos resultados</h2>

Total de testes | Aprovados | Reprovados
-- | -- | --
4 | 4 | 0

