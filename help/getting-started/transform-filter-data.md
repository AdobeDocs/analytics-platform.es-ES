---
title: Transformar y filtrar datos para Customer Journey Analytics
description: Compare las opciones para transformar y filtrar datos en Experience Platform y Customer Journey Analytics, y descubra qué cambios se aplican a los datos históricos.
feature: Basics
role: Admin
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '1185'
ht-degree: 8%
---
# Transformación y filtrado de datos

Puede transformar y filtrar los datos en varios puntos entre el momento en que se recopilan en Adobe Experience Platform y el momento en que ve los informes en Customer Journey Analytics.

**Transformar** opciones cambia o agrega valores. **Filtrar** opciones para enrutar, quitar u ocultar filas.

Cuando realice un cambio, determinará lo siguiente:

* **Datos afectados**: Si el cambio se aplica a datos que ya ha recopilado (datos históricos) o solo a datos nuevos (datos de ahora en adelante)
* **Aplicaciones afectadas**: Si el cambio está disponible para otras aplicaciones de Experience Platform o solo para Customer Journey Analytics

## Comprender las opciones de transformación y filtrado {#compare}

En el diagrama siguiente se muestran las opciones para transformar y filtrar datos en Experience Platform y Customer Journey Analytics, y dónde se aplica cada opción. Cada número corresponde a una fila de la tabla que sigue al diagrama.

![Diagrama de 12 opciones numeradas para transformar o filtrar datos, colocadas donde cada una se aplica en Experience Platform y Customer Journey Analytics.](assets/data-transform-filter-options.png){zoomable="yes"}

En la tabla siguiente se muestra cada opción en orden de flujo de datos, desde la recopilación hasta la creación de informes.

