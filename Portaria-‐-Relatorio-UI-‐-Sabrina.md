# Resultados da Execução — Interface (UI) Portaria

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
| CT01 — Validação visual de acesso liberado | Acesso liberado | Acesso liberado | Aprovado ✅ |
| CT02 — Validação visual de erro ao enviar campo vazio | Código é obrigatório | Código é obrigatório | Aprovado ✅ |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| `report.html` | Resumo executivo da execução dos testes | [report.html](https://github.com/user-attachments/files/28410675/report.html) |
| `log.html` | Log detalhado da execução dos testes | [log.html](https://github.com/user-attachments/files/28410620/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [output.xml](https://github.com/user-attachments/files/28410633/output.xml) |

---

## Comando de execução utilizado

```bash
robot tests/portaria.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |