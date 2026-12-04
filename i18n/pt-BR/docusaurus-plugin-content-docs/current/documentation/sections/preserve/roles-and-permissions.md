---
title: "Perfis e permissões"
description: "Quem pode ver o Preserve, quem pode escanear e extrair, e quem só pode ler o arquivo."
sidebar_position: 10
---

# Perfis e permissões

O acesso ao Preserve depende de três coisas: a **licença** da organização, o **perfil** do usuário (nível no módulo e permissões internas) e a **participação no workspace**.

:::note
Os nomes dos perfis do Preserve ainda estão sendo definidos e podem mudar em uma versão posterior. Esta página descreve os níveis de acesso e as permissões como funcionam hoje.
:::

---

## Licença

O Preserve precisa estar habilitado para a organização por meio de uma licença própria. Sem ela, ninguém vê o Preserve, nem mesmo os superadministradores, e ao abrir um link do Preserve aparece **O Preserve não está habilitado para a sua organização**. Consulte [Limites e perguntas frequentes](./limits-and-faq.md).

---

## Participação no workspace

O Preserve funciona **por workspace**. Você só vê os arquivos, as extrações, os escaneamentos e as conexões dos workspaces em que é um membro ativo. Um arquivo de outro workspace não fica visível, nem mesmo pelo seu link.

---

## Nível no módulo e permissão

Cada perfil tem um nível no módulo Preserve, definido em **Configurações** → **Perfis** (consulte [Perfis e permissões](/docs/documentation/sections/Settings/rol)):

| Nível | O que o perfil pode fazer no Preserve |
|---|---|
| **Sem acesso** | O Preserve não aparece. |
| **Ver** | Ler tudo: visão geral, cofres históricos, inventário de origem (inclusive abrir os campos de uma tabela), extrações e a sua conciliação, verificações e datasets. Executar **Transações SAP** sobre arquivos consultáveis. |
| **Operar** | Tudo o que **Ver** permite, mais o que a permissão interna permite. |

O Preserve tem uma permissão interna: **administrar o Preserve (escanear e extrair)**. Marcá-la permite que o perfil opere o módulo. Com ela, o perfil também pode:

- **Escanear a origem** e cancelar um escaneamento em andamento.
- Calcular o plano e **Iniciar extração**.
- **Reextrair** as linhas que faltam.
- Alterar a **conexão de consulta** de um arquivo.

Os botões que o perfil não pode usar ficam desabilitados (por exemplo, **Reextrair as N linhas**).

O **superadministrador** do tenant sempre opera o Preserve.

### Resumo

| Ação | Ver | Operar com administrar o Preserve |
|---|---|---|
| Ver arquivos, inventário, extrações, verificações | Sim | Sim |
| Executar transações SAP e ver a sua consulta | Sim | Sim |
| Escanear ou cancelar um escaneamento | Não | Sim |
| Iniciar uma extração | Não | Sim |
| Reextrair as linhas que faltam | Não | Sim |
| Alterar a conexão de consulta | Não | Sim |

:::note
Os perfis criados antes da existência dos níveis por módulo mantêm o acesso que tinham: um perfil com **administrar o Preserve (escanear e extrair)** opera o Preserve; qualquer outro perfil pode vê-lo.
:::

---

## Os jobs e os nós de um arquivo

Os jobs e os nós que o Preserve cria são jobs e nós comuns do Crestone, visíveis em **Jobs**, **Nós** e **Monitoramento** para quem tem essas permissões. Editar ou excluir um deles pede confirmação, porque ele pertence a um arquivo do Preserve. Consulte [Extrações](./extractions.md).

---

## Usuários no destino

Os perfis do Crestone controlam o que as pessoas podem fazer no Crestone. O próprio arquivo é protegido no destino com o uso de dois usuários de banco de dados:

- O **usuário de carga** (a conexão de **Destino**) cria e grava o arquivo.
- O **usuário de consulta** (a **Conexão de consulta**) apenas o lê. As transações SAP leem o arquivo com esse usuário.

Assim, nada do que lê o arquivo a partir do Crestone pode modificá-lo. O Preserve não pode impedir que alguém com outro usuário altere as tabelas fora do Crestone: o destino pertence à sua organização, assim como o seu controle de acesso. Consulte [Arquivos](./archives.md).

---

## Páginas relacionadas

- [Primeiros passos](./getting-started.md)
- [Limites e perguntas frequentes](./limits-and-faq.md)
