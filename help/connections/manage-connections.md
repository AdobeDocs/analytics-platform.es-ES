---
title: Administrar Conexiones En Customer Journey Analytics
description: Obtenga información sobre cómo administrar conexiones a conjuntos de datos de Experience Platform en Customer Journey Analytics (Customer Journey Analytics).
mini-toc-levels: 3
exl-id: 0a87518c-3608-44ad-b5e3-976f97560433
solution: Customer Journey Analytics
feature: Connections
role: Admin
autotag-review: '2026-05-19T08:50:02.853Z'
TQID: 'https://experienceleague.adobe.com/iJ5jp3wtWSrJzCnJqIceIHwwLideF-U2puXvit5GFac'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 6c97e9e61e670ea622d01df0c0f90fd0a1b6f413
workflow-type: tm+mt
source-wordcount: '7306'
ht-degree: 83%
---
# Administrar conexiones {#manage-connections}

>[!CONTEXTUALHELP]
>id="connections_use_ajo"
>title="Usar conexión de Journey Optimizer"
>abstract="Aprovecha las funcionalidades avanzadas de creación de informes de Customer Journey Analytics con Journey Optimizer."

>[!CONTEXTUALHELP]
>id="connections_cancel_ajo"
>title="Cancelar conexión de Journey Optimizer"
>abstract="Cancela las funciones avanzadas de creación de informes de Customer Journey Analytics con Journey Optimizer."


Una vez que haya [creado o editado una o más conexiones](/help/connections/create-connection.md), puede administrarlas en **[!UICONTROL Conexiones]**. La interfaz [!UICONTROL Connections] le permite:

* Vea todas las conexiones, incluido el propietario, la zona protegida y cuándo se crearon y modificaron las conexiones.
* Edición de una conexión
* Eliminar una conexión.
* Crear una vista de datos a partir de una conexión.
* Ver todos los conjuntos de datos de una conexión.
* Compruebe el estado de los conjuntos de datos de la conexión y del proceso de ingesta. Por ejemplo, cuándo están disponibles los datos para poder empezar con los informes y análisis en Analysis Workspace.
* Identifique cualquier discrepancia des datos debido a una configuración incorrecta. ¿Le faltan filas? En caso afirmativo, ¿qué filas le faltan y por qué? ¿No ha configurado correctamente las conexiones y esto ha hecho que falten datos en Customer Journey Analytics?
* Obtenga información sobre el uso de la filas ingeridas y notificables en todas las conexiones.

