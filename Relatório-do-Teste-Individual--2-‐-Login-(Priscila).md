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

<img width="1179" height="398" alt="Captura de tela 2026-06-04 194600" src="https://github.com/user-attachments/assets/a1f760ee-5500-464c-aff4-cd816d7c254a" />

### Link do repositório:

[UI - 2](https://github.com/sabrinadiaas/lake-lounge-club/commit/04ff5b81ff5b0895a1a93a8aa4dc4cd513ac490f)

Comando de execução utilizado

``robot login_tests2_individual.robot``