---
title: "Extrações"
description: "Inicie uma extração com o assistente, acompanhe o andamento, leia a conciliação e corrija o que não chegou."
sidebar_position: 5
---

# Extrações

Uma **extração** copia as tabelas selecionadas da origem para o destino, concilia cada tabela por contagem e executa as verificações do dump no destino. Cada extração cria um novo arquivo, exceto a reextração de linhas faltantes, que completa o arquivo ao qual pertence.

Abra **Preserve** → **Extrações** para acompanhá-las, ou clique em **Nova extração** para iniciar uma. Iniciar uma extração requer a permissão para administrar o Preserve.

---

## Assistente Nova extração

O assistente tem quatro passos. Use **Próximo** e **Voltar** para navegar entre eles, e **Cancelar** para sair.

### Passo 1: Origem

Escolha a conexão SAP ou Oracle. Cada cartão mostra a versão detectada, ou **Ainda não escaneada**. Se não houver nenhuma, adicione primeiro uma em **Conexões**.

### Passo 2: Tabelas

O passo mostra as tabelas que você marcou no inventário de origem, agrupadas por **Componente**, com **Tabelas**, **Registros** e **Tamanho**. Clique em **Alterar no inventário** para adicionar ou remover tabelas. As views nunca são extraídas, mesmo que estejam selecionadas.

O Preserve avisa sobre os tipos de tabela **antes** de extrair:

- **Faltam tabelas de apoio**: listas de códigos, TCURX ou DD07L/DD07T que a seleção usa. Clique em **Adicioná-la** ou **Adicionar as N**.
- **Tabelas operacionais** (*estas tabelas mudam com a operação diária*): uma vez arquivadas, mostram como as coisas estavam no corte, não como estão hoje. Clique em **Extrair mesmo assim** para mantê-las, ou em **Não extrair este tipo** para removê-las.
- **Tabelas técnicas (classe L)**: logs do sistema e dados temporários. Clique em **Não extrair este tipo** para removê-las.

As suas decisões ficam registradas com a extração (*extraídas mesmo assim* / *excluídas*) e são exibidas no seu detalhe.

Se você estiver em um teste, este passo também mostra quantas tabelas ainda restam. Consulte [Limites e perguntas frequentes](./limits-and-faq.md).

### Passo 3: Corte e destino

| Campo | O que informar |
|---|---|
| **Data e hora de corte** | A data que o arquivo representa, por exemplo a entrada em produção do novo sistema. O padrão é o fim do mês anterior. Ela fica registrada no arquivo e não filtra o que é extraído. |
| **Destino** | Onde o arquivo é carregado. O dialeto de consulta desse destino é exibido abaixo dele. |
| **Conexão de consulta** | A conexão que lê o arquivo: um usuário somente leitura no mesmo destino. **Igual ao destino (não recomendado)** lê com o usuário que carrega, que pode gravar. |

As tabelas e os campos mantêm os seus nomes SAP no destino (por exemplo, EKKO, NETPR). Os montantes são escalados com as casas decimais de cada campo no dicionário do SAP.

### Passo 4: Confirmar

Revise o resumo: **Origem**, **Tabelas**, **Data de corte**, **Destino**, **Consultado com**, o que acontece **Depois** (conciliação tabela a tabela e as sete verificações do dump) e o registro no **Catálogo de datasets**. Abaixo dele:

- **Como é executado**: o plano de execução (veja abaixo).
- **Verificações prévias à extração, a partir do inventário**. Consulte [Prontidão e verificações](./readiness-checks.md).

Clique em **Iniciar extração**. O Preserve mostra *EXT-00N na fila. O andamento aparece em Extrações.* e a abre.

<!-- screenshot: Passo Confirmar com o resumo, Como é executado e as verificações prévias à extração -->

---

## Plano de execução e paralelismo

**Como é executado** mostra como a seleção é extraída:

- **Tabelas e faixas**: por exemplo, *1.200 tabelas (12 grupos de tabelas pequenas) em 4 faixas paralelas*.
- **As tabelas pequenas são extraídas em grupos**: as tabelas de até 10.000 registros são agrupadas, porque cada leitura tem um custo fixo de vários segundos.
- **As tabelas vazias não são lidas**: elas são criadas vazias no destino, com as suas colunas. Se uma delas tiver registros no momento em que a extração for executada, ela é extraída como as demais.
- **Em paralelo**: a quantidade de faixas. O valor padrão é marcado como **(recomendado)**.
- Uma **duração** no topo. No SAP, é um limite inferior, calculado com o custo fixo de cada leitura; o volume de dados soma-se a ele. No Oracle, é uma estimativa a partir das linhas a ler.

No SAP, há uma faixa por slot de **Extração paralela** configurado para a sua organização (até 16). Sem slots, as faixas compartilham uma única conexão SAP, até 4 ao mesmo tempo. Consulte [Extração paralela](/docs/documentation/sections/Settings/parallelExtraction). No Oracle, cada faixa é uma conexão com o banco de dados, até 8.

As maiores tabelas começam primeiro, e cada faixa executa um job após o outro. As tabelas muito grandes são lidas em intervalos de chave, uma parte de cada vez.

---

## Como é executado no Crestone

O Preserve não move os dados por conta própria: ele cria **jobs** comuns do Crestone e os executa com o mesmo motor de **Executar job**. Um job é um conjunto de nós do Crestone; o Preserve fala apenas de jobs. Os jobs recebem nomes como `Preserve EXT-001 · tables 0001`, e as suas execuções aparecem em [Monitoramento](/docs/documentation/sections/monitor).

Esses jobs, e os nós que eles contêm, são marcados como parte de um arquivo do Preserve. Se você editar ou excluir um deles em **Jobs** ou **Nós**, o Crestone pede confirmação: *Isto faz parte de um arquivamento do Preserve*, com o aviso *Se você alterá-lo, pode quebrar o arquivamento.* Clique em **Cancelar** para deixá-lo como está, ou em **Alterar mesmo assim**.

:::warning
Não altere nem exclua os jobs de um arquivo. Eles são o registro de como o arquivo foi carregado.
:::

---

## Acompanhar o andamento

A lista **Extrações** mostra cada extração com **Extração**, **Arquivo**, **Escopo**, **Status**, **Progresso**, **Início** e **Duração**. Status:

| Status | Significado |
|---|---|
| **Extraindo** | Ainda em execução. |
| **Concluída · confere** | Todas as tabelas coincidem com a contagem da origem. |
| **Concluída · com diferenças** | Todas as tabelas chegaram, mas pelo menos uma tem menos ou mais linhas do que a origem. |
| **Falhou** | Pelo menos uma tabela falhou. O arquivo não pode ser consultado até que todas as tabelas cheguem. |
| **Interrompida** | Alguém a interrompeu. O que já tinha chegado fica no arquivo; as tabelas que não terminaram ficam **Interrompida**. |

Selecione uma extração para ver as suas tabelas: **Tabela**, **Saíram do SAP**, **Chegaram ao arquivo**, **Andamento**, **Diferença**, **Tempo** e **Resultado**, com um link para o seu **Job**. Quando uma tabela tem um erro, a mensagem aparece abaixo da sua linha.

<!-- screenshot: Detalhe da extração com a tabela de conciliação -->

---

## Interromper uma extração

Uma extração em andamento mostra **Interromper extração** acima das suas tabelas, para quem pode administrar o Preserve. Depois de confirmar:

- Nenhum job novo começa, e os jobs da extração que estão em execução são cancelados. Eles aparecem como cancelados em [Monitoramento](/docs/documentation/sections/monitor).
- A extração fica **Interrompida** em poucos segundos, assim como as suas tabelas que não tinham terminado. Uma tabela cujos dados já estavam a caminho é conciliada normalmente.
- As tabelas que chegaram ficam no arquivo. O arquivo não pode ser consultado, como depois de uma extração que falhou.
- Uma extração interrompida não recomeça quando o Crestone é reiniciado.

