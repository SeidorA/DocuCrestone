---
title: "Transações SAP"
description: "Reproduza transações SAP sobre um arquivo com a mesma tela de seleção e a mesma saída que no SAP, e a lista de transações disponíveis."
sidebar_position: 8
---

# Transações SAP

**Transações SAP** reproduz transações SAP sobre um arquivo do Preserve. Você digita o código da transação, preenche uma tela de seleção organizada como a do SAP e obtém a mesma lista ou o mesmo documento que o SAP mostrava, lidos do arquivo. As transações são verificadas executando-as no SAP e no Preserve e comparando os resultados; o selo de cada transação mostra o seu status.

Abra **Preserve** → **Transações SAP**. O arquivo deve estar **Consultável**.

:::note
Nesta versão, as transações SAP são executadas sobre arquivos armazenados em **PostgreSQL**. Em outros destinos, a transação responde com um erro.
:::

---

## Encontrar uma transação

A tela inicial pergunta **De qual transação SAP você precisa?**

1. Digite um código ou uma descrição em **Buscar transações** (por exemplo, `FBL3N` ou `saldo`).
2. Se quiser, escolha um módulo em **Filtrar por módulo** (ou **Todos os módulos**).
3. Clique na transação.

Cada transação mostra o seu módulo, o seu título e um selo:

| Selo | Significado |
|---|---|
| **Verificada** | Os seus resultados coincidiram com o SAP nos casos de verificação. |
| **Não verificada** | Ainda não foi comparada com o SAP. |
| **Respondida no SAP** | Falta no arquivo uma tabela de que a transação precisa (*Ao arquivo faltam* e a tabela). Arquive-a junto com as outras tabelas de que a transação precisa (cada extração cria um novo arquivo) ou responda a pergunta no SAP. |

<!-- screenshot: Tela inicial de Transações SAP com a caixa de busca e o filtro por módulo -->

---

## A tela de seleção

A tela de seleção é desenhada como no SAP: um quadro por bloco, uma linha por campo.

- **Código da transação**: digite outro código para trocar de transação. `/nFBL3N` e `fbl3n` funcionam, como no campo de comando do SAP.
- **Intervalos**: preencha **de** e **até**. O botão ao lado de um intervalo abre **Seleção múltipla**, onde você adiciona valores únicos ou intervalos, um por linha (**Adicionar linha**, **Copiar (F8)**). Você pode colar uma coluna de valores em uma linha.
- As **datas** são informadas no formato `AAAAMMDD`. Use `*` em um valor único para corresponder a um padrão.
- Os campos exibidos desabilitados estão na tela do SAP, mas não têm significado sobre um arquivo (**Não é usado no Preserve**). Passe o cursor sobre o ícone de informação para ver o motivo, ou em que o campo difere do SAP.
- **Variantes**: salve a tela preenchida como uma visão com o nome que quiser e reutilize-a depois. **Padrão** é a visão padrão. As visões salvas ficam guardadas no seu navegador.

Clique em **Executar (F8)**.

<!-- screenshot: Tela de seleção da FBL3N no visualizador de transações -->

---

## Visões de lista e de documento

A maioria das transações mostra uma **lista**, como uma lista ALV do SAP:

- Linhas agrupadas como no SAP (por exemplo, por conta), com os seus totais. Os totais são os verificados contra o SAP e não são recalculados na tela.
- **Primeira conta**, **Conta anterior**, **Próxima conta**, **Última conta** para navegar entre os grupos; **Expandir tudo** e **Recolher tudo**.
- **Buscar na lista**, ordenação e filtro por coluna, e **Colunas** para mostrá-las, ocultá-las e reordená-las. Salve o layout das colunas para reutilizá-lo (fica guardado no seu navegador).
- Clique em uma partida individual para ver o seu detalhe (tabela do arquivo, exercício, partida individual, data de lançamento).
- **Informações** abre **Informações da lista**: transação, programa, arquivo, quantidade de partidas individuais, tabelas de origem, **Verificado contra o SAP** e as seleções usadas.

As transações de exibição (FB03, VA03, VA23, VD03, VF03, VL03N e a declaração de impostos S_ALR_87012357) mostram um **documento** com o seu cabeçalho e as suas visões, como no SAP.

