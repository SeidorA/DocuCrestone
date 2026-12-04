---
title: "Consultar o arquivo"
description: "As formas de consultar um arquivo do Preserve hoje, a regra da resposta em uma data e a prévia da tela Consulta."
sidebar_position: 7
---

# Consultar o arquivo

Um arquivo pode ser consultado quando o seu status é **Consultável**, ou seja, quando todas as tabelas da extração chegaram. Nesta versão, há duas formas de consultá-lo:

1. **Transações SAP** sobre o arquivo, com a mesma tela de seleção e a mesma saída que você tinha no SAP. Esta é a forma principal. Consulte [Transações SAP](./sap-transactions.md).
2. **SQL diretamente no destino**, com as suas próprias ferramentas e o usuário de consulta somente leitura.

A tela **Consulta**, com uma grade e filtros, e o chat do **Analyze** sobre o arquivo pertencem a uma versão posterior (consulte [Prévia da tela Consulta](#prévia-da-tela-consulta)).

---

## Toda resposta tem uma data

Um arquivo está congelado. Toda resposta obtida dele é válida **na sua data de arquivamento**, não hoje. O Preserve distingue três tipos de resposta:

| Tipo | Exemplo | Como é respondida |
|---|---|---|
| **Resposta** | Faturamento por cliente em 2024. | O arquivo a responde. A data não importa: o faturamento de 2024 é o mesmo hoje e daqui a um ano. |
| **Resposta em uma data** | Quais pedidos de compra estão em aberto? | Respondida na data do arquivo, com o que estava em aberto naquele momento. É uma resposta, não um erro. |
| **Exige SAP** | Estoque atual, remessas em aberto, pedidos em andamento hoje. | Um arquivo não consegue respondê-las com honestidade. Elas são respondidas no SAP. |

Por isso a **Data de corte** e a **Data de arquivamento** estão sempre visíveis no topo das telas do Preserve e no visualizador de transações. Consulte [Arquivos](./archives.md).

---

## Consultar o destino com SQL

O arquivo é um conjunto de tabelas comuns no seu destino, então qualquer ferramenta capaz de lê-lo (um cliente SQL, o Power BI, um notebook) pode consultá-lo.

1. Conecte-se com o **usuário de consulta somente leitura**, nunca com o usuário de carga.
2. Encontre o schema do arquivo: o código do arquivo em minúsculas, com `-` substituído por `_` (por exemplo, `arc_ecc_2026_10`).
3. Consulte as tabelas pelos seus nomes SAP (EKKO, BKPF, VBRK…).

Tenha em mente as mesmas regras que as verificações do dump protegem:

- **Mandante**: as tabelas dependentes de mandante mantêm a sua coluna MANDT. Inclua-a em todos os joins.
- **Montantes**: os campos CURR são armazenados como o SAP os armazena. Para moedas com uma quantidade de casas decimais diferente de duas, escale-os com a TCURX, como o SAP faz.
- **Códigos**: use as listas de códigos e a DD07T para obter os textos.
- **Datas**: cada linha tem `_archive_code` e `_archived_at`. Informe `_archived_at` junto com os seus resultados.

:::tip
Para ver um exemplo que funciona, abra uma transação SAP, execute-a e clique em **Ver a consulta**: ela mostra o SQL exato que gerou a lista, e você pode reutilizá-lo como ponto de partida.
:::

---

## Prévia da tela Consulta

A tela **Consulta** (no grupo **Consulta** da barra lateral do Preserve) mostra como funcionará a grade de consulta de uma versão posterior:

- Escolha uma **Pergunta validada ou tabela** e filtre-a (por exemplo, **Empresa**, **Ano**, **Fornecedor**).
- Um cabeçalho fixo mostra o arquivo, a sua data e o estado da última extração (**Extraído**, **Conciliado**, **Conferido**, **Validado**).
- Cada resultado mostra as tabelas de onde vem, **Ver a consulta** com o SQL exato, e **Exportar**.
- As perguntas sobre "agora" são respondidas na data do arquivo (*Este é o estado em* e a data), com um link para as linhas que havia.
- As perguntas que o arquivo não consegue responder aparecem em **O que este arquivo não responde**, marcadas como **Requer SAP**, em vez de ficarem ocultas.

:::note
Nesta versão, ainda não é possível executar consultas no destino a partir desta tela. As perguntas, os valores e os fornecedores que ela mostra são **dados de exemplo ilustrativos**, assim como as telas **Perguntas validadas** e **Log de auditoria**. Use as transações SAP ou SQL no destino para consultar o seu arquivo.
:::

<!-- screenshot: Prévia da tela Consulta com a grade de resultados e o cabeçalho de congelado na data -->

---

## Analyze

O link **Perguntar no Analyze** da barra do arquivo ainda não está disponível para arquivos: *O Analyze ainda não pode consultar este arquivo*. O chat sobre o arquivo está previsto para uma versão posterior.

Cada tabela arquivada é registrada no catálogo de datasets e começa **não habilitada para o Analyze**. Consulte [Datasets](./datasets.md).

---

## Páginas relacionadas

- [Transações SAP](./sap-transactions.md)
- [Arquivos](./archives.md)
- [Perfis e permissões](./roles-and-permissions.md)
