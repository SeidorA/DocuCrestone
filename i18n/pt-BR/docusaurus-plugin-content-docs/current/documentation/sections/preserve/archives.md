---
title: "Arquivos"
description: "Cofres históricos: códigos dos arquivos, as duas datas do arquivo, as abas Tabelas, Verificações, Catálogo e Extrações, e a conexão de consulta."
sidebar_position: 6
---

# Arquivos (Cofres históricos)

Cada **arquivo** é uma cópia da origem congelada em uma data. Abra **Preserve** → **Cofres históricos** para ver todos os arquivos do workspace.

<!-- screenshot: Lista de Cofres históricos com um arquivo selecionado e as suas abas -->

---

## A lista de arquivos

| Coluna | Significado |
|---|---|
| **Arquivo** | O código do arquivo, por exemplo `ARC-ECC-PRD-2024-12`. É formado a partir do nome da conexão de origem e do mês de corte; um segundo arquivo com a mesma base recebe `-2`, `-3`… |
| **Origem** | A conexão de origem e a versão detectada (por exemplo, *SAP ECC 6.0* ou *S/4HANA*). |
| **Data de corte** | A data informada quando o arquivo foi criado. |
| **Destino** | A plataforma e a conexão em que o arquivo foi carregado, e a conexão com que ele é lido: **Consultado com** *conexão*, ou **Consultado com a conexão de carga** (não recomendado). |
| **Volume** | Tamanho na origem, e **tabelas · linhas**. |
| **Status** | **Consultável**, ou **Extraindo N%**. |

Clique em um arquivo para abrir as suas abas abaixo da lista. Enquanto ele ainda está sendo extraído, só a aba **Extrações** tem conteúdo: *Este arquivo ainda está sendo extraído*.

---

## Data de corte e data de arquivamento

Todo arquivo tem **duas datas**, sempre exibidas juntas no topo das telas do Preserve e no visualizador de transações SAP:

| Data | Quem a define | Significado |
|---|---|---|
| **Data de corte** | Você, no assistente. | A data que o arquivo representa, por exemplo quando o sistema foi congelado. **Ela não filtra o que foi extraído.** |
| **Data de arquivamento** | O Preserve. | Quando as tabelas foram realmente lidas da origem. Se as tabelas foram lidas em dias diferentes, mostra um intervalo (de – até). |

O Preserve sempre copia tabelas inteiras. Se você olhasse apenas a data de corte, poderia pensar que os dados são daquela data, quando na verdade foram lidos depois. Por isso as duas datas são sempre exibidas.

Cada tabela do arquivo no destino também tem duas colunas adicionais: `_archive_code` (o código do arquivo) e `_archived_at` (quando a origem foi lida para essa tabela). Assim, uma consulta feita diretamente no destino consegue saber em que data os seus dados são válidos.

:::note
Um arquivo congelado não está "desatualizado": ele está correto na sua data de arquivamento. As perguntas sobre o estado atual (pedidos em aberto, estoque atual) são respondidas naquela data. Só o SAP pode dizer como estão hoje.
:::

---

## Aba Tabelas

Lista as tabelas do arquivo com **Tabela**, **Descrição**, **Componente**, **Classe de dados**, **Registros**, **No arquivo** e **Conciliação** (**Confere** ou *Faltam N linhas*).

A coluna **No arquivo** informa como cada tabela pode ser usada a partir de um arquivo:

- **Pode ser respondida a partir do arquivo**: responde perguntas sobre o passado da mesma forma que no SAP.
- **Respondida na data de corte**: dados mestres, mostrados como estavam na data de corte.
- **Não pode ser respondida a partir de um arquivo**: tabelas operacionais que mudam com a operação diária. O seu estado "atual" exige o SAP; elas podem ser consultadas em uma data.

As listas de códigos da origem que não foram arquivadas aparecem no final como **Não extraída** / **Não está no dump**, para que você possa adicioná-las em uma extração posterior. Clique em uma tabela para abrir os seus campos.

As tabelas mantêm os seus nomes SAP no destino. Se a conexão de origem não estiver mais disponível, a aba lista apenas os nomes das tabelas arquivadas.

## Aba Verificações

As sete verificações do dump, antes de extrair e no destino. Consulte [Prontidão e verificações](./readiness-checks.md).

## Aba Catálogo (prévia)

O catálogo lista de quais tabelas arquivadas as perguntas validadas precisam, para o chat do Analyze. Ele pertence a uma versão posterior e hoje mostra conteúdo de exemplo ou *Aguardando validação*. As tabelas que você pode consultar hoje estão no catálogo de datasets. Consulte [Datasets](./datasets.md).

## Aba Extrações

As extrações deste arquivo: a primeira e qualquer reextração de linhas que faltavam. Clique em uma delas para abri-la em **Extrações**. Consulte [Extrações](./extractions.md).

---

## Onde o arquivo é armazenado

Cada arquivo recebe um schema próprio no destino, com o nome do código do arquivo em minúsculas (por exemplo, `ARC-ECC-2026-10` vira `arc_ecc_2026_10`).

- **PostgreSQL, SQL Server, Fabric SQL database e Fabric Warehouse**: uma tabela por tabela SAP, com os tipos do dicionário do SAP.
- **Fabric Lakehouse**: tabelas Delta em `Tables/`, sob o schema do arquivo. O endpoint de análise SQL do Lakehouse mostra uma nova tabela cerca de 40 segundos depois que ela é gravada.

---

## A conexão de consulta

A **conexão de consulta** é o usuário somente leitura que as transações SAP (e, em versões posteriores, a grade de consulta e o Analyze) usam para ler o arquivo. Ela é escolhida no assistente, em **Corte e destino**. Deve ser uma conexão do mesmo tipo que o destino, apontando para o mesmo servidor e banco de dados com outro usuário.

Assim, um usuário carrega enquanto outro, somente leitura, consulta: nada do que lê o arquivo a partir do Crestone pode modificá-lo.

- **PostgreSQL**: o Preserve concede ao usuário de consulta o acesso de leitura ao schema do arquivo, inclusive às tabelas carregadas depois por reextrações.
- **SQL Server e Fabric**: conceda você mesmo o acesso de leitura. Consulte [Primeiros passos](./getting-started.md).

### Alterar a conexão de consulta

A conexão de consulta de um arquivo existente pode ser alterada, por exemplo para passar do usuário de carga para um usuário somente leitura. No PostgreSQL, o Preserve primeiro concede o acesso de leitura ao novo usuário; se não conseguir, a alteração não é feita e o motivo é exibido. Alterá-la requer a permissão para administrar o Preserve.

:::note
A tela **Cofres históricos** ainda não tem um botão para alterar a conexão de consulta. Peça ao administrador do Crestone que faça a alteração.
:::

---

## Páginas relacionadas

- [Transações SAP](./sap-transactions.md)
- [Consultar o arquivo](./query.md)
- [Datasets](./datasets.md)
