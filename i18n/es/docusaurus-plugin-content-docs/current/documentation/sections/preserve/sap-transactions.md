---
title: "Transacciones SAP"
description: "Reproducir transacciones SAP sobre un archivo con la misma pantalla de selección y la misma salida que en SAP, y la lista de transacciones disponibles."
sidebar_position: 8
---

# Transacciones SAP

**Transacciones SAP** reproduce transacciones SAP sobre un archivo de Preserve. Escribes el código de transacción, completas una pantalla de selección organizada como la de SAP y obtienes la misma lista o el mismo documento que mostraba SAP, leídos desde el archivo. Las transacciones se verifican ejecutándolas en SAP y en Preserve y comparando los resultados; la insignia de cada transacción muestra su estado.

Abre **Preserve** → **Transacciones SAP**. El archivo debe estar **Consultable**.

:::note
En esta versión, las transacciones SAP funcionan sobre archivos guardados en **PostgreSQL**. Sobre otros destinos, la transacción responde con un error.
:::

---

## Buscar una transacción

El lanzador pregunta **¿Qué transacción SAP necesitas?**

1. Escribe un código o una descripción en **Buscar transacciones** (por ejemplo `FBL3N` o `saldo`).
2. Si quieres, elige un módulo en **Filtrar por módulo** (o **Todos los módulos**).
3. Haz clic en la transacción.

Cada transacción muestra su módulo, su título y una insignia:

| Insignia | Significado |
|---|---|
| **Verificada** | Sus resultados coincidieron con SAP en los casos de verificación. |
| **Sin verificar** | Todavía no se comparó con SAP. |
| **Se responde en SAP** | Al archivo le falta una tabla que la transacción necesita (*Al archivo le faltan* y la tabla). Archívala junto con las demás tablas que necesita la transacción (cada extracción crea un archivo nuevo), o responde la pregunta en SAP. |

<!-- screenshot: lanzador de Transacciones SAP con el cuadro de búsqueda y el filtro por módulo -->

---

## La pantalla de selección

La pantalla de selección se dibuja como en SAP: un marco por bloque, una fila por campo.

- **Código de transacción**: escribe otro código para cambiar de transacción. Funcionan tanto `/nFBL3N` como `fbl3n`, igual que en el campo de comandos de SAP.
- **Rangos**: completa **desde** y **hasta**. El botón junto a un rango abre **Selección múltiple**, donde agregas valores únicos o rangos, uno por fila (**Agregar fila**, **Copiar (F8)**). Puedes pegar una columna de valores en una fila.
- Las **fechas** se ingresan como `AAAAMMDD`. Usa `*` en un valor único para buscar por patrón.
- Los campos que se muestran deshabilitados están en la pantalla de SAP, pero no significan nada sobre un archivo (**No se usa en Preserve**). Pasa el cursor sobre el ícono de información para ver por qué, o en qué se diferencia un campo de SAP.
- **Variantes**: guarda la pantalla completada como una vista con un nombre propio y reutilízala después. **Estándar** es la variante por defecto. Las vistas guardadas se conservan en tu navegador.

Haz clic en **Ejecutar (F8)**.

<!-- screenshot: pantalla de selección de FBL3N en el visor de transacciones -->

---

## Vistas de lista y de documento

La mayoría de las transacciones muestran una **lista**, como una lista ALV de SAP:

- Filas agrupadas como en SAP (por ejemplo por cuenta), con sus totales. Los totales son los verificados contra SAP y no se recalculan en pantalla.
- **Primera cuenta**, **Cuenta anterior**, **Cuenta siguiente**, **Última cuenta** para moverte entre grupos; **Expandir todo** y **Contraer todo**.
- **Buscar en la lista**, ordenar y filtrar por columna, y **Columnas** para mostrarlas, ocultarlas y reordenarlas. Guarda la disposición de columnas para reutilizarla (se conserva en tu navegador).
- Haz clic en una partida individual para ver su detalle (tabla del archivo, ejercicio, partida individual, fecha de contabilización).
- **Información** abre **Información de la lista**: transacción, programa, archivo, cantidad de partidas individuales, tablas de origen, **Verificado contra SAP** y las selecciones usadas.

Las transacciones de visualización (FB03, VA03, VA23, VD03, VF03, VL03N y la declaración de impuestos S_ALR_87012357) muestran un **documento** con su cabecera y sus vistas, como en SAP.

La barra de herramientas tiene **Atrás (F3)**, **Exportar CSV**, **Ver la consulta** y **Pantalla completa**. El selector de archivo y las dos fechas del archivo siguen visibles sobre el visor. Haz clic en **Todas las transacciones** para volver al lanzador.

### Ver la consulta

**Ver la consulta** muestra **La consulta detrás de esta lista**: el SQL exacto que se ejecutó contra el archivo, con sus parámetros. **Ocultar la consulta** la cierra.

### Verificado contra SAP

La insignia **Verificado contra SAP · coinciden N/M listas** significa que N de M listas de verificación capturadas en SAP coincidieron con el resultado en Preserve. El diálogo **Información** muestra la fecha, el sistema SAP contra el que se verificó y los casos usados.

### Avisos y errores

- *Esta lista se apoya en supuestos que SAP no haría*: una tabla opcional (por ejemplo tipos de cambio o textos) no está en el archivo, así que la lista indica lo que supuso.
- *Ninguna partida coincide con estas selecciones.*: no hay coincidencias; amplía la selección.
- *El archivo no pudo responder*: consulta [Solución de problemas](./troubleshooting.md).

---

## Transacciones disponibles en la versión 2.0

La versión 2.0 incluye **47 transacciones**. Cada una muestra su estado de verificación con la insignia descrita arriba. Hay más transacciones previstas para la versión 2.1.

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
| **PP** | COOIS | Production Order Information System, con sus listas **Production Orders: Items** y **Production Orders: Operations** |
| | COOISPI | Process Orders, con sus listas **Process Orders: Items** y **Process Orders: Operations/Phases** |
| **PS** | CN43N | Structure Overview: WBS Elements |

:::note
Sobre un archivo, las transacciones solo muestran datos. QA32 muestra los datos del lote de inspección tal como se archivaron; no se puede cambiar nada.
:::

---

## Páginas relacionadas

- [Consultar el archivo](./query.md)
- [Archivos](./archives.md)
- [Solución de problemas](./troubleshooting.md)
