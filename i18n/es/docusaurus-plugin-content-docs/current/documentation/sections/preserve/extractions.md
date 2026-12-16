---
title: "Extracciones"
description: "Iniciar una extracción con el asistente, seguir su avance, leer la conciliación y corregir lo que no llegó."
sidebar_position: 5
---

# Extracciones

Una **extracción** copia las tablas seleccionadas del origen al destino, concilia cada tabla por recuento y ejecuta las verificaciones del volcado en el destino. Cada extracción crea un archivo nuevo, salvo la reextracción de filas faltantes, que completa el archivo al que pertenece.

Abre **Preserve** → **Extracciones** para seguirlas, o haz clic en **Nueva extracción** para iniciar una. Iniciar una extracción requiere el permiso para administrar Preserve.

---

## Asistente Nueva extracción

El asistente tiene cuatro pasos. Usa **Siguiente** y **Atrás** para moverte entre ellos, y **Cancelar** para salir.

### Paso 1: Origen

Elige la conexión SAP u Oracle. Cada tarjeta muestra la versión detectada, o **Todavía sin escanear**. Si no hay ninguna, primero agrega una en **Conexiones**.

### Paso 2: Tablas

El paso muestra las tablas que marcaste en el inventario de origen, agrupadas por **Componente**, con **Tablas**, **Registros** y **Tamaño**. Haz clic en **Cambiar en el inventario** para agregar o quitar tablas. Las vistas nunca se extraen, aunque estén seleccionadas.

Preserve avisa sobre los tipos de tabla **antes** de extraer:

- **Faltan tablas de apoyo**: listas de códigos, TCURX o DD07L/DD07T que usa la selección. Haz clic en **Agregarla** o en **Agregar las N**.
- **Tablas operativas** (*estas tablas cambian con la operación diaria*): una vez archivadas, muestran cómo estaban las cosas a la fecha de corte, no cómo están hoy. Haz clic en **Extraer igualmente** para mantenerlas, o en **No extraer este tipo** para quitarlas.
- **Tablas técnicas (clase L)**: logs del sistema y datos temporales. Haz clic en **No extraer este tipo** para quitarlas.

Tus decisiones quedan registradas con la extracción (*extraídas igualmente* / *excluidas*) y se muestran en su detalle.

Si estás en una prueba, este paso también muestra cuántas tablas te quedan. Consulta [Límites y preguntas frecuentes](./limits-and-faq.md).

### Paso 3: Corte y destino

| Campo | Qué ingresar |
|---|---|
| **Fecha y hora de corte** | La fecha que representa el archivo, por ejemplo la salida en vivo del sistema nuevo. Por defecto es el fin del mes anterior. Queda escrita en el archivo y no filtra lo que se extrae. |
| **Destino** | Dónde se carga el archivo. Debajo se muestra el dialecto de consulta de ese destino. |
| **Conexión de consulta** | La conexión que lee el archivo: un usuario de solo lectura en el mismo destino. **Igual que el destino (no recomendado)** lee con el usuario que carga, que puede escribir. |

Las tablas y los campos conservan sus nombres SAP en el destino (por ejemplo EKKO, NETPR). Los importes se escalan con los decimales de cada campo según el diccionario de SAP.

### Paso 4: Confirmar

Revisa el resumen: **Origen**, **Tablas**, **Fecha de corte**, **Destino**, **Consultado con**, lo que pasa **Después** (conciliación tabla por tabla y las siete verificaciones del volcado) y la entrada del **Catálogo de datasets**. Debajo:

- **Cómo se ejecuta**: el plan de ejecución (ver más abajo).
- **Controles previos a la extracción, desde el inventario**. Consulta [Preparación y verificaciones](./readiness-checks.md).

Haz clic en **Iniciar extracción**. Preserve muestra *EXT-00N en cola. El avance se ve en Extracciones.* y la abre.

<!-- screenshot: paso Confirmar con el resumen, Cómo se ejecuta y los controles previos a la extracción -->

---

## Plan de ejecución y paralelismo

**Cómo se ejecuta** muestra cómo se extrae la selección:

- **Tablas y carriles**: por ejemplo *1.200 tablas (12 grupos de tablas pequeñas) en 4 carriles en paralelo*.
- **Las tablas pequeñas se extraen en grupos**: las tablas de hasta 10.000 registros se agrupan, porque cada lectura tiene un costo fijo de varios segundos.
- **Las tablas vacías no se leen**: se crean vacías en el destino con sus columnas. Si una tiene registros cuando se ejecuta la extracción, se extrae como las demás.
- **En paralelo**: la cantidad de carriles. El valor por defecto está marcado **(recomendado)**.
- Una **duración** en la parte superior. Para SAP es un mínimo, calculado a partir del costo fijo de cada lectura; el volumen de datos se suma encima. Para Oracle es una estimación a partir de las filas que hay que leer.

Para SAP, hay un carril por cada slot de **Extracción en paralelo** configurado para tu organización (hasta 16). Sin slots, los carriles comparten una conexión SAP, hasta 4 a la vez. Consulta [Extracción en paralelo](/docs/documentation/sections/Settings/parallelExtraction). Para Oracle, cada carril es una conexión a la base de datos, hasta 8.

Las tablas más grandes empiezan primero y cada carril ejecuta un job tras otro. Las tablas muy grandes se leen en rangos de clave, una parte por vez.

---

## Cómo se ejecuta en Crestone

Preserve no mueve los datos por sí mismo: crea **jobs** comunes de Crestone y los ejecuta con el mismo motor que **Ejecutar job**. Un job es un conjunto de nodos de Crestone; Preserve solo habla de jobs. Los jobs se llaman como `Preserve EXT-001 · tables 0001` y sus ejecuciones aparecen en [Monitor](/docs/documentation/sections/monitor).

Estos jobs, y los nodos que contienen, están marcados como parte de un archivo de Preserve. Si editas o borras uno en **Jobs** o **Nodos**, Crestone pide confirmación: *Esto es parte de un archivado de Preserve. Si lo cambias, puedes romper el archivado.* Haz clic en **Cancelar** para dejarlo como está, o en **Cambiarlo igual**.

:::warning
No cambies ni borres los jobs de un archivo. Son el registro de cómo se cargó el archivo.
:::

---

## Seguir el avance

La lista **Extracciones** muestra cada extracción con **Extracción**, **Archivo**, **Alcance**, **Estado**, **Progreso**, **Inicio** y **Duración**. Estados:

| Estado | Significado |
|---|---|
| **Extrayendo** | Todavía en ejecución. |
| **Completa · coincide** | Cada tabla coincide con el recuento del origen. |
| **Completa · con diferencias** | Llegaron todas las tablas, pero al menos una tiene menos o más filas que el origen. |
| **Fallida** | Falló al menos una tabla. El archivo no se puede consultar hasta que lleguen todas las tablas. |
| **Detenida** | Alguien la detuvo. Lo que había llegado queda en el archivo; las tablas que no terminaron quedan **Detenida**. |

Selecciona una extracción para ver sus tablas: **Tabla**, **Salieron de SAP**, **Llegaron al archivo**, **Avance**, **Diferencia**, **Tiempo** y **Resultado**, con un enlace a su **Job**. Cuando una tabla tiene un error, el mensaje aparece debajo de su fila.

<!-- screenshot: detalle de una extracción con la tabla de conciliación -->

---

## Detener una extracción

Una extracción en curso muestra **Detener extracción** sobre sus tablas, para quien puede administrar Preserve. Después de confirmar:

- No empieza ningún job nuevo y se cancelan los jobs de la extracción que están corriendo. Aparecen cancelados en [Monitor](/docs/documentation/sections/monitor).
- La extracción queda **Detenida** en pocos segundos, igual que sus tablas que no habían terminado. Una tabla cuyos datos ya venían en camino se concilia como siempre.
- Las tablas que llegaron quedan en el archivo. El archivo no se puede consultar, como después de una extracción fallida.
- Una extracción detenida no vuelve a empezar cuando Crestone se reinicia.