| # | Opción | Qué hace | Donde | Tipo | Se aplica a |
| --- | --- | --- | --- | --- | --- |
| 1 | [Detección de bots de secuencia de datos](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/bot-detection) | Agrega una puntuación de bots a cada evento que recopila a través de Edge Network. | Edge Network | Transformación | Solo datos de avance |
| 2 | [Configuraciones de secuencia de datos dinámica](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/configure-dynamic-datastream) | Elimina eventos o los enruta a otros conjuntos de datos o servicios, según las reglas. | Edge Network | Filtro | Solo datos de avance |
| 3 | [Preparación de los datos](https://experienceleague.adobe.com/es/docs/experience-platform/data-prep/home) | Asigna y transforma los valores de campo antes de que se escriban en un conjunto de datos. | Conectores de origen o Edge Network | Transformación | Solo datos de avance |
| 4 | [Distiller de datos](https://experienceleague.adobe.com/es/docs/experience-platform/query/data-distiller/overview) | Utiliza SQL para escribir datos transformados en nuevos conjuntos de datos. Requiere el complemento Data Distiller. | Lago de datos | Transformación | Datos históricos y futuros, escritos en un nuevo conjunto de datos |
| 5 | [Filtro en conexiones](/help/connections/create-connection.md#enable-row-filtering) (Beta) | Excluye las filas de evento que no cumplen las condiciones antes de ingerirlas. | Conexión | Filtro | Solo datos de avance, a menos que Adobe ejecute un relleno |
| 6 | [Filtrado de consentimiento](/help/connections/consent-reporting-filtering/consent-overview.md#consent-filtering) | Excluye a las personas que no coinciden con las políticas de consentimiento aplicables antes de que se introduzcan sus datos. Requiere Adobe Healthcare Shield o Privacy &amp; Security Shield. | Conexión | Filtro | Solo datos de avance |
| 7 | [Datos de búsqueda](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md) | Agrega campos a eventos haciendo coincidir un campo clave con un conjunto de datos de búsqueda. | Conexión | Transformación | Datos históricos y futuros |
| 8 | [Campos derivados](/help/data-views/derived-fields/derived-fields.md) | Reescribe, combina o clasifica valores de campo con reglas. | Vista de datos | Transformación | Datos históricos y futuros |
| 9 | [Configuración de componentes](/help/data-views/component-settings/overview.md) | Da formato a los valores o los agrupa, y establece la persistencia y la atribución. | Vista de datos | Transformación | Datos históricos y futuros |
| 10 | [Incluir/excluir valores](/help/data-views/component-settings/include-exclude-values.md) | Limita una dimensión o métrica a los valores que coinciden con sus criterios. | Vista de datos | Filtro | Datos históricos y futuros |
| 11 | [Segmentos de vista de datos](/help/data-views/create-dataview.md#segment-settings) | Incluye o excluye datos en todos los informes que utilizan la vista de datos. | Vista de datos | Filtro | Datos históricos y futuros |
| 12 | [Segmentos](/help/components/segments/seg-overview.md) | Filtra un panel, una visualización o una solicitud de API. | WORKSPACE y API | Filtro | Datos históricos y futuros |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm "Applies to" for Data Distiller, Lookup data, and Component settings. -->

## Decida cuándo utilizar cada opción de transformación y filtrado {#choose}

Tenga en cuenta las siguientes ventajas y limitaciones al decidir qué opciones utilizar para la transformación y el filtrado de datos.

>[!TIP]
>
>Las opciones en el nivel de vista de datos son las más flexibles para transformar y filtrar datos, ya que cualquier configuración que seleccione o cambie en una vista de datos es retroactiva y no destructiva. En otras palabras, los cambios en la vista de datos no cambian permanentemente los datos subyacentes.
>
>Sin embargo, cada opción tiene sus propias ventajas y limitaciones.

| Donde | Usar cuando | Ventajas | Limitaciones |
| --- | --- | --- | --- |
| Vista de datos<ul><li>Campos derivados</li><li>Configuración de componentes</li><li>Incluir/excluir valores</li><li>Segmentos de vista de datos</li></ul> | Desea que el cambio se aplique a todos los informes que utilicen la vista de datos, incluidos los datos históricos. | <ul><li>Se aplica a los datos históricos y futuros sin cambiar los conjuntos de datos existentes.</li><li>Puede cambiar o quitar opciones en cualquier momento sin volver a procesar los datos.</li></ul> | <ul><li>Solo los informes que utilizan la vista de datos ven el cambio.</li><li>Los campos derivados complejos pueden ralentizar los informes. Si es así, mueva la lógica a la preparación de datos o a un conjunto de datos de búsqueda. Para obtener instrucciones, consulte [Directrices de campos derivados](/help/use-cases/data-views/derived-fields/guidelines.md).</li></ul> |
| Conexión (filtrado)<ul><li>Filtrar en Conexiones</li><li>Filtrado de consentimiento</li></ul> | Desea mantener los datos fuera de Customer Journey Analytics. | <ul><li>Reduce la cantidad de datos introducidos en Customer Journey Analytics.</li><li>Ayuda a cumplir los requisitos de consentimiento.</li></ul> | <ul><li>Solo se aplica a los datos de avance (un nuevo filtro de fila se aplica a los datos históricos solo si Adobe ejecuta un relleno).</li><li>No se pueden recuperar los datos excluidos eliminando el filtro.</li></ul> |
| Conexión (datos de búsqueda)<ul><li>Datos de búsqueda</li></ul> | Desea agregar atributos de un conjunto de datos independiente, como detalles de productos o campañas, a los eventos. | <ul><li>Se aplica a los datos históricos y de avance sin cambiar los conjuntos de datos de evento.</li><li>Puede reemplazar campos derivados complejos que ralentizan los informes.</li></ul> | <ul><li>Requiere un campo de clave que coincida con un campo del conjunto de datos de evento.</li><li>Los valores de búsqueda no dependen del tiempo. Un cambio en un registro de búsqueda se aplica a todos los datos históricos.</li></ul> |
| Conectores de origen o Edge Network<ul><li>Detección de bots de flujo de datos</li><li>Configuraciones de flujo de datos dinámico</li><li>Preparación de datos</li></ul> | Desea que otras aplicaciones de Experience Platform vean el cambio. | Cambia los datos antes de que se escriban en un conjunto de datos, por lo que todas las aplicaciones que lo utilicen lo verán. | <ul><li>Solo se aplica a los datos de avance.</li><li>La detección de bots de flujo de datos y las configuraciones de flujo de datos dinámico solo se aplican a los datos recopilados mediante Edge Network.</li></ul> |
| Lago de datos<ul><li>Data Distiller</li></ul> | Desea transformar los datos históricos antes de que lleguen a Customer Journey Analytics. | Se aplica a los datos históricos y futuros sin cambiar los conjuntos de datos existentes. | <ul><li>Escribe los resultados en un nuevo conjunto de datos, que debe agregar a su conexión.</li><li>Si la conexión también incluye el conjunto de datos original, elimínelo para que los eventos no se cuenten dos veces.</li><li>Requiere el complemento Data Distiller.</li></ul> |
| WORKSPACE y API<ul><li>Segmentos</li></ul> | Desea que el cambio se aplique únicamente a un panel, una visualización o una solicitud de API específicos. | <ul><li>Se aplica a los datos históricos y futuros sin cambiar los conjuntos de datos o la vista de datos existentes.</li><li>Afecta únicamente a los informes en los que se aplica.</li></ul> | <ul><li>Debe aplicar el segmento a cada panel, visualización o solicitud donde lo desee.</li><li>Otros informes que usan la vista de datos no verán el cambio.</li></ul> |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm that keeping both the original dataset and the Data Distiller output dataset in a connection counts events twice. Confirm that lookup values aren't time-based, so a change to a lookup record applies to all historical data. -->

## Ejemplo: excluir tráfico de bots {#bot-example}

Las siguientes opciones muestran cómo funciona el mismo objetivo en diferentes puntos del flujo:

| Opción | How | Resultado |
| --- | --- | --- |
| Configuraciones de flujo de datos dinámico | Cree una regla que descarte eventos con una puntuación de bots alta de [detección de bots de secuencia de datos](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/bot-detection). | Los eventos de bots nunca llegan al conjunto de datos. Ninguna aplicación de Experience Platform puede utilizarlos. |
| Segmentos de vista de datos | Cree un segmento que excluya eventos con una puntuación de bots alta y luego [agréguelo a la vista de datos](/help/data-views/create-dataview.md#segment-settings). | Los eventos de bots permanecen en el conjunto de datos, pero se excluyen de todos los informes que utilizan la vista de datos, incluidos los datos históricos. |
| Campos derivados | Utilice la plantilla de función [Detección simple de bots](/help/data-views/derived-fields/derived-fields.md#botdetection) para marcar el tráfico de bots. | Los eventos de bots permanecen en los informes y se pueden segmentar o desglosar por el indicador. |

{style="table-layout:auto"}

Para saber en qué se diferencia el procesamiento de datos de Customer Journey Analytics de Adobe Analytics, consulte [Comparar el procesamiento de datos](/help/getting-started/aa-vs-cja/data-processing-comparisons.md).
