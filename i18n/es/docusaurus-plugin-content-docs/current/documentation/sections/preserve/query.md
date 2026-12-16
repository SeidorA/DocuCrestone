---
title: "Consultar el archivo"
description: "Las formas de consultar hoy un archivo de Preserve, la regla de la respuesta a una fecha y la vista previa de la pantalla Consulta."
sidebar_position: 7
---

# Consultar el archivo

Un archivo se puede consultar cuando su estado es **Consultable**, es decir, cuando llegaron todas las tablas de la extracción. En esta versión hay dos formas de consultarlo:

1. **Transacciones SAP** sobre el archivo, con la misma pantalla de selección y la misma salida que tenías en SAP. Es la forma principal. Consulta [Transacciones SAP](./sap-transactions.md).
2. **SQL directamente contra el destino**, con tus propias herramientas y el usuario de consulta de solo lectura.

La pantalla **Consulta** con una grilla y filtros, y el chat de **Analyze** sobre el archivo, corresponden a una versión posterior (consulta [Vista previa de la pantalla Consulta](#vista-previa-de-la-pantalla-consulta)).

---

## Cada respuesta tiene una fecha

Un archivo está congelado. Cada respuesta que da es válida **a su fecha de archivado**, no a hoy. Preserve distingue tres tipos de respuestas:

| Tipo | Ejemplo | Cómo se responde |
|---|---|---|
| **Respuesta** | Facturación por cliente en 2024. | La responde el archivo. La fecha no importa: la facturación de 2024 es la misma hoy que dentro de un año. |
| **Respuesta a una fecha** | ¿Qué pedidos de compra están abiertos? | Se responde a la fecha del archivo, con lo que estaba abierto entonces. Es una respuesta, no un error. |
| **Requiere SAP** | Stock actual, entregas abiertas, pedidos en curso hoy. | Un archivo no puede responderlas con honestidad. Se responden en SAP. |

Por eso la **Fecha de corte** y la **Fecha de archivado** siempre están visibles en la parte superior de las pantallas de Preserve y en el visor de transacciones. Consulta [Archivos](./archives.md).

---

## Consultar el destino con SQL

El archivo es un conjunto de tablas comunes en tu destino, así que cualquier herramienta que pueda leerlo (un cliente SQL, Power BI, un notebook) puede consultarlo.

1. Conéctate con el **usuario de consulta de solo lectura**, nunca con el usuario de carga.
2. Busca el esquema del archivo: el código del archivo en minúsculas, con `-` reemplazado por `_` (por ejemplo `arc_ecc_2026_10`).
3. Consulta las tablas por sus nombres SAP (EKKO, BKPF, VBRK…).

Ten en cuenta las mismas reglas que protegen las verificaciones del volcado:

- **Mandante**: las tablas dependientes del mandante conservan su columna MANDT. Inclúyela en cada join.
- **Importes**: los campos CURR se guardan como los guarda SAP. Para monedas con una cantidad de decimales distinta de dos, escálalos con TCURX, como hace SAP.
- **Códigos**: usa las listas de códigos y DD07T para los textos.
- **Fechas**: cada fila lleva `_archive_code` y `_archived_at`. Informa `_archived_at` junto con tus resultados.

:::tip
Para ver un ejemplo que funciona, abre una transacción SAP, ejecútala y haz clic en **Ver la consulta**: muestra el SQL exacto que produjo la lista, y puedes reutilizarlo como punto de partida.
:::

---

## Vista previa de la pantalla Consulta

La pantalla **Consulta** (en el grupo **Consulta** de la barra lateral de Preserve) muestra cómo funcionará la grilla de consulta de una versión posterior:

- Elige una **Pregunta validada o tabla** y fíltrala (por ejemplo **Sociedad**, **Año**, **Proveedor**).
- Un encabezado fijo muestra el archivo, su fecha y el estado de la última extracción (**Extraído**, **Conciliado**, **Comprobado**, **Validado**).
- Cada resultado muestra las tablas de las que viene, **Ver la consulta** con el SQL exacto, y **Exportar**.
- Las preguntas sobre el "ahora" se responden a la fecha del archivo (*Este es el estado al* y la fecha), con un enlace a las filas que había.
- Las preguntas que el archivo no puede responder aparecen en **Lo que este archivo no responde**, marcadas como **Requiere SAP**, en lugar de ocultarse.

:::note
En esta versión todavía no está construida la ejecución de consultas contra el destino desde esta pantalla. Las preguntas, las cifras y los proveedores que muestra son **datos de ejemplo ilustrativos**, igual que las pantallas **Preguntas validadas** y **Registro de auditoría**. Usa las transacciones SAP o SQL contra el destino para consultar tu archivo.
:::

<!-- screenshot: vista previa de la pantalla Consulta con la grilla de resultados y el encabezado de congelado a una fecha -->

---

## Analyze

El enlace **Preguntar en Analyze** de la barra del archivo todavía no está disponible para los archivos: *Analyze todavía no puede consultar este archivo*. El chat sobre el archivo está previsto para una versión posterior.

Cada tabla archivada se registra en el catálogo de datasets y empieza **no habilitada para Analyze**. Consulta [Datasets](./datasets.md).

---

## Páginas relacionadas

- [Transacciones SAP](./sap-transactions.md)
- [Archivos](./archives.md)
- [Roles y permisos](./roles-and-permissions.md)
