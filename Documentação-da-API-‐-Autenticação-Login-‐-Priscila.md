# Documentação da API - Autenticação de Usuário

`Endpoint`

POST /api/login

## Descrição
Responsável por realizar a autenticação de clientes e adminstradores no aplicativo. Caso os dados enviados sejam válidos, o sistema valida as credenciais e retorna um token de acesso para navegar no aplicativo.

## Requisição

### Headers

Plaintext

`Content-Type: application/json`

Body

<img width="501" height="169" alt="image" src="https://github.com/user-attachments/assets/d15eef84-2f12-4ca1-bc7b-21170e2a91f6" />

### Respostas 

###  **200- Autenticado com sucesso**

<img width="1286" height="416" alt="image" src="https://github.com/user-attachments/assets/86831dd6-ed2d-47d8-bede-c2d6c8d2e2f4" />

### **400- Senha inválida**

<img width="678" height="205" alt="image" src="https://github.com/user-attachments/assets/3b1e7fe7-2e2e-4f12-9d57-e55910cb0b60" />

### **401- Credenciais inválidas**

<img width="584" height="197" alt="image" src="https://github.com/user-attachments/assets/8a34f99d-2b00-43c5-99af-990b4a2a8b2c" />
