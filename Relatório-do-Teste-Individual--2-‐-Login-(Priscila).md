# Relatório de Execução do Segundo Teste de Interface

| Caso de Teste (CT) | Cenário de Entrada | Comportamento da Interface | Situação Final |
| :--- | :--- | :--- | :--- |
| **CTUI02** - Ambos Vazios | E-mail: (vazio)<br>Senha: (vazio) | Bloqueou o envio e exibiu o alerta esperado | 🟢 **PASS** |
| **CTUI03** - Apenas E-mail | E-mail: carlos@email.com<br>Senha: (vazio) | Bloqueou o envio e exibiu o alerta de senha | 🟢 **PASS** |
| **CTUI04** - Apenas Senha | E-mail: (vazio)<br>Senha: 123 | Bloqueou o envio e exibiu o alerta de e-mail | 🟢 **PASS** |

## Resumo do Teste 
* **Testes Planejados:** 3
* **Testes Executados:** 3
* **Sucesso (Pass):** 3
* **Falhas (Fail):** 0
* **Taxa de Assertividade:** 100% 🚀

---

## Conclusão e Evidências

O segundo script de automação rodou com absoluto sucesso. O Robot Framework interagiu com precisão ao testar as regras de restrição do formulário, deixando os campos estrategicamente em branco. 

A interface gráfica do **Lake Lounge Club** comportou-se de forma robusta, disparando as mensagens `"Email inválido"` e `"Senha inválida"` exatamente nos momentos certos. Isto comprova que o sistema impede requisições incompletas e protege a integridade da autenticação antes de acionar o servidor.

### Evidência de Execução 

<img width="1179" height="398" alt="image" src="https://github.com/user-attachments/assets/f8b94302-7158-4348-abb9-2fd69ad45e56" />
