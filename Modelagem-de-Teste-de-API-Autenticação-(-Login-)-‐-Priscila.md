

# Modelagem de Teste de API

Endpoint

`POST/api/Login`

**Particição de Equivalência - E-mail**
<img width="1872" height="201" alt="image" src="https://github.com/user-attachments/assets/93705d9f-919c-401f-b504-a1a41159e0b9" />

**Análise de Valor de Borda - Senha**
<img width="1864" height="146" alt="image" src="https://github.com/user-attachments/assets/ae3e0b60-fcd2-47e8-a00e-3813baa267b6" />

# Casos de teste
### **CT01 — Partição P1: E-mail Inválido**

<img width="1171" height="169" alt="image" src="https://github.com/user-attachments/assets/35269512-7509-4674-9141-f723cf14c6d2" />

## Resultado Esperado
E-mail inválido

## CT02 — Partição P2 - E-mail não cadastrado

<img width="692" height="185" alt="image" src="https://github.com/user-attachments/assets/6fcffbd3-9c10-4b49-9b69-4baed2ca6bd5" />

### Resultado Esperado 
Credenciais inválida

## CT03 — Partição P3: Login com Sucesso 

<img width="509" height="143" alt="image" src="https://github.com/user-attachments/assets/bf444f35-2f18-4aef-809c-acd49558b12b" />


### Resultado Esperado 
Autenticado com sucesso

## CT04 — Borda B1: Senha inválida (Comprimento insuficiente)

<img width="748" height="179" alt="image" src="https://github.com/user-attachments/assets/48e8e593-cdbe-4341-b20b-963fead1b1af" />

### Resultado Esperado 
Senha iválida

