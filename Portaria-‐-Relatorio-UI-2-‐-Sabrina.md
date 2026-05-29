# Resultados da Execução — Interface (UI) Portaria 2

**Responsável:** Sabrina
**Módulo:** Portaria (Catraca)

## Ambiente de Testes

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:3000/ |
| **Data de execução** | 29/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Validação de Acesso Liberado | Acesso realizado com sucesso | Acesso realizado com sucesso | Aprovado ✅ |
| CT02 — Validação da Regra R1 (Campo Vazio) | Código é obrigatório | Código é obrigatório | Aprovado ✅ |
| CT03 — Validação da Regra R2 (Código Inexistente) | Código não encontrado | Código não encontrado | Aprovado ✅ |
| CT04 — Validação da Regra R3 (Sócio Inadimplente) | Acesso bloqueado | Acesso bloqueado | Aprovado ✅ |

---

## Arquivos de Evidência da Execução
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| `report.html` | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28410904/report.html) |
| `log.html` | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28410910/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28410917/output.xml) |

> **Nota:** Os arquivos de evidência física gerados pelo comando encontram-se disponíveis na raiz do repositório de testes do projeto.
---

## Comando de execução utilizado

```bash
robot tests/portaria2.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |