---
title: "Límites y preguntas frecuentes"
description: "Límites de la prueba de Preserve, límites de volumen y respuestas a preguntas frecuentes."
sidebar_position: 11
---

# Límites y preguntas frecuentes

---

## Límites de la prueba

Preserve se puede probar antes de comprarlo. La licencia de prueba tiene su propia fecha de fin y un **límite en la cantidad de tablas** que puedes archivar (3 tablas en la prueba estándar).

- El límite cuenta las **tablas distintas** que tu organización envió a archivar, por sistema de origen, durante **toda la prueba**, no por extracción.
- Reextraer una tabla ya archivada no vuelve a contar.
- Una tabla de una extracción fallida, o de un archivo borrado después, sigue contando.
- El paso **Tablas** del asistente muestra *N de M tablas usadas en la prueba de Preserve*. Si la selección agrega más tablas nuevas de las que te quedan, muestra *La prueba archiva hasta M tablas* y no puedes iniciar la extracción hasta que quites algunas.

Con Preserve comprado no hay límite de tablas.

---

## Límites de volumen y de tiempo

:::note
Los límites de volumen y de tiempo de una licencia de Preserve (por ejemplo el volumen archivado incluido, o la duración del proyecto de archivado) todavía se están definiendo. Esta página se actualizará cuando se definan.
:::

Lo que hace el producto hoy:

- Las tablas con más de mil millones de registros se marcan en las verificaciones como tablas que necesitan particionamiento. No se rechazan.
- Las tablas muy grandes se leen en rangos de clave, así que una sola tabla no necesita caber en una única lectura.
- La duración que muestra el plan antes de extraer es un mínimo para SAP: el tiempo real depende del volumen de datos, de la cantidad de slots de Extracción en paralelo y del destino.

---

## Preguntas frecuentes

### ¿Preserve cambia algo en SAP?

No. Preserve solo lee. No escribe, no crea objetos ni borra nada en el origen.

### ¿Puedo archivar solo algunas columnas o solo algunos años?

No. Preserve copia tablas completas, con todos sus campos y filas. Tú eliges qué tablas archivar. La fecha de corte no filtra filas. Consulta [Archivos](./archives.md).

### ¿La fecha de corte filtra los datos?

No. Es informativa. La **Fecha de archivado** indica cuándo se leyeron realmente los datos. Consulta [Archivos](./archives.md).

### ¿Qué mandante de SAP se archiva?

El mandante con el que inicia sesión la conexión de origen. Para archivar varios mandantes, crea un archivo por mandante, cada uno con una conexión a ese mandante.

### ¿Tengo que escanear de nuevo antes de cada extracción?

No siempre, pero Preserve lo recomienda cuando el escaneo tiene más de 30 días: los recuentos pueden haber cambiado y puede haber tablas nuevas. Consulta [Inventario y escaneo](./inventory-and-scan.md).

### ¿Puedo consultar el archivo mientras todavía se está extrayendo?

No. Un archivo pasa a **Consultable** cuando llegaron todas las tablas. Si falló alguna tabla, sigue sin poder consultarse. Consulta [Extracciones](./extractions.md).

### Faltan algunas filas. ¿Tengo que extraer de nuevo la tabla completa?

No. Haz clic en **Reextraer las N filas** en la extracción: solo se vuelven a leer las filas faltantes. Consulta [Extracciones](./extractions.md).

### ¿La conciliación compara los valores?

No. Compara la cantidad de filas por tabla, en el origen y en el archivo. Demuestra que no faltan filas ni hay filas duplicadas, no que cada valor sea idéntico.

### ¿Puedo archivar en Snowflake o Databricks?

Todavía no. Consulta los destinos compatibles en [Primeros pasos](./getting-started.md).

### ¿Puedo editar los jobs y nodos que creó Preserve?

Puedes, después de confirmar, pero no deberías: cambiarlos puede romper el archivo. Consulta [Extracciones](./extractions.md).

### ¿Quién decide cuánto tiempo se conserva el archivo?

Tú. El archivo vive en tu destino y permanece ahí mientras lo conserves. La pantalla **Políticas de retención** todavía está por definir.

### ¿Por qué una transacción dice "Se responde en SAP"?

Al archivo le falta una tabla que la transacción necesita. Una transacción solo lee el archivo que seleccionaste, y cada nueva extracción crea un archivo nuevo: incluye en la misma extracción todas las tablas que necesita la transacción. Consulta [Transacciones SAP](./sap-transactions.md).

### ¿Puedo chatear con el archivo en Analyze?

Todavía no. Está previsto para una versión posterior. Consulta [Consultar el archivo](./query.md).

---

## Páginas relacionadas

- [Solución de problemas](./troubleshooting.md)
- [Roles y permisos](./roles-and-permissions.md)
