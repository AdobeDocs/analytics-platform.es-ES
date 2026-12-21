---
title: Administración de fuentes de datos en Customer Journey Analytics
description: Obtenga información sobre cómo filtrar, editar, duplicar, detener, pausar, activar, etiquetar y archivar fuentes de datos en Customer Journey Analytics y ver su historial de trabajos.
hide: true
feature: Components
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 2%
---
# Administración de fuentes de datos

{{release-limited-testing}}

Después de [crear una fuente de datos](create-feed.md), puede buscarla, editarla, duplicarla, detenerla, pausarla, activarla, etiquetarla y archivarla, así como ver su historial de trabajos.

Los administradores pueden ver las fuentes de datos que crean todos los usuarios de la organización. <!-- SME CHECK: Do non-admins see only the data feeds they create? Unlike the Full-table exports and Logs tabs, the Data feeds tab has no "View ... for all users" option. Is the Created by filter available to non-admins? -->

<!-- FOLLOW-UP: Add a screenshot of the Data feeds tab. -->

## Filtrado y búsqueda de fuentes de datos

Para encontrar la información que necesita, puede filtrar la lista de fuentes de datos o buscar una fuente de datos.

### Filtrado de la lista de fuentes de datos

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. Select usa la ficha [!UICONTROL **Fuentes de datos**].

