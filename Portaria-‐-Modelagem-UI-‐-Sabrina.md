# Modelagem de Testes de Interface (UI)

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)
**Ferramentas:** Robot Framework + SeleniumLibrary

Este documento descreve os cenários de teste de interface (tela) para o painel do recepcionista do Lake Lounge Club. O objetivo é validar o comportamento visual do sistema e as interações do usuário (digitação e clique) ao processar a leitura de códigos na portaria.

---

### Cenários de Teste (Formato BDD)

**Cenário 01: Validação visual de acesso liberado (Sócio Adimplente)**
*   **Dado** que o recepcionista acessa a página da Portaria
*   **Quando** ele digita o código válido "S101" no campo de leitura
*   **E** clica no botão "Validar Acesso"
*   **Então** o sistema deve exibir a mensagem "Acesso liberado" na tela
*   **E** a cor da caixa de aviso deve ficar verde

---

**Cenário 02: Validação visual de erro ao enviar campo vazio**
*   **Dado** que o recepcionista acessa a página da Portaria
*   **Quando** ele não preenche o campo de código (deixa vazio)
*   **E** clica no botão "Validar Acesso"
*   **Então** o sistema deve exibir um alerta na tela com a mensagem "Código é obrigatório"