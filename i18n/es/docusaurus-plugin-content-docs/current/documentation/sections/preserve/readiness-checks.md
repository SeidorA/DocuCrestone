---
title: "Preparación y verificaciones"
description: "Las siete verificaciones del volcado que Preserve ejecuta antes de extraer y de nuevo en el destino, y la pantalla Preparación."
sidebar_position: 4
---

# Preparación y verificaciones

Antes de extraer, Preserve te indica si la selección tiene lo que necesita para leerse correctamente después. Después de extraer, vuelve a comprobar lo mismo sobre lo que realmente llegó al destino. Son las **siete verificaciones del volcado**.

---

## Las siete verificaciones del volcado

Cada verificación se calcula primero desde el inventario, antes de extraer, sin leer datos de negocio. Después de la extracción se ejecuta de nuevo en el destino, a partir de las tablas del archivo, los campos leídos durante el escaneo y la conciliación. No vuelve a llamar a SAP.

| # | Verificación | Antes de extraer (inventario) | En el destino |
|---|---|---|---|
| 1 | **MANDT existe y los joins lo incluyen** | Cuenta las tablas dependientes del mandante con MANDT en la clave. | Cada tabla dependiente del mandante llegó con su campo de mandante. |
| 2 | **El documento de material tiene una fecha real** | MKPF (ECC) o MATDOC (S/4HANA) está seleccionada y su fecha de contabilización (BUDAT) es de tipo fecha. | BUDAT llegó como columna de fecha, no como texto. Si no, los filtros por fecha compararían texto. |
| 3 | **Decimales implícitos por campo** | TCURX está seleccionada, así que los importes se pueden escalar por moneda. | Cada campo de importe o cantidad (CURR, QUAN) tiene cargado su campo de referencia, y TCURX tiene filas. |
| 4 | **ACDOCA o BSEG** | S/4HANA: ACDOCA contiene las partidas individuales y BSEG es una vista, que no se extrae. ECC: BSEG es una tabla clúster, que se extrae junto con BKPF. | S/4HANA: filas de ACDOCA. ECC: BSEG llegó junto con BKPF, su cabecera de documento. |
| 5 | **Listas de códigos presentes** | Las listas de códigos y los valores fijos de dominio que usan los campos seleccionados están en la selección. | Esas tablas de apoyo tienen filas en el archivo. |
| 6 | **Volumen y cantidad de filas** | La tabla más grande y sus registros. Por encima de mil millones de registros, Preserve marca que necesita particionamiento. | Cada tabla coincide con el recuento del origen; lista las que no coinciden. |
| 7 | **Dialecto de acceso** | La plataforma de destino y su dialecto de consulta (por ejemplo SQL de PostgreSQL o T-SQL). | El destino responde consultas e informa su versión. |

Las verificaciones 1, 3 y 5 están marcadas como **falla en silencio**: si se omiten, nada se rompe, pero las respuestas salen mal (filas de otros mandantes mezcladas, importes desfasados por un factor, códigos técnicos en lugar de textos).

:::note
Para un origen **Oracle** solo aplican las verificaciones 6 y 7. Las verificaciones 1 a 5 leen tablas y campos de SAP y muestran **No aplica**.
:::

### Resultados

| Resultado | Significado |
|---|---|
| **Superado** | La verificación está bien. |
| **Advertencia** | Falta algo. El detalle indica qué. |
| **Por decidir** | Información que conviene revisar, por ejemplo una tabla muy grande. |
| **No aplica** | La verificación no aplica a esta selección o a este origen. |
| **Pendiente** | Todavía no se ejecutó (la verificación en el destino se ejecuta cuando termina la extracción). |

---

## Controles previos en el asistente

El paso **Confirmar** del asistente **Nueva extracción** muestra **Controles previos a la extracción, desde el inventario**.

- Si todos pasan: *Los siete controles previos a la extracción pasaron. Se ejecutan de nuevo en el destino después de extraer.*
- Si hay avisos: *1 aviso antes de extraer* (o más). Puedes extraer igualmente: los avisos se registran y se muestran en las verificaciones del archivo. O haz clic en **Volver al paso 2** y agrega lo que falta.

Sin un escaneo no hay controles previos a la extracción, y la extracción no puede iniciarse.

<!-- screenshot: paso Confirmar con la tabla de controles previos a la extracción -->

---

## Verificaciones después de extraer

Abre **Bóvedas históricas**, selecciona el archivo y abre la pestaña **Verificaciones**. Cada verificación muestra **Antes de extraer (inventario)**, **En el destino** y el **Detalle** de ambos. Cuando falta una tabla de apoyo, usa **Agregar lo que falta a la próxima extracción**.

La pantalla **Resumen** también muestra **Verificaciones del volcado** con cuántas se superaron (por ejemplo *6 de 7 · 1 advertencia*) y **Ver verificaciones**.

<!-- screenshot: Bóvedas históricas, pestaña Verificaciones -->

---

## Preparación (vista previa)

La pantalla **Preparación** muestra seis fases por las que pasa un archivo después de la extracción: **Verificaciones**, **Semilla**, **Ajuste**, **Validación**, **Catálogo** y **Agente**. La pantalla **Resumen** muestra las mismas fases como una franja (*Preparación del archivo · fase N de 6*).

Solo la primera fase, **Verificaciones**, refleja hoy tu archivo: es el resultado de las siete verificaciones del volcado. Las demás fases (preguntas medidas contra SAP, el catálogo para Analyze y el agente de chat) corresponden a una versión posterior. En esta versión, estas pantallas, la pantalla **Preguntas validadas** y el detalle de validación de una pregunta muestran **contenido de ejemplo** o *Bloqueada: no hay un SAP contra el cual validar*.

:::note
No te bases en las cifras de fidelidad que muestran las pantallas Preparación, Preguntas validadas o Consulta: son ilustrativas. La verificación contra SAP que aplica hoy es la de cada transacción SAP. Consulta [Transacciones SAP](./sap-transactions.md).
:::

---

## Páginas relacionadas

- [Inventario y escaneo](./inventory-and-scan.md)
- [Extracciones](./extractions.md)
- [Archivos](./archives.md)
