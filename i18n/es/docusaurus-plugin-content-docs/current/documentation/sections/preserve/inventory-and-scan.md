---
title: "Inventario y escaneo"
description: "Escanear un origen SAP u Oracle, leer el inventario de origen y elegir las tablas que se archivan."
sidebar_position: 3
---

# Inventario de origen y escaneo

El **Inventario de origen** lista todo lo que tiene el origen: las tablas, su clasificación, cuántos registros tiene cada una y cuánto espacio ocupa. Es la base para elegir qué archivar. No puedes iniciar una extracción desde un origen que no se escaneó.

Abre **Preserve** → **Inventario de origen**.

<!-- screenshot: Inventario de origen con la fila de indicadores, los filtros y la lista de tablas -->

---

## Escanear el origen

1. Elige la **Conexión de origen**. Solo se listan las conexiones SAP y Oracle del espacio de trabajo.
2. Haz clic en **Escanear el origen** (primer escaneo) o en **Escanear de nuevo**.
3. Un recuadro de avance muestra **Escaneando** con cada paso y cuántas tablas lleva.

Puedes seguir trabajando mientras se ejecuta el escaneo. El inventario anterior, si existe, se conserva hasta que termina el nuevo escaneo. Haz clic en **Cancelar** para detenerlo: *Escaneo cancelado. Se conserva el inventario anterior.*

Escanear requiere el permiso para administrar Preserve. Consulta [Roles y permisos](./roles-and-permissions.md).

### Qué lee el escaneo

El escaneo **nunca lee datos de negocio**.

- **SAP**: lee el diccionario ABAP por RFC: tablas, tipo, clase de entrega y textos, clase de datos, componente de aplicación y las tablas base de las vistas. La cantidad de registros sale de las estadísticas de la base de datos, sin contar; donde el sistema no tiene una función de estadísticas, se cuenta cada tabla. El tamaño y los índices salen del catálogo de la base de datos.
- **Oracle**: lee el catálogo de la base de datos con el usuario de la conexión. Se omiten los esquemas que mantiene Oracle (SYS, SYSTEM y similares). Las tablas sin estadísticas se cuentan.

Los campos, los valores fijos de dominio y los índices no se leen al principio: se leen de SAP la primera vez que abres una tabla.

### Pasos del escaneo

| Paso | Qué pasa |
|---|---|
| **diccionario** | Tablas, clase de datos, textos, componentes y tablas base de las vistas. |
| **estadísticas** | Registros estimados, a partir de las estadísticas de la base de datos. |
| **recuento** | Registros por tabla, contados (solo en sistemas sin estadísticas). |
| **tamaños** | Tamaño e índices de las tablas con datos. |
| **guardado** | Guardado del inventario. |

Si algo no se pudo obtener (por ejemplo los tamaños), el inventario lo muestra en **Lo que no se obtuvo en el último escaneo**.

### Antigüedad del escaneo

El encabezado muestra **Último escaneo** con su fecha, su duración y quién lo ejecutó. Cuando el escaneo tiene más de 30 días, Preserve avisa *El escaneo tiene más de 30 días*: la cantidad de registros puede haber cambiado y puede haber tablas nuevas. Escanea de nuevo antes de extraer.

Si el último escaneo falló, se conserva el inventario anterior. Revisa la conexión en **Conexiones** y escanea de nuevo.

---

## Leer el inventario

La fila de indicadores muestra la **versión detectada** (por ejemplo ECC 6.0 o S/4HANA), los **objetos de diccionario**, las **tablas transparentes**, las **tablas con datos** y el **volumen total**.

### Columnas del inventario

| Columna | Significado |
|---|---|
| **Tabla** | Nombre de la tabla SAP (o `OWNER.TABLE` en Oracle). |
| **Descripción** | Texto en el idioma de la conexión. |
| **Componente** | Componente de aplicación SAP (por ejemplo MM, SD, FI), tomado del diccionario. |
| **Tipo** | **Transparente**, **Vista** o **Clúster**. |
| **Clase de entrega** | **Aplicación**, **Customizing**, **Temporal** o **Sistema**. |
| **Clase de datos** | **Maestros**, **Transaccional**, **Customizing** o **Diccionario**. |
| **Campos** | Cantidad de campos (una vez leídos). |
| **Registros** | Estimados a partir de las estadísticas de la base de datos, o contados. El recuento exacto se toma al extraer y es la base de la conciliación. |
| **Tamaño** | Tamaño en la base de datos de origen. |
| **Nota** | La marca de clasificación, si la hay. |

### Clasificación

Preserve clasifica cada tabla a partir del diccionario y marca las que requieren una decisión:

| Marca | Regla | Qué significa |
|---|---|---|
| **Vista: no se extrae** | El tipo de la tabla es vista. | No tiene datos propios. Extrae en su lugar las tablas que lee. Las vistas nunca se extraen. |
| **Técnica** | Clase de entrega L (se muestra como **Temporal**). | Logs del sistema y datos temporales: pesados y sin utilidad para preguntas de negocio. |
| **Lista de códigos** | Tablas de customizing y valores fijos de dominio (DD07L, DD07T). | Tablas de apoyo pequeñas que dan sus textos a los códigos. |
| **Operativa** | En la lista curada de Preserve (por ejemplo tablas de stock como MARD). | Cambia con la operación diaria. Se puede archivar, pero solo SAP puede decir su estado actual. |
| **Tabla Z del cliente** | El nombre empieza con Z o Y. | Desarrollo propio. Confirma con el negocio qué contiene. |

### Detalle de una tabla

Haz clic en una tabla para abrir su detalle: componente, tipo, clase de entrega y de datos, registros (estimados o contados), tamaño, los **Campos** (clave, tipo de dato, longitud, decimales, campo de referencia, valores fijos) y los **Índices**. La primera vez, Preserve lee los campos desde SAP (*Leyendo los campos desde SAP…*). El panel también indica qué regla clasificó la tabla. Desde ahí puedes usar **Seleccionar** o **Quitar de la selección**.

---

## Elegir las tablas

1. Usa **Buscar tabla o descripción**, **Componente**, **Clase de entrega** y **Solo con datos** para acotar la lista.
2. Marca las tablas, o usa **Seleccionar las N tablas que coinciden** en el encabezado para marcar todas las tablas que muestran los filtros.
3. Haz clic en **Usar en una nueva extracción**. El asistente se abre en el paso **Tablas**.

:::tip
Las tablas con cero registros no necesitan extraerse para conservar su estructura: Preserve las crea vacías en el destino, con sus columnas. Consulta [Extracciones](./extractions.md).
:::

---

## Tablas de apoyo

Muchos campos dependen de tablas de apoyo pequeñas para leerse correctamente: listas de códigos como T161 (con sus tablas de textos), **TCURX** para escalar los importes por moneda y **DD07L/DD07T** para los textos de los valores fijos. Sin ellas, una respuesta muestra códigos técnicos o importes con una cantidad equivocada de decimales.

Al seleccionar tablas, el asistente comprueba qué tablas de apoyo usan y le faltan a la selección, y muestra *Faltan tablas de apoyo* con **Agregarla** o **Agregar las N**. Casi no pesan. Los campos se leen de SAP hasta 100 tablas por vez; haz clic en **Comprobar de nuevo** para seguir con el resto.

---

## Páginas relacionadas

- [Preparación y verificaciones](./readiness-checks.md)
- [Extracciones](./extractions.md)
