---
title: "Datasets"
description: "Cómo aparecen en el catálogo de datasets de Crestone las tablas archivadas y las tablas de origen escaneadas."
sidebar_position: 9
---

# Preserve en el catálogo de datasets

Cada tabla que archiva Preserve se registra en el catálogo de **Datasets** de Crestone, junto a las tablas cargadas por los jobs de Move. Así puedes encontrar las tablas archivadas, ver su estructura y saber a qué archivo y a qué fecha pertenecen, sin abrir Preserve.

---

## Tablas archivadas

A medida que se concilia cada tabla de una extracción, Preserve la guarda en el catálogo de datasets. Esto pasa siempre: no hay opción para desactivarlo. Las tablas que fallaron no se registran.

Cada tabla archivada aparece con:

| Campo | Significado |
|---|---|
| **Origen** | **Preserve** (*Se creó desde Preserve*). |
| **Conexión** | La conexión de destino en la que se cargó el archivo. |
| **Campos** | Las columnas de la tabla del archivo, incluidas `_archive_code` y `_archived_at`. |
| **Archivo** | El código del archivo, por ejemplo `ARC-ECC-PRD-2024-12`. |
| **Archivado** | La fecha de archivado: cuándo se leyó el origen para esta tabla. |
| **Extracción** | La extracción que la archivó, por ejemplo `EXT-001`. |
| **Fecha de corte** | La fecha de corte del archivo. |
| **Jobs y nodos** | El job y el nodo de Crestone que la cargaron. |

Cuando más adelante se reextraen filas faltantes, el dataset conserva la fecha de archivado y la extracción de la carga que archivó la tabla, no las de la reextracción.

<!-- screenshot: detalle del dataset de una tabla archivada con Archivo, Archivado, Extracción y Fecha de corte -->

---

## No habilitado para Analyze por defecto

Una tabla archivada empieza **no habilitada para Analyze**, como cualquier dataset nuevo. La línea **Catálogo de datasets** del paso **Confirmar** del asistente te lo recuerda.

El chat sobre los archivos de Preserve está previsto para una versión posterior. Consulta [Consultar el archivo](./query.md).

---

## Tablas de origen del inventario

El escaneo del origen también alimenta el catálogo. Cuando abres una tabla en el **Inventario de origen** y Preserve lee sus campos desde SAP, el dataset de la tabla de origen se actualiza con:

- **Registros en el origen** (marcado como *estimado* cuando sale de las estadísticas de la base de datos).
- **Tamaño en el origen** e **Índices**.
- **Campos leídos**.

Estos valores se marcan como **Medido por Preserve**. Las tablas del inventario que ya tienen un dataset enlazan con él.

---

## Encontrar tablas archivadas

1. Abre **Datasets** desde la barra lateral principal de Crestone.
2. Busca por nombre de tabla (por ejemplo `BKPF`). La columna **Origen** muestra **Preserve** para las tablas archivadas.
3. Abre un dataset para ver su archivo, su fecha de archivado y sus campos.

---

## Páginas relacionadas

- [Archivos](./archives.md)
- [Extracciones](./extractions.md)
