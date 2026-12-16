---
title: "Prontidão e verificações"
description: "As sete verificações do dump que o Preserve executa antes de extrair e novamente no destino, e a tela Prontidão."
sidebar_position: 4
---

# Prontidão e verificações

Antes de você extrair, o Preserve informa se a seleção tem o que precisa para ser lida corretamente depois. Após a extração, ele verifica as mesmas coisas novamente sobre o que realmente chegou ao destino. Essas são as **sete verificações do dump**.

---

## As sete verificações do dump

Cada verificação é calculada primeiro a partir do inventário, antes de extrair, sem ler dados de negócio. Após a extração, ela é executada novamente no destino, a partir das tabelas do arquivo, dos campos lidos durante o escaneamento e da conciliação. Ela não chama o SAP novamente.

| # | Verificação | Antes de extrair (inventário) | No destino |
|---|---|---|---|
| 1 | **MANDT existe e os joins o incluem** | Conta as tabelas dependentes de mandante com MANDT na chave. | Cada tabela dependente de mandante chegou com o seu campo de mandante. |
| 2 | **O documento de material tem uma data real** | A MKPF (ECC) ou a MATDOC (S/4HANA) está selecionada e a sua data de lançamento (BUDAT) é do tipo data. | O BUDAT chegou como coluna de data, não como texto. Caso contrário, os filtros de data comparariam texto. |
| 3 | **Decimais implícitos por campo** | A TCURX está selecionada, para que os montantes possam ser escalados por moeda. | Cada campo de montante ou de quantidade (CURR, QUAN) tem o seu campo de referência carregado, e a TCURX tem linhas. |
| 4 | **ACDOCA ou BSEG** | S/4HANA: a ACDOCA contém as partidas individuais e a BSEG é uma view, que não é extraída. ECC: a BSEG é uma tabela cluster, extraída junto com a BKPF. | S/4HANA: linhas da ACDOCA. ECC: a BSEG chegou junto com a BKPF, o cabeçalho do seu documento. |
| 5 | **Listas de códigos presentes** | As listas de códigos e os valores fixos de domínio que os campos selecionados usam estão na seleção. | Essas tabelas de apoio têm linhas no arquivo. |
| 6 | **Volume e quantidade de linhas** | A maior tabela e os seus registros. Acima de um bilhão de registros, o Preserve sinaliza que ela precisa de particionamento. | Cada tabela coincide com a contagem da origem; lista as que não coincidem. |
| 7 | **Dialeto de acesso** | A plataforma de destino e o seu dialeto de consulta (por exemplo, SQL do PostgreSQL ou T-SQL). | O destino responde a consultas e informa a sua versão. |

As verificações 1, 3 e 5 são marcadas como **falha em silêncio**: se forem puladas, nada quebra, mas as respostas saem erradas (linhas de outros mandantes misturadas, montantes multiplicados por um fator, códigos técnicos em vez de textos).

:::note
Para uma origem **Oracle**, só as verificações 6 e 7 se aplicam. As verificações 1 a 5 leem tabelas e campos do SAP e mostram **Não se aplica**.
:::

### Resultados

| Resultado | Significado |
|---|---|
| **Aprovada** | A verificação está correta. |
| **Alerta** | Falta algo. O detalhe informa o quê. |
| **A decidir** | Informação que você deve revisar, por exemplo uma tabela muito grande. |
| **Não se aplica** | A verificação não se aplica a esta seleção ou origem. |
| **Pendente** | Ainda não executada (a verificação no destino é executada quando a extração termina). |

---

## Verificações prévias no assistente

O passo **Confirmar** do assistente **Nova extração** mostra **Verificações prévias à extração, a partir do inventário**.

- Se todas forem aprovadas: *As sete verificações prévias à extração foram aprovadas. Elas são executadas novamente no destino após a extração.*
- Se houver avisos: *1 aviso antes de extrair* (ou mais). Você pode extrair mesmo assim: os avisos são registrados e exibidos nas verificações do arquivo. Ou clique em **Voltar ao passo 2** e adicione o que falta.

Sem um escaneamento não há verificações prévias, e a extração não pode ser iniciada.

<!-- screenshot: Passo Confirmar com a tabela de verificações prévias à extração -->

---

## Verificações após a extração

Abra **Cofres históricos**, selecione o arquivo e abra a aba **Verificações**. Cada verificação mostra **Antes de extrair (inventário)**, **No destino** e o **Detalhe** de ambas. Quando falta uma tabela de apoio, use **Adicionar o que falta à próxima extração**.

A tela **Visão geral** também mostra **Verificações do dump**, com quantas foram aprovadas (por exemplo, *6 de 7 · 1 alerta*), e **Ver verificações**.

<!-- screenshot: Cofres históricos, aba Verificações -->

---

## Prontidão (prévia)

A tela **Prontidão** mostra seis fases pelas quais um arquivo passa após a extração: **Verificações**, **Semente**, **Ajuste**, **Validação**, **Catálogo** e **Agente**. A tela **Visão geral** mostra as mesmas fases em uma faixa (*Prontidão do arquivo · fase N de 6*).

Hoje, só a primeira fase, **Verificações**, reflete o seu arquivo: ela é o resultado das sete verificações do dump. As outras fases (perguntas medidas contra o SAP, o catálogo para o Analyze e o agente de chat) pertencem a uma versão posterior. Nesta versão, essas telas, a tela **Perguntas validadas** e o detalhe de validação de uma pergunta mostram **conteúdo de exemplo** ou *Bloqueada: não há um SAP contra o qual validar*.

:::note
Não confie nos números de fidelidade exibidos nas telas Prontidão, Perguntas validadas ou Consulta: eles são ilustrativos. A verificação contra o SAP que vale hoje é a de cada transação SAP. Consulte [Transações SAP](./sap-transactions.md).
:::

---

## Páginas relacionadas

- [Inventário e escaneamento](./inventory-and-scan.md)
- [Extrações](./extractions.md)
- [Arquivos](./archives.md)