[!UICONTROL Conexiones] tiene dos interfaces: [[!UICONTROL Lista]](#list) y [[!UICONTROL Uso]](#usage).


## Lista

La interfaz **[!UICONTROL Lista]** es la interfaz predeterminada para Conexiones. Si no está seleccionada, seleccione la pestaña **[!UICONTROL Lista]** para tener acceso a la interfaz.

La interfaz **[!UICONTROL Lista]** muestra una tabla de todas las conexiones disponibles.
△
![vista de lista](assets/list-view.png)

En la tabla están disponibles las siguientes columnas o iconos.

| Columna o icono | Descripción |
| --- | --- |
| **[!UICONTROL _Nombre_]** | Nombre descriptivo de la conexión. Seleccione el nombre del hipervínculo para ver los [detalles de la conexión](#connection-details). |
| ![Información](/help/assets/icons/InfoOutline.svg) | Para ver información sobre [!UICONTROL Conjuntos de datos incluidos], [!UICONTROL Zona protegida], [!UICONTROL Propietario] etc, seleccione ![Información](/help/assets/icons/InfoOutline.svg) junto al nombre de la conexión.<p>Una ventana emergente muestra detalles sobre el conjunto de datos. <p>![Ventana emergente de información de la conexión](assets/connection-info-popup.png) |
| ![Vista de datos](/help/assets/icons/DataAdd.svg) | Para [crear una vista de datos](#create-a-data-view) para la conexión, seleccione ![Vista de datos](/help/assets/icons/DataAdd.svg). Este icono solo se muestra cuando no hay ninguna vista de datos asociada a la conexión. |
| ![Más](/help/assets/icons/More.svg) | Seleccione ![Más](/help/assets/icons/More.svg) para abrir un menú contextual. Puede seleccionar lo siguiente: <p>![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar]** para [editar](#edit-a-connection) una conexión.<p>![Eliminar](/help/assets/icons/Delete.svg) **[!UICONTROL Eliminar]** para [eliminar](#delete-a-connection) una conexión.<p>![Vista de datos](/help/assets/icons/DataAdd.svg) **[!UICONTROL Crear nueva vista de datos]** para [crear una nueva vista de datos](#create-a-data-view) para la conexión.<p>![GraphPathing](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Mapa de conexión]** para ver un [mapa de conexión](#map-a-connection) para la conexión. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Tipo de conexión &#x200B;]** | El tipo de conexión: conexión basada en **[!UICONTROL personas]** o en **[!UICONTROL cuentas]**. |
| **[!UICONTROL Conjuntos de datos]** | Uno o más vínculos a los conjuntos de datos que forman parte de la conexión. Puede seleccionar el hipervínculo del conjunto de datos para ver el conjunto de datos en la conexión. Si más conjuntos de datos forman parte de la conexión seleccionada, seleccione **[!UICONTROL +*x* más]** para mostrar el panel **[!UICONTROL Conjuntos de datos incluidos]**. Este panel muestra vínculos a todos los conjuntos de datos y una opción para ![buscar](/help/assets/icons/Search.svg) buscar conjuntos de datos específicos que forman parte de la conexión.<p>![Conjuntos de datos incluidos](assets/datasets-included.png)<p>Seleccione un nombre de conjunto de datos para abrir el conjunto de datos en la interfaz de Experience Platform en una nueva pestaña. |
| **[!UICONTROL Zona protegida]** | La [zona protegida de Adobe Experience Platform](https://experienceleague.adobe.com/es/docs/experience-platform/sandbox/home) desde la que esta conexión obtiene sus conjuntos de datos. Seleccione esta zona protegida cuando haya creado la conexión. Una vez guardada una conexión, no puede cambiar la zona protegida. |
| **[!UICONTROL Propietario]** | La persona que creó la conexión. |
| **[!UICONTROL Importar datos nuevos]** | Estado de la importación de nuevos datos para conjuntos de datos: <p>![Estado verde](assets/status-green.svg)    **[!UICONTROL _x _Activado]**&#x200B;para conjuntos de datos configurados para importar datos nuevos y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _x Desactivado_]** para conjuntos de datos no configurados para importar datos nuevos. |
| **[!UICONTROL Fecha de creación]** | La marca de tiempo en la que se creó la conexión. |
| **[!UICONTROL Última modificación]** | La marca de tiempo en la que se actualizó la conexión por última vez. |
| **[!UICONTROL Datos de relleno]** | El estado para los datos de relleno entre conjuntos de datos.<p>![Estado rojo](assets/status-red.svg)   **[!UICONTROL _x _error de rellenos]**&#x200B;para el número de rellenos con error entre conjuntos de datos,<p>![Estado naranja](assets/status-orange.svg)   **[!UICONTROL _x _rellenos en curso]**&#x200B;para el número de rellenos en procesamiento entre conjuntos de datos,<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _rellenos completados]**&#x200B;para el número de rellenos completados para los conjuntos de datos, y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _Desactivado_]** en caso de que no se definan rellenos para los conjuntos de datos de la conexión. |
| **[!UICONTROL Integraciones]** | Muestra todas las aplicaciones de Experience Platform habilitadas con la conexión. |
| **[!UICONTROL Usar en CJA]** | Muestra si la conexión se ha habilitado para su uso con Customer Journey Analytics. |

Para definir qué columnas desea mostrar en la tabla, seleccione ![Configuración de columna](/help/assets/icons/ColumnSetting.svg). En el cuadro de diálogo **[!UICONTROL Personalizar tabla]**, seleccione las columnas que desea mostrar. Luego selecciona **[!UICONTROL Aplicar]**.

### Buscar conexiones

Puede buscar conexiones rápidamente usando el cuadro ![Buscar](/help/assets/icons/Search.svg).

### Filtrar conexiones

Para aplicar un filtro a la lista de conexiones, seleccione ![Filtro](/help/assets/icons/Filter.svg). A continuación, seleccione una de las siguientes opciones de filtro:

| Opción de filtro | Descripción |
|---------|----------|
| **[!UICONTROL Conjuntos de datos]** | Solo se muestran las conexiones asociadas a los conjuntos de datos seleccionados. |
| **[!UICONTROL Propietario]** | Solo se muestran las conexiones que pertenecen a las personas seleccionadas. |
| **[!UICONTROL Zona protegida]** | Solo se muestran las conexiones disponibles en las zonas protegidas seleccionadas. |
| **[!UICONTROL Tipo de conexión]** | Filtrar por conexiones de [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} basadas en **[!UICONTROL persona]** o en **[!UICONTROL cuenta]**. |
| **[!UICONTROL Usar en CJA]** | Seleccione **[!UICONTROL Activado]** para mostrar solo las conexiones habilitadas para usar con Customer Journey Analytics. Seleccione **[!UICONTROL Desactivado]** para mostrar solamente las conexiones que aún no se han habilitado para usar con Customer Journey Analytics. |
| **[!UICONTROL Integraciones]** | Solo se muestran las conexiones con las integraciones seleccionadas. |

Select ![Filtro](/help/assets/icons/Filter.svg) **[!UICONTROL Ocultar filtros]** para ocultar el panel de filtros.

### Edición de una conexión

Para editar una conexión:

1. Seleccione ![Más](/help/assets/icons/More.svg) junto al nombre de la conexión
1. Seleccione ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar]** en el menú contextual.

Como alternativa, puede:

1. Seleccionar la fila de conexión.

1. Seleccionar ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar]** en la barra de acciones azul.

Consulte [Crear o editar una conexión](create-connection.md) para obtener más información.


### Eliminar una conexión {#connections-delete}

Para eliminar una conexión:

1. Seleccione ![Más](/help/assets/icons/More.svg) junto al nombre de la conexión.
1. Seleccione ![Eliminar](/help/assets/icons/Delete.svg) **[!UICONTROL Eliminar]**.

Como alternativa, puede:

1. Seleccionar la fila de conexión.

1. Seleccione ![Eliminar](/help/assets/icons/Delete.svg) **[!UICONTROL Eliminar]** en la barra de acciones azul.

Al eliminar una conexión, un panel **[!UICONTROL Eliminar conexión]** indica qué vistas de datos se eliminan y qué proyectos de Workspace se ven afectados.

* En ➊ **[!UICONTROL Información]**, se muestran las implicaciones de la eliminación de la conexión.

  ![Eliminar conexión](assets/delete-connection.png)

  Seleccione **[!UICONTROL Continuar]** para confirmar la eliminación.

* En ➋ **[!UICONTROL Confirmación]**, escriba el nombre de la conexión en **[!UICONTROL Escribir nombre de conexión]** y seleccione **[!UICONTROL Eliminar]** para eliminar la conexión. Seleccione **[!UICONTROL Cancelar]** para cancelar.

Consulte [Implicaciones de la eliminación](/help/technotes/deletion.md) para obtener más información sobre cómo eliminar una conexión.


### Crear una vista de datos para una conexión

Para crear una vista de datos para una conexión:

1. Seleccione ![Más](/help/assets/icons/More.svg) junto al nombre de la conexión.
1. Seleccione ![Añadir vista de datos](/help/assets/icons/DataAdd.svg) **[!UICONTROL Crear nueva vista de datos]**.

Como alternativa, puede:

1. Seleccionar la fila de conexión.

1. Seleccione ![Añadir vista de datos](/help/assets/icons/DataAdd.svg) **[!UICONTROL Crear vista de datos]** en la barra de acciones azul.

Consulte [Creación o edición de una vista de datos](/help/data-views/create-dataview.md) para obtener más información.

### Conexiones de Journey Optimizer

Puede utilizar una conexión de Journey Optimizer en Customer Journey Analytics para proporcionar el siguiente valor adicional a su conexión:

* Realice un análisis detallado de los datos de Journey Optimizer en Customer Journey Analytics (mediante el botón **[!UICONTROL Analizar en CJA]** de Journey Optimizer).

  Para obtener más información, consulte [Analizar en Customer Journey Analytics](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/reporting/channel-report/report-cja-manage#cja-template).

* Edite la conexión de Journey Optimizer y las vistas de datos asociadas

  Para obtener más información sobre las opciones de edición, consulte [Editar una conexión](#edit-a-connection).


>[!IMPORTANT]
>
>Cuando se habilita una conexión de Journey Optimizer para Customer Journey Analytics, cada fila se contabiliza en las filas con licencia mensual y aparece en la interfaz de usuario de uso de conexiones. Seleccione la opción **[!UICONTROL Usar en CJA]** en la conexión solo si se siente cómodo con el uso adicional de filas de datos en Customer Journey Analytics.
>
>**Si tenía derecho a usar Customer Journey Analytics y Journey Optimizer entre octubre de 2024 y octubre de 2025, consulte el siguiente documento sobre las [Conexiones habilitadas para AJO](https://view.adobe.com/viewer/1ed94fc35c7860b260766c620889e7a0#1)**.

Para habilitar esta funcionalidad, su organización necesita acceder a Customer Journey Analytics. Si no tiene acceso, póngase en contacto con su representante de ventas de Adobe.

#### Uso de una conexión de Journey Optimizer {#use-connection-in-cja}

Para utilizar una conexión de Journey Optimizer en Customer Journey Analytics:

1. Busque la conexión de Journey Optimizer que desea utilizar con Customer Journey Analytics.

   1. Seleccione ![Filtro](/help/assets/icons/Filter.svg) **[!UICONTROL Filtro]** en la pestaña **[!UICONTROL Conexiones]**.

   1. En la sección **[!UICONTROL Usar en CJA]**, seleccione **[!UICONTROL Desactivado]**.

      Se mostrarán todas las conexiones de Journey Optimizer que no están configuradas actualmente para su uso en Customer Journey Analytics.

      ![Filtro para mostrar las conexiones no habilitadas para AJO](assets/remove-ajo-connection.png)

1. Seleccione el nombre de la conexión de Journey Optimizer.

1. Seleccione ![UsersShare](/help/assets/icons/UseInCJA.svg) **[!UICONTROL Usar en CJA]**.

   ![Botón Usar en CJA](assets/connection-use-in-cja.png)

   Aparecerá el cuadro de diálogo **[!UICONTROL Usar esta conexión en Customer Journey Analytics]**.

1. Active la opción **[!UICONTROL Usar conexión en CJA]**.

1. Seleccione **[!UICONTROL Usar conexión]**. <!-- double-check these dialog button names -->

#### Eliminación de una conexión de Journey Optimizer {#remove-connection-in-cja}

Puede quitar una conexión de Journey Optimizer de Customer Journey Analytics en cualquier momento. Sin embargo, si quita la conexión de Customer Journey Analytics después de usarla, se producirá lo siguiente:

* La conexión de Journey Optimizer y las vistas de datos asociadas se restablecerán a su estado predeterminado y ya no se podrán editar

* Se eliminará cualquier campo derivado personalizado asociado a la conexión.

* Ya no podrá realizar un análisis detallado de los datos de Journey Optimizer en Customer Journey Analytics.

  Esto significa que el botón **[!UICONTROL Analizar en CJA]** de Journey Optimizer está deshabilitado.

>[!IMPORTANT]
>
>La facturación de la conexión en Customer Journey Analytics incluye el mes completo durante el cual se quita la conexión.


Para quitar la conexión de Customer Journey Analytics:

1. Busque la conexión de Journey Optimizer que desea quitar de Customer Journey Analytics.

   1. Seleccione ![Filtro](/help/assets/icons/Filter.svg) **[!UICONTROL Filtro]** en la pestaña **[!UICONTROL Conexiones]**.

   1. En la sección **[!UICONTROL Usar en CJA]**, seleccione **[!UICONTROL Activado]**.

      Se mostrarán todas las conexiones de Journey Optimizer que están configuradas actualmente para su uso en Customer Journey Analytics.

      ![Filtro para mostrar las conexiones habilitadas para AJO](assets/enabled-ajo-connection.png)

1. Para ver la conexión, seleccione el nombre de la conexión de Journey Optimizer que desea quitar de Customer Journey Analytics.

1. Cuando visualice la conexión de Journey Optimizer, seleccione **[!UICONTROL Quitar de CJA]**.

   Aparecerá el cuadro de diálogo **[!UICONTROL Quitar esta conexión de Customer Journey Analytics]**:

   ![Botón Quitar de CJA](assets/connection-remove-from-cja.png)

1. Desactive la opción **[!UICONTROL Quitar la conexión de CJA]**.

1. Seleccione **[!UICONTROL Quitar conexión]**.

### Asignar una conexión

Para ver un [mapa de conexión](/help/connections/create-connection.md#connection-map) que detalla las relaciones entre los conjuntos de datos que forman parte de una conexión:

1. Seleccione ![Más](/help/assets/icons/More.svg) junto al nombre de la conexión.
1. Seleccione ![GraphPathing](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Mapa de conexión]**.

### Detalles de conexión {#connection-detail}

Para ir a los detalles de una conexión, seleccione un nombre de conexión con hipervínculo en la tabla de conexiones.

![Ventana de todos los conjuntos de datos que muestra los widgets y la configuración](assets/conn-details.png)

La página Detalles de conexiones le proporciona una vista detallada del estado de una conexión. Puedes realizar lo siguiente:

* Compruebe el estado de los conjuntos de datos de la conexión y del proceso de ingesta.
* Identifique los problemas de configuración que pueden provocar registros omitidos o eliminados.
* Ver cuándo están disponibles los datos para los informes.

| Interfaz de usuario | Descripción |
| --- | --- |
| ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conexión]** | Para editar los detalles de una conexión, seleccione ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conexión]**. Consulte [Crear o editar una conexión](create-connection.md) para obtener más información. |
| **[!UICONTROL *Selector de conjunto de datos *]** | Seleccione uno o todos los conjuntos de datos para mostrar los detalles de la conexión. No puede seleccionar conjuntos de datos múltiples. El valor predeterminado es **[!UICONTROL Todos los conjuntos de datos]**. |
| **[!UICONTROL *Selector de intervalo de fechas *]** | Seleccione un intervalo de fecha para mostrar los detalles de la conexión. Edite la fecha de inicio, la fecha de finalización o seleccione ![Calendario](/help/assets/icons/Calendar.svg) para abrir el selector de intervalos de fechas. En el selector de intervalos de fechas, seleccione un intervalo de fechas utilizando uno de los períodos predefinidos (por ejemplo, **[!UICONTROL Últimos 6 meses]**) o utilice el calendario para seleccionar las fechas de inicio y finalización. Seleccione **[!UICONTROL Aplicar]** para aplicar el nuevo intervalo de fecha a los detalles de la conexión. |
| **[!UICONTROL Registros de datos de evento]** | El número total de filas del conjunto de datos de evento disponibles para la creación de informes, **para toda la conexión**. Este recuento es independiente de cualquier intervalo de fecha o selección de conjunto de datos. |
| [!UICONTROL **[!UICONTROL Métricas]**] | Resuma los registros de evento, búsqueda, perfil y conjunto de datos de resumen que se añaden, omiten y eliminan, y el número de lotes añadidos. Estas métricas se basan en **el conjunto de datos y el intervalo de fecha que ha seleccionado**.<p>Seleccione **[!UICONTROL Comprobar detalles]** para mostrar la ventana emergente **[!UICONTROL Comprobar detalles omitidos]**. La ventana emergente enumera el número de registros omitidos y el motivo de todos los conjuntos de datos de evento o conjuntos de datos seleccionados.<p>![Registros omitidos](assets/skipped-records.png)<p>Seleccione la ventana emergente ![Información](/help/assets/icons/InfoOutline.svg) para obtener más información. Por algunas razones que se han omitido, como el [!UICONTROL ID de visitante vacío], la ventana emergente muestra **[!UICONTROL PSQL de muestra para EQS]** (Experience Platform para el servicio de consultas) que puede usar en [Servicio de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/home) para consultar los registros omitidos en el conjunto de datos. Seleccione ![Copiar](/help/assets/icons/Copy.svg) **[!UICONTROL Copiar PSQL de muestra para EQS]** para copiar el SQL. |
| **[!UICONTROL Registros añadidos]** | Una visualización para indicar cuántas filas se añadieron en el período de tiempo seleccionado, **para el conjunto de datos y el intervalo de fecha que ha seleccionado**. Se actualiza cada 10 minutos. |
| **[!UICONTROL Registros omitidos]** | Una visualización para indicar cuántas filas se omitieron en el período de tiempo seleccionado, **para el conjunto de datos y el intervalo de fecha que ha seleccionado**. Las razones para omitir registros incluyen que faltan marcas de tiempo, que falta o no es válido el ID de persona o el ID de cuenta de [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}, etc. Se actualiza cada 10 minutos. <p>Los ID de persona no válidos (como `undefined`, `00000000` o cualquier combinación de números y letras en un [!UICONTROL ID de persona] que aparecen en un evento más de un millón de veces en un mes determinado) son ID que no se pueden atribuir a ningún usuario o persona en particular. Estas filas no se pueden ingerir en el sistema, y conllevan a la creación de informes e ingestas propensas a errores. Para corregir los ID de persona o ID de cuenta no válidos de [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}, tiene tres opciones:<ul><li>Utilice [Identificación](/help/stitching/overview.md) para rellenar los ID de usuario sin definir o todos cero con ID de usuario válidos.</li><li>Deje los ID de usuario en blanco, que también se omitirán durante la ingesta (es preferible a los ID de usuario no válidos o compuestos únicamente por ceros).</li><li>Corrija cualquier ID de usuario no válido en el sistema antes de ingerir los datos.</li></ul> |
| **[!UICONTROL Registros eliminados]** | Una visualización para indicar cuántas filas se eliminaron en el período de tiempo seleccionado, **para el conjunto de datos y el intervalo de fecha que ha seleccionado**. Alguien podría haber eliminado un conjunto de datos en [!DNL Experience Platform], por ejemplo. Se actualiza cada 10 minutos.<p>En algunos casos, este valor también puede incluir registros reemplazados, como con la vinculación o algunas actualizaciones del conjunto de datos de búsqueda. Observe este ejemplo:</p><ul><li>Carga un registro en un conjunto de datos de perfil individual de XDM, configurado para la ingesta como datos de búsqueda de perfil por parte de Customer Journey Analytics. En los detalles de la conexión, este conjunto de datos mostraría un registro añadido.</li><li>Carga un duplicado del registro original en el mismo conjunto de datos de AEP, que ahora contiene dos registros. Customer Journey Analytics ingiere el registro adicional del conjunto de datos de búsqueda de perfiles o cuenta [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. Al ver que ya se ha introducido un perfil o registro de cuenta en la conexión para ese ID de persona o ID de cuenta de [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}, Customer Journey Analytics elimina su versión anterior y añade los nuevos datos de perfil. En los detalles de la conexión, esta acción representaría un registro añadido y uno eliminado, ya que Customer Journey Analytics solo conserva los datos de búsqueda del perfil más reciente para cualquier ID de persona o ID de cuenta ingeridos de [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}.</li><li>En total, el conjunto de datos de AEP contiene dos registros que son idénticos. Por otro lado, los detalles de conexión de Customer Journey Analytics muestran el estado de sus datos ingeridos: 2 registros añadidos y 1 registro eliminado para este conjunto de datos de perfil. </li></ul> |
| ![Buscar](/help/assets/icons/Search.svg) | Campo de búsqueda del conjunto de datos. Puede buscar la tabla de conjuntos de datos por el nombre de conjunto de datos o el ID de conjunto de datos. |
| [!UICONTROL Tabla de conjuntos de datos] | Los conjuntos de datos que forman parte de la conexión. Consulte la tabla siguiente para obtener más explicaciones. Seleccione ![SelectBox](/help/assets/icons/SelectBox.svg) un único conjunto de datos para mostrar solo los detalles de conexión del conjunto de datos seleccionado. Esto equivale a la selección de un conjunto de datos desde el **[!UICONTROL _Selector de conjunto de datos_]**. |

La tabla de conjuntos de datos muestra las siguientes columnas para cada conjunto de datos:

| Columna | Descripción |
| --- | --- |
| **[!UICONTROL Conjuntos de datos]** | El nombre del conjunto de datos. Puede seleccionar el hipervínculo para abrir el conjunto de datos en la interfaz de usuario de Experience Platform en una nueva pestaña. Puede seleccionar la fila o la casilla de verificación para mostrar solo los detalles del conjunto de datos seleccionado. |
| **[!UICONTROL ID de conjunto de datos]** | El ID del conjunto de datos generado por Experience Platform. |
| **[!UICONTROL Registros añadidos]** | El número de registros del conjunto de datos (filas) añadidos a una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Registros omitidos]** | El número de registros del conjunto de datos (filas) omitidos durante la transferencia de datos de una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Registros eliminados]** | El número de registros del conjunto de datos (filas) que se han quitado de una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Lotes añadidos]** | El número de lotes que se han añadido a una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Última incorporación]** | La marca de tiempo del último lote que se ha añadido a una conexión. |
| **[!UICONTROL Tipo de fuente de datos]** | El tipo de fuente. El tipo de fuente se define al añadir un conjunto de datos a una conexión. |
| **[!UICONTROL Tipo de conjunto de datos]** | El [tipo de conjunto de datos](create-connection.md#dataset-types). El tipo puede ser **[!UICONTROL Evento]**, **[!UICONTROL Perfil]**, **[!UICONTROL Búsqueda]**, **[!UICONTROL Resumen]**. Un conjunto de datos adhoc o relacional se ha identificado mediante **[!UICONTROL (Adhoc)]** o **[!UICONTROL (Relacional)]**. Por ejemplo, **[!UICONTROL Evento (ad hoc)]** o **[!UICONTROL Búsqueda (relacional)]**. |
| **[!UICONTROL Vinculado]** | Si un conjunto de datos está [habilitado para la vinculación en la interfaz de usuario de la conexión](/help/stitching/use-stitching-ui.md), el valor es **[!UICONTROL true]**. De lo contrario, el valor es **[!UICONTROL false]**. Los conjuntos de datos enlazados que son el resultado de la [solicitud para vincular el procedimiento](/help/stitching//use-stitching.md) no se identifican como enlazados en esta tabla y, de forma predeterminada, tienen un valor de **[!UICONTROL false]**. |
| **[!UICONTROL Esquema]** | El esquema de Adobe Experience Platform en el que se basa este conjunto de datos. |
| **[!UICONTROL Importar datos nuevos]** | Estado de la importación de nuevos datos para el conjunto de datos: <p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _Activado]**&#x200B;si el conjunto de datos está configurado para importar datos nuevos y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _x Desactivado_]** si el conjunto de datos está configurado para no importar una nueva importación de datos. |
| **[!UICONTROL Datos de transformación]** | El estado de transformación de los conjuntos de datos de consulta B2B aplicables. Consulte [Transformación de conjuntos de datos para búsquedas B2B](transform-datasets-b2b-lookups.md) para obtener más información.<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _Activado]**&#x200B;para conjuntos de datos aplicables habilitados para la transformación, <p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _x Desactivado_]** para conjuntos de datos aplicables no habilitados para la transformación y<p>**[!UICONTROL N/A]** para todos los demás conjuntos de datos, no aplicables para la transformación. |
| **[!UICONTROL Datos de relleno]** | El estado de los datos de relleno del conjunto de datos.<p>![Estado rojo](assets/status-red.svg)   **[!UICONTROL _x _rellenos fallidos]**&#x200B;para el número de rellenos fallidos,<p>![Estado rojo](assets/status-orange.svg)   **[!UICONTROL _x _rellenos en procesamiento]**&#x200B;para el número de rellenos que se están procesando.<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _rellenos completados]**&#x200B;para el número de rellenos completados y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _Desactivado_]** en caso de que no se hayan configurado rellenos. |

>[!IMPORTANT]
>
>Los datos introducidos antes del 13 de agosto de 2021 no se reflejan en la interfaz [!UICONTROL Conexiones].
>

#### Panel de conexión

Cuando no se selecciona ningún conjunto de datos individual en la tabla de conjuntos de datos, el panel derecho muestra las opciones y los detalles de la conexión.

| Opciones | Descripción |
| --- | --- |
| ![Actualizar](/help/assets/icons/Refresh.svg) **[!UICONTROL Actualizar]** | Para actualizar la conexión y permitir que se reflejen los registros añadidos recientemente, seleccione ![Actualizar](/help/assets/icons/Refresh.svg) **[!UICONTROL Actualizar]**. |
| ![Eliminar](/help/assets/icons/Delete.svg) **[!UICONTROL Eliminar]** | [Elimine](#delete-a-connection) esta conexión. |
| ![Añadir vista de datos](/help/assets/icons/DataAdd.svg) **[!UICONTROL Crear vista de datos]** | [Cree una vista de datos](#create-a-data-view) en función de la conexión. Consulte [Vistas de datos](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/data-views) para obtener más información. |
| **[!UICONTROL Usar en CJA]** | Utilice una conexión de Journey Optimizer en Customer Journey Analytics para añadir valor adicional a la conexión de Journey Optimizer. Para obtener más información, consulte [Usar una conexión de Journey Optimizer en Customer Journey Analytics](#use-a-journey-optimizer-connection-in-customer-journey-analytics). |
| **[!UICONTROL Nombre de la conexión]** | Muestra el nombre descriptivo de la conexión. |
| **[!UICONTROL Descripción de la conexión]** | Muestra una descripción más detallada que describe el propósito de esta conexión. |
| **[!UICONTROL Zona protegida]** | La [zona protegida de Adobe Experience Platform](https://experienceleague.adobe.com/es/docs/experience-platform/sandbox/home) desde la que esta conexión obtiene sus conjuntos de datos. Seleccione esta zona protegida cuando haya creado la conexión. Una vez guardada una conexión, no puede cambiar la zona protegida. |
| **[!UICONTROL ID de conexión]** | Un identificador generado para la conexión. Puede utilizar ![Copiar](/help/assets/icons/Copy.svg) para copiar el valor. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Tipo de ID principal &#x200B;]** | El tipo de identificador principal de la conexión: **[!UICONTROL Persona]** para una conexión basada en personas, **[!UICONTROL Cuenta]** para una conexión basada en cuentas. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL Contenedores &#x200B;]** | Los contenedores configurados para la conexión. |
| **[!UICONTROL Vistas de datos mediante conexión]** | Las vistas de datos que utilizan esta conexión. |
| **[!UICONTROL Importar datos nuevos]** | Estado de la importación de nuevos datos para conjuntos de datos: <p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _Activado]**&#x200B;para saber cuántos conjuntos de datos se han configurado para importar datos nuevos y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _x Desactivado_]** para cuántos conjuntos de datos se desactiva la nueva importación de datos nuevos. |
| **[!UICONTROL Datos de relleno]** | El estado de los datos de relleno para los conjuntos de datos.<p>![Estado rojo](assets/status-red.svg)   **[!UICONTROL _x _rellenos fallidos]**&#x200B;para el número de rellenos fallidos entre conjuntos de datos,<p>![Estado naranja](assets/status-orange.svg)   **[!UICONTROL _x _rellenos en proceso]**&#x200B;para el número de rellenos en proceso entre conjuntos de datos,<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _rellenos completados]**&#x200B;para el número de rellenos completados para los conjuntos de datos y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _Desactivado_]** en caso de que no se definan rellenos para los conjuntos de datos de la conexión. |
| **[!UICONTROL Datos de transformación]** | El estado de transformación de los conjuntos de datos de consulta B2B aplicables. Consulte [Transformación de conjuntos de datos para búsquedas B2B](transform-datasets-b2b-lookups.md) para obtener más información.<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _Activado]**&#x200B;para el número de conjuntos de datos habilitados para la transformación. |
| **[!UICONTROL Creado por]** | El nombre de la persona que ha creado la conexión. |
| **[!UICONTROL Última modificación]** | La marca de tiempo del último cambio en la conexión. |
| **[!UICONTROL Última modificación de:]** | El nombre de la persona que modificó la conexión por última vez. |

#### Panel Conjunto de datos

Cuando se selecciona una fila de conjunto de datos en la tabla de conjuntos de datos, un panel a la derecha de la interfaz Conexiones muestra detalles del conjunto de datos seleccionado.

| Detalles | Descripción |
| --- | --- |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL ID de cuenta global &#x200B;]** | La identidad que ha especificado como ID de cuenta global para la conexión. Solo se aplica a una conexión basada en cuentas para la que se ha configurado un contenedor de cuenta global. |
| [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL ID de cuenta &#x200B;]** | La identidad que ha especificado como ID de cuenta para la conexión. Solo se aplica a una conexión basada en cuentas para la que no se ha configurado ningún contenedor de cuenta global. |
| **[!UICONTROL ID de la persona]** | La identidad que ha especificado como ID de persona para la conexión. |
| **[!UICONTROL Clave]** | La clave que ha especificado para un conjunto de datos de consulta. |
| **[!UICONTROL Clave de coincidencia]** | La clave de coincidencia que ha especificado para un conjunto de datos de consulta. |
| **[!UICONTROL Marca de tiempo]** | La marca de tiempo definida para un conjunto de datos de evento. |
| **[!UICONTROL Registros disponibles]** | El número total de filas ingeridas para este conjunto de datos, para el período de tiempo particular seleccionado a través del calendario. Una vez añadidos, no hay latencia en cuanto a la aparición de datos en los informes. Sin embargo, cuando crea una conexión completamente nueva, hay [latencia](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2c-overview/cja-faq). |
| **[!UICONTROL Registros añadidos]** | El número de registros del conjunto de datos (filas) añadidos a una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Registros omitidos]** | El número de registros del conjunto de datos (filas) omitidos durante la transferencia de datos de una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Lotes añadidos]** | El número de lotes que se ha añadido a una conexión. |
| **[!UICONTROL Registros eliminados]** | El número de registros del conjunto de datos (filas) que se han quitado de una conexión durante el intervalo de fechas seleccionado. |
| **[!UICONTROL Última incorporación]** | La marca de tiempo del último lote que se ha añadido a una conexión. |
| **[!UICONTROL Importar datos nuevos]** | Estado de la importación de nuevos datos para el conjunto de datos: <p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _Activado]**&#x200B;si el conjunto de datos está configurado para importar datos nuevos y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _x Desactivado_]** si el conjunto de datos está configurado para no importar datos nuevos. |
| **[!UICONTROL Datos de relleno]** | El estado de los datos de relleno del conjunto de datos.<p>![Estado rojo](assets/status-red.svg)   **[!UICONTROL _x _rellenos fallidos]**&#x200B;para el número de rellenos fallidos,<p>![Estado rojo](assets/status-orange.svg)   **[!UICONTROL _x _rellenos en procesamiento]**&#x200B;para el número de rellenos que se están procesando.<p>![Estado verde](assets/status-green.svg)   **[!UICONTROL _x _rellenos completados]**&#x200B;para el número de rellenos completados, y<p>![Estado gris](assets/status-gray.svg)   **[!UICONTROL _Desactivado_]** en caso de que no se hayan configurado rellenos.<p>Para mostrar un cuadro de diálogo con información general de los rellenos anteriores para el conjunto de datos, seleccione <img src="./assets/pastbackfill.svg" alt="Rellenos anteriores" width="15"/> **[!UICONTROL Rellenos anteriores]**. |
| **[!UICONTROL Tipo de fuente de datos]** | Tipo de fuente de datos definido al añadir el conjunto de datos a la conexión. |
| **[!UICONTROL Tipo de conjunto de datos]** | El [tipo de conjunto de datos](create-connection.md#dataset-types). El tipo puede ser **[!UICONTROL Evento]**, **[!UICONTROL Perfil]**, **[!UICONTROL Búsqueda]**, **[!UICONTROL Resumen]**. Un conjunto de datos adhoc o relacional se ha identificado mediante **[!UICONTROL (Adhoc)]** o **[!UICONTROL (Relacional)]**. Por ejemplo, **[!UICONTROL Evento (ad hoc)]** o **[!UICONTROL Búsqueda (relacional)]**. |
| **[!UICONTROL Esquema]** | El esquema de Adobe Experience Platform en el que se basa este conjunto de datos. |
| **[!UICONTROL ID de conjunto de datos]** | El ID de conjunto de datos, tal como se genera en Experience Platform. |


## Uso {#connections-usage}

>[!CONTEXTUALHELP]
>id="connections_usage_keyusagemetrics"
>title="Métricas de uso clave"
>abstract="Proporcione datos mensuales y totales para las filas principales e históricas notificables."

>[!CONTEXTUALHELP]
>id="connections_usage_monthlyingestedrows"
>title="Filas introducidas mensualmente"
>abstract="Mide el número total de registros añadidos al sistema cada mes para proporcionar información sobre el crecimiento de los datos y las tasas de ingesta."

>[!CONTEXTUALHELP]
>id="connections_usage_monthlyreportablerows"
>title="Filas mensuales notificables"
>abstract="Realiza el seguimiento del número de filas disponibles para la creación de informes. Las filas notificables son las filas introducidas menos las filas que se omiten y eliminan durante la ingesta. Las filas notificables sirven como métrica clave para la facturación y el uso de datos."

>[!CONTEXTUALHELP]
>id="connections_usage_detailbreakdown"
>title="Desglose detallado."
>abstract="Puede ver métricas detalladas por conexión, conjunto de datos, zona protegida y etiquetas, con la opción de descargar un archivo CSV de los datos."

>[!CONTEXTUALHELP]
>id="connections_usage_otherdatasets"
>title="Otros conjuntos de datos"
>abstract="Para los meses anteriores a septiembre de 2024, los datos se recopilaron en el nivel de conjunto de datos y se muestran como *Otros conjuntos de datos* para una mayor claridad. Desde septiembre de 2024, los datos se recopilan en un nivel de conjunto de datos granular y *Otros conjuntos de datos* dejan de aparecer."

>[!CONTEXTUALHELP]
>id="connections_usage_unknowndatasetsorconnections"
>title="Conjuntos de datos o conexiones desconocidos"
>abstract="Los conjuntos de datos o conexiones desconocidos se muestran con sus ID."

>[!CONTEXTUALHELP]
>id="connections_usage_datanotavailable"
>title="Datos no disponibles"
>abstract="Los datos históricos anteriores a septiembre de 2024 no están disponibles debido a limitaciones del sistema. Las métricas se recopilan y muestran a partir de septiembre de 2024. El gráfico muestra los últimos 18 meses en la cronología y los datos futuros aparecerán a medida que los datos estén disponibles."

>[!CONTEXTUALHELP]
>id="connections_corereportablerows"
>title="Filas notificables de datos principales"
>abstract="El número total de filas disponibles durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de eventos de enero de 2023 a enero de 2024."

>[!CONTEXTUALHELP]
>id="connections_historicalreportablerows"
>title="Filas históricas notificables"
>abstract="El número total de filas disponibles durante un período anterior a 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento anterior a enero de 2023."


>[!CONTEXTUALHELP]
>id="connections_averagerowsize"
>title="Tamaño promedio de fila"
>abstract="La cantidad media de almacenamiento consumida por cada fila de datos ingeridos y almacenados para el mes actual (en kB), con un cambio porcentual en comparación con el mes anterior."


>[!CONTEXTUALHELP]
>id="connections_coredatavolume"
>title="Volumen de datos principales"
>abstract="La cantidad total de datos almacenados en el disco con marca de tiempo para el mes actual (en TB), con un cambio porcentual en comparación con el mes anterior."


>[!CONTEXTUALHELP]
>id="connections_breakdown_corereportablerows"
>title="Filas notificables de datos principales"
>abstract="Las filas principales notificables son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."

>[!CONTEXTUALHELP]
>id="connections_breakdown_historicalreportablerows"
>title="Filas históricas notificables"
>abstract="Las filas históricas notificables son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."

>[!CONTEXTUALHELP]
>id="connections_breakdown_cumulativereportablerows"
>title="Filas notificables acumulativas"
>abstract="Las filas notificables acumulativas son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."


>[!CONTEXTUALHELP]
>id="connections_extendeddatacapacityrows"
>title="Filas de capacidad de datos extendidas"
>abstract="El número total de filas disponibles durante un período anterior a 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento anterior a enero de 2023."

>[!CONTEXTUALHELP]
>id="connections_breakdown_extendeddatacapacityrows"
>title="Filas de capacidad de datos extendidas"
>abstract="Las filas de capacidad de datos extendida son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."

>[!CONTEXTUALHELP]
>id="connections_aca_corereportablerows"
>title="Filas notificables de datos principales de Content Analytics"
>abstract="El número total de filas disponibles de Content Analytics durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024."

>[!CONTEXTUALHELP]
>id="connections_usage_aca_monthlyreportablerows"
>title="Filas mensuales de Content Analytics"
>abstract="Realiza el seguimiento del número de filas de Content Analytics disponibles para la creación de informes. Las filas notificables son las filas introducidas menos las filas que se omiten y eliminan durante la ingesta. Las filas notificables sirven como métrica clave para la facturación y el uso de datos."

>[!CONTEXTUALHELP]
>id="connections_breakdown_aca_corereportablerows"
>title="Filas notificables de datos principales de Content Analytics"
>abstract="Las filas principales notificables de Content Analytics son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."


>[!CONTEXTUALHELP]
>id="connections_b2b_coreportablebusinessperson profiles"
>title="Filas notificables del perfil del profesional principal"
>abstract="El número total de filas disponibles notificables del perfil de la empresa durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024."

>[!CONTEXTUALHELP]
>id="connections_b2b_historicalreportablebusinessperson profiles"
>title="Filas notificables históricas de la empresa"
>abstract="El número total de filas disponibles notificables de la empresa durante un período anterior a 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento anterior a enero de 2023."

>[!CONTEXTUALHELP]
>id="connections_breakdown_b2b_corereportablebusinessperson profiles"
>title="Filas notificables del perfil de la empresa"
>abstract="Las filas principales notificables del perfil de la empresa son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."

>[!CONTEXTUALHELP]
>id="connections_breakdown_b2b_historicalreportablebusinessperson profiles"
>title="Filas notificables históricas de la empresa"
>abstract="Las filas históricas notificables del perfil de la empresa son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."

>[!CONTEXTUALHELP]
>id="connections_monthlymediastarts"
>title="Inicios de medios mensuales"
>abstract="El número total de inicios de medios mensuales durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de inicios de medios disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024."

>[!CONTEXTUALHELP]
>id="connections_breakdown_monthlymediastarts"
>title="Inicios de medios mensuales"
>abstract="Los inicios de medios mensuales son valores de instantánea, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."


>[!CONTEXTUALHELP]
>id="connections_breakdown_aca_monthlyreportablerows"
>title="Filas mensuales de Content Analytics"
>abstract="Las filas mensuales de Content Analytics son valores de instantáneas, no totales agregados. Estos valores se actualizan de forma dinámica en función del último mes del intervalo de fecha seleccionado. Los valores reflejan la instantánea del mes seleccionado."



La interfaz [!UICONTROL Uso] muestra el uso de filas ingeridas y notificables en todas las conexiones. Si no está seleccionada, seleccione la pestaña **[!UICONTROL Uso]** para tener acceso a la interfaz.

Esta interfaz le ayuda a determinar si el uso de Customer Journey Analytics cumple con lo acordado contractualmente. Además de la finalidad de monitorización, puede utilizar la interfaz de uso para planificar la renovación de su licencia de Customer Journey Analytics.

Para cada módulo al que tiene derecho, hay disponible una sección contraíble con detalles de uso.

### Uso de Customer Journey Analytics


La interfaz **[!UICONTROL Customer Journey Analytics usage]** usa las siguientes métricas:

| Nombre de la métrica | Descripción |
|---|---|
| **Filas de datos principales de las que se puede informar** | Recuento de filas de los últimos 13 meses. |
| **Filas de capacidad de datos extendidas** | Recuento de filas disponibles durante un periodo superior a 13 meses. |
| **Filas ingeridas** | Cantidad de filas introducidas para un periodo específico. |
| **Volumen de datos principales** | La cantidad total de datos almacenados en el disco. |
| **Tamaño promedio de fila** | La cantidad promedio de almacenamiento consumido para cada fila de datos introducidos y almacenados. |

>[!NOTE]
>
>A partir de julio de 2024, se recopilan los datos de los registros principales, históricos y totales. Póngase en contacto con el administrador de cuentas para obtener los datos históricos anteriores.
>

La interfaz **[!UICONTROL Uso de Customer Journey Analytics]** consta de dos paneles:

* El panel **[!UICONTROL Métricas de uso de claves]** que muestra:

  * Cuatro visualizaciones de resumen que muestran los cambios totales y porcentuales del mes anterior para:

    * **[!UICONTROL Filas notificables de datos principales]**. El número total de filas disponibles durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de eventos de enero de 2023 a enero de 2024.
    * **[!UICONTROL Filas de capacidad de datos extendida]**. El número total de filas disponibles durante un período anterior a 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento anterior a enero de 2023.
    * **[!UICONTROL Filas ingeridas mensualmente]**. Las filas introducidas durante el mes de facturación, con un cambio porcentual en comparación con el mes anterior
    * **[!UICONTROL Volumen de datos principales]**. La cantidad total de datos almacenados en el disco con marca de tiempo para el mes actual (en TB), con un cambio porcentual en comparación con el mes anterior.
    * **[!UICONTROL Tamaño promedio de fila]**. El almacenamiento promedio consumido por cada fila ingerida durante el mes actual (en kB), con el cambio porcentual desde el mes anterior.

  * Visualización de dos barras verticales que muestran las **[!UICONTROL filas de datos principales de las que se puede informar]** y las **[!UICONTROL filas de capacidad de datos extendida]** durante los últimos 13 meses.

    Cuando se pasa el puntero por encima de cualquier barra apilada de la visualización, una ventana emergente muestra el número de filas de esa parte específica de la barra.

* Un panel combinado que muestra tres subpaneles para:

  +++ Filas ingeridas

  Las **[!UICONTROL Filas ingeridas]** mensualmente: mide el número total de registros añadidos al sistema cada mes, lo que proporciona información sobre el crecimiento de los datos y las tasas de ingesta. El subpanel ofrece un resumen del total de filas introducidas de este mes y el cambio con respecto al mes anterior.

  Puede pasar el puntero por encima de los puntos de datos en las visualizaciones para mostrar una ventana emergente con más detalles. Puede seleccionar **[!UICONTROL Intervalo de tiempo]** que se aplica tanto a **[!UICONTROL filas ingeridas]** como a **[!UICONTROL filas reportables]**. Utilice ![Calendario](/help/assets/icons/Calendar.svg) para seleccionar el intervalo de tiempo.

  +++

  +++ Filas notificables

  La visualización **[!UICONTROL Filas notificables]** registra el número de filas disponibles para la creación de informes mediante la sustracción de las filas omitidas y eliminadas de las filas ingeridas, lo que sirve como una métrica clave para facturación y el uso de datos. El subpanel ofrece dos resúmenes:

  * **[!UICONTROL Total de filas sobre las que se puede realizar un informe]**: Un resumen del total de filas sobre las que se puede realizar un informe hasta este mes.
  * **[!UICONTROL Mes del informe mensual]**: un resumen del total de filas del informe de este mes y el cambio con respecto al mes anterior.

  Puede pasar el puntero por encima de los puntos de datos en las visualizaciones para mostrar una ventana emergente con más detalles. Puede seleccionar **[!UICONTROL Intervalo de tiempo]** que se aplica tanto a **[!UICONTROL filas ingeridas]** como a **[!UICONTROL filas reportables]**. Utilice ![Calendario](/help/assets/icons/Calendar.svg) para seleccionar el intervalo de tiempo.

  +++

  +++ Desglose de detalles

  Puede usar la tabla **[!UICONTROL Desglose de detalles]** para ver las métricas detalladas por conexión, conjunto de datos, zona protegida y etiquetas. Los conjuntos de datos se comunican utilizando ID en lugar de nombres, ya que los nombres de los conjuntos de datos se pueden modificar durante un período de creación de informes. Los conjuntos de datos o conexiones desconocidos se notifican con sus ID.

  Para los meses anteriores a septiembre de 2024, los datos se recopilaron en el nivel de conjunto de datos y se muestran como [!UICONTROL Otros conjuntos de datos] para una mayor claridad. A partir de septiembre de 2024, los datos se recopilarán en un nivel de conjunto de datos granular y ya no aparecerán [!UICONTROL Otros conjuntos de datos].

  * Para cambiar el desglose, seleccione una combinación para **[!UICONTROL Ver por]** y **[!UICONTROL Desglosar por]**.

    | Opciones de **[!UICONTROL Ver por]** | Opciones de **[!UICONTROL Desglosar por]** |
    |---|---|
    | **[!UICONTROL Conexión]** | **[!UICONTROL -]** y **[!UICONTROL Conjunto de datos]** |
    | **[!UICONTROL Conjunto de datos]** | **[!UICONTROL -]** |
    | **[!UICONTROL Zona protegida]** | **[!UICONTROL Conexión]** |
    | **[!UICONTROL Etiqueta]** | **[!UICONTROL Conexión]** |

  Puede seleccionar el mes para el que desea realizar el desglose. Select por mes a partir de **[!UICONTROL mes de desglose]**.


  +++

### Uso de Content Analytics

La interfaz **[!UICONTROL Uso de Content Analytics]** usa las siguientes métricas:

| Nombre de la métrica | Descripción |
|---|---|
| **Filas de informes principales de Content Analytics** | El número total de filas disponibles de Content Analytics durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024. |
| **Filas mensuales de Content Analytics** | Realiza el seguimiento del número de filas de Content Analytics disponibles para la creación de informes. Las filas notificables son las filas introducidas menos las filas que se omiten y eliminan durante la ingesta. Las filas notificables sirven como métrica clave para la facturación y el uso de datos. |

>[!NOTE]
>
>A partir de julio de 2024, se recopilan los datos de los registros principales, históricos y totales. Póngase en contacto con el administrador de cuentas para obtener los datos históricos anteriores.
>

La interfaz **[!UICONTROL Uso de Content Analytics]** consta de dos paneles:

* El panel **[!UICONTROL Métricas de uso de claves]** que muestra:

  * Dos visualizaciones de resumen que muestran los cambios totales y porcentuales desde el mes anterior para:

    * **[!UICONTROL Filas principales de Analytics de las que se puede realizar informes]**. El número total de filas disponibles de Content Analytics durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024.
    * **[!UICONTROL Filas mensuales de Content Analytics]**. Realiza el seguimiento del número de filas de Content Analytics disponibles para la creación de informes. Las filas notificables son las filas introducidas menos las filas que se omiten y eliminan durante la ingesta. Las filas notificables sirven como métrica clave para la facturación y el uso de datos.

  * Una visualización de barras verticales apiladas que muestra las **[!UICONTROL filas principales de informes de Content Analytics]** durante los últimos 13 meses.

    Cuando se pasa el puntero por encima de cualquier barra apilada de la visualización, una ventana emergente muestra el número de filas de esa parte específica de la barra.

* Panel combinado que muestra dos subpaneles para:

  +++ Filas mensuales de Content Analytics

  El subpanel **[!UICONTROL Filas mensuales de Content Analytics]** mide la cantidad total de registros mensuales de Content Analytics agregados al sistema cada mes, lo que proporciona insight a las tasas de crecimiento e ingesta de datos. El subpanel ofrece un resumen del total de filas introducidas de este mes y el cambio con respecto al mes anterior.

  Puede pasar el puntero por encima de los puntos de datos en la visualización para mostrar una ventana emergente con más detalles. Puede seleccionar un **[!UICONTROL intervalo de tiempo]** o usar ![Calendario](/help/assets/icons/Calendar.svg) para seleccionarlo.

  +++

  +++ Desglose de detalles

  Puede usar la tabla **[!UICONTROL Desglose de detalles]** para ver las métricas detalladas por conexión, conjunto de datos, zona protegida y etiquetas. Los conjuntos de datos se comunican utilizando ID en lugar de nombres, ya que los nombres de los conjuntos de datos se pueden modificar durante un período de creación de informes. Los conjuntos de datos o conexiones desconocidos se notifican con sus ID.

  Para los meses anteriores a septiembre de 2024, los datos se recopilaron en el nivel de conjunto de datos y se muestran como [!UICONTROL Otros conjuntos de datos] para una mayor claridad. A partir de septiembre de 2024, los datos se recopilarán en un nivel de conjunto de datos granular y ya no aparecerán [!UICONTROL Otros conjuntos de datos].

  * Para cambiar el desglose, seleccione una combinación para **[!UICONTROL Ver por]** y **[!UICONTROL Desglosar por]**.

    | Opciones de **[!UICONTROL Ver por]** | Opciones de **[!UICONTROL Desglosar por]** |
    |---|---|
    | **[!UICONTROL Conexión]** | **[!UICONTROL -]** y **[!UICONTROL Conjunto de datos]** |
    | **[!UICONTROL Conjunto de datos]** | **[!UICONTROL -]** |
    | **[!UICONTROL Zona protegida]** | **[!UICONTROL Conexión]** |
    | **[!UICONTROL Etiqueta]** | **[!UICONTROL Conexión]** |

  Puede seleccionar el mes para el que desea realizar el desglose. Select por mes a partir de **[!UICONTROL mes de desglose]**.

  +++


### Uso de Customer Journey Analytics B2B Edition

La interfaz **[!UICONTROL Uso de Customer Journey Analytics B2B edition]** usa las siguientes métricas:

| Nombre de la métrica | Descripción |
|---|---|
| **Perfiles principales de personas de negocios de los que se puede informar** | Número total de filas del perfil de una persona de negocios disponibles durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de eventos de enero de 2023 a enero de 2024. |
| **Perfiles históricos de personas de negocios de los que se puede informar** | Número total de filas del perfil de una persona de negocios a las que se puede realizar un informe disponibles durante un período de más de 13 meses en el mes actual, con un cambio porcentual en comparación con el mes anterior. Por ejemplo, el 1 de febrero de 2024, el número muestra el total de filas disponibles con una marca de tiempo de evento anterior a enero de 2023. |

>[!IMPORTANT]
>
>Los números de perfiles de personas de negocios notificados son la suma de los perfiles de personas de negocios de cada conexión. los perfiles empresariales no se deduplican en todas las conexiones, pero son aditivos.

>[!NOTE]
>
>A partir de julio de 2024, se recopilan los datos de los registros principales, históricos y totales. Póngase en contacto con el administrador de cuentas para obtener los datos históricos anteriores.
>

La interfaz **[!UICONTROL Uso de Customer Journey Analytics B2B edition]** consta de un panel que muestra subpaneles para:

+++ Perfiles principales de personas de negocios notificables.

El subpanel **[!UICONTROL Perfiles de personas de negocios notificables principales]** mide el número total de registros de perfiles de personas de negocios notificables principales mensuales agregados al sistema cada mes, lo que proporciona a insight información sobre el crecimiento de los datos y las tasas de ingesta. El subpanel ofrece un resumen del total de filas introducidas de este mes y el cambio con respecto al mes anterior.

Puede pasar el ratón sobre los puntos de datos de la visualización para mostrar una ventana emergente con más detalles que se apliquen a los **[!UICONTROL perfiles principales de personas de negocios que se pueden incluir en informes]** y a los **[!UICONTROL perfiles históricos de personas de negocios que se pueden incluir en informes]**. Utilice ![Calendario](/help/assets/icons/Calendar.svg) para seleccionar el intervalo de tiempo.

+++

+++ Perfiles históricos de empresarios notificables.

El subpanel **[!UICONTROL Perfiles históricos de personas de negocios notificables]** mide la cantidad total de registros mensuales de perfiles históricos de personas de negocios notificables agregados al sistema cada mes, lo que proporciona insight en el crecimiento de los datos y las tasas de ingesta. El subpanel ofrece un resumen del total de filas introducidas de este mes y el cambio con respecto al mes anterior.

Puede pasar el ratón sobre los puntos de datos de la visualización para mostrar una ventana emergente con más detalles que se apliquen a los **[!UICONTROL perfiles principales de personas de negocios que se pueden incluir en informes]** y a los **[!UICONTROL perfiles históricos de personas de negocios que se pueden incluir en informes]**. Utilice ![Calendario](/help/assets/icons/Calendar.svg) para seleccionar el intervalo de tiempo.

+++

+++ Desglose de detalles

Puede usar la tabla **[!UICONTROL Desglose de detalles]** para ver las métricas detalladas por conexión, conjunto de datos, zona protegida y etiquetas. Los conjuntos de datos se comunican utilizando ID en lugar de nombres, ya que los nombres de los conjuntos de datos se pueden modificar durante un período de creación de informes. Los conjuntos de datos o conexiones desconocidos se notifican con sus ID.

Para los meses anteriores a septiembre de 2024, los datos se recopilaron en el nivel de conjunto de datos y se muestran como [!UICONTROL Otros conjuntos de datos] para una mayor claridad. A partir de septiembre de 2024, los datos se recopilan en un nivel de conjunto de datos granular y [!UICONTROL Otros conjuntos de datos] dejan de aparecer.

* Para cambiar el desglose, seleccione una combinación para **[!UICONTROL Ver por]** y **[!UICONTROL Desglosar por]**.

  | Opciones de **[!UICONTROL Ver por]** | Opciones de **[!UICONTROL Desglosar por]** |
  |---|---|
  | **[!UICONTROL Conexión]** | **[!UICONTROL -]** y **[!UICONTROL Conjunto de datos]** |
  | **[!UICONTROL Zona protegida]** | **[!UICONTROL Conexión]** |
  | **[!UICONTROL Etiqueta]** | **[!UICONTROL Conexión]** |

Puede seleccionar el mes para el que desea realizar el desglose. Select por mes a partir de **[!UICONTROL mes de desglose]**.

+++


#### Informar sobre perfiles de personas de negocios para una conexión

Puede obtener perfiles aproximados de personas de negocios para una sola conexión en Analysis Workspace a través de un informe simple.

1. Utilice una vista de datos que contenga todos los eventos de una sola conexión sin aplicar filtros de evento.
1. Cree una tabla de forma libre.
   1. Utilice la dimensión **[!UICONTROL Mes]**.
   1. Usar la métrica **[!UICONTROL Personas]**.
   1. (Opcional) Aplique una segmentación por ID de conjunto de datos para ver los perfiles de personas de negocios de un conjunto de datos dentro de una conexión.


   ![Proyecto de Workspace para informar sobre perfiles de personas de negocios en una sola conexión](assets/report-bpp-connection.png)

La métrica mensual **[!UICONTROL Personas]** coincide con los perfiles de personas de negocios porque:

* En una conexión basada en cuentas, cuando se incorporan datos, se crea un ID único para cada cuenta + par de personas que se encuentran en el conjunto de datos de evento. Este par cuenta + persona es lo que se utiliza como identificador de persona para la métrica personas. Si un ID de persona está vinculado a dos cuentas diferentes, se trata como dos personas.
* Analysis Workspace solo informa sobre los recuentos de eventos y la facturación de Adobe solo observa los conjuntos de datos de eventos.

### Uso de medios de streaming

La interfaz **[!UICONTROL Uso de medios de streaming]** usa las siguientes métricas:

| Nombre de la métrica | Descripción |
|---|---|
| **Inicios de medios mensuales** | El número total de inicios de medios mensuales durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de inicios de medios disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024. |

>[!NOTE]
>
>A partir de julio de 2024, se recopilan los datos de los registros principales, históricos y totales. Póngase en contacto con el administrador de cuentas para obtener los datos históricos anteriores.
>


La interfaz **[!UICONTROL Uso de medios de transmisión]** consta de dos paneles:

* El panel **[!UICONTROL Métricas de uso de claves]** que muestra:

  * Una visualización de resumen que muestra los cambios totales y porcentuales del mes anterior para **[!UICONTROL inicios mensuales de contenido]**.

    El número total de inicios de medios mensuales durante los últimos 13 meses para el mes actual, con un cambio porcentual en comparación con el mes anterior.  Por ejemplo, el 1 de febrero de 2024, el número muestra el total de inicios de medios disponibles con una marca de tiempo de evento de enero de 2023 a enero de 2024.

  * Una visualización de barras verticales apiladas que muestra los **[!UICONTROL inicios de medios mensuales]** durante los últimos 13 meses.

    Cuando se pasa el puntero por encima de cualquier barra apilada de la visualización, una ventana emergente muestra el número de filas de esa parte específica de la barra.

* Panel combinado que muestra dos subpaneles para:

  +++ Inicios de medios mensuales

  El subpanel **[!UICONTROL Inicios de contenidos mensuales]** mide la cantidad total de registros de inicios de contenidos mensuales agregados al sistema cada mes, lo que proporciona a insight tasas de ingesta y crecimiento de datos. El subpanel ofrece un resumen del total de filas introducidas de este mes y el cambio con respecto al mes anterior.

  Puede pasar el puntero por encima de los puntos de datos en la visualización para mostrar una ventana emergente con más detalles. Puede seleccionar un **[!UICONTROL intervalo de tiempo]** o usar ![Calendario](/help/assets/icons/Calendar.svg) para seleccionarlo.

  +++

  +++ Desglose de detalles

  Puede usar la tabla **[!UICONTROL Desglose de detalles]** para ver las métricas detalladas por conexión, conjunto de datos, zona protegida y etiquetas. Los conjuntos de datos se comunican utilizando ID en lugar de nombres, ya que los nombres de los conjuntos de datos se pueden modificar durante un período de creación de informes. Los conjuntos de datos o conexiones desconocidos se notifican con sus ID.

  Para los meses anteriores a septiembre de 2024, los datos se recopilaron en el nivel de conjunto de datos y se muestran como [!UICONTROL Otros conjuntos de datos] para una mayor claridad. A partir de septiembre de 2024, los datos se recopilan en un nivel de conjunto de datos granular y [!UICONTROL Otros conjuntos de datos] dejan de aparecer.

  * Para cambiar el desglose, seleccione una combinación para **[!UICONTROL Ver por]** y **[!UICONTROL Desglosar por]**.

    | Opciones de **[!UICONTROL Ver por]** | Opciones de **[!UICONTROL Desglosar por]** |
    |---|---|
    | **[!UICONTROL Conexión]** | **[!UICONTROL -]** y **[!UICONTROL Conjunto de datos]** |
    | **[!UICONTROL Conjunto de datos]** | **[!UICONTROL -]** |
    | **[!UICONTROL Zona protegida]** | **[!UICONTROL Conexión]** |
    | **[!UICONTROL Etiqueta]** | **[!UICONTROL Conexión]** |

  Puede seleccionar el mes para el que desea realizar el desglose. Select por mes a partir de **[!UICONTROL mes de desglose]**.

  +++


>[!MORELIKETHIS]
>
>Tutorial [Ver, solucionar problemas y modificar la configuración de conexiónt](https://experienceleague.adobe.com/es/docs/customer-journey-analytics-learn/tutorials/connections/connections-details-experience-in-cja).
>[Administrar el uso de Customer Journey Analytics](/help/technotes/estimate-usage.md)
>
