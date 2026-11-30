---
name: fabric-semantic-model-app
description: "Construir y depurar Fabric Apps con React/Vite respaldadas por un modelo semántico de Microsoft Fabric o Power BI mediante Rayfin. Usar cuando un proyecto deba conectarse a un modelo semántico existente, descubrir tablas y relaciones, escribir consultas DAX verificadas, convertir resultados reales en datos tipados para la interfaz, agregar filtros dependientes, conservar la autenticación o validar una aplicación basada en un modelo semántico."
argument-hint: "Describe el modelo semántico, la vista de negocio y los filtros que necesita la Fabric App"
user-invocable: true
disable-model-invocation: false
---

# Fabric App con modelo semántico

Construir una Fabric App desde un modelo semántico existente sin inventar esquemas, filas, relaciones ni valores de negocio. Esta skill es reutilizable entre clientes y proyectos; adaptar nombres, paquetes, alias de conectores y requisitos visuales al workspace objetivo.

## Principios fundamentales

- Tratar el modelo semántico como la fuente de verdad.
- Inspeccionar el modelo real antes de escribir DAX o código de mapeo de la interfaz.
- Usar los paquetes Rayfin instalados en el proyecto y su documentación como contrato de la API.
- Mantener habilitadas la autenticación y la autorización de Fabric. Nunca saltarse el `auth gate` existente.
- Preferir un único límite de consulta verificada y un mapper tipado en lugar de repartir llamadas al conector entre los componentes.
- No reemplazar los datos reales por datos simulados cuando el modelo no esté disponible. Mostrar un estado de carga o error útil.
- Nunca adivinar nombres de columnas, relaciones, medidas, identificadores ni valores de negocio.
- Mantener el descubrimiento de la fuente, la escritura de consultas, la composición de la interfaz y la validación como checkpoints separados.

## Cuándo usarla

Usar esta skill cuando la solicitud incluya uno o más de estos objetivos:

- Crear una Fabric App desde un modelo semántico existente de Power BI o Fabric.
- Reemplazar acceso legacy a SQL, ORM o entidades por consultas al modelo semántico.
- Mostrar datos operativos, CRM, financieros o analíticos desde un modelo real.
- Descubrir tablas, columnas, relaciones o filas de ejemplo del modelo semántico.
- Agregar filtros de fecha, cliente, contrato, búsqueda o selectores dependientes sobre datos reales.
- Diagnosticar permisos del conector, estructura DAX, carga, mapeo o problemas responsive de filtros.

## Flujo de trabajo

### 1. Confirmar la fuente y el contrato de la aplicación

Antes de editar el código de la aplicación, identificar:

- El modelo semántico de Fabric o Power BI y el alias del conector.
- La vista de negocio que necesita el usuario, incluyendo columnas visibles y filtros requeridos.
- Si la aplicación es de solo lectura o también administra registros. Esta skill cubre lecturas respaldadas por el modelo; usar la capacidad de datos del proyecto para escrituras propias de la aplicación.
- Las convenciones existentes de autenticación, tema, layout y validación.

Si el modelo o la fuente son ambiguos, preguntar por el identificador faltante. No seleccionar otro modelo ni crear filas de ejemplo de forma silenciosa.

### 2. Leer la guía del proyecto correspondiente a las versiones instaladas

Usar primero las instrucciones del repositorio. En proyectos Rayfin:

1. Leer el `AGENTS.md` raíz o las instrucciones del proyecto.
2. Leer los metadatos de los paquetes instalados del cliente Rayfin y del conector de modelos semánticos de Fabric.
3. Seguir la ruta de documentación de Rayfin declarada por los metadatos de los paquetes.
4. Inspeccionar la configuración actual del conector en `rayfin/rayfin.yml` o en el archivo equivalente.
5. Reutilizar la fábrica de cliente, el contexto de autenticación y las convenciones de consultas existentes.

No introducir un segundo patrón de inicialización del cliente si el proyecto ya tiene uno.

### 3. Descubrir el modelo semántico mediante una consulta verificada

