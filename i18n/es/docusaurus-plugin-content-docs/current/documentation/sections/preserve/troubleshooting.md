---
title: "Solución de problemas"
description: "Casos reales de fallo en los escaneos, las extracciones y las transacciones de Preserve, qué significan y qué hacer."
sidebar_position: 12
---

# Solución de problemas

Cada tabla fallida muestra su mensaje de error debajo de su fila en **Extracciones**. Esta página explica los mensajes que es más probable que veas. Los mensajes que genera el sistema se citan en inglés, tal como aparecen.

---

## Tablas que fallan y se reintentan al final

**Qué ves:** una tabla falla primero y luego vuelve a mostrar **Extrayendo** cerca del final de la extracción. Si vuelve a fallar, su mensaje termina con *Retried alone at the end and it failed again.* (se reintentó sola al final y volvió a fallar).

**Qué significa:** cuando se leen varias tablas al mismo tiempo por una conexión SAP compartida, algunas llamadas pueden no recibir datos de SAP. Preserve reintenta esos fallos hasta tres veces y, cuando terminaron todos los carriles, reintenta cada tabla fallida sola, una por vez. Normalmente la tabla pasa cuando se lee sola.

**Qué hacer:** si sigue fallando, lee la primera parte del mensaje, que es el error original, y búscalo más abajo. Luego inicia una nueva extracción. Si fallan muchas tablas, probablemente la causa es común a todas (SAP caído, una autorización faltante): corrige eso primero.

---

## "Timeout: No activity for 5 minutes"

**Qué significa:** el nodo esperó datos de SAP y no llegó ninguno. La lectura en SAP se colgó o terminó sin informar a Crestone.

**Qué hacer:**

1. Comprueba que SAP y el gateway estén activos, y que los procesos de trabajo de SAP no estén agotados.
2. Comprueba que el microservicio ABAP esté en ejecución (consulta [Todos los nodos fallan tras unos 60 segundos](#todos-los-nodos-fallan-tras-unos-60-segundos)).
3. Baja **En paralelo** en el asistente, o configura slots de Extracción en paralelo para que los carriles no compartan una sola conexión. Consulta [Extracción en paralelo](/docs/documentation/sections/Settings/parallelExtraction).

---

## Errores de JCo y RFC

**Qué ves:** mensajes como *connection to partner … broken*, *Error when opening an RFC connection*, *GW_TIMEOUT_REG_PRGM* o *SAP sent no data for* seguido de una tabla.

**Qué significa:** falló la llamada entre SAP y el microservicio ABAP de Crestone. Cuando hay varios extractores registrados con el mismo Program ID de SAP, el gateway puede entregar una llamada al equivocado. Estos errores suelen resolverse en otro intento, así que Preserve los reintenta automáticamente.

**Qué hacer:** si una tabla sigue fallando con ellos, revisa el gateway y el registro del Program ID en SAP (transacción SMGW), y la conexión SAP RFC del origen en **Conexiones**. Configurar slots de Extracción en paralelo le da a cada carril su propio registro.

---

## Todos los nodos fallan tras unos 60 segundos

**Qué ves:** durante una extracción muy grande, todos los nodos empiezan a fallar después de unos 60 segundos, con un error de Kafka que indica que un topic está *not present in metadata*.

**Qué significa:** el microservicio ABAP de Crestone se quedó sin memoria de Java (heap) y dejó de responder. Los nodos no pueden publicar ni leer su estado, así que todos fallan de la misma forma.

**Qué hacer (acción del operador):** quien opere la instalación de Crestone debe **reiniciar el microservicio ABAP y darle más memoria** (un heap de Java más grande). Luego inicia una nueva extracción con las tablas que fallaron. Para archivos muy grandes, dimensiona la memoria del microservicio antes de extraer.

---

## Errores de token de OneLake en extracciones a Lakehouse

**Qué se veía:** las extracciones largas a un **Microsoft Fabric Lakehouse** fallaban después de aproximadamente una hora con un error de autorización de OneLake.

**Estado: corregido.** El token de acceso de OneLake dura aproximadamente una hora. Preserve ahora lo renueva antes de que venza, así que las extracciones largas a Lakehouse continúan.

Si todavía ves *OneLake refused the service principal*, las credenciales de la conexión Fabric OneLake son incorrectas o vencieron. Revisa el service principal (client ID, secret, tenant) y su acceso al workspace de Fabric.

---

## Diferencias en tablas de log

**Qué ves:** una tabla como **DDLOG** termina como **No coincide**, con *SAP counts N rows; the extraction delivered M.* (SAP cuenta N filas; la extracción entregó M).

**Qué significa:** la tabla cambió mientras se leía. Las tablas de log y de buffer reciben y borran filas todo el tiempo, así que el recuento tomado después de la carga difiere de lo que se leyó. No significa que se hayan perdido datos de una tabla de negocio.

**Qué hacer:**

- Decide si realmente necesitas la tabla. Las tablas de log suelen ser **Tablas técnicas (clase L)**: usa **No extraer este tipo** en el asistente.
- Si la necesitas, extráela cuando el sistema esté tranquilo, idealmente después de congelarlo. **Reextraer las N filas** solo ayuda cuando faltan filas, no cuando SAP las borró mientras tanto.

---

## Otros mensajes

| Mensaje | Qué hacer |
|---|---|
| *Scan the source before extracting* | El origen no tiene un escaneo completo. Escanéalo en **Inventario de origen**. |
| *El último escaneo falló* | Revisa la conexión de origen en **Conexiones** y escanea de nuevo. Se conserva el inventario anterior. |
| *A scan of this connection is already running.* | Ya hay un escaneo de esta conexión en curso. Espera a que termine, o cancélalo. |
| *Loading archives into … is not supported yet* / *An SAPABAP source is archived into …* | El destino no admite este origen. Consulta los pares compatibles en [Primeros pasos](./getting-started.md). |
| *The Preserve trial archives up to N tables…* | La prueba de Preserve archiva hasta N tablas. Quita tablas de la selección. Consulta [Límites y preguntas frecuentes](./limits-and-faq.md). |
| *SAP couldn't count the table … the source rows are the rows the extraction delivered.* | SAP no devolvió un recuento, así que la conciliación comparó el archivo con las filas entregadas. El motivo está entre paréntesis. Si necesitas un recuento independiente, cuenta la tabla en SAP y compara. |
| *The archive table couldn't be created* | El usuario de carga no puede crear tablas en el destino, o no se acepta un tipo. Revisa los permisos del usuario de carga. |
| *Loaded, but the archive code and date couldn't be added* | La tabla se cargó, pero no se pudieron agregar las columnas `_archive_code` y `_archived_at`. Revisa los permisos del usuario de carga y extrae de nuevo. |
| *The archive lacks …: answer this in SAP.* | La transacción necesita una tabla que no está en este archivo. Consulta [Transacciones SAP](./sap-transactions.md). |
| *Transaction replicas run on PostgreSQL archives only.* | Por ahora, las transacciones SAP necesitan un archivo en PostgreSQL. |
| *Cannot reach the archive* | La conexión de consulta no puede conectarse al destino. Revisa esa conexión, su usuario y la red. |
| *Not a … connection of this workspace: the query connection reads the same destination…* | La conexión de consulta debe ser del mismo tipo que el destino y apuntar a la misma base de datos. |

---

## Páginas relacionadas

- [Extracciones](./extractions.md)
- [Límites y preguntas frecuentes](./limits-and-faq.md)
