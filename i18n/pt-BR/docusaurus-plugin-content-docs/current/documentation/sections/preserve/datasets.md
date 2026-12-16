---
title: "Datasets"
description: "Como as tabelas arquivadas e as tabelas de origem escaneadas aparecem no catálogo de datasets do Crestone."
sidebar_position: 9
---

# O Preserve no catálogo de datasets

Cada tabela que o Preserve arquiva é registrada no catálogo **Datasets** do Crestone, ao lado das tabelas carregadas pelos jobs do Move. Assim, você pode encontrar as tabelas arquivadas, ver a sua estrutura e saber a que arquivo e a que data elas pertencem, sem abrir o Preserve.

---

## Tabelas arquivadas

À medida que cada tabela de uma extração é conciliada, o Preserve a salva no catálogo de datasets. Isso sempre acontece: não há opção para desativar. As tabelas que falharam não são registradas.

Cada tabela arquivada aparece com:

| Campo | Significado |
|---|---|
| **Origem** | **Preserve** (*Criado pelo Preserve*). |
| **Conexão** | A conexão de destino em que o arquivo foi carregado. |
| **Campos** | As colunas da tabela do arquivo, incluindo `_archive_code` e `_archived_at`. |
| **Arquivo** | O código do arquivo, por exemplo `ARC-ECC-PRD-2024-12`. |
| **Arquivado** | A data de arquivamento: quando a origem foi lida para esta tabela. |
| **Extração** | A extração que a arquivou, por exemplo `EXT-001`. |
| **Data de corte** | A data de corte do arquivo. |
| **Jobs e nós** | O job e o nó do Crestone que a carregaram. |

Quando linhas que faltavam são reextraídas mais tarde, o dataset mantém a data de arquivamento e a extração da carga que arquivou a tabela, não as da reextração.

<!-- screenshot: Detalhe do dataset de uma tabela arquivada com Arquivo, Arquivado, Extração e Data de corte -->

---

## Não habilitada para o Analyze por padrão

Uma tabela arquivada começa **não habilitada para o Analyze**, como qualquer dataset novo. A linha **Catálogo de datasets** do passo **Confirmar** do assistente lembra você disso.

O chat sobre os arquivos do Preserve está previsto para uma versão posterior. Consulte [Consultar o arquivo](./query.md).

---

## Tabelas de origem do inventário

O escaneamento da origem também alimenta o catálogo. Quando você abre uma tabela no **Inventário de origem** e o Preserve lê os seus campos do SAP, o dataset da tabela de origem é atualizado com:

- **Registros na origem** (marcados como *estimado* quando vêm das estatísticas do banco de dados).
- **Tamanho na origem** e **Índices**.
- **Campos lidos**.

Esses valores são marcados como **Medido pelo Preserve**. As tabelas do inventário que já têm um dataset ficam vinculadas a ele.

---

## Encontrar as tabelas arquivadas

1. Abra **Dataset** pela barra lateral principal do Crestone.
2. Busque pelo nome da tabela (por exemplo, `BKPF`). A coluna **Origem** mostra **Preserve** para as tabelas arquivadas.
3. Abra um dataset para ver o seu arquivo, a data de arquivamento e os campos.

---

## Páginas relacionadas

- [Arquivos](./archives.md)
- [Extrações](./extractions.md)
