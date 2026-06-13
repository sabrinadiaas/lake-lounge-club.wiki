# Relatório de Execução de Testes — Limite Mensal
**Responsável:** Mariana \
**Módulo:** Gestão de Convites \
**Endpoint:** `POST /api/convites`

## Ambiente de testes
*   **Ferramenta:** Postman
*   **Ambiente:** Local (localhost)
*   **Base URL:** http://localhost:3000
*   **Data de execução:** 12/06/2026

---

## Casos de Teste e Evidências

### CT01 — Quantidade abaixo do limite (3º Convite)
*   **Resultado esperado:** 201 - Convite emitido com sucesso
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/1c9b6998-cafd-4521-b5a3-d9fbb5b59bdb" />

### CT02 - Limite exato / Borda (4º Convite)
*   **Resultado esperado:** 201 - Convite emitido com sucesso
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/04ff5dc8-9fc0-4279-b799-8ca2fb281ebe" />

### CT03 - Quantidade acima do limite (5º Convite)
*   **Resultado esperado:** 400 - Limite mensal de convites excedido
*   **Resultado obtido:** 400 - Limite mensal de convites excedido
*   **Status:** Aprovado ✅
### Evidência (Response Body - Postman):

<img width="2198" height="148" alt="image" src="https://github.com/user-attachments/assets/9e57b9a8-80eb-42f5-a511-92b6d39252cd" />

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 1 | 2 |

## Conclusão
A conclusão é que a aplicação está respondendo consistentemente com a mensagem 'Dados incompletos' e com o código de estado HTTP 400 (Bad Request) quando tenta realizar uma ação (provavelmente o envio ou emissão de um convite).
Esta resposta fixa está fazendo com que os cenários de sucesso e de erro de limite falhem, porque o servidor não está processando os dados conforme o esperado.