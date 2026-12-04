---
title: "Visão geral"
description: "O que é o CRESTONE Preserve, como um arquivo é construído e um mapa das suas telas."
sidebar_position: 1
---

# Visão geral do CRESTONE Preserve

O **CRESTONE Preserve** arquiva um sistema SAP legado (ECC ou S/4HANA), ou um banco de dados Oracle, antes que ele seja desativado. Ele copia as tabelas que você escolhe para um destino na sua própria plataforma de dados, comprova por contagem que todas as linhas chegaram e mantém o arquivo disponível para consulta. Nos arquivos SAP, você pode abrir as mesmas transações SAP que usava antes (FBL3N, VA03, ME2N e outras) e obter as mesmas listas, lidas do arquivo e verificadas contra o SAP.

<!-- screenshot: Tela Visão geral do Preserve com os quadros Arquivos, Última extração e Verificações do dump -->

---

## Por que o Preserve

Quando um sistema legado é desligado, auditores, autoridades fiscais e usuários de negócio continuam precisando do seu histórico. O Preserve oferece:

- Um **arquivo na sua própria plataforma**, em tabelas abertas (PostgreSQL, SQL Server ou Microsoft Fabric). Você decide por quanto tempo mantê-lo.
- **Prova de que o arquivo está completo**: uma contagem de linhas por tabela, na origem e no arquivo, com a lista das linhas que faltam quando os números diferem.
- **Transações SAP sobre o arquivo**, com a mesma tela de seleção e a mesma saída que no SAP.
- **Datas claras**: cada arquivo mostra a sua data de corte e a sua data de arquivamento, para que ninguém leia dados congelados como se fossem atuais.

---

## Conceitos principais

| Conceito | Descrição |
|---|---|
| **Origem** | A conexão SAP ou Oracle do workspace que é arquivada. O Preserve usa as conexões que você já tem em **Conexões** e nunca pede credenciais próprias. |
| **Inventário de origem** | O resultado do escaneamento da origem: cada tabela, o seu tipo, a sua classificação, a quantidade de registros e o tamanho. É a base para escolher o que arquivar. |
| **Extração** | Uma execução que copia as tabelas selecionadas para o destino e as concilia. O seu código tem o formato `EXT-001`. |
| **Arquivo** | A cópia congelada da origem no destino. O seu código é formado a partir da origem e do mês de corte, por exemplo `ARC-S4P-2025-03`. Os arquivos são listados em **Cofres históricos**. |
| **Data de corte** | Uma data que você informa ao criar o arquivo. É informativa: não filtra o que é extraído. |
| **Data de arquivamento** | A data e a hora em que as tabelas foram realmente lidas da origem. É definida pelo Preserve; você não a escolhe. |
| **Conciliação** | A comparação, tabela por tabela, da contagem de linhas entre o que saiu da origem e o que chegou ao arquivo. |
| **Verificações do dump** | Sete verificações executadas antes de extrair e novamente no destino. Consulte [Prontidão e verificações](./readiness-checks.md). |

:::note
O Preserve copia **tabelas inteiras**: todos os campos e todas as linhas, sem filtros. Você só escolhe quais tabelas arquivar. Das tabelas SAP dependentes de mandante, ele lê as linhas do mandante (MANDT) em que a conexão faz logon; para arquivar vários mandantes, crie um arquivo por mandante.
:::

---

## Como funciona

1. **Escaneie a origem.** O Preserve lê o dicionário do SAP (ou o catálogo do Oracle), nunca dados de negócio, e monta o inventário de origem. Consulte [Inventário e escaneamento](./inventory-and-scan.md).
2. **Escolha as tabelas.** Marque as tabelas no inventário. O Preserve avisa sobre views, tabelas operacionais e técnicas, e sobre as tabelas de apoio (listas de códigos, casas decimais das moedas) de que a seleção precisa.
3. **Defina a data de corte e o destino.** Escolha onde o arquivo ficará e qual conexão somente leitura vai consultá-lo.
4. **Verifique antes de extrair.** As sete verificações do dump são calculadas a partir do inventário e exibidas antes de você confirmar.
5. **Extraia.** O Preserve cria os jobs e os nós do Crestone, executa-os em paralelo e mostra o andamento. Consulte [Extrações](./extractions.md).
6. **Concilie.** Cada tabela é contada na origem e no arquivo. As linhas que faltam são listadas e podem ser reextraídas sozinhas.
7. **Verifique no destino.** As sete verificações são executadas novamente sobre o que o destino contém.
8. **Consulte.** Quando todas as tabelas chegam, o arquivo fica **Consultável**: abra transações SAP sobre ele ou consulte as suas tabelas no destino. Consulte [Transações SAP](./sap-transactions.md).

Cada tabela arquivada também entra no catálogo de datasets com o código do arquivo e a data de arquivamento. Consulte [Datasets](./datasets.md).

---

## Mapa das telas

Abra o Preserve pela barra lateral principal do Crestone. A barra lateral do Preserve tem três grupos:

| Grupo | Entrada | O que você faz ali |
|---|---|---|
| **Arquivo** | **Visão geral** | Resumo dos arquivos, da última extração e da sua conciliação, e das verificações do dump. |
| | **Prontidão** | Fases do arquivo após a extração (prévia). Consulte [Prontidão e verificações](./readiness-checks.md). |
| | **Cofres históricos** | Os seus arquivos, com as suas tabelas, verificações e extrações. Consulte [Arquivos](./archives.md). |
| | **Inventário de origem** | Escanear uma origem e escolher as tabelas a arquivar. Consulte [Inventário e escaneamento](./inventory-and-scan.md). |
| | **Extrações** | Andamento e conciliação de cada extração, e o assistente **Nova extração**. Consulte [Extrações](./extractions.md). |
| **Consulta** | **Consulta** | Tela de consulta (prévia). Consulte [Consultar o arquivo](./query.md). |
| | **Perguntas validadas** | Perguntas medidas contra o SAP (prévia). Consulte [Consultar o arquivo](./query.md). |
| | **Transações SAP** | Reproduzir transações SAP sobre o arquivo. Consulte [Transações SAP](./sap-transactions.md). |
| **Conformidade** | **Log de auditoria** | Registro das consultas (prévia). |
| | **Políticas de retenção** | Tela a definir. |

Uma barra no topo da maioria das telas mostra o **Arquivo** em uso, a sua **Data de corte** e a sua **Data de arquivamento**, a origem, o volume, a quantidade de tabelas e se ele está **Consultável**. Use o seletor dessa barra para trocar de arquivo.

---

## Páginas relacionadas

- [Primeiros passos](./getting-started.md)
- [Perfis e permissões](./roles-and-permissions.md)
- [Limites e perguntas frequentes](./limits-and-faq.md)
