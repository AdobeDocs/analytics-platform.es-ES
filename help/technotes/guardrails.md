---
title: Protecciones de Customer Journey Analytics
description: Obtenga información acerca de las protecciones para Customer Journey Analytics
solution: Customer Journey Analytics
feature: Administration
role: Admin
exl-id: f093ac54-7d31-449b-a441-a65856a1d535
TQID: 'https://experienceleague.adobe.com/vNCqAk1-4e34AJrXqzHJgrTDtly-FZTqOGRISjkX5Q8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ce4c06290385493708dee973ee69de87209ddd8e
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 9%
---
# protecciones de Customer Journey Analytics

Este documento proporciona límites para varios componentes de Customer Journey Analytics. Para obtener protecciones, parámetros de ámbito y derechos, consulte la [Descripción del producto para Customer Journey Analytics](https://helpx.adobe.com/es/legal/product-descriptions/customer-journey-analytics.html?lang=es), la [Descripción del producto para el complemento de Adobe Analytics: Customer Journey Analytics](https://helpx.adobe.com/es/legal/product-descriptions/adobe-analytics-addon-customer-journey-analytics.html?lang=es) o la [Descripción del producto para Customer Journey Analytics B2B edition](https://helpx.adobe.com/es/legal/product-descriptions/customer-journey-analytics-b2b.html).

## Tipos de límite

Existen dos tipos de límites predeterminados en este documento:

| tipo de protección | Descripción |
|----------|---------|
| **Protecciones de rendimiento (límite flexible)** | Las protecciones de rendimiento son límites de uso relacionados con el ámbito de los casos de uso. Al superar las barreras de rendimiento, puede experimentar una degradación y latencia del rendimiento. Adobe no es responsable de esta degradación del rendimiento. Los clientes que exceden de manera consistente una protección de rendimiento pueden optar por licenciar capacidad adicional para evitar la degradación del rendimiento. |
| **Protecciones impuestas por el sistema (límite estricto)** | La interfaz de usuario o la API de Customer Journey Analytics aplican las protecciones impuestas por el sistema. Estos son límites que no se pueden superar, ya que la interfaz de usuario y la API le impiden hacerlo o devuelven un error. |

{style="table-layout:auto"}

Algunas de las funciones y su valor asociado para el límite dependen del paquete de Customer Journey Analytics al que esté autorizado.

>[!NOTE]
>
>Los valores descritos en este documento están sujetos a cambios en función de las continuas mejoras realizadas en el producto. Vuelva regularmente para ver las actualizaciones. Si está interesado en conocer los límites personalizados, póngase en contacto con su representante del servicio de atención al cliente.

## Consultas SQL ad hoc

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Tiempo de espera para intentarlo de nuevo | 90 | Protección impuesta por el sistema | Número máximo de segundos antes de que el motor de informes responda que la solicitud tarda demasiado en devolver los resultados (posiblemente debido a otras solicitudes simultáneas); es posible solicitar de nuevo. |
| Tiempo de espera para no volver a intentarlo | 600 | Protección impuesta por el sistema | Número máximo de segundos antes de que se agote el tiempo de espera de las consultas Ad Hoc SQL. De lo contrario, se indica que el número máximo de segundos antes de que los motores de informes notifiquen que la solicitud ha tardado demasiado en devolver los resultados y no se debe volver a intentar. Es muy probable que la solicitud nunca devuelva resultados debido a problemas en el proceso en segundo plano. |
| Métricas | 150 | Protección impuesta por el sistema | Número máximo de métricas en una solicitud. |
| Filas de salida de consulta interactiva | 50 000 | Protección impuesta por el sistema | Número predeterminado de filas devueltas a menos que se especifique lo contrario. |

{style="table-layout:auto"}

## Proyectos Analysis Workspace

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Filas visibles por tabla | 400 | Protección impuesta por el sistema | Número máximo de filas visibles en cualquier tabla de forma libre de un proyecto de Analysis Workspace. |
| Filas exportables por tabla | 50 000 | Protección impuesta por el sistema | Número máximo de filas que se pueden exportar por dimensión única. |
| Paneles por proyecto | 15 | Protección impuesta por el sistema | Número máximo de [paneles](../analysis-workspace/home.md#panels) por proyecto. |
| Visualizaciones por panel | 25 | Protección impuesta por el sistema | Número máximo de [visualizaciones](../analysis-workspace/home.md#visualizations) por panel. |
| Campos derivados por tabla de forma libre | 5 | Protección impuesta por el sistema | Número máximo de campos derivados diferentes en una sola tabla de forma libre. |
| Comentarios por proyecto | 1.000 | Protección impuesta por el sistema | Número máximo de comentarios por proyecto. |
| Respuestas por comentario | 100 | Protección impuesta por el sistema | Número máximo de respuestas por comentario. |
| Imágenes por comentario | 5 | Protección impuesta por el sistema | Número máximo de imágenes por comentario. |
| Tamaño de imagen | 2 | Protección impuesta por el sistema | Tamaño máximo de carga por imagen en MB. |

{style="table-layout:auto"}


<!-- at flatview GA, add: - Dimension columns per freeform table - 5 - System-enforced guardrail - Maximum number of dimensions per freeform table. -->

<!--

## Attribution AI

| Name |  Value | Description | PD? |
|---|--:|---|:---:|
| Attribution AI models | 35 | Maximum number of Attribution AI Model per year to analyze the impact of up to an average of 60 independent touchpoints on a specified conversion event.  | ![check](/help/assets/icons/Checkmark.svg)  |
| Region based iterations | 10 | Maximum number of region-based iterations of each Attribution AI model. | ![check](/help/assets/icons/Checkmark.svg)  |
| Export Insights batches | 12 | Maximum number of export batches times the number of authorized Attribution AI Insights per year. | ![check](/help/assets/icons/Checkmark.svg) |

-->

## Públicos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Segmentos de audiencia | 20 | Protección impuesta por el sistema | Número máximo de [segmentos](../components/segments/seg-overview.md) por audiencia. |
| Número de identidades de la audiencia | 20 millones | Protección impuesta por el sistema | Número máximo de identidades por audiencia. |
| Frecuencia de actualización de audiencia | 4 | Protección impuesta por el sistema | Frecuencia máxima en horas que se puede actualizar una [audiencia](../components/audiences/audiences-overview.md). |
| Ventana retrospectiva de actualización de audiencia | 90 | Protección impuesta por el sistema | Número máximo de días para actualizar la ventana retrospectiva. |
| Actualizando fecha de caducidad de audiencia | 13 | Protección impuesta por el sistema | La audiencia deja de actualizarse durante un número máximo de meses a partir de la fecha de creación. Los clientes pueden prolongar esta duración otros 13 meses. |
| Número de audiencias actualizadas | 75 - 150 | Protección impuesta por el sistema | Número máximo de [audiencias que están configuradas para actualizarse](/help/components/audiences/publish.md#audience-builder) en una frecuencia programada (las actualizaciones únicas no se contabilizan en este límite). El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |

{style="table-layout:auto"}

Consulte también [Protecciones de Real-time Customer Data Platform](https://experienceleague.adobe.com/es/docs/experience-platform/rtcdp/guardrails/overview) de Experience Platform.


## Caducidad automatizada del conjunto de datos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|:---:|
| Órdenes de trabajo | 20 | Protección impuesta por el sistema | Número máximo de órdenes de trabajo de caducidad automatizada de conjuntos de datos por mes. |

{style="table-layout:auto"}



## Conexiones, vistas de datos, proyectos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Proyectos | 50 000 | Protección impuesta por el sistema | Número máximo de proyectos para una organización. |
| Vistas de datos por organización | 5.000 | Protección impuesta por el sistema | Número máximo de [vistas de datos](../data-views/data-views.md) para una organización. |
| Vistas de datos por conexión | 500-1000 | Protección impuesta por el sistema | Número máximo de vistas de datos para una conexión. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Conjuntos de datos | 100 | Protección impuesta por el sistema | Número máximo de [conjuntos de datos](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/overview.html?lang=es) por conexión. |
| Conexiones | 1000 | Protección impuesta por el sistema | Número máximo de [conexiones](../connections/overview.md) para una organización. |
| Título de conexión | 500 | Protección impuesta por el sistema | Número máximo de caracteres para un título de conexión. |
| Métricas | 5.000 | Protección impuesta por el sistema | Número máximo de métricas en una vista de datos. |
| Dimensiones | 5.000 | Protección impuesta por el sistema | Número máximo de dimensiones en una vista de datos. |
| Título de anotación | 100 | Protección impuesta por el sistema | Número máximo de caracteres para un título de anotación. |
| Descripción de anotación | 250 | Protección impuesta por el sistema | Número máximo de caracteres para una descripción de anotación. |
| Campos de esquema | 10 | Protección impuesta por el sistema | Número máximo de campos de esquema (sin incluir los campos estándar) al definir reglas para un [campo derivado](../data-views/derived-fields/derived-fields.md). |
| Campos de búsqueda/perfil | 3 | Protección impuesta por el sistema | Número máximo de campos de esquema de búsqueda o perfil dentro del número máximo de campos de esquema (sin incluir los campos estándar) al definir reglas para un campo derivado. |
| Campos derivados | 100 - 500 | Protección impuesta por el sistema | Número máximo de campos derivados por conexión. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |

{style="table-layout:auto"}


## Límites de transferencia de datos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Campos | 10.000 | Protección impuesta por el sistema | Número máximo de propiedades o campos por fila en un conjunto de datos. |
| Cadenas únicas | 10 millones - 1 mil millones | Protección impuesta por el sistema | Número máximo de claves únicas por conjunto de datos de búsqueda. Depende del paquete de Customer Journey Analytics (consulte la Descripción del producto).<ul><li>Fundación: 10 millones.</li><li>Select: 100 millones</li><li>Prime: 250 millones.</li><li>Ultimate: 1.000 millones</li><ul> |
| Filas por persona | 1 millón | Protección impuesta por el sistema | Número máximo de filas por ID de persona único en un mes determinado dentro de una conexión. |
| Filas por día | 2.500 millones | Protección de rendimiento | Número promedio máximo de filas por día en una conexión. |
| Filas por conexión y año | Varía según el centro de datos asignado (consulte la descripción para obtener más información) | Protección de rendimiento | Límite de filas por año en una conexión. Los límites enumerados a continuación pueden aumentar con el tiempo para permitir más filas por conexión. <p>El límite de filas varía según el centro de datos asignado, de la siguiente manera:</p><ul><li>**EE. UU. Azure (predeterminado para clientes de EE. UU.)**: aproximadamente 500 000 millones (aproximadamente 42 000 millones al mes)</li><li>**EE. UU. AWS (disponible a petición para clientes de EE. UU.)**: aproximadamente 250 000 millones (unos 21 000 millones al mes)</li><li>**Amsterdam**: aproximadamente 250 mil millones (alrededor de 21 mil millones por mes)</li><li>**Canadá**: aproximadamente 250 mil millones (alrededor de 21 mil millones por mes)</li><li>**Todos los demás centros de datos**: 25 mil millones (aproximadamente 2 mil millones por mes)</li></ul><p>Si espera superar estos límites y desea evitar problemas de degradación del rendimiento, póngase en contacto con el equipo de su cuenta de Adobe para discutir configuraciones alternativas.</p><p>Las organizaciones pueden elegir su centro de datos cuando implementen inicialmente AEP+Aplicaciones. Esta decisión se basa generalmente en los requisitos de residencia de datos de cada cliente. Todos los casos de uso de AEP + Aplicaciones (no solo los volúmenes de fila en Customer Journey Analytics) deben tenerse en cuenta al elegir un centro de datos.</p><p>Para obtener información sobre cómo ver a qué centro de datos está asignado, consulte [ubicaciones de alojamiento de Customer Journey Analytics](/help/technotes/data-centers.md).</p> |
| Tamaño de fila | 2 | Protección de rendimiento / Protección reforzada por el sistema | Tamaño promedio en kilobytes por fila de datos introducidos en Customer Journey Analytics (límite flexible). Un límite estático para el tamaño de fila viene determinado por las protecciones para la ingesta de datos en Experience Platform. |

{style="table-layout:auto"}

Consulte también [Protecciones de Experience Platform para la ingesta de datos](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=es).


## Exportación de datos de destinos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Exportación de datos | Almacenamiento total autorizado de Data Lake | Protección de rendimiento | El cliente puede utilizar la exportación del conjunto de datos de destino para exportar los datos del cliente en el lago de datos hasta el almacenamiento total autorizado del lago de datos. |
| Conjuntos de datos disponibles | Perfil y evento | Protección impuesta por el sistema | Conjuntos de datos de evento, perfil o búsqueda creados en la interfaz de usuario de Experience Platform después de ingerir o recopilar datos a través de fuentes, SDK web, SDK móvil, Conector de datos de Analytics y Audience Manager. |

{style="table-layout:auto"}

Consulte también [Protecciones de exportación de conjuntos de datos](https://experienceleague.adobe.com/es/docs/experience-platform/destinations/guardrails#dataset-exports) de Experience Platform


## Zona de aterrizaje de datos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Zona de aterrizaje de datos por zona protegida | 1 | Protección impuesta por el sistema | Número máximo de zonas de aterrizaje de datos por zona protegida. |
| Almacenamiento de datos | 7 | Protección impuesta por el sistema | La cantidad máxima de días que los datos se almacenan en la zona de aterrizaje de datos antes de eliminarse. |

{style="table-layout:auto"}


## Vinculación basada en el campo

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Conjuntos de datos vinculados | 5 - 50 | Protección impuesta por el sistema | Número máximo de conjuntos de datos enlazados por cliente. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Longitud de relleno | 6 - 25 | Protección impuesta por el sistema | Número máximo de meses de datos de relleno. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Ventana de reproducción/Frecuencia de reproducción | 1/1 - 30/7 | Protección impuesta por el sistema | Ventana retrospectiva máxima en días/frecuencia de reproducción. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |

{style="table-layout:auto"}


## Vinculación basada en gráficos

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Conjuntos de datos vinculados | 15 - 50 | Protección impuesta por el sistema | Número máximo de conjuntos de datos enlazados por cliente. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Longitud de relleno | 6 - 25 | Protección impuesta por el sistema | Número máximo de meses de datos de relleno. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Ventana de reproducción/Frecuencia de reproducción | 1/1 - 30/7 | Protección impuesta por el sistema | Ventana retrospectiva máxima en días/frecuencia de reproducción. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |


## Vinculación de persona a cuenta B2B

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Ventana de reproducción a corto plazo / Frecuencia de reproducción | 7/7 | Protección impuesta por el sistema | Ventana retrospectiva en días / frecuencia de reproducción en días. Cada semana, [vinculación de persona a cuenta de B2B](../stitching/b2b/b2b-person-to-account-stitching.md#data-update-schedule) actualiza los datos de los últimos 7 días. |
| Ventana de reproducción a largo plazo / Frecuencia de reproducción | De 3 a 6 meses al mes | Protección impuesta por el sistema | Cada mes, la vinculación de personas B2B a cuentas actualiza los datos de los últimos 3 meses (Prime) o 6 meses (Ultimate). |

{style="table-layout:auto"}


## Segmentos y métricas calculadas

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Contenedores por segmento | 50 | Protección impuesta por el sistema | Número máximo de contenedores por segmento. |
| Métricas por métrica calculada | 25 | Protección impuesta por el sistema | Número máximo de métricas por métrica calculada. |
| Métricas y dimensiones por segmento | 25 | Protección impuesta por el sistema | Número máximo de métricas y dimensiones únicas por segmento. |
| Contenedores anidados por segmento | 10 | Protección impuesta por el sistema | Número máximo de contenedores anidados por segmento. |
| Reglas por segmento | 100 | Protección impuesta por el sistema | Número máximo de reglas por segmento. |
| Comparaciones de cadenas por Dimension y por segmento | 100 | Protección impuesta por el sistema | Número máximo de comparaciones de cadenas por dimensión por segmento. |
| Métricas calculadas | 50 000 | Protección impuesta por el sistema | Número máximo de métricas calculadas para una organización. |
| Segmentos | 50 000 | Protección impuesta por el sistema | Número máximo de segmentos que puede definir para una organización. |
| Llamadas de API | 120 | Protección impuesta por el sistema | Solicitudes de API por minuto (12 solicitudes cada 6 segundos). |

{style="table-layout:auto"}


## aplicación móvil

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Mosaicos | 16 | Protección impuesta por el sistema | Número máximo de mosaicos por cuadro de resultados. |
| Segmentos | 10 | Protección impuesta por el sistema | Número máximo de segmentos por cuadro de resultados. |
| Dimensiones | 10 | Protección impuesta por el sistema | Número máximo de dimensiones por cuadro de resultados. |

{style="table-layout:auto"}

## Report Builder

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Tamaño del archivo del libro | 5 | Protección impuesta por el sistema | Tamaño máximo de archivo en MB de un libro programado. |
| Bloques de datos | 1000 | Protección impuesta por el sistema | Número máximo de [bloques de datos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=es) por libro. |
| Métricas | 20 | Protección impuesta por el sistema | Número máximo de métricas por bloque de datos. |
| Intervalo de intervalo de fecha | 13 | Protección impuesta por el sistema | Número máximo de meses que puede abarcar un intervalo de fecha por bloque de datos. |
| Filas | 50 000 | Protección impuesta por el sistema | Número máximo de filas por bloque de datos. |

{style="table-layout:auto"}


## Exportación de tabla completa

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Filas por informe | 3 millones - 300 millones | Protección impuesta por el sistema | Número máximo de filas de informes por informe. El valor varía en función del paquete de Customer Journey Analytics (consulte la Descripción del producto). |
| Dimensiones por tabla | 10 | Protección impuesta por el sistema | Número máximo de dimensiones por tabla. |
| Métricas por tabla | 10 | Protección impuesta por el sistema | Número máximo de métricas por tabla. |
| Frecuencia de programación | 1 | Protección impuesta por el sistema | Las exportaciones se pueden programar una vez (1) al día o en un horario más largo (por ejemplo: una vez cada 2 días o semanalmente). |

{style="table-layout:auto"}


## Métricas y dimensiones compartidas

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Biblioteca compartida | 1 | Protección impuesta por el sistema | Número máximo de bibliotecas compartidas para una conexión. |
| Métricas compartidas | 10.000 | Protección impuesta por el sistema | Número máximo de métricas compartidas por biblioteca compartida. |
| Dimensiones compartidas | 10.000 | Protección impuesta por el sistema | Número máximo de dimensiones compartidas por biblioteca compartida. |

{style="table-layout:auto"}


## Data Insights Agent

<!-- FOLLOW-UP: Data Insights Agent has been replaced by Coworker, but the data view setting is still in the UI. Confirm with the SME whether this guardrail still applies. -->

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Vistas de datos | 50 | Protección impuesta por el sistema | Número máximo de vistas de datos que se pueden habilitar para Data Insights Agent. Cuando hay más vistas de datos habilitadas, solo están disponibles en Data Insights Agent las vistas de datos más utilizadas. Esta protección no afecta a las [protecciones que definen la cantidad máxima de vistas de datos que puede definir para una conexión o dentro de su organización](#connections-data-views-projects). |


## Customer Journey Analytics B2B Edition

| Nombre | Valor | Tipo de límite | Descripción |
|---|--:|---|---|
| Filas portátiles del Perfil de persona de negocios (BPP) | 1 millón | Protección de rendimiento | Promedio de filas notificables por 1000 perfiles notificables de personas de negocios. |
| Filas reportables por cuenta | 1 millón - 3 millones | Protección de rendimiento | Número máximo de filas sobre las que se puede realizar un informe por cuenta en un mes determinado (límite flexible). |


## Latencias

>[!NOTE]
>
>Los tiempos de procesamiento a continuación son protecciones, no acuerdos contractuales de nivel de servicio (SLA). La latencia varía según la configuración del cliente, los volúmenes de datos y las aplicaciones de los consumidores. Los tiempos de procesamiento reales suelen ser más rápidos. Consulte su contrato de Customer Journey Analytics para conocer las condiciones contractuales y los SLA específicos. Consulte [Protecciones para la ingesta de datos](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=es) de Experience Platform para obtener más información.

| Flujo de datos | Latencia esperada |
|---|---|
| Conector de Adobe Analytics a Adobe Analytics Source (A4T activado) | &lt; 30 minutos |
| Conector de Adobe Analytics Source al perfil del cliente en tiempo real (A4T no habilitado) | &lt; 2 minutos |
| Conector de Adobe Analytics Source al perfil del cliente en tiempo real (A4T activado) | &lt; 30 minutos |
| Ingesta de datos en el lago de datos desde Edge Network o ingesta de transmisión | &lt; 60 minutos |
| Ingesta de datos en el lago de datos desde el conector de Adobe Analytics Source | &lt; 2,25 horas |
| Ingesta de datos en Customer Journey Analytics desde Data Lake | &lt; 90 minutos |
| Vinculación (característica opcional; consulte [Información general sobre la vinculación](../stitching/overview.md) para obtener más información) | &lt; 4 horas |
| Relleno de menos de 10 000 millones de eventos en el conector Source de Adobe Analytics (máximo de 13 meses de datos históricos) | &lt; 4 semanas |
| Publicación de audiencias en el Perfil del cliente en tiempo real, lo que incluye la creación automática del segmento de flujo continuo y permite que el segmento esté listo para recibir los datos. | ≈ 60 minutos |
| Frecuencia de actualización para audiencias | Actualice cada 4 horas, diariamente, semanalmente o mensualmente. |

| Latencias de informes en tiempo real | Latencia esperada |
|---|---|
| SDK/API de Edge Network en Edge Network | &lt; 7 minutos |
| Conectores de streaming | &lt; 17 minutos |
| Conector de origen de Adobe Analytics | &lt; 17 minutos |
| Otros conectores de origen (incluidos los datos por lotes) | &lt; 25 horas |

{style="table-layout:auto"}
