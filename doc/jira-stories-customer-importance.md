# Jira Stories - Classificação de Importância do Cliente Baseada no Nome

> **Note:** This file documents the Jira items created for tracking this work. The corresponding Jira issues have been created in the COG-GTM project (MBA board).

---

## Epic: Classificação de Importância do Cliente Baseada no Nome

- **Jira Key:** [MBA-1352](https://cog-gtm.atlassian.net/browse/MBA-1352)
- **Assignee:** Shawn
- **Description:** Alterar o critério de classificação de importância do cliente nos programas de análise de cartão de crédito. A regra atual classifica o cliente com base no número da conta (conta '0001' = VERY VIP, demais = REGULAR). A nova regra deve classificar com base no número de letras do nome do cliente: 10+ letras (excluindo espaços) = VERY VIP, menos de 10 = REGULAR. A mudança afeta os fluxos sequencial (CSSTATUS.cbl) e assíncrono (CSSTATS2.cbl).

---

## Story 1: Alterar lógica de classificação no fluxo sequencial (CSSTATUS.cbl)

- **Jira Key:** [MBA-1353](https://cog-gtm.atlassian.net/browse/MBA-1353)
- **Assignee:** Shawn
- **Parent Epic:** MBA-1352
- **Description:** No programa `src/CSSTATUS.cbl`, substituir a lógica de classificação atual (baseada no número da conta) por uma lógica que lê o nome do cliente do container GETNAMECONTAINER, conta as letras alfabéticas (excluindo espaços) e classifica: 10+ letras → VERY VIP, menos de 10 → REGULAR.
- **Acceptance Criteria:**
  - O programa lê o nome do container.
  - A contagem exclui espaços.
  - Classificação correta por faixa.
  - Comentários atualizados.

---

## Story 2: Alterar lógica de classificação no fluxo assíncrono (CSSTATS2.cbl)

- **Jira Key:** [MBA-1354](https://cog-gtm.atlassian.net/browse/MBA-1354)
- **Assignee:** Shawn
- **Parent Epic:** MBA-1352
- **Description:** No programa `src/CSSTATS2.cbl`, substituir a lógica de classificação atual por uma que replica o lookup do nome internamente (pois no fluxo assíncrono o container GETNAMECONTAINER pode não estar disponível), conta letras e classifica.
- **Acceptance Criteria:**
  - O programa obtém o nome replicando a lógica do GETNAME.
  - Contagem exclui espaços.
  - Classificação correta.
  - Comentários atualizados.

---

## Story 3: Validação end-to-end da nova classificação

- **Jira Key:** [MBA-1355](https://cog-gtm.atlassian.net/browse/MBA-1355)
- **Assignee:** Shawn
- **Parent Epic:** MBA-1352
- **Description:** Validar que ambos os fluxos (sequencial via SEQPNT e assíncrono via ASYNCPNT) produzem o mesmo resultado de classificação. Conta '0001' (PRADEEP GOHIL, 12 letras) = VERY VIP. Outras contas (JOE BLOGS, 8 letras) = REGULAR.
- **Acceptance Criteria:**
  - Fluxos retornam mesma classificação para mesma conta.
  - Sem regressão nos demais campos.