A barra de ferramentas tem **Voltar (F3)**, **Exportar CSV**, **Ver a consulta** e **Tela cheia**. O seletor de arquivo e as duas datas do arquivo ficam visíveis acima do visualizador. Clique em **Todas as transações** para voltar à tela inicial.

### Ver a consulta

**Ver a consulta** mostra **A consulta por trás desta lista**: o SQL exato executado no arquivo, com os seus parâmetros. **Ocultar a consulta** a fecha.

### Verificado contra o SAP

O selo **Verificado contra o SAP · N/M listas coincidem** significa que N de M listas de verificação capturadas no SAP coincidiram com o resultado no Preserve. A caixa de diálogo **Informações** mostra a data, o sistema SAP contra o qual a verificação foi feita e os casos usados.

### Avisos e erros

- *Esta lista se apoia em premissas que o SAP não adotaria*: uma tabela opcional (por exemplo, taxas de câmbio ou textos) não está no arquivo, então a lista informa o que presumiu.
- *Nenhuma partida corresponde a estas seleções.*: nada corresponde; amplie a seleção.
- *O arquivo não conseguiu responder*: consulte [Solução de problemas](./troubleshooting.md).

---

## Transações disponíveis na versão 2.0

A versão 2.0 inclui **47 transações**. Cada uma mostra o seu status de verificação com o selo descrito acima. Mais transações estão previstas para a versão 2.1.

| Módulo | Código | Título |
|---|---|---|
| **FI** | FBL3N | G/L Account Line Item Display |
| | FBL1N | Vendor Line Item Display |
| | FBL5N | Customer Line Item Display |
| | FS10N | G/L Account Balance Display |
| | FK10N | Vendor Balance Display |
| | FD10N | Customer Balance Display |
| | FAGLL03 | G/L Account Line Item Display (New G/L) |
| | F.01 | Balance Sheet/Profit and Loss Statement |
| | FB03 | Display Document |
| | S_ALR_87012357 | Advance Return for Tax on Sales/Purchases |
| | AR01 | Asset Balances |
| | S_ALR_87011963 | Asset Balances: Group Totals |
| | S_ALR_87011990 | Asset History Sheet |
| **SD** | VA03 | Display Sales Order |
| | VA05 | List of Sales Orders |
| | VD03 | Display Customer (Sales Area) |
| | V.02 | Incomplete Sales Orders |
| | VA23 | Display Quotation |
| | VA25 | List of Quotations |
| | VL03N | Display Outbound Delivery |
| | VL06F | List of Outbound Deliveries |
| | VL06G | Outbound Deliveries for Goods Issue |
| | VF03 | Display Billing Document |
| | VF05 | List of Billing Documents |
| **MM** | ME2N | Purchasing Documents per Document Number |
| | ME2M | Purchasing Documents per Material |
| | ME2L | Purchasing Documents per Supplier |
| | ME2K | Purchasing Documents per Account Assignment |
| | MB51 | Material Document List |
| | MB52 | Warehouse Stocks of Material |
| | MB5B | Stocks for Posting Date |
| | MMBE | Stock Overview |
| **CO** | KSB1 | Cost Centers: Actual Line Items |
| | KSB2 | Cost Centers: Commitment Line Items |
| | KSB5 | Display Actual Cost Documents |
| | KOB1 | Orders: Actual Line Items |
| | KOB2 | Orders: Commitment Line Items |
| **PM** | IW29 | Display Notifications |
| | IW39 | Display PM Orders |
| | IW47 | Display PM Order Confirmations |
| | IW49N | Display Order Operations |
| **QM** | QA32 | Change Data for Inspection Lot |
| | QA33 | Display Data for Inspection Lot |
| | QM11 | Display Quality Notifications |
| **PP** | COOIS | Production Order Information System, com as listas **Production Orders: Items** e **Production Orders: Operations** |
| | COOISPI | Process Orders, com as listas **Process Orders: Items** e **Process Orders: Operations/Phases** |
| **PS** | CN43N | Structure Overview: WBS Elements |

:::note
Sobre um arquivo, as transações apenas exibem dados. A QA32 mostra os dados do lote de inspeção como foram arquivados; nada pode ser alterado.
:::

---

## Páginas relacionadas

- [Consultar o arquivo](./query.md)
- [Arquivos](./archives.md)
- [Solução de problemas](./troubleshooting.md)