Si al detener hay una tabla leyéndose en SAP, Crestone deja de esperarla, pero el proceso de SAP sigue hasta terminar su lectura (se ve en SM50).

Para extraer las tablas detenidas, elígelas en una extracción nueva.

## Pausar y reanudar una extracción

Junto a **Detener extracción**, una extracción en curso muestra **Pausar**, para quien puede administrar Preserve. No pide confirmación:

- Como al detenerla, no empieza ningún job nuevo y se cancelan los que están corriendo. Mientras está en pausa no arranca ningún reintento, tampoco el reintento final.
- La extracción queda **Pausada**, con quién la pausó. Las tablas que habían terminado quedan como estaban; las que no, esperan como **Pausadas**.
- Una extracción pausada sigue en pausa cuando Crestone se reinicia.

**Reanudar** vuelve a correr solo las tablas pausadas, cada una desde el principio: lo que un job cancelado haya llegado a cargar se reemplaza, y las tablas que ya están en el archivo no vuelven a correr. Si los jobs que canceló la pausa todavía están terminando, Reanudar pide intentarlo de nuevo en un momento.

Una extracción pausada también se puede detener con **Detener extracción**.

## Conciliación por recuento

A medida que termina cada tabla, Preserve cuenta la tabla en el origen en ese momento y la compara con las filas del archivo. Usa el recuento del origen, no lo que los jobs dicen que entregaron, para que no se puedan ocultar filas perdidas.

| Resultado | Significado |
|---|---|
| **Coincide** | La misma cantidad de filas en el origen y en el archivo. |
| **No coincide** | Los recuentos difieren. Cuando al archivo le faltan filas, Preserve carga las claves de la tabla desde el origen y lista las filas que no llegaron. |
| **Falló** | La tabla no se pudo extraer o cargar. |

La conciliación demuestra que no faltan filas ni hay filas duplicadas. No compara el contenido de cada valor.

### Valores que quedaron vacíos

A veces SAP guarda un valor que no es del tipo de su campo: un campo de hora que tiene `740`, o un número empaquetado con bytes dañados. El mismo SAP no puede mostrar esos valores como hora o como número.

Preserve archiva la tabla igual. El valor queda vacío en el archivo, y la fila de la tabla dice qué campo, cuántos valores y un ejemplo. Por ejemplo: *AETIM: 6 value(s) SAP has are not a valid time and were left empty, e.g. '740'.* La tabla sigue **Coincide**, porque llegaron todas las filas.

Un número empaquetado con todos los bytes en cero nunca tuvo un valor, así que queda vacío sin nota, como una fecha inicial.

### Reextraer las filas faltantes

Cuando faltan filas, el detalle muestra *Faltan N filas* y la tabla **Las N filas que no llegaron**, con sus campos clave y una columna **Contexto** (se listan hasta 1.000 filas por tabla; el recuento indica el resto).

Haz clic en **Reextraer las N filas**. Preserve inicia una nueva extracción sobre el mismo archivo (alcance *Reextracción de N filas*) que lee solo esas filas, no la tabla completa.

---

## Cuando fallan tablas

1. Preserve reintenta hasta tres veces los fallos que suelen resolverse solos (errores de RFC y del gateway).
2. Cuando terminaron todos los carriles, cada tabla fallida se reintenta **sola**, una por vez. Si vuelve a fallar, su mensaje termina con *Retried alone at the end and it failed again.* (se reintentó sola al final y volvió a fallar).
3. Si alguna tabla sigue fallida, la extracción termina como **Fallida** y muestra *N of M tables failed.* (fallaron N de M tablas).

Lee el mensaje de cada tabla fallida, corrige la causa e inicia una nueva extracción. Una nueva extracción crea un archivo nuevo; las tablas ya archivadas no vuelven a contar para el límite de una prueba. Consulta [Solución de problemas](./troubleshooting.md).

---

## Páginas relacionadas

- [Archivos](./archives.md)
- [Datasets](./datasets.md)
- [Solución de problemas](./troubleshooting.md)