1. Icono **Filter** ![Filter icon](/help/assets/icons/Filter.svg) de Select.

   Puede filtrar por los siguientes criterios:

   | Filtro | Descripción |
   | --- | --- |
   | [!UICONTROL **Estado**] | El estado de la fuente de datos. Los siguientes estados están disponibles: <ul><li>[!UICONTROL **Activo**]: la fuente de datos se está ejecutando y los trabajos están programados.</li><li>[!UICONTROL **Detenido**]: una fuente activa que se detuvo. Cuando [activa](#activate-a-data-feed) una fuente de datos detenida, no envía datos durante el tiempo en que se detuvo. Para obtener esos datos, cree una fuente de relleno para las fechas que faltan.</li><li>[!UICONTROL **En pausa**]: Una fuente de relleno que se pausó. Cuando [activa](#activate-a-data-feed) una fuente de datos en pausa, se reanuda donde se detuvo.</li><li>[!UICONTROL **Error**]: los últimos 5 trabajos de la fuente de datos han dado error en una fila. No hay más trabajos programados hasta que [active](#activate-a-data-feed) la fuente de datos. Se envía un correo electrónico para notificarle que la fuente de datos se ha desactivado.</li><li>[!UICONTROL **Completado**]: la programación de la fuente de datos finalizó. Una fuente de relleno envió datos para todas sus fechas o una fuente activa alcanzó su fecha de caducidad.</li><li>[!UICONTROL **Archivado**]: la fuente de datos estaba [archivada](#archive-a-data-feed). Las fuentes de datos archivadas no se pueden cambiar ni restaurar.</li></ul> <!-- SME CHECK (Error): Who receives the "feed deactivated" email: the users in the Notify field, the creator, or both? FOLLOW-UP: Planned statuses not yet in the UI: Error complete (shows as an error but behaves like Completed), Draft (save as draft), and Pending. Add them when they ship. --> |
   | [!UICONTROL **Tipo de cuenta**] | El tipo de cuenta de nube a la que la fuente de datos envía datos. Están disponibles los siguientes tipos de cuenta: <ul><li>[!UICONTROL **Zona de aterrizaje de datos de AEP**]</li><li>[!UICONTROL **ARN de la función Amazon S3**]</li><li>[!UICONTROL **Almacenamiento en la nube de Google**]</li><li>[!UICONTROL **Azure RBAC**]</li><li>[!UICONTROL **Azure SAS**]</li><li>[!UICONTROL **Snowflake**]</li></ul><p>Para obtener información sobre cómo configurar cuentas y las ubicaciones dentro de ellas, consulte [Configurar cuentas de exportación en la nube](/help/components/exports/cloud-export-accounts.md) y [Configurar ubicaciones de exportación en la nube](/help/components/exports/cloud-export-locations.md).</p> |
   | [!UICONTROL **Tipo**] | Tipo de fuente de datos. Están disponibles los siguientes tipos: <ul><li>[!UICONTROL **Relleno**]: Una fuente de relleno que envía datos históricos.</li><li>[!UICONTROL **Diario**]: Fuente activa que envía datos diariamente.</li><li>[!UICONTROL **Por hora**]: Fuente activa que envía datos cada hora.</li></ul><p>Para obtener más información, consulte los campos [!UICONTROL **Tipo de fuente**] y [!UICONTROL **Frecuencia**] en [Crear y configurar una fuente de datos](create-feed.md#create-and-configure-data-feed).</p> |
   | [!UICONTROL **Creado por**] | El usuario que creó la fuente de datos. |

   {style="table-layout:auto"}

### Buscar fuentes de datos

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. Select usa la ficha [!UICONTROL **Fuentes de datos**].

1. En el campo de búsqueda situado en la esquina superior derecha, empiece a escribir el nombre de la fuente de datos que está buscando. La búsqueda solo coincide con los nombres de las fuentes de datos.

## Ver detalles de fuentes de datos

Puede ver los detalles de una fuente de datos sin necesidad de abrirla.

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. Select usa la ficha [!UICONTROL **Fuentes de datos**].

1. Select muestra el icono **Información** ![Información](/help/assets/icons/InfoOutline.svg) junto al nombre de la fuente de datos.

   Se muestran los siguientes detalles:

   * [!UICONTROL **Descripción**]: La descripción de la fuente de datos.
   * [!UICONTROL **ID**]: El ID que se asigna a la fuente de datos cuando se crea.
   * [!UICONTROL **Creado por**]: El usuario que creó la fuente de datos.
   * [!UICONTROL **Cuenta**]: Cuenta de nube a la que la fuente de datos envía datos.
   * [!UICONTROL **Último envío**]: La fecha y la hora en que la fuente de datos envió los datos por última vez.

## Edición de una fuente de datos

Puede editar los detalles, la estructura de datos y la configuración de envío de una fuente de datos. No se puede cambiar la vista de datos, el tipo de fuente o la fecha de inicio después de crear una fuente de datos. Para usar una vista de datos, un tipo de fuente o una fecha de inicio diferentes, [cree una nueva fuente de datos](create-feed.md).

Esta opción está disponible para todos los [estados](#filter-the-list-of-data-feeds) excepto [!UICONTROL **Archivado**].

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que aparece junto a la fuente de datos que desea editar.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Seleccione [!UICONTROL **Editar**].

   Se muestra la página de edición con las siguientes fichas: [!UICONTROL **Detalles**], [!UICONTROL **Estructura de datos**] y [!UICONTROL **Envío**].

1. Actualice cualquiera de las opciones disponibles. Para obtener información sobre cada opción, consulte [Crear y configurar una fuente de datos](create-feed.md#create-and-configure-data-feed) en [Crear una fuente de datos](create-feed.md).

1. Select [!UICONTROL **Next**] para pasar a la siguiente pestaña, luego selecciona [!UICONTROL **Guardar**] en la pestaña [!UICONTROL **Entrega**].

<!--
SME CHECK:
- Is the final button on the Delivery tab Save, as when you create a data feed?
- Do changes apply starting with the next job? What happens to jobs that are in progress?
- For a Completed backfill feed, does changing the End date restart the data feed?
- Can you change the start date of a live feed that hasn't started yet?
- Does selecting the data feed name in the Feed name column also open the edit page?
-->

## Duplicación de una fuente de datos

Puede duplicar una fuente de datos existente. Esta opción está disponible para todos los estados.

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que hay junto a la fuente de datos que desea duplicar.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Seleccione [!UICONTROL **Duplicar**].

   Se crea un duplicado de la fuente de datos. El nombre de la nueva fuente de datos coincide con el nombre de la fuente de datos original, con _[!UICONTROL Copia de]_ agregada al principio.

1. (Opcional) [Edite la nueva fuente de datos](#edit-a-data-feed), incluido el nombre y cualquier otra configuración que desee cambiar.

<!--
SME CHECK:
- What is the status of a new duplicate? The test data feed "Copy of test" shows Completed with a Last send date, so duplicates might start sending data right away.
- create-feed.md says that data feeds that use the same data view must have different column definitions. A duplicate has the same columns as the original. Does that rule still apply? If so, add a note here.
- The "Copy of" prefix appears translated in some test data feeds (for example, "Copie de" or "のコピー"). Is the prefix based on the language of the user who duplicates the data feed?
-->

## Detener o pausar una fuente de datos

Puede detener una fuente activa o pausar una fuente de relleno:

* **Detener una fuente activa:** La fuente de datos deja de enviar datos. Cuando [vuelve a activar](#activate-a-data-feed) la fuente de datos, no se envían datos durante el tiempo en que se detuvo. Para obtener esos datos, cree una fuente de relleno para las fechas que faltan.

* **Pausar una fuente de relleno:** La fuente de datos deja de enviar datos. Cuando [vuelva a activar](#activate-a-data-feed) la fuente de datos, se reanudará donde se detuvo.

Esta opción solo está disponible para fuentes de datos que tienen un [estado](#filter-the-list-of-data-feeds) de [!UICONTROL **Activo**] o [!UICONTROL **Error**].

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que hay junto a la fuente de datos que desea detener o pausar.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Select [!UICONTROL **Stop**] (para fuentes activas) o [!UICONTROL **Pause**] (para fuentes de relleno).

   El estado de la fuente de datos cambia a [!UICONTROL **Detenido**] o [!UICONTROL **En pausa**].

<!--
SME CHECK:
- Is there a confirmation dialog?
- What happens to a job that's in progress when you stop or pause the data feed? (The PRD mentions jobs stuck in Pending after a feed was stopped.)
-->

## Activar una fuente de datos

Puede activar una fuente de datos que se haya detenido, pausado o desactivado debido a errores. Al activar una fuente de datos, su estado cambia a [!UICONTROL **Activo**] y los trabajos se vuelven a programar:

* **Fuentes en directo detenidas:** La fuente de datos reanuda el envío de datos, pero no envía datos durante el tiempo en que se detuvo. Para obtener esos datos, cree una fuente de relleno para las fechas que faltan.

* **Fuentes de relleno en pausa:** La fuente de datos se reanuda donde se detuvo.

* **Fuentes de datos con errores:** Antes de activar la fuente de datos, busque y corrija la causa de los trabajos con errores. Para ver qué trabajos han fallado, [vea el historial de trabajos](#view-job-history-for-a-data-feed).

  <!-- SME CHECK: When you activate a live feed that has a status of Error, does it send the data for the time that it was in Error, or does it skip that time, like a stopped feed? -->

Esta opción solo está disponible para fuentes de datos que tienen un [estado](#filter-the-list-of-data-feeds) de [!UICONTROL **Detenido**], [!UICONTROL **Pausado**] o [!UICONTROL **Error**].

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que aparece junto a la fuente de datos que desea activar.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Select [!UICONTROL **Activar**].

## Ver el historial de trabajos de una fuente de datos

Cada fuente de datos crea trabajos que envían datos a su destino de nube. Puede ver los trabajos de una fuente de datos, incluido su estado.

Esta opción está disponible para todos los estados.

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla de verificación situada junto a la fuente de datos cuyo historial de trabajos desee ver.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Select [!UICONTROL **Historial de trabajos**].

   La pestaña [!UICONTROL **Registros**] muestra los trabajos de la fuente de datos. Para obtener más información sobre la ficha [!UICONTROL **Registros**], consulte [Administrar registros de exportación](/help/components/exports/manage-export-logs.md).

<!-- SME CHECK: Does the Logs tab open filtered to the selected data feed (for example, with the Export ID filter filled in)? Is each log one job (one delivery)? -->

## Etiquetado de una fuente de datos

Al aplicar etiquetas a una fuente de datos, puede verlas en la columna [!UICONTROL **Etiquetas**]. También puede agregar etiquetas al [crear una fuente de datos](create-feed.md).

Esta opción está disponible para todos los [estados](#filter-the-list-of-data-feeds) excepto [!UICONTROL **Archivado**].

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que hay junto a una o varias fuentes de datos que desee etiquetar.

1. Select [!UICONTROL **Editar etiquetas**].

1. En el cuadro de diálogo [!UICONTROL **Fuente de etiquetas**], escriba el nombre de una etiqueta para crear una etiqueta nueva o elija una etiqueta existente en el menú desplegable.

1. Select [!UICONTROL **Aplicar etiquetas**].

<!-- SME CHECK: When you select multiple data feeds, does the dialog show the tags that the data feeds have in common (as it does for full table exports)? Do the new tags replace or add to existing tags? -->

## Archivar una fuente de datos

Al archivar una fuente de datos, esta deja de enviar datos y no se puede cambiar. No puede deshacer esta acción. Las fuentes de datos archivadas permanecen en la ficha [!UICONTROL **Fuentes de datos**] con el estado [!UICONTROL **Archivadas**]. Aún puede [duplicar](#duplicate-a-data-feed) una fuente de datos archivada o [ver su historial de trabajos](#view-job-history-for-a-data-feed).

Esta opción solo está disponible para fuentes de datos que tienen un [estado](#filter-the-list-of-data-feeds) de [!UICONTROL **Detenido**], [!UICONTROL **En pausa**], [!UICONTROL **Error**] o [!UICONTROL **Completado**]. Para archivar una fuente de datos activa, primero [detenerla o pausarla](#stop-or-pause-a-data-feed).

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], active la casilla que aparece junto a la fuente de datos que desea archivar.

   Esta opción no está disponible cuando se seleccionan varias fuentes de datos.

1. Select [!UICONTROL **Archive**] y, a continuación, seleccione [!UICONTROL **Archive**] cuando vea el mensaje de confirmación.

<!--
SME CHECK:
- The PRD says that archived data feeds are hidden by default and shown through the filter, but the Data feeds tab currently shows archived data feeds by default. Which is correct?
- Does archiving affect files that were already delivered?
-->

## Configurar columnas en la ficha [!UICONTROL Fuentes de datos]

Puede agregar o quitar columnas para configurar qué información se muestra.

Select usa un encabezado de columna para ordenar las fuentes de datos por esa columna. De forma predeterminada, las fuentes de datos se ordenan por la fecha y la hora de la última modificación.

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], seleccione el icono **Personalizar tabla** ![Personalizar icono de tabla](/help/assets/icons/ColumnSetting.svg) sobre la tabla.

1. En el cuadro de diálogo [!UICONTROL **Personalizar tabla**], seleccione las columnas que desee mostrar. La columna [!UICONTROL **Nombre de fuente**] siempre se muestra.

   Las columnas disponibles son las siguientes:

   | Columna | Descripción |
   | --- | --- |
   | [!UICONTROL **ID**] | El ID que se asigna a la fuente de datos cuando se crea. |
   | [!UICONTROL **Estado**] | El estado de la fuente de datos. Para obtener una descripción de cada estado, consulte el filtro [!UICONTROL **Estado**] en [Filtrar la lista de fuentes de datos](#filter-the-list-of-data-feeds). |
   | [!UICONTROL **Etiquetas**] | Las etiquetas aplicadas a la fuente de datos. Para obtener información sobre cómo aplicar etiquetas a una fuente de datos, consulte [Etiquetar una fuente de datos](#tag-a-data-feed). |
   | [!UICONTROL **Tipo**] | El tipo de fuente de datos: [!UICONTROL **Relleno**], [!UICONTROL **Diario**] o [!UICONTROL **Por hora**]. |
   | [!UICONTROL **Tipo de cuenta**] | El tipo de cuenta de nube a la que la fuente de datos envía datos. |
   | [!UICONTROL **Cuenta**] | Cuenta de nube a la que la fuente de datos envía datos. |
   | [!UICONTROL **Ubicación**] | La ubicación de la cuenta a la que la fuente de datos envía los datos. |
   | [!UICONTROL **Creado por**] | El usuario que creó la fuente de datos. |
   | [!UICONTROL **Fecha de creación**] | Fecha y hora de creación de la fuente de datos. |
   | [!UICONTROL **Última modificación**] | Fecha y hora de la última modificación de la fuente de datos. Las fuentes de datos se ordenan por esta columna de forma predeterminada. |
   | [!UICONTROL **Última fecha de envío**] | Fecha y hora en que la fuente de datos envió los datos por última vez. |
   | [!UICONTROL **Fecha de inicio**] | La fecha en la que comienza la fuente de datos. |
   | [!UICONTROL **Fecha de finalización/caducidad**] | La fecha de finalización de una fuente de relleno o la fecha de caducidad de una fuente activa. |

   {style="table-layout:auto"}

   De manera predeterminada, se muestran las siguientes columnas: [!UICONTROL **Estado**], [!UICONTROL **Etiquetas**], [!UICONTROL **Tipo**], [!UICONTROL **Tipo de cuenta**], [!UICONTROL **Última modificación**] y [!UICONTROL **Última fecha de envío**].

1. Seleccione [!UICONTROL **Aplicar**].

## Creación de una fuente de datos desde la página Exportaciones

1. En Customer Journey Analytics, seleccione [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. En la ficha [!UICONTROL **Fuentes de datos**], seleccione [!UICONTROL **Crear**].

1. Rellene los campos disponibles para crear la fuente de datos. Para obtener información acerca de cada campo, vea [Crear una fuente de datos](create-feed.md).
