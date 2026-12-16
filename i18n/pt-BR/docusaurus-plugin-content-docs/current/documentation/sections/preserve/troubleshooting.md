---
title: "Solução de problemas"
description: "Casos reais de falha em escaneamentos, extrações e transações do Preserve, o que significam e o que fazer."
sidebar_position: 12
---

# Solução de problemas

Cada tabela com falha mostra a sua mensagem de erro abaixo da sua linha em **Extrações**. Esta página explica as mensagens que você tem mais chances de ver.

---

## Tabelas que falham e são reprocessadas no final

**O que você vê:** uma tabela falha primeiro e depois volta a mostrar **Extraindo** perto do fim da extração. Se falhar de novo, a sua mensagem termina com *Retried alone at the end and it failed again.* (reprocessada sozinha no final e falhou novamente).

**O que significa:** quando várias tabelas são lidas ao mesmo tempo por uma conexão SAP compartilhada, algumas chamadas podem não receber dados do SAP. O Preserve tenta novamente essas falhas até três vezes e, quando todas as faixas terminam, reprocessa cada tabela com falha sozinha, uma de cada vez. Normalmente, a tabela passa quando é processada sozinha.

**O que fazer:** se ainda falhar, leia a primeira parte da mensagem, que é o erro original, e procure-o abaixo. Depois, inicie uma nova extração. Se muitas tabelas falharem, a causa provavelmente é comum a todas (SAP fora do ar, uma autorização faltando): corrija isso primeiro.

---

## "Timeout: No activity for 5 minutes"

**O que significa:** o job esperou dados do SAP e nenhum chegou (nenhuma atividade durante 5 minutos). A leitura no SAP travou ou terminou sem informar o Crestone.

**O que fazer:**

1. Verifique se o SAP e o gateway estão no ar e se os processos de trabalho do SAP não estão esgotados.
2. Verifique se o microsserviço ABAP está em execução (consulte [Todos os jobs falham após cerca de 60 segundos](#todos-os-jobs-falham-após-cerca-de-60-segundos)).
3. Diminua **Em paralelo** no assistente, ou configure slots de Extração paralela para que as faixas não compartilhem uma única conexão. Consulte [Extração paralela](/docs/documentation/sections/Settings/parallelExtraction).

---

## Erros de JCo e de RFC

**O que você vê:** mensagens como *connection to partner … broken*, *Error when opening an RFC connection*, *GW_TIMEOUT_REG_PRGM* ou *SAP sent no data for* e o nome de uma tabela.

**O que significa:** a chamada entre o SAP e o microsserviço ABAP do Crestone falhou. Quando vários extratores estão registrados com o mesmo Program ID do SAP, o gateway pode entregar uma chamada ao extrator errado. Esses erros costumam se resolver em uma nova tentativa, por isso o Preserve tenta novamente de forma automática.

**O que fazer:** se uma tabela continuar falhando com esses erros, verifique o gateway e o registro do Program ID no SAP (transação SMGW), e a conexão RFC do SAP da origem em **Conexões**. Configurar slots de Extração paralela dá a cada faixa o seu próprio registro.

---

## Todos os jobs falham após cerca de 60 segundos

**O que você vê:** durante uma extração muito grande, todos os jobs começam a falhar após cerca de 60 segundos, com um erro do Kafka dizendo que um tópico *not present in metadata* (não está presente nos metadados).

**O que significa:** o microsserviço ABAP do Crestone ficou sem memória Java (heap) e parou de responder. Os jobs não conseguem publicar nem ler o seu status, então todos falham da mesma forma.

**O que fazer (ação do operador):** quem opera a instalação do Crestone deve **reiniciar o microsserviço ABAP e dar mais memória a ele** (um heap Java maior). Depois, inicie uma nova extração com as tabelas que falharam. Para arquivos muito grandes, dimensione a memória do microsserviço antes de extrair.

---

## Erros de token do OneLake em extrações para Lakehouse

**O que você via:** extrações longas para um **Microsoft Fabric Lakehouse** falhavam após cerca de uma hora com um erro de autorização do OneLake.

**Status: corrigido.** O token de acesso do OneLake dura cerca de uma hora. Agora o Preserve o renova antes que expire, então as extrações longas para Lakehouse continuam.

Se você ainda vir *OneLake refused the service principal* (o OneLake recusou o service principal), as credenciais da conexão Fabric OneLake estão erradas ou expiradas. Verifique o service principal (client ID, secret, tenant) e o seu acesso ao workspace do Fabric.

---

## Divergência em tabelas de log

**O que você vê:** uma tabela como a **DDLOG** termina como **Não coincide**, com *SAP counts N rows; the extraction delivered M.* (o SAP conta N linhas; a extração entregou M).

**O que significa:** a tabela mudou enquanto estava sendo lida. As tabelas de log e de buffer recebem e excluem linhas o tempo todo, então a contagem feita após a carga difere do que foi lido. Isso não significa que dados de uma tabela de negócio foram perdidos.

**O que fazer:**

- Decida se você realmente precisa da tabela. As tabelas de log costumam ser **Tabelas técnicas (classe L)**: use **Não extrair este tipo** no assistente.
- Se precisar dela, extraia-a quando o sistema estiver sem atividade, de preferência depois de congelado. **Reextrair as N linhas** só ajuda quando faltam linhas, não quando o SAP as excluiu nesse meio-tempo.

---

## Outras mensagens

| Mensagem | O que fazer |
|---|---|
| *Scan the source before extracting* | A origem não tem um escaneamento completo. Escaneie-a em **Inventário de origem**. |
| *O último escaneamento falhou* | Verifique a conexão de origem em **Conexões** e escaneie novamente. O inventário anterior é mantido. |
| *A scan of this connection is already running.* | Já há um escaneamento desta conexão em andamento. Aguarde o término ou cancele-o. |
| *Loading archives into … is not supported yet* / *An SAPABAP source is archived into …* | O destino não é compatível com esta origem. Veja os pares compatíveis em [Primeiros passos](./getting-started.md). |
| *The Preserve trial archives up to N tables…* | O teste do Preserve arquiva até N tabelas. Remova tabelas da seleção. Consulte [Limites e perguntas frequentes](./limits-and-faq.md). |
| *SAP couldn't count the table … the source rows are the rows the extraction delivered.* | O SAP não retornou uma contagem, então a conciliação comparou o arquivo com as linhas entregues. O motivo está entre parênteses. Se você precisar de uma contagem independente, conte a tabela no SAP e compare. |
| *The archive table couldn't be created* | O usuário de carga não consegue criar tabelas no destino, ou um tipo não é aceito. Verifique as permissões do usuário de carga. |
| *Loaded, but the archive code and date couldn't be added* | A tabela foi carregada, mas não foi possível adicionar as colunas `_archive_code` e `_archived_at`. Verifique as permissões do usuário de carga e extraia novamente. |
| *The archive lacks …: answer this in SAP.* | A transação precisa de uma tabela que não está neste arquivo. Consulte [Transações SAP](./sap-transactions.md). |
| *Transaction replicas run on PostgreSQL archives only.* | Atualmente, as transações SAP precisam de um arquivo em PostgreSQL. |
| *Cannot reach the archive* | A conexão de consulta não consegue se conectar ao destino. Verifique essa conexão, o seu usuário e a rede. |
| *Not a … connection of this workspace: the query connection reads the same destination…* | A conexão de consulta deve ser do mesmo tipo que o destino e apontar para o mesmo banco de dados. |

---

## Páginas relacionadas

- [Extrações](./extractions.md)
- [Limites e perguntas frequentes](./limits-and-faq.md)
