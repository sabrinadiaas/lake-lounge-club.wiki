# Documentação da API - Autenticação de Usuário

`Endpoint`

POST /api/login

## Descrição
Responsável por realizar a autenticação de clientes e adminstradores no aplicativo. Caso os dados enviados sejam válidos, o sistema valida as credenciais e gera o acesso para navegar no aplicativo.

## Requisição

### Headers

Plaintext

`Content-Type: application/json`

Body

<img width="501" height="169" alt="image" src="https://github.com/user-attachments/assets/d15eef84-2f12-4ca1-bc7b-21170e2a91f6" />

### Respostas 

###  **200- Autenticado com sucesso**

<img width="860" height="43" alt="image" src="https://github.com/user-attachments/assets/e53fd0fc-c4af-4a96-8e1b-5b09bb378be2" />

### **400- Senha inválida**

<img width="416" height="49" alt="image" src="https://github.com/user-attachments/assets/742ef14b-c604-49bb-ad35-c010f49129b9" />

### **401- Credenciais inválidas**

<img width="530" height="38" alt="image" src="https://github.com/user-attachments/assets/199e9e37-433a-4226-9ca0-102c97f20a19" />
