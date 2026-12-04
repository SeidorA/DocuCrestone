---
title: "Roles y permisos"
description: "Quién puede ver Preserve, quién puede escanear y extraer, y quién solo puede leer el archivo."
sidebar_position: 10
---

# Roles y permisos

El acceso a Preserve depende de tres cosas: la **licencia** de la organización, el **rol** del usuario (nivel del módulo y permisos internos) y la **membresía en el espacio de trabajo**.

:::note
Los nombres de los roles de Preserve todavía se están definiendo y pueden cambiar en una versión posterior. Esta página describe los niveles de acceso y los permisos tal como funcionan hoy.
:::

---

## Licencia

Preserve debe estar habilitado para la organización con su propia licencia. Sin ella, nadie ve Preserve, ni siquiera los superadmins, y al abrir un enlace de Preserve se muestra **Preserve no está habilitado para tu organización**. Consulta [Límites y preguntas frecuentes](./limits-and-faq.md).

---

## Membresía en el espacio de trabajo

Preserve funciona **por espacio de trabajo**. Solo ves los archivos, extracciones, escaneos y conexiones de los espacios de trabajo en los que eres miembro activo. Un archivo de otro espacio de trabajo no es visible, ni siquiera con su enlace.

---

## Nivel del módulo y permiso

Cada rol tiene un nivel en el módulo Preserve, que se define en **Configuración** → **Roles** (consulta [Roles y permisos](/docs/documentation/sections/Settings/rol)):

| Nivel | Qué puede hacer el rol en Preserve |
|---|---|
| **Sin acceso** | Preserve no aparece. |
| **Ver** | Leer todo: resumen, bóvedas históricas, inventario de origen (incluido abrir los campos de una tabla), extracciones y su conciliación, verificaciones y datasets. Ejecutar **Transacciones SAP** sobre archivos consultables. |
| **Operar** | Todo lo de **Ver**, más lo que permita el permiso interno. |

Preserve tiene un permiso interno: **administrar Preserve (escanear y extraer)**. Marcarlo permite que el rol opere el módulo. Con él, el rol también puede:

- **Escanear el origen** y cancelar un escaneo en curso.
- Calcular el plan e **Iniciar extracción**.
- **Reextraer** filas faltantes.
- Cambiar la **conexión de consulta** de un archivo.

Los botones que el rol no puede usar aparecen deshabilitados (por ejemplo **Reextraer las N filas**).

El **superadmin** del tenant siempre opera Preserve.

### Resumen

| Acción | Ver | Operar con administrar Preserve |
|---|---|---|
| Ver archivos, inventario, extracciones, verificaciones | Sí | Sí |
| Ejecutar transacciones SAP y ver su consulta | Sí | Sí |
| Escanear o cancelar un escaneo | No | Sí |
| Iniciar una extracción | No | Sí |
| Reextraer filas faltantes | No | Sí |
| Cambiar la conexión de consulta | No | Sí |

:::note
Los roles creados antes de que existieran los niveles de módulo conservan el acceso que tenían: un rol con **administrar Preserve (escanear y extraer)** opera Preserve; cualquier otro rol puede verlo.
:::

---

## Los jobs y nodos de un archivo

Los jobs y nodos que crea Preserve son jobs y nodos comunes de Crestone, visibles en **Jobs**, **Nodos** y **Monitor** para quien tenga esos permisos. Editar o borrar uno pide confirmación, porque pertenece a un archivo de Preserve. Consulta [Extracciones](./extractions.md).

---

## Usuarios en el destino

Los roles de Crestone controlan lo que las personas pueden hacer en Crestone. El archivo en sí se protege en el destino usando dos usuarios de base de datos:

- El **usuario de carga** (la conexión **Destino**) crea y escribe el archivo.
- El **usuario de consulta** (la **Conexión de consulta**) solo lo lee. Las transacciones SAP leen el archivo con este usuario.

Así, nada que lea el archivo desde Crestone puede modificarlo. Preserve no puede impedir que alguien con otro usuario cambie las tablas fuera de Crestone: el destino pertenece a tu organización, y también su control de acceso. Consulta [Archivos](./archives.md).

---

## Páginas relacionadas

- [Primeros pasos](./getting-started.md)
- [Límites y preguntas frecuentes](./limits-and-faq.md)
