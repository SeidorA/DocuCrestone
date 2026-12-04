---
title: "Limites e perguntas frequentes"
description: "Limites do teste do Preserve, limites de volume e respostas a perguntas comuns."
sidebar_position: 11
---

# Limites e perguntas frequentes

---

## Limites do teste

O Preserve pode ser testado antes da contratação. A licença de teste tem uma data de término própria e um **limite de quantidade de tabelas** que você pode arquivar (3 tabelas no teste padrão).

- O limite conta as **tabelas distintas** que a sua organização enviou para arquivar, por sistema de origem, durante **todo o teste**, não por extração.
- Reextrair uma tabela já arquivada não conta de novo.
- Uma tabela de uma extração que falhou, ou de um arquivo excluído depois, continua contando.
- O passo **Tabelas** do assistente mostra *N de M tabelas usadas no teste do Preserve*. Se a seleção adicionar mais tabelas novas do que as que restam, ele mostra *O teste arquiva até M tabelas* e você não pode iniciar a extração até remover algumas.

Com o Preserve contratado, não há limite de tabelas.

---

## Limites de volume e de tempo

:::note
Os limites de volume e de tempo de uma licença do Preserve (por exemplo, o volume arquivado incluído ou a duração do projeto de arquivamento) ainda estão sendo definidos. Esta página será atualizada quando estiverem.
:::

O que o produto faz hoje:

- As tabelas com mais de um bilhão de registros são sinalizadas nas verificações como tabelas que precisam de particionamento. Elas não são recusadas.
- As tabelas muito grandes são lidas em intervalos de chave, então uma única tabela não precisa caber em uma só leitura.
- A duração exibida no plano antes de extrair é um limite inferior no SAP: o tempo real depende do volume de dados, da quantidade de slots de Extração paralela e do destino.

---

## Perguntas frequentes

### O Preserve altera algo no SAP?

Não. O Preserve apenas lê. Ele não grava, não cria objetos e não exclui nada na origem.

### Posso arquivar apenas algumas colunas ou apenas alguns anos?

Não. O Preserve copia tabelas inteiras, com todos os seus campos e linhas. Você escolhe quais tabelas arquivar. A data de corte não filtra linhas. Consulte [Arquivos](./archives.md).

### A data de corte filtra os dados?

Não. Ela é informativa. A **Data de arquivamento** indica quando os dados foram realmente lidos. Consulte [Arquivos](./archives.md).

### Qual mandante SAP é arquivado?

O mandante em que a conexão de origem faz logon. Para arquivar vários mandantes, crie um arquivo por mandante, cada um com uma conexão para esse mandante.

### Preciso escanear novamente antes de cada extração?

Nem sempre, mas o Preserve recomenda isso quando o escaneamento tem mais de 30 dias: as contagens podem ter mudado e pode haver tabelas novas. Consulte [Inventário e escaneamento](./inventory-and-scan.md).

### Posso consultar o arquivo enquanto ele ainda está sendo extraído?

Não. Um arquivo fica **Consultável** quando todas as tabelas chegaram. Se alguma tabela falhou, ele continua não consultável. Consulte [Extrações](./extractions.md).

### Faltam algumas linhas. Preciso extrair a tabela inteira de novo?

Não. Clique em **Reextrair as N linhas** na extração: apenas as linhas que faltam são lidas novamente. Consulte [Extrações](./extractions.md).

### A conciliação compara os valores?

Não. Ela compara a quantidade de linhas por tabela, na origem e no arquivo. Comprova que não há linhas faltando nem duplicadas, mas não que cada valor seja idêntico.

### Posso arquivar no Snowflake ou no Databricks?

Ainda não. Veja os destinos compatíveis em [Primeiros passos](./getting-started.md).

### Posso editar os jobs e os nós que o Preserve criou?

Pode, depois de confirmar, mas não deve: alterá-los pode quebrar o arquivo. Consulte [Extrações](./extractions.md).

### Quem decide por quanto tempo o arquivo é mantido?

Você. O arquivo fica no seu destino e permanece lá enquanto você o mantiver. A tela **Políticas de retenção** ainda está a definir.

### Por que uma transação diz "Respondida no SAP"?

Falta no arquivo uma tabela de que a transação precisa. Uma transação só lê o arquivo que você selecionou, e cada nova extração cria um novo arquivo: inclua na mesma extração todas as tabelas de que a transação precisa. Consulte [Transações SAP](./sap-transactions.md).

### Posso conversar com o arquivo no Analyze?

Ainda não. Isso está previsto para uma versão posterior. Consulte [Consultar o arquivo](./query.md).

---

## Páginas relacionadas

- [Solução de problemas](./troubleshooting.md)
- [Perfis e permissões](./roles-and-permissions.md)
