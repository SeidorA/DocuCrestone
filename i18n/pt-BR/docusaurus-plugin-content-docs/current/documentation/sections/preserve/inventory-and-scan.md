---
title: "Inventário e escaneamento"
description: "Escaneie uma origem SAP ou Oracle, leia o inventário de origem e escolha as tabelas a arquivar."
sidebar_position: 3
---

# Inventário de origem e escaneamento

O **Inventário de origem** lista tudo o que a origem tem: as tabelas, a sua classificação, quantos registros cada uma contém e quanto espaço ocupa. É a base para escolher o que arquivar. Não é possível iniciar uma extração a partir de uma origem que não foi escaneada.

Abra **Preserve** → **Inventário de origem**.

<!-- screenshot: Inventário de origem com a linha de KPIs, os filtros e a lista de tabelas -->

---

## Escanear a origem

1. Escolha a **Conexão de origem**. Só são listadas as conexões SAP e Oracle do workspace.
2. Clique em **Escanear a origem** (primeiro escaneamento) ou em **Escanear novamente**.
3. Um quadro de andamento mostra **Escaneando**, com cada etapa e quantas tabelas já foram processadas.

Você pode continuar trabalhando enquanto o escaneamento é executado. O inventário anterior, se houver, é mantido até o novo escaneamento terminar. Clique em **Cancelar** para interrompê-lo: *Escaneamento cancelado. O inventário anterior é mantido.*

Escanear requer a permissão para administrar o Preserve. Consulte [Perfis e permissões](./roles-and-permissions.md).

### O que o escaneamento lê

O escaneamento **nunca lê dados de negócio**.

- **SAP**: lê o dicionário ABAP por RFC: tabelas, tipo, classe de entrega e textos, classe de dados, componente de aplicação e as tabelas base das views. A quantidade de registros vem das estatísticas do banco de dados, sem contar; quando o sistema não tem função de estatísticas, cada tabela é contada. O tamanho e os índices vêm do catálogo do banco de dados.
- **Oracle**: lê o catálogo do banco de dados com o usuário da conexão. Os schemas mantidos pelo Oracle (SYS, SYSTEM e semelhantes) são ignorados. As tabelas sem estatísticas são contadas.

Os campos, os valores fixos de domínio e os índices não são lidos de antemão: eles são lidos do SAP na primeira vez que você abre uma tabela.

### Etapas do escaneamento

| Etapa | O que acontece |
|---|---|
| **dicionário** | Tabelas, classe de dados, textos, componentes e tabelas base das views. |
| **estatísticas** | Registros estimados, a partir das estatísticas do banco de dados. |
| **contagem** | Registros por tabela, contados (só em sistemas sem estatísticas). |
| **tamanhos** | Tamanho e índices das tabelas com dados. |
| **salvamento** | Salvando o inventário. |

Se algo não pôde ser obtido (por exemplo, os tamanhos), o inventário mostra isso em **O que não foi obtido no último escaneamento**.

### Idade do escaneamento

O cabeçalho mostra **Último escaneamento**, com a data, a duração e quem o executou. Quando o escaneamento tem mais de 30 dias, o Preserve avisa *O escaneamento tem mais de 30 dias*: a quantidade de registros pode ter mudado e pode haver tabelas novas. Escaneie novamente antes de extrair.

Se o último escaneamento falhou, o inventário anterior é mantido. Verifique a conexão em **Conexões** e escaneie novamente.

---

## Ler o inventário

A linha de KPIs mostra a **versão detectada** (por exemplo, ECC 6.0 ou S/4HANA), os **objetos de dicionário**, as **tabelas transparentes**, as **tabelas com dados** e o **volume total**.

### Colunas do inventário

| Coluna | Significado |
|---|---|
| **Tabela** | Nome da tabela SAP (ou `OWNER.TABLE` no Oracle). |
| **Descrição** | Texto no idioma da conexão. |
| **Componente** | Componente de aplicação SAP (por exemplo, MM, SD, FI), obtido do dicionário. |
| **Tipo** | **Transparente**, **View** ou **Cluster**. |
| **Classe de entrega** | **Aplicação**, **Customizing**, **Temporária** ou **Sistema**. |
| **Classe de dados** | **Mestre**, **Transacional**, **Customizing** ou **Dicionário**. |
| **Campos** | Quantidade de campos (depois de lidos). |
| **Registros** | Estimados a partir das estatísticas do banco de dados, ou contados. A contagem exata é feita na extração e é a base da conciliação. |
| **Tamanho** | Tamanho no banco de dados de origem. |
| **Nota** | A marca de classificação, se houver. |

### Classificação

O Preserve classifica cada tabela a partir do dicionário e marca as que exigem uma decisão:

| Marca | Regra | O que significa |
|---|---|---|
| **View: não é extraída** | O tipo da tabela é view. | Não tem dados próprios. Extraia as tabelas que ela lê. As views nunca são extraídas. |
| **Técnica** | Classe de entrega L (exibida como **Temporária**). | Logs do sistema e dados temporários: pesados e sem utilidade para perguntas de negócio. |
| **Lista de códigos** | Tabelas de customizing e valores fixos de domínio (DD07L, DD07T). | Pequenas tabelas de apoio que dão textos aos códigos. |
| **Operacional** | Na lista curada do Preserve (por exemplo, tabelas de estoque como MARD). | Muda com a operação diária. Pode ser arquivada, mas só o SAP pode informar o seu estado atual. |
| **Tabela Z do cliente** | O nome começa com Z ou Y. | Desenvolvimento sob medida. Confirme com a área de negócio o que ela contém. |

### Detalhe da tabela

Clique em uma tabela para abrir o seu detalhe: componente, tipo, classe de entrega e de dados, registros (estimados ou contados), tamanho, os **Campos** (chave, tipo de dado, tamanho, decimais, campo de referência, valores fixos) e os **Índices**. Na primeira vez, o Preserve lê os campos do SAP (*Lendo os campos do SAP…*). O painel também informa qual regra classificou a tabela. Use **Selecionar** ou **Remover da seleção** a partir dali.

---

## Escolher as tabelas

1. Use **Buscar tabela ou descrição**, **Componente**, **Classe de entrega** e **Somente com dados** para restringir a lista.
2. Marque as tabelas, ou use **Selecionar as N tabelas correspondentes** no cabeçalho para marcar todas as tabelas que os filtros mostram.
3. Clique em **Usar em uma nova extração**. O assistente abre no passo **Tabelas**.

:::tip
As tabelas com zero registros não precisam ser extraídas para manter a sua estrutura: o Preserve as cria vazias no destino, com as suas colunas. Consulte [Extrações](./extractions.md).
:::

---

## Tabelas de apoio

Muitos campos dependem de pequenas tabelas de apoio para serem lidos corretamente: listas de códigos como a T161 (com as suas tabelas de textos), a **TCURX** para escalar os montantes por moeda e a **DD07L/DD07T** para os textos dos valores fixos. Sem elas, uma resposta mostra códigos técnicos ou montantes com a quantidade errada de casas decimais.

Quando você seleciona tabelas, o assistente verifica quais tabelas de apoio elas usam e faltam na seleção, e mostra *Faltam tabelas de apoio* com **Adicioná-la** ou **Adicionar as N**. Elas quase não pesam. Os campos são lidos do SAP em até 100 tabelas por vez; clique em **Verificar novamente** para continuar com o restante.

---

## Páginas relacionadas

- [Prontidão e verificações](./readiness-checks.md)
- [Extrações](./extractions.md)