Usar la operación de consulta soportada por el conector. En el conector de modelos semánticos Fabric de Rayfin, la operación habitual es `executeQuery`; no asumir que existe una operación genérica `getSchema`.

Descubrir progresivamente:

1. Consultar los metadatos del modelo con el patrón DAX `INFO.VIEW.TABLES()` cuando esté disponible.
2. Identificar tablas candidatas y confirmar sus nombres exactos.
3. Inspeccionar columnas mediante metadatos del modelo o una consulta de muestra acotada.
4. Ejecutar una consulta pequeña con `TOPN` o equivalente sobre la tabla candidata.
5. Comprobar nulabilidad, tipos de datos, duplicados y valores representativos.
6. Verificar las relaciones usando los metadatos del modelo y consultas dirigidas con `LOOKUPVALUE` o tablas relacionadas, únicamente después de confirmar los campos base.

Mantener las consultas de descubrimiento temporales y acotadas. Registrar las decisiones verificadas sobre tablas, columnas, relaciones y alias en el módulo de consultas o en un documento de referencia del proyecto.

### 4. Crear un módulo estable de consultas DAX

Mantener las consultas del modelo semántico en un módulo dedicado como `packages/frontend/src/queries/` o su equivalente en el proyecto.

Aplicar estas prácticas:

- Seleccionar únicamente los campos necesarios para la pantalla solicitada.
- Dar a cada campo consumido un alias explícito y estable.
- Incluir alias auxiliares ocultos para dimensiones de filtro como cliente o contrato cuando la interfaz los necesite, manteniendo enfocada la tabla visible.
- Preferir las relaciones del modelo y expresiones `LOOKUPVALUE` verificadas sobre joins del lado del cliente.
- Hacer que las relaciones faltantes devuelvan null y mostrar un fallback honesto como `Sin cliente` o `No disponible`.
- Mantener explícitas las expresiones de fecha y duración, y probar su formato con filas reales.
- Evitar búsquedas de texto sobre toda la consulta cuando el filtro específico pueda enviarse a DAX de forma segura; en caso contrario, filtrar el conjunto verificado en un view model tipado.
- No exponer objetos crudos de respuesta del conector a los componentes React.

Una consulta debe tener un único punto de entrada, por ejemplo `detalleActividades()`, y un tipo de resultado o mapper que haga evidente la forma esperada.

### 5. Mapear y validar los resultados reales

Crear un mapper pequeño en el límite de datos que maneje la forma real de respuesta del conector:

- Resolver los índices de columnas por alias en lugar de asumir posiciones fijas.
- Normalizar valores null, vacíos, numéricos, fechas y duraciones.
- Conservar el valor original el tiempo suficiente para diagnosticar cambios inesperados del modelo.
- Mantener las funciones de formato separadas de la ejecución de consultas.
- Devolver un view model tipado para tablas, tarjetas o gráficos.
- Informar columnas inesperadas o malformadas como un error accionable en lugar de mostrar silenciosamente una tabla vacía.

Probar el mapper con filas representativas: relaciones completas, relaciones faltantes, descripciones vacías, fechas inválidas y duraciones cero o null.

### 6. Integrar autenticación y shell de la aplicación de forma segura

Conservar intacto el límite de infraestructura existente:

`theme provider -> error boundary -> auth provider -> auth gate -> app shell -> data view`

La aplicación no debe renderizar datos protegidos del modelo antes de autenticar al usuario. Mantener las llamadas al conector dentro del flujo autenticado y conservar el manejo de tokens y permisos del proyecto.

Para el shell de la interfaz:

- Colocar la navegación global y el título de página en componentes de layout.
- Mantener los componentes de datos enfocados en filtros y estados de carga, error, vacío y resultados.
- Usar los design tokens del proyecto en lugar de inventar valores de espaciado arbitrarios.
- Usar los assets reales de marca de `public/` cuando estén disponibles.
- Usar labels semánticos y controles accesibles.

### 7. Implementar filtros como un view model responsive

Para filtros de fecha, cliente, contrato y texto:

- Mantener cada filtro aplicable de forma independiente.
- Restablecer los selectores dependientes cuando cambie su selección padre.
- Deshabilitar un selector dependiente únicamente cuando no exista su padre o el modelo no tenga opciones verificadas.
- Incluir intencionalmente valores null o sin asignar si la vista de negocio los requiere.
- Mantener el estado de filtros local a la vista de datos, salvo que la aplicación necesite persistencia en la URL.
- Usar `min-w-0`, `w-full` y `max-w-full` en elementos de grid y selects nativos para que las opciones largas no expandan el panel.
- Usar `grid-cols-1` en anchos reducidos y agregar columnas progresivamente en breakpoints mayores.
- Verificar que cada token de espaciado exista en el tema del proyecto. En sistemas de tokens Tailwind, valores como `py-150` o `py-250` pueden convertirse en escalas numéricas inesperadamente grandes si no están definidos.
- Si la fila de filtros sigue demasiado densa, mover los controles debajo del encabezado detrás de un botón explícito de Filtros, pero no ocultar filtros requeridos sin un control visible para descubrirlos.

El predicado combinado debe ser fácil de auditar y no debe volver obligatorio un campo solo porque la búsqueda está vacía o falta una relación.

### 8. Validar el flujo completo

Ejecutar comprobaciones enfocadas después de cada cambio relevante y luego los checks finales del proyecto:

1. Ejecutar la consulta real del conector contra el modelo previsto.
2. Ejecutar el typecheck.
3. Ejecutar las pruebas del mapper y de los componentes.
4. Ejecutar el lint.
5. Compilar la aplicación.
6. Iniciar el servidor de desarrollo y verificar los estados autenticado, carga, error, vacío y con resultados.
7. Revisar viewports de escritorio y móvil, especialmente el ancho del sidebar, el wrapping del header, los controles de filtros, las tablas horizontales y los labels largos.
8. Confirmar que el navegador no tenga overflow horizontal causado por filtros o controles de layout.

Cuando falle una consulta, clasificar el fallo antes de editar: capacidad del conector, autenticación, permisos, sintaxis DAX, columna faltante, relación o forma del mapper. Corregir la capa que controla el problema en lugar de añadir un workaround en la interfaz.

## Troubleshooting reutilizable

### El conector rechaza el descubrimiento del esquema

Usar la operación `executeQuery` soportada por el conector y descubrir los metadatos mediante DAX, normalmente `INFO.VIEW.TABLES()`, si el modelo lo permite. No continuar reintentando una operación `getSchema` no soportada.

### La consulta no devuelve filas

Verificar el identificador del modelo, el alias del conector, los nombres exactos de tablas y columnas, las relaciones activas, los filtros de fecha y los permisos. Ejecutar primero la consulta más pequeña posible y agregar expresiones de a una.

### El cliente o contrato relacionado aparece vacío

Confirmar la cadena de relaciones y las columnas clave con una consulta dirigida. Conservar los null cuando la fila de origen no tenga incidente o contrato relacionado; no eliminar la actividad salvo que el requisito de negocio lo indique explícitamente.

### La interfaz muestra una tabla vacía mientras carga

Separar los estados de carga, error, vacío y resultados. Hacer visibles y accionables los fallos del conector. No usar registros de reemplazo para que la tabla parezca completa.

### Un selector se sale de su panel

Inspeccionar los anchos calculados y el padding. Comprobar tokens de diseño indefinidos como `py-150` o `py-250`, aplicar luego `min-w-0` al elemento del grid y `w-full min-w-0 max-w-full` al input o select. Verificar tanto en móvil como en escritorio.

## Criterios de finalización

Una Fabric App respaldada por un modelo semántico está completa cuando:

- El modelo y el conector previstos están verificados.
- La consulta usa un esquema y relaciones confirmados.
- Los resultados reales pasan por un límite tipado.
- La autenticación y los permisos permanecen intactos.
- Los estados de carga, error, vacío y resultados son honestos.
- Los filtros son correctos de forma independiente y responsive.
- El shell es utilizable en escritorio y móvil.
- Pasan el typecheck, las pruebas, el lint, el build y las comprobaciones en navegador.
