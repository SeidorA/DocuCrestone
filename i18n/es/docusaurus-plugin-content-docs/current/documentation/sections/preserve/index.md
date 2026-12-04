---
title: "Resumen"
description: "Qué es CRESTONE Preserve, cómo se construye un archivo y un mapa de sus pantallas."
sidebar_position: 1
---

# Resumen de CRESTONE Preserve

**CRESTONE Preserve** archiva un sistema SAP heredado (ECC o S/4HANA), o una base de datos Oracle, antes de darlo de baja. Copia las tablas que elijas a un destino en tu propia plataforma de datos, demuestra por recuento que llegaron todas las filas y mantiene el archivo consultable. En los archivos de SAP puedes abrir las mismas transacciones SAP que usabas antes (FBL3N, VA03, ME2N y otras) y obtener las mismas listas, leídas desde el archivo y verificadas contra SAP.

<!-- screenshot: pantalla Resumen de Preserve con los recuadros Archivos, Última extracción y Verificaciones del volcado -->

---

## Por qué Preserve

Cuando se apaga un sistema heredado, los auditores, las autoridades tributarias y los usuarios de negocio siguen necesitando su historia. Preserve te ofrece:

- Un **archivo en tu propia plataforma**, en tablas abiertas (PostgreSQL, SQL Server o Microsoft Fabric). Tú decides cuánto tiempo conservarlo.
- **Prueba de que el archivo está completo**: un recuento de filas por tabla, en el origen y en el archivo, con la lista de filas faltantes cuando no coinciden.
- **Transacciones SAP sobre el archivo**, con la misma pantalla de selección y la misma salida que en SAP.
- **Fechas claras**: cada archivo muestra su fecha de corte y su fecha de archivado, para que nadie lea datos congelados como si fueran actuales.

---

## Conceptos clave

| Concepto | Descripción |
|---|---|
| **Origen** | La conexión SAP u Oracle del espacio de trabajo que se archiva. Preserve usa las conexiones que ya tienes en **Conexiones** y nunca pide credenciales propias. |
| **Inventario de origen** | El resultado de escanear el origen: cada tabla, su tipo, clasificación, cantidad de registros y tamaño. Es la base para elegir qué archivar. |
| **Extracción** | Una ejecución que copia las tablas seleccionadas al destino y las concilia. Su código tiene la forma `EXT-001`. |
| **Archivo** | La copia congelada del origen en el destino. Su código se arma con el origen y el mes de corte, por ejemplo `ARC-S4P-2025-03`. Los archivos se listan en **Bóvedas históricas**. |
| **Fecha de corte** | Una fecha que escribes al crear el archivo. Es informativa: no filtra lo que se extrae. |
| **Fecha de archivado** | La fecha y hora en que las tablas se leyeron realmente del origen. La fija Preserve; no la eliges tú. |
| **Conciliación** | La comparación, fila por fila, del recuento entre lo que salió del origen y lo que llegó al archivo. |
| **Verificaciones del volcado** | Siete verificaciones que se ejecutan antes de extraer y de nuevo en el destino. Consulta [Preparación y verificaciones](./readiness-checks.md). |

:::note
Preserve copia **tablas completas**: todos los campos y todas las filas, sin filtros. Solo eliges qué tablas archivar. De las tablas SAP dependientes del mandante lee las filas del mandante (MANDT) con el que inicia sesión la conexión; para archivar varios mandantes, crea un archivo por mandante.
:::

---

## Cómo funciona

1. **Escanea el origen.** Preserve lee el diccionario de SAP (o el catálogo de Oracle), nunca datos de negocio, y construye el inventario de origen. Consulta [Inventario y escaneo](./inventory-and-scan.md).
2. **Elige las tablas.** Marca las tablas en el inventario. Preserve avisa sobre las vistas, las tablas operativas y técnicas, y sobre las tablas de apoyo (listas de códigos, decimales por moneda) que la selección necesita.
3. **Define la fecha de corte y el destino.** Elige dónde vive el archivo y qué conexión de solo lectura lo consulta.
4. **Verifica antes de extraer.** Las siete verificaciones del volcado se calculan desde el inventario y se muestran antes de que confirmes.
5. **Extrae.** Preserve crea los jobs y nodos de Crestone, los ejecuta en paralelo y muestra el avance. Consulta [Extracciones](./extractions.md).
6. **Concilia.** Cada tabla se cuenta en el origen y en el archivo. Las filas faltantes se listan y se pueden reextraer por separado.
7. **Verifica en el destino.** Las siete verificaciones se ejecutan de nuevo sobre lo que contiene el destino.
8. **Consulta.** Cuando llegaron todas las tablas, el archivo pasa a **Consultable**: abre transacciones SAP sobre él o consulta sus tablas en el destino. Consulta [Transacciones SAP](./sap-transactions.md).

Cada tabla archivada también entra en el catálogo de datasets con su código de archivo y su fecha de archivado. Consulta [Datasets](./datasets.md).

---

## Mapa de pantallas

Abre Preserve desde la barra lateral principal de Crestone. La barra lateral de Preserve tiene tres grupos:

| Grupo | Entrada | Qué haces ahí |
|---|---|---|
| **Archivo** | **Resumen** | Resumen de los archivos, la última extracción y su conciliación, y las verificaciones del volcado. |
| | **Preparación** | Fases del archivo después de la extracción (vista previa). Consulta [Preparación y verificaciones](./readiness-checks.md). |
| | **Bóvedas históricas** | Tus archivos con sus tablas, verificaciones y extracciones. Consulta [Archivos](./archives.md). |
| | **Inventario de origen** | Escanear un origen y elegir las tablas que se archivan. Consulta [Inventario y escaneo](./inventory-and-scan.md). |
| | **Extracciones** | Avance y conciliación de cada extracción, y el asistente **Nueva extracción**. Consulta [Extracciones](./extractions.md). |
| **Consulta** | **Consulta** | Pantalla de consulta (vista previa). Consulta [Consultar el archivo](./query.md). |
| | **Preguntas validadas** | Preguntas medidas contra SAP (vista previa). Consulta [Consultar el archivo](./query.md). |
| | **Transacciones SAP** | Reproducir transacciones SAP sobre el archivo. Consulta [Transacciones SAP](./sap-transactions.md). |
| **Cumplimiento** | **Registro de auditoría** | Registro de consultas (vista previa). |
| | **Políticas de retención** | Pantalla por definir. |

Una barra en la parte superior de la mayoría de las pantallas muestra el **Archivo** en uso, su **Fecha de corte** y su **Fecha de archivado**, el origen, el volumen, la cantidad de tablas y si es **Consultable**. Usa su selector para cambiar de archivo.

---

## Páginas relacionadas

- [Primeros pasos](./getting-started.md)
- [Roles y permisos](./roles-and-permissions.md)
- [Límites y preguntas frecuentes](./limits-and-faq.md)
