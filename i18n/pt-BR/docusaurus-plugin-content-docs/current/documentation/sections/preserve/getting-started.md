---
title: "Primeiros passos"
description: "Pré-requisitos do Preserve (origem, destino, acesso) e um passo a passo do seu primeiro arquivo."
sidebar_position: 2
---

# Primeiros passos com o Preserve

Esta página lista o que você precisa antes de arquivar e guia você pelo seu primeiro arquivo, do escaneamento à primeira consulta.

---

## Antes de começar

### Licença do Preserve

O Preserve tem licença própria, separada da do Move. Se a sua organização não a tiver, ao abrir o Preserve aparece **O Preserve não está habilitado para a sua organização** e o módulo não aparece na navegação. Fale com quem administra o Crestone na sua organização. Consulte [Limites e perguntas frequentes](./limits-and-faq.md) para o teste.

### Acesso

- Para **ver** o Preserve, você precisa de um perfil com pelo menos o nível **Ver** no módulo Preserve.
- Para **escanear** e **extrair**, você precisa do nível **Operar** e da permissão **administrar o Preserve (escanear e extrair)**.

Consulte [Perfis e permissões](./roles-and-permissions.md).

### Conexão de origem

O Preserve arquiva a partir das conexões do workspace. Ele não pede credenciais próprias.

| Origem | Conexão | Observações |
|---|---|---|
| **SAP ECC ou S/4HANA** | Uma conexão SAP ABAP, por meio do microsserviço ABAP do Crestone (o mesmo que o Move usa). | O Preserve lê as tabelas diretamente por RFC. Ele nunca grava, cria ou exclui nada no SAP. O Preserve detecta durante o escaneamento se o sistema é ECC ou S/4HANA. |
| **Oracle Database 19c** | Uma conexão Oracle. | O Preserve lê o catálogo do banco de dados com o próprio usuário da conexão. As tabelas são nomeadas `OWNER.TABLE`. |

Para extrações SAP mais rápidas, configure slots de **Extração paralela**. Consulte [Extração paralela](/docs/documentation/sections/Settings/parallelExtraction).

### Conexão de destino

O arquivo fica em um destino seu. Cada tipo de origem pode ser arquivado nestes destinos:

| Origem | Destinos compatíveis |
|---|---|
| SAP | **PostgreSQL**, **Microsoft Fabric SQL database**, **Microsoft Fabric Warehouse** (ambos com uma conexão Fabric SQL), **Microsoft Fabric Lakehouse** (com uma conexão Fabric OneLake) |
| Oracle | **SQL Server** |

:::note
As conexões Snowflake e Databricks podem aparecer na lista de destinos, mas o carregamento de arquivos nelas ainda não é compatível: ao iniciar uma extração, a resposta é *Loading archives into … is not supported yet* (o carregamento de arquivos nesse destino ainda não é compatível).
:::

:::tip
Atualmente, as transações SAP sobre o arquivo funcionam com arquivos armazenados em **PostgreSQL**. Se você pretende usá-las, escolha um destino PostgreSQL. Consulte [Transações SAP](./sap-transactions.md).
:::

### Dois usuários no destino

Use **dois usuários diferentes** no destino, cada um em uma conexão própria do Crestone para o mesmo servidor e banco de dados:

| Usuário | Escolhido como | O que faz | Permissões |
|---|---|---|---|
| Usuário de carga | **Destino** | Cria o schema do arquivo e carrega as tabelas. | Criar schemas e tabelas, gravar. |
| Usuário de consulta | **Conexão de consulta** | Lê o arquivo para as transações SAP (e, mais adiante, para a grade de consulta e o Analyze). | **Somente leitura**. |

O Crestone não cria esses usuários: crie-os primeiro no seu destino.

- **PostgreSQL**: o Preserve concede ao usuário de consulta o acesso de leitura (`USAGE` no schema do arquivo e `SELECT` nas suas tabelas, inclusive nas tabelas carregadas depois). Você só precisa criar o usuário e permitir que ele se conecte ao banco de dados.
- **SQL Server, Fabric SQL database e Fabric Warehouse**: conceda você mesmo o acesso de leitura, por exemplo adicionando o usuário de consulta a `db_datareader` no banco de dados do arquivo. O usuário de carga precisa criar schemas e tabelas (por exemplo, `db_ddladmin` e `db_datawriter`).
- **Fabric Lakehouse**: a identidade de consulta só precisa da função **Viewer** no workspace (ou de `ReadData` no endpoint SQL do Lakehouse). Não lhe dê **Contributor** nem uma função superior.

---

## O seu primeiro arquivo

### 1. Escaneie a origem

1. Abra **Preserve** → **Inventário de origem**.
2. Escolha a **Conexão de origem**.
3. Clique em **Escanear a origem** (ou em **Escanear novamente** em um escaneamento posterior).
4. Aguarde o fim do escaneamento. Enquanto isso, você pode continuar trabalhando.

Consulte [Inventário e escaneamento](./inventory-and-scan.md).

### 2. Escolha as tabelas

1. No inventário, use a busca e os filtros **Componente**, **Classe de entrega** e **Somente com dados**.
2. Marque as tabelas a arquivar. Nada vem pré-selecionado.
3. Clique em **Usar em uma nova extração**.

### 3. Execute o assistente

O assistente **Nova extração** tem quatro passos: **Origem**, **Tabelas**, **Corte e destino** e **Confirmar**. Revise os avisos, escolha o destino e a **Conexão de consulta**, confira o plano e clique em **Iniciar extração**. Consulte [Extrações](./extractions.md).

### 4. Acompanhe o andamento

O Preserve abre **Extrações** com a nova extração. Cada tabela mostra **Saíram do SAP**, **Chegaram ao arquivo**, a **Diferença** e o **Resultado**.

### 5. Consulte o arquivo

Quando o arquivo mostrar **Consultável**, abra **Transações SAP**, digite um código de transação (por exemplo, `FBL3N`) e execute-a. Consulte [Transações SAP](./sap-transactions.md).

<!-- screenshot: Início de Transações SAP com o filtro por módulo -->

---

## Páginas relacionadas

- [Visão geral](./index.md)
- [Perfis e permissões](./roles-and-permissions.md)
- [Solução de problemas](./troubleshooting.md)
