## Modelagem de Teste de API - Senha

Endpoint

`Post/api/Login`

Teste de Borda - Senha
| índice | Descrição  | Limite de Borda  | Resultado Esperado |
| :--- | :---: | ---: | ---: |
| B1 | Valor minimo| 3 caracteres |Valido |
| B2 | Abaixo do Mínimo | 2 caracteres  |Inválida |
| B3 | Borda Vazia | 0 |Inválida |

## Casos de Teste

* ### **Borda B1: Comprimento no Limite Mínimo (3 caracteres)**

<img width="443" height="139" alt="image" src="https://github.com/user-attachments/assets/b591af2e-c8ec-48bc-9d92-bb2ff0e6d775" />

### **Resultado Esperado**

Login realizado com sucesso

* ### **Borda B2: Comprimento Abaixo do Limite Mínimo (2 caracteres)**

<img width="483" height="136" alt="image" src="https://github.com/user-attachments/assets/bdb4ee5e-c252-401b-a329-36fe5aa65776" />

### **Resultado Esperado**

Senha inválida

* ### **Borda B3: Campo de Senha Completamente Vazio (0 caracteres)**

<img width="464" height="132" alt="image" src="https://github.com/user-attachments/assets/ce3c5451-04b4-41ed-9bdd-d86bf97a6ec2" />

### **Resultado Esperado**

Senha inválida