Se, ao interromper, uma tabela estiver sendo lida no SAP, o Crestone deixa de esperar por ela, mas o processo do SAP continua até terminar a leitura (veja na SM50).

Para extrair as tabelas interrompidas, escolha-as em uma nova extração.

## Pausar e retomar uma extração

Ao lado de **Interromper extração**, uma extração em andamento mostra **Pausar**, para quem pode administrar o Preserve. Não pede confirmação:

- Como ao interromper, nenhum job novo começa e os que estão em execução são cancelados. Enquanto está pausada, nenhuma nova tentativa começa, nem a tentativa final.
- A extração fica **Pausada**, com quem a pausou. As tabelas que tinham terminado ficam como estavam; as que não, esperam como **Pausadas**.
- Uma extração pausada continua pausada quando o Crestone é reiniciado.

**Retomar** roda de novo só as tabelas pausadas, cada uma desde o início: o que um job cancelado tenha chegado a carregar é substituído, e as tabelas que já estão no arquivo não rodam de novo. Se os jobs que a pausa cancelou ainda estiverem terminando, Retomar pede para tentar de novo em um momento.

Uma extração pausada também pode ser interrompida com **Interromper extração**.

## Conciliação por contagem

À medida que cada tabela termina, o Preserve conta a tabela na origem naquele momento e compara com as linhas do arquivo. Ele usa a contagem da origem, e não o que os jobs dizem ter entregado, para que nenhuma linha perdida passe despercebida.

| Resultado | Significado |
|---|---|
| **Coincide** | A mesma quantidade de linhas na origem e no arquivo. |
| **Não coincide** | As contagens diferem. Quando faltam linhas no arquivo, o Preserve carrega as chaves da tabela a partir da origem e lista as linhas que não chegaram. |
| **Falhou** | Não foi possível extrair ou carregar a tabela. |

A conciliação comprova que não há linhas faltando nem duplicadas. Ela não compara o conteúdo de cada valor.

### Valores que ficaram vazios

Às vezes o SAP guarda um valor que não é do tipo do seu campo: um campo de hora com `740`, ou um número compactado com bytes danificados. O próprio SAP não consegue mostrar esses valores como hora ou como número.

O Preserve arquiva a tabela mesmo assim. O valor fica vazio no arquivo, e a linha da tabela diz qual campo, quantos valores e um exemplo. Por exemplo: *AETIM: 6 value(s) SAP has are not a valid time and were left empty, e.g. '740'.* A tabela continua **Coincide**, porque todas as linhas chegaram.

Um número compactado com todos os bytes em zero nunca teve um valor, então fica vazio sem nota, como uma data inicial.

### Reextrair as linhas que faltam

Quando faltam linhas, o detalhe mostra *Faltam N linhas* e a tabela **As N linhas que não chegaram**, com os seus campos chave e uma coluna **Contexto** (são listadas até 1.000 linhas por tabela; a contagem informa o restante).

Clique em **Reextrair as N linhas**. O Preserve inicia uma nova extração no mesmo arquivo (escopo *Re-extraction of N rows*, isto é, reextração de N linhas) que lê apenas essas linhas, não a tabela inteira.

---

## Quando tabelas falham

1. O Preserve tenta novamente, até três vezes, as falhas que costumam se resolver sozinhas (erros de RFC e de gateway).
2. Quando todas as faixas terminam, cada tabela com falha é reprocessada **sozinha**, uma de cada vez. Se falhar de novo, a sua mensagem termina com *Retried alone at the end and it failed again.* (reprocessada sozinha no final e falhou novamente).
3. Se ainda restar alguma tabela com falha, a extração termina como **Falhou** e mostra *N of M tables failed.* (N de M tabelas falharam).

Leia a mensagem de cada tabela com falha, corrija a causa e inicie uma nova extração. Uma nova extração cria um novo arquivo; as tabelas já arquivadas não contam de novo no limite de um teste. Consulte [Solução de problemas](./troubleshooting.md).

---

## Páginas relacionadas

- [Arquivos](./archives.md)
- [Datasets](./datasets.md)
- [Solução de problemas](./troubleshooting.md)
