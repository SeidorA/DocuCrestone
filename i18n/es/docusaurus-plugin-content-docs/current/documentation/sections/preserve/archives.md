---
title: "Archivos"
description: "Bóvedas históricas: códigos de archivo, las dos fechas del archivo, las pestañas Tablas, Verificaciones, Catálogo y Extracciones, y la conexión de consulta."
sidebar_position: 6
---

# Archivos (Bóvedas históricas)

Cada **archivo** es una copia del origen congelada a una fecha. Abre **Preserve** → **Bóvedas históricas** para ver todos los archivos del espacio de trabajo.

<!-- screenshot: lista de Bóvedas históricas con un archivo seleccionado y sus pestañas -->

---

## La lista de archivos

| Columna | Significado |
|---|---|
| **Archivo** | El código del archivo, por ejemplo `ARC-ECC-PRD-2024-12`. Se arma con el nombre de la conexión de origen y el mes de corte; un segundo archivo con la misma base recibe `-2`, `-3`… |
| **Origen** | La conexión de origen y la versión detectada (por ejemplo *SAP ECC 6.0* o *S/4HANA*). |
| **Fecha de corte** | La fecha que se escribió al crear el archivo. |
| **Destino** | La plataforma y la conexión en las que se cargó el archivo, y la conexión con la que se lee: **Consultado con** *conexión*, o **Consultado con la conexión de carga** (no recomendado). |
| **Volumen** | Tamaño en el origen, y **tablas · filas**. |
| **Estado** | **Consultable**, o **Extrayendo N%**. |

Haz clic en un archivo para abrir sus pestañas debajo de la lista. Mientras todavía se está extrayendo, solo la pestaña **Extracciones** tiene contenido: *Este archivo todavía se está extrayendo.*

---

## Fecha de corte y fecha de archivado

Cada archivo tiene **dos fechas**, que siempre se muestran juntas en la parte superior de las pantallas de Preserve y en el visor de transacciones SAP:

| Fecha | Quién la fija | Significado |
|---|---|---|
| **Fecha de corte** | Tú, en el asistente. | La fecha que representa el archivo, por ejemplo cuándo se congeló el sistema. **No filtra lo que se extrajo.** |
| **Fecha de archivado** | Preserve. | Cuándo se leyeron realmente las tablas del origen. Si las tablas se leyeron en días distintos, muestra un rango (desde – hasta). |

Preserve siempre copia tablas completas. Si solo lees la fecha de corte, podrías pensar que los datos son de esa fecha, cuando en realidad se leyeron después. Por eso siempre se muestran las dos fechas.

Cada tabla del archivo en el destino también lleva dos columnas adicionales: `_archive_code` (el código del archivo) y `_archived_at` (cuándo se leyó el origen para esa tabla). Una consulta directa contra el destino puede saber a qué fecha son válidos sus datos.

:::note
Un archivo congelado no es "viejo": es correcto a su fecha de archivado. Las preguntas sobre el estado actual (pedidos abiertos, stock actual) se responden a esa fecha. Solo SAP puede decir cómo están hoy.
:::

---

## Pestaña Tablas

Lista las tablas del archivo con **Tabla**, **Descripción**, **Componente**, **Clase de datos**, **Registros**, **En el archivo** y **Conciliación** (**Coincide** o *Faltan N filas*).

La columna **En el archivo** indica cómo se puede usar cada tabla desde un archivo:

- **Se puede responder desde el archivo**: responde las preguntas sobre el pasado igual que en SAP.
- **Responde a la fecha de corte**: datos maestros, mostrados como estaban a la fecha de corte.
- **No se puede responder desde un archivo**: tablas operativas que cambian con la operación diaria. Su estado "actual" requiere SAP; se pueden consultar a una fecha.

Las listas de códigos del origen que no se archivaron se listan al final como **No extraída** / **No está en el volcado**, para que puedas agregarlas en una extracción posterior. Haz clic en una tabla para abrir sus campos.

Las tablas conservan sus nombres SAP en el destino. Si la conexión de origen ya no está disponible, la pestaña solo lista los nombres de las tablas archivadas.

## Pestaña Verificaciones

Las siete verificaciones del volcado, antes de extraer y en el destino. Consulta [Preparación y verificaciones](./readiness-checks.md).

## Pestaña Catálogo (vista previa)

El catálogo lista qué tablas archivadas necesitan las preguntas validadas, para el chat de Analyze. Corresponde a una versión posterior y por ahora muestra contenido de ejemplo o *Esperando validación*. Las tablas que puedes explorar hoy están en el catálogo de datasets. Consulta [Datasets](./datasets.md).

## Pestaña Extracciones

Las extracciones de este archivo: la primera y cualquier reextracción de filas faltantes. Haz clic en una para abrirla en **Extracciones**. Consulta [Extracciones](./extractions.md).

---

## Dónde se guarda el archivo

Cada archivo recibe su propio esquema en el destino, con el nombre del código del archivo en minúsculas (por ejemplo `ARC-ECC-2026-10` se convierte en `arc_ecc_2026_10`).

- **PostgreSQL, SQL Server, Fabric SQL database y Fabric Warehouse**: una tabla por cada tabla SAP, con tipos tomados del diccionario de SAP.
- **Fabric Lakehouse**: tablas Delta en `Tables/` bajo el esquema del archivo. El endpoint de análisis SQL del Lakehouse muestra una tabla nueva unos 40 segundos después de que se escribe.

---

## La conexión de consulta

La **conexión de consulta** es el usuario de solo lectura que usan las transacciones SAP (y, en versiones posteriores, la grilla de consulta y Analyze) para leer el archivo. Se elige en el asistente, en **Corte y destino**. Debe ser una conexión del mismo tipo que el destino, que apunte al mismo servidor y la misma base de datos con otro usuario.

Así un usuario carga mientras otro, de solo lectura, consulta: nada que lea el archivo desde Crestone puede modificarlo.

- **PostgreSQL**: Preserve otorga al usuario de consulta acceso de lectura al esquema del archivo, incluidas las tablas que carguen después las reextracciones.
- **SQL Server y Fabric**: otorga tú mismo el acceso de lectura. Consulta [Primeros pasos](./getting-started.md).

### Cambiar la conexión de consulta

La conexión de consulta de un archivo existente se puede cambiar, por ejemplo para pasar del usuario de carga a un usuario de solo lectura. En PostgreSQL, Preserve primero otorga acceso de lectura al usuario nuevo; si no puede, el cambio no se hace y se muestra el motivo. Cambiarla requiere el permiso para administrar Preserve.

:::note
La pantalla **Bóvedas históricas** todavía no tiene un botón para cambiar la conexión de consulta. Pide a tu administrador de Crestone que la cambie.
:::

---

## Páginas relacionadas

- [Transacciones SAP](./sap-transactions.md)
- [Consultar el archivo](./query.md)
- [Datasets](./datasets.md)
