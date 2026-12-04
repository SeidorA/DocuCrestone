---
title: "Primeros pasos"
description: "Requisitos previos de Preserve (origen, destino, acceso) y un recorrido por tu primer archivo."
sidebar_position: 2
---

# Primeros pasos con Preserve

Esta página lista lo que necesitas antes de archivar y te guía en tu primer archivo, desde el escaneo hasta la primera consulta.

---

## Antes de empezar

### Licencia de Preserve

Preserve tiene su propia licencia, independiente de Move. Si tu organización no la tiene, al abrir Preserve se muestra **Preserve no está habilitado para tu organización** y el módulo no aparece en la navegación. Habla con quien administra Crestone en tu organización. Consulta [Límites y preguntas frecuentes](./limits-and-faq.md) para la prueba.

### Acceso

- Para **ver** Preserve necesitas un rol con al menos el nivel **Ver** en el módulo Preserve.
- Para **escanear** y **extraer** necesitas el nivel **Operar** y el permiso **administrar Preserve (escanear y extraer)**.

Consulta [Roles y permisos](./roles-and-permissions.md).

### Conexión de origen

Preserve archiva desde las conexiones del espacio de trabajo. No pide credenciales propias.

| Origen | Conexión | Notas |
|---|---|---|
| **SAP ECC o S/4HANA** | Una conexión SAP ABAP, a través del microservicio ABAP de Crestone (el mismo que usa Move). | Preserve lee las tablas directamente por RFC. Nunca escribe, crea ni borra nada en SAP. Preserve detecta durante el escaneo si el sistema es ECC o S/4HANA. |
| **Oracle Database 19c** | Una conexión Oracle. | Preserve lee el catálogo de la base de datos con el propio usuario de la conexión. Las tablas se nombran `OWNER.TABLE`. |

Para extracciones SAP más rápidas, configura slots de **Extracción en paralelo**. Consulta [Extracción en paralelo](/docs/documentation/sections/Settings/parallelExtraction).

### Conexión de destino

El archivo vive en un destino propio. Cada tipo de origen se puede archivar en estos destinos:

| Origen | Destinos compatibles |
|---|---|
| SAP | **PostgreSQL**, **Microsoft Fabric SQL database**, **Microsoft Fabric Warehouse** (ambos con una conexión Fabric SQL), **Microsoft Fabric Lakehouse** (con una conexión Fabric OneLake) |
| Oracle | **SQL Server** |

:::note
Las conexiones Snowflake y Databricks pueden aparecer en la lista de destinos, pero todavía no se pueden cargar archivos en ellas: al iniciar una extracción, la respuesta es *Loading archives into … is not supported yet* (todavía no se admite cargar archivos en ese destino).
:::

:::tip
Por ahora, las transacciones SAP sobre el archivo funcionan con archivos guardados en **PostgreSQL**. Si piensas usarlas, elige un destino PostgreSQL. Consulta [Transacciones SAP](./sap-transactions.md).
:::

### Dos usuarios en el destino

Usa **dos usuarios distintos** en el destino, cada uno en su propia conexión de Crestone al mismo servidor y la misma base de datos:

| Usuario | Se elige como | Qué hace | Permisos |
|---|---|---|---|
| Usuario de carga | **Destino** | Crea el esquema del archivo y carga las tablas. | Crear esquemas y tablas, escribir. |
| Usuario de consulta | **Conexión de consulta** | Lee el archivo para las transacciones SAP (y, más adelante, para la grilla de consulta y Analyze). | **Solo lectura**. |

Crestone no crea estos usuarios: créalos primero en tu destino.

- **PostgreSQL**: Preserve otorga al usuario de consulta acceso de lectura (`USAGE` sobre el esquema del archivo y `SELECT` sobre sus tablas, incluidas las tablas que se carguen después). Solo tienes que crear el usuario y permitir que se conecte a la base de datos.
- **SQL Server, Fabric SQL database y Fabric Warehouse**: otorga tú mismo el acceso de lectura, por ejemplo agregando el usuario de consulta a `db_datareader` en la base de datos del archivo. El usuario de carga necesita crear esquemas y tablas (por ejemplo `db_ddladmin` y `db_datawriter`).
- **Fabric Lakehouse**: la identidad de consulta solo necesita el rol **Viewer** en el workspace (o `ReadData` en el endpoint SQL del Lakehouse). No le des **Contributor** ni un rol superior.

---

## Tu primer archivo

### 1. Escanea el origen

1. Abre **Preserve** → **Inventario de origen**.
2. Elige la **Conexión de origen**.
3. Haz clic en **Escanear el origen** (o en **Escanear de nuevo** para un escaneo posterior).
4. Espera a que termine el escaneo. Mientras tanto puedes seguir trabajando.

Consulta [Inventario y escaneo](./inventory-and-scan.md).

### 2. Elige las tablas

1. En el inventario, usa la búsqueda y los filtros **Componente**, **Clase de entrega** y **Solo con datos**.
2. Marca las tablas que quieres archivar. No hay nada preseleccionado.
3. Haz clic en **Usar en una nueva extracción**.

### 3. Ejecuta el asistente

El asistente **Nueva extracción** tiene cuatro pasos: **Origen**, **Tablas**, **Corte y destino** y **Confirmar**. Revisa los avisos, elige el destino y la **Conexión de consulta**, revisa el plan y haz clic en **Iniciar extracción**. Consulta [Extracciones](./extractions.md).

### 4. Sigue el avance

Preserve abre **Extracciones** con la nueva extracción. Cada tabla muestra **Salieron de SAP**, **Llegaron al archivo**, la **Diferencia** y el **Resultado**.

### 5. Consulta el archivo

Cuando el archivo muestre **Consultable**, abre **Transacciones SAP**, escribe un código de transacción (por ejemplo `FBL3N`) y ejecútala. Consulta [Transacciones SAP](./sap-transactions.md).

<!-- screenshot: lanzador de Transacciones SAP con el filtro por módulo -->

---

## Páginas relacionadas

- [Resumen](./index.md)
- [Roles y permisos](./roles-and-permissions.md)
- [Solución de problemas](./troubleshooting.md)
