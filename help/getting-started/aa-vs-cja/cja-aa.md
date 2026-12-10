---
title: Compatibilidad con las funciones de Customer Journey Analytics
description: Obtenga más información sobre las funciones de Customer Journey Analytics en comparación con las funciones de Adobe Analytics establecidas.
exl-id: be19aa27-58aa-438d-806c-e27c9a289797
solution: Customer Journey Analytics
feature: Basics
role: User
TQID: 'https://experienceleague.adobe.com/3TqNaNKkAo2Ug92F5244fVbnv-Po6x5l2sAf3ZHZuCw'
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
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
subfeature_v2:
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: aff2ef09-fc60-4018-9197-e2befd623064
    internal-label: Anomaly detection
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d13dba12-733d-4914-8d92-d643658bbe5d
    internal-label: Forecasting
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: d47d27f9-fcd6-414d-a127-a8a739dac811
    internal-label: Experimentation panel
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e0be3531-517c-451a-b2ff-6fcafd56ca0d
    internal-label: Media concurrent viewers panel
  - id: e2ff1689-912e-40ed-a029-ed8d02d9f34a
    internal-label: Media playback time spent panel
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: e4a0bad2-b448-47f1-9fa6-222ebdb3b5b0
    internal-label: Alerts
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '3125'
ht-degree: 96%
---
# Compatibilidad con las funciones de Customer Journey Analytics

Las siguientes tablas indican qué funciones de Customer Journey Analytics son únicas y qué funciones de Adobe Analytics son compatibles, parcialmente compatibles o no compatibles con Customer Journey Analytics. Estas listas cambiarán con el tiempo a medida que se añadan funciones a Customer Journey Analytics.

## Funciones únicas de Adobe Customer Journey Analytics {#cja-not-aa}

En la tabla siguiente se enumeran las funciones disponibles en Customer Journey Analytics, pero que no son compatibles con Adobe Analytics.

<!-- FOLLOW-UP: When Coworker becomes available in Adobe Analytics, remove the "coming soon" sentence and move the Coworker row to the Fully supported table. -->

| Función | Más detalles |
| --- | --- |
| **Capacidad para combinar conjuntos de datos (como grupos de informes de Adobe Analytics)** | Customer Journey Analytics le permite [combinar datos](/help/connections/combined-dataset.md) de varios grupos de informes como si fueran un único grupo de informes de Adobe Analytics. |
| **Alojamiento para cualquier tipo de datos** | Customer Journey Analytics se combina con la capacidad de Experience Platform para albergar todo tipo de esquemas y datos. Con [Modelo de datos de experiencia (XDM)](https://experienceleague.adobe.com/es/docs/experience-platform/xdm/home), los datos se pueden representar y organizar de forma uniforme, listos para la combinación y exploración. Adobe Analytics se centra principalmente en los datos de análisis web y móviles con algunas funcionalidades para [importar datos](https://experienceleague.adobe.com/es/docs/analytics/import/home). |
| **B2B Edition** | [Customer Journey Analytics B2B Edition](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition?lang=es) ayuda a las compañías B2B a alinear sus equipos de marketing, ventas y productos al proporcionar información útil sobre las cuentas que impulsa el crecimiento de los ingresos. Con la cuenta en el centro del modelo de datos, todo el análisis se centra en el recorrido de la cuenta. Al añadir una nueva capa de entidades (cuentas, oportunidades y grupos de compra) sobre los eventos basados en personas y tiempo, se crea una imagen completa del ciclo vital de ingresos y marketing B2B. |
| **Extensión de BI** | La [Extensión de BI](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-usecases/data-export/bi-extension) le permite conectar Customer Journey Analytics directamente a herramientas de visualización de BI populares, como Power BI o Tableau. Con esta extensión, puede hacer que los informes de BI coincidan con precisión con lo que ve en Analysis Workspace y otras interfaces del sistema de informes de Customer Journey Analytics. Esta extensión proporciona una forma mucho más sencilla de obtener informes de BI para Customer Journey Analytics sin necesidad de volver a crear informes/métricas a partir de datos sin procesar. |
| **Comentarios en los proyectos de Workspace** | Los comentarios le permiten compartir datos y hacer preguntas en el entorno de un [proyecto de Analysis Workspace](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/build-workspace-project/comment-projects?lang=en). Esto puede agilizar los debates sobre los datos, manteniendo las conversaciones en el contexto de los datos que se están debatiendo. |
| **Content Analytics** | [Content Analytics](https://experienceleague.adobe.com/es/docs/analytics-platform/using/content-analytics/content-analytics) ayuda a los especialistas en marketing a comprender cómo afecta el contenido a los indicadores de rendimiento clave que ha definido una empresa. Además de los datos de comportamiento, Content Analytics recopila datos sobre cómo se consume el contenido y cómo este genera impacto. |
| **Coworker** | [Adobe CX Enterprise Coworker](/help/analysis-workspace/coworker.md) es un compañero de IA que responde preguntas en lenguaje natural acerca de sus datos. Utiliza componentes de las vistas de datos y los datos reales para crear visualizaciones, encontrar perspectivas y explicar por qué han cambiado las métricas. Próximamente, nuestro compañero de trabajo llegará a Adobe Analytics. |
| **Análisis entre dispositivos** | Customer Journey Analytics admite la combinación perfecta de conjuntos de datos específicos del dispositivo desde sesiones no autenticadas y autenticadas. Customer Journey Analytics ofrece rellenar los datos históricos en dispositivos conocidos. En Adobe Analytics, esta posibilidad se limita a un único grupo de informes y al uso de un gráfico de dispositivos. |
| **Mejoras de dimensión** | Customer Journey Analytics proporciona mayor flexibilidad al utilizar las dimensiones: <ul><li>**Dimensiones personalizadas basadas en números**: [cree sus propias dimensiones basadas en números dentro de una vista de datos](/help/data-views/create-dataview.md#components).</li><li>**Ordenar dimensiones basadas en cadenas**: [ordene alfabéticamente las dimensiones basadas en cadenas en una tabla de forma libre.](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#sort-tables) </li></ul><p>En Adobe Analytics, solo había disponibles unas cuantas dimensiones numéricas integradas y no era posible ordenar por dimensiones basadas en cadenas.</p> |
| **Campos derivados** | Los [Campos derivados](/help/data-views/derived-fields/derived-fields.md) permiten realizar transformaciones durante el tiempo del informe en los datos. Los datos se pueden combinar, corregir o crear sobre la marcha y aplicar estas transformaciones de forma retroactiva a todos los informes. |
| **Opciones mejoradas de seguridad y privacidad**: preparación para la HIPAA | Customer Journey Analytics está preparado para la HIPAA y ofrece [opciones de seguridad adicionales](/help/privacy/cmk.md) para el cumplimiento de la normativa. Adobe Analytics no está preparado para la HIPAA. |
| **Análisis de experimentación** | Customer Journey Analytics puede evaluar [el alza y la confianza de cualquier experimento](/help/analysis-workspace/c-panels/experimentation.md) de cualquier fuente de datos definida como parte de una conexión. Esta evaluación le permite comprender las relaciones de causa y efecto entre las interacciones de los clientes que abarcan cualquier canal. Analytics se limita al análisis de experimentación mediante A4T. |
| **Previsión** | La [Previsión](/help/analysis-workspace/c-forecast/forecasting.md) es una función de inteligencia artificial/aprendizaje automático que incluye una predicción estadística de datos relacionados con series temporales basada en los datos históricos que ya existen en Customer Journey Analytics. Las previsiones pueden aparecer en tablas de forma libre y visualizaciones de gráficos de líneas. |
| **Análisis guiado** | El [análisis guiado](/help/guided-analysis/overview.md) permite a los usuarios autoabastecerse de datos e información de alta calidad sobre el recorrido del cliente mediante flujos de trabajo guiados, basados en los datos en canales múltiples de Customer Journey Analytics. |
| **Pies de ilustración inteligentes** | Los [pies de ilustración inteligentes](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions) utilizan el aprendizaje automático avanzado y la IA generativa para suministrar información valiosa en lenguaje natural para las visualizaciones de Workspace. Los pies de ilustración inteligentes son compatibles con las siguientes visualizaciones: Línea, Multilínea, Barra, Barra horizontal, Anillo, Área, Flujo y Visita en orden previsto. |
| **Lienzo de recorrido** | El [Lienzo del recorrido](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=en) es una visualización en Analysis Workspace que le permite analizar cómo las personas pasan o salen de un recorrido definido. |
| **Uso del producto** | [Uso del producto](https://experienceleague.adobe.com/es/docs/analytics-platform/using/tools/product-usage/usage-overview) le muestra cómo su organización utiliza Customer Journey Analytics. |
| **Transformaciones de tiempo de informes** | Las [Vistas de datos](/help/data-views/data-views.md) de Customer Journey Analytics le permiten interpretar aún más los datos de una conexión. Puede modificar o quitar datos sin cambiar la implementación. Utilice subcadenas para manipular dimensiones. Cree métricas a partir de cualquier valor o filtre subeventos. Todas estas transformaciones se realizan de manera no destructiva. Adobe Analytics proporciona funciones limitadas a través de grupos de informes virtuales y longitud de sesión personalizada. |
| **Métricas y dimensiones compartidas en vistas de datos** | Las métricas y dimensiones compartidas le permiten [aplicar la configuración de dimensiones y métricas en varias vistas de datos](/help/data-views/shared-metrics-dimensions/smd-overview.md). Los cambios realizados en una dimensión o métrica compartida se aplican a todas las instancias de esa dimensión o métrica en todas las vistas de datos aplicables. |
| **Acceso SQL** | Con la opción Data Distiller, Customer Journey Analytics puede eliminar las limitaciones de los datos recopilados en el procesamiento back-end de Adobe. Puede modificar los datos con SQL, crear valores y conjuntos de datos únicos para su empresa y continuar explorando. Analytics no admite ningún tipo de acceso SQL a sus datos. |
| **Unión** | [Vinculación](/help/stitching/overview.md) es una potente función que aumenta la idoneidad de un conjunto de datos de evento para el análisis en canales múltiples. El análisis en canales múltiples es un caso de uso principal que Customer Journey Analytics puede gestionar. El análisis en canales múltiples le permite combinar y ejecutar informes sin problemas en varios conjuntos de datos de diferentes canales, según un identificador común (ID de persona). |
| **Plantillas de Adobe Journey Optimizer** | Personalice la nueva interfaz de informes en Adobe Journey Optimizer creando o editando una [plantilla](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=en) en Customer Journey Analytics y, a continuación, guardando la plantilla para usarla en la página Informes de Journey Optimizer. |
| **Métricas y dimensiones de clientes ilimitadas** | Las dimensiones de Customer Journey Analytics son ilimitadas; los valores pueden ser numéricos, de texto, de objetos, de listas o de mezclas de todos. Las dimensiones pueden estar anidadas o ser jerárquicas. <br/>Por el contrario, Adobe Analytics admite hasta un máximo de 75 props y 250 eVars. |
| **Valores únicos ilimitados** | Customer Journey Analytics admite valores únicos ilimitados o elementos de dimensión que se pueden registrar dentro de una sola dimensión.<p>No hay [límites de cardinalidad en una dimensión](/help/components/dimensions/high-cardinality.md), lo que permite que aparezca y se cuente cualquier valor único.</p><p>Este enfoque quita las limitaciones en la creación de informes y los análisis que pueden existir en implementaciones de Adobe Analytics a gran escala, lo que da como resultado etiquetas de [!UICONTROL Poco tráfico].</p><p>En Customer Journey Analytics, es posible ver una etiqueta [!UICONTROL Únicos excedidos], pero estos se producen con mucha menos frecuencia y se pueden mitigar aplicando un filtro o segmento a los datos.</p> |

## Funciones y componentes de Adobe Analytics totalmente compatibles {#full-support}

| Función Adobe Analytics | Notas sobre la compatibilidad con Customer Journey Analytics |
| --- | --- |
| **Detección de anomalías** | Compatibilidad total |
| **Transferencia de recursos** | Compatibilidad total |
| **Características de atribución** | Compatibilidad total |
| **Detección de bots** | Compatibilidad total. [Detección de bots de secuencia de datos](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/bot-detection) agrega una puntuación de bots a cada evento en el campo `botDetection.score`, lo que le permite crear segmentos para incluir o excluir datos de bots. También puede usar la plantilla de campo derivada [Detección simple de bots](/help/data-views/derived-fields/derived-fields.md#botdetection). |
| **Métricas calculadas** | Compatibilidad total. Las métricas calculadas existentes en la versión tradicional de Analysis Workspace no se transfieren a Customer Journey Analytics. |
| **Eventos de calendario** | Compatibilidad total. Los eventos de calendario se han implementado como [Anotaciones](/help/components/annotations/overview.md) en Workspace. |
| **Descarga de CSV** | Compatibilidad total |
| **Calendarios personalizados** | Compatibilidad total |
| **Comparaciones de fechas** | Compatibilidad total |
| **Intervalos de fechas** | Se admite toda la funcionalidad de intervalo de fechas. |
| **Dimensiones** | Compatibilidad total. Customer Journey Analytics utiliza XDM y admite dimensiones ilimitadas. Customer Journey Analytics no está vinculado a las eVars o props personalizadas de Adobe Analytics tradicional. |
| **Eliminación de RGPD** | Compatibilidad total; tenga en cuenta que RGPD ahora se gestiona en coordinación con [!UICONTROL Adobe Experience Platform]. Customer Journey Analytics hereda los cambios de datos que [!UICONTROL Experience Platform] genera en los conjuntos de datos subyacentes. |
| **Creación de informes de alza y confianza** | Compatibilidad total a través del [panel Experimentación](/help/analysis-workspace/c-panels/experimentation.md) |
| **Variables de lista/props de lista** | Compatibilidad total. Customer Journey Analytics aprovecha XDM y admite matrices de cadenas ilimitadas que pueden utilizarse de manera similar a listVars. |
| **eVars de comercialización** | Compatibilidad total a través de [dimensiones de enlace y métricas de enlace](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/component-settings/persistence) |
| **Métricas** | Compatibilidad total; Customer Journey Analytic emplea el Modelo de datos de experiencia (XDM), admite métricas ilimitadas y no está vinculado a los eventos de éxito personalizados de Adobe Analytics. Tenga en cuenta que algunas métricas estándar han cambiado de nombre desde la versión tradicional de Adobe Analytics: Visitantes = Personas, Visitas = Sesiones, Hits = Eventos. |
| **Migración de proyectos, segmentos y métricas calculadas de Adobe Analytics a Customer Journey Analytics** | Compatibilidad total. |
| **Paneles de control y cuadro de resultados para móviles** | Compatibilidad total |
| **Paneles** | Compatibilidad total con los siguientes paneles: Panel en blanco, Atribución, Forma libre, Información rápida y Elemento siguiente o anterior. |
| **Exportación de PDF** | Compatibilidad total |
| **Revisión del proyecto** | Compatibilidad total |
| **Vinculación de proyectos** | Compatibilidad total |
| **Plantillas de producto** | Incluye [plantillas creadas previamente](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/use-templates) y [plantillas de la compañía](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/create-templates#access-a-company-template). |
| **Procesamiento de tiempo de informe** | Compatibilidad total; Customer Journey Analytics depende exclusivamente del procesamiento de tiempo de informe. |
| **Acceso a la API creación de informes** | Compatibilidad total. Disponible a través de la [API de Customer Journey Analytics](https://developer.adobe.com/cja-apis/docs/). |
| **Informes y proyectos programados** | Compatibilidad total |
| **Segmentos** | Compatibilidad total. Anteriormente, los segmentos se denominaban *Filtros* en Customer Journey Analytics. |
| **Colección de medios de streaming** | Los datos de medios de streaming están disponibles mediante el conector de datos de Analytics como parte del panel Visualizadores simultáneos de medios y el panel Tiempo invertido en la reproducción de medios de Workspace. |
| **Fuentes de datos de nivel de resumen** | Compatibilidad total |
| **Grupos de informes virtuales** | Compatibilidad total. [Las vistas de datos](/help/data-views/create-dataview.md) son el equivalente de Customer Journey Analytics de los grupos de informes en Adobe Analytics. |
| **Depuración de componentes de grupo de informes virtuales** | Compatibilidad total. La depuración de componentes forma parte de la funcionalidad de vista de datos. |
| **Dimensiones del Dispositivo, Explorador, Referente, Tecnología** | Se admite para ambos conjuntos basados en el [conector de origen de Analytics](https://experienceleague.adobe.com/es/docs/experience-platform/sources/connectors/adobe-applications/analytics) y para conjuntos de datos generados por WebSDK. Consulte la [documentación sobre las variables de Analytics admitidas a través de ADC](https://experienceleague.adobe.com/es/docs/experience-platform/sources/connectors/adobe-applications/mapping/analytics). Si utiliza la recopilación de datos del SDK web de Experience Platform, actualmente no se admiten el dispositivo y las dimensiones basadas en la búsqueda de dispositivos. Está planificada la compatibilidad futura. Para añadir búsquedas de dispositivos y exploradores a la secuencia de datos del SDK web, consulte [esta documentación](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/configure) |

## Compatible de una nueva forma {#new-support}

| Función | Notas |
| --- | --- |
| **Advertising** | Puede [recopilar datos históricos de ID de AMO e ID de EF para usarlos en Customer Journey Analytics](https://experienceleague.adobe.com/es/docs/advertising/integrations/analytics/planning/rvars-to-evars). |
| **Alertas** | El proceso de [utilización de alertas en Customer Journey Analytics](/help/components/c-intelligent-alerts/alerts-feature-comparison.md) es casi idéntico al de las alertas en Adobe Analytics. <p>Sin embargo, debido al tiempo que tarda la recopilación de datos en Customer Journey Analytics, las alertas horarias no están disponibles. En Customer Journey Analytics, las alertas se pueden configurar para alertas diarias, semanales o mensuales.</p> |
| **Analytics for Target (A4T)** | La [integración entre Adobe Customer Journey Analytics y Target](https://experienceleague.adobe.com/es/docs/target/using/integrate/cja/target-reporting-in-cja) proporciona potentes herramientas de análisis y ahorro de tiempo para su programa de optimización. |
| **Publicación del público** | Compatible si tiene licencia con la plataforma de datos del cliente o los productos de Journey Optimizer de Adobe. [Publicación de públicos](/help/components/audiences/audiences-overview.md) envía públicos al perfil del cliente en tiempo real en Experience Platform. |
| **Clasificaciones** | Los conjuntos de datos de búsqueda son el equivalente de las clasificaciones de Adobe Analytics. Las clasificaciones utilizadas en Analytics se pueden importar a Experience Platform y a Customer Journey Analytics mediante el conector de origen de clasificaciones de Analytics. Los conjuntos de datos de búsqueda también se pueden cargar directamente en Experience Platform y estar disponibles en Customer Journey Analytics. |
| **Generador de reglas de clasificación** | Admitido mediante [subcadenas](/help/data-views/component-settings/substring.md) en Customer Journey Analytics. Utiliza manipulaciones de cadenas en el tiempo del informe en lugar de conjuntos de datos de búsqueda. |
| **Longitud de sesión personalizada** | La longitud de sesión se puede configurar mediante las opciones de [Configuración de sesión](../../data-views/create-dataview.md#session-settings) en una Vista de datos. Consulte [Configuración de sesiones](../../data-views/session-settings.md) para obtener más información. <br/>La gestión de eventos móviles en segundo plano se admite mediante el SDK móvil de Adobe Experience Platform. Consulte [Ciclo de vida para Edge Network](https://developer.adobe.com/client-sdks/documentation/lifecycle-for-edge-network/) para obtener más información. |
| **Conversión de moneda** | Se admite como parte del [formato de un componente de métrica](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/component-settings/format) en una vista de datos. |
| **Atributos del cliente** | Los conjuntos de datos de perfil son el equivalente de la atribución del cliente. Los conjuntos de datos de perfil no se importan automáticamente desde CX Enterprise, pero deben cargarse en Experience Platform antes de que estén disponibles en Customer Journey Analytics. |
| **Fuentes de datos** | La exportación de datos de primera generación de conjuntos de datos está disponible a través de la [API de acceso a datos de Experience Platform](https://experienceleague.adobe.com/es/docs/experience-platform/data-access/api) y mediante [Destinos de Experience Platform](https://experienceleague.adobe.com/es/docs/experience-platform/destinations/ui/activate/export-datasets). Estas opciones proporcionan una exportación a nivel de evento/fila de todos los datos recopilados o introducidos en el lago de datos de Experience Platform. Las columnas de datos de procesamiento posterior no están disponibles porque las columnas posteriores se calculan en el momento de la consulta. La exportación de columnas de publicación está disponible a través del sistema de creación de informes. |
| **Creación de informes de Data Warehouse** | La [Exportación de tablas completas de Customer Journey Analytics](/help/analysis-workspace/export/export-cloud.md) es la evolución de los informes de Data Warehouse en Adobe Analytics, con muchas funciones nuevas y a menudo solicitadas que no están disponibles en Data Warehouse en la actualidad. |
| **Métricas y dimensiones de Entradas, Salidas y Tiempo empleado** | Todas estas son ahora compatibles (las entradas y salidas ahora se denominan inicios de sesión y fines de sesión) y se calculan de forma ligeramente distinta. |
| **Configuración de persistencia de eVar** | Las eVars ya no forman parte de Customer Journey Analytics. Sin embargo, la configuración de persistencia ahora forma parte de las Vistas de datos y está disponible para todas las dimensiones. Tenga en cuenta que la persistencia se basa en el procesamiento de intervalos del informe, no en el procesamiento de la recopilación de datos. Las dimensiones configuradas en las Vistas de datos se limitan a una persistencia máxima de 90 días y no admiten persistencia ilimitada. |
| **Dimensiones de segmentación geográfica** | [Compatibilidad total](https://experienceleague.adobe.com/es/docs/experience-platform/datastreams/configure) |
| **Vinculación basada en gráficos** | A través de la [Identificación basada en gráficos](https://experienceleague.adobe.com/es/docs/analytics-platform/using/stitching/overview#graph-based-stitching), puede aprovechar la potencia del gráfico de identidad en [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/es/docs/experience-platform/identity/home) para elevar los conjuntos de datos a su identidad preferida. |
| **Alertas** | El proceso de utilización de [alertas](/help/components/c-intelligent-alerts/intelligent-alerts.md) en Customer Journey Analytics es casi idéntico al de las alertas en Adobe Analytics. Sin embargo, existen [diferencias importantes](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-components/alerts/alerts-feature-comparison). |
| **Ofuscación de IP** | Para clientes de Customer Journey Analytics que utilicen el conector de origen de Analytics para rellenar datos de Adobe Analytics en Customer Journey Analytics: la configuración de ofuscación de la IP aplicada en Adobe Analytics fluye hasta los datos de Customer Journey Analytics. Puede controlar esta configuración en Adobe Analytics según sea necesario.<p>Para clientes de Customer Journey Analytics que utilizan el SDK web de Experience Platform para rellenar datos en Platform y Customer Journey Analytics directamente. Puede utilizar la preparación de datos para la recopilación de datos en Platform con el fin de configurar reglas que ofusquen la dirección IP en función de los requisitos de la compañía. |
| **Canales de marketing** | Al utilizar el conector de origen de Analytics, los datos de los canales de marketing se incorporan a Customer Journey Analytics a través de ese conector. Las reglas del canal de marketing deben seguir configurándose en la versión tradicional de Adobe Analytics y algunas no son compatibles. Consulte [Canales de marketing de Customer Journey Analytics](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-usecases/aa-data/marketing-channels) para obtener más información. <br/>Para implementaciones de WebSDK, las reglas de procesamiento de los canales de marketing en tiempo de informe son compatibles mediante [Campos derivados](../../data-views/derived-fields/derived-fields.md). |
| **Persistencia de la variable de comercialización** | Compatibilidad total a través de [dimensiones de enlace y métricas de enlace](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/component-settings/persistence) |
| **Anulación de duplicación métrica** | Está configurado en métricas dentro de las vistas de datos. La anulación de duplicación de métricas se produce en el nivel de persona o sesión en lugar de en el nivel de conjunto de datos, vista de datos o conexión. |
| **Creación de informes de sesión nueva frente a repetida** | Anteriormente, se realizaba mediante la dimensión Número de visita. Se admiten sesiones nuevas y repetidas [con una ventana retrospectiva de 13 meses](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-usecases/data-views/data-views-usecases). |
| **Reglas de procesamiento, reglas de VISTA, reglas de procesamiento de canales de marketing** | Se admite mediante la funcionalidad de preparación de datos de Adobe Experience Platform así como [campos derivados](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/derived-fields) tanto para conjuntos de datos basados en WebSDK como para datos del conector de origen de Analytics. |
| **Variable products** | Dentro de Experience Platform, los usuarios pueden utilizar una matriz de objetos dentro de un esquema del conjunto de datos para satisfacer este caso práctico. Dentro de Customer Journey Analytics, los clientes tienen la capacidad de usar cualquier número de variables de producto y no están restringidos a una sola variable como en Adobe Analytics. |
| **Uso compartido de proyectos** | El uso compartido de proyectos solo es compatible entre los usuarios de Customer Journey Analytics; no existe el uso compartido de proyectos entre Customer Journey Analytics y la versión tradicional de Analysis Workspace. |
| **Creación de informes en tiempo real** | La creación de informes en tiempo real en Customer Journey Analytics muestra y actualiza datos y visualizaciones en uno o varios paneles de Analysis Workspace en tiempo real. |
| **Report Builder** | Compatible con un nuevo complemento de Office 365 para Microsoft Excel. |
| **Permisos de usuario/controles de acceso de datos** | Customer Journey Analytics distingue entre administradores de productos, administradores de perfiles de productos y usuarios de [Adobe Admin Console](https://experienceleague.adobe.com/es/docs/core-services/interface/administration/admin-tool-experience-cloud). Solo los administradores de productos pueden crear, actualizar y eliminar conexiones, proyectos, segmentos o métricas calculadas que hayan creado otros usuarios. Los administradores de productos y los administradores de perfil de productos pueden editar las vistas de datos. Hay disponibles permisos de usuario adicionales para tareas como crear métricas calculadas, segmentos o anotaciones. |
| **Visualizaciones** | Todas las visualizaciones de Workspace son compatibles. |
| **Identificación entre dispositivos y canales** | Admitido para conjuntos de datos de eventos que contienen información de identidad. Consulte [Vinculación](../../stitching/overview.md). |

## Compatibilidad parcial {#partial}

| Función | Notas |
| --- | --- |
| **Paneles de Workspace** | El panel en blanco, el panel de atribución, el panel de forma libre y las perspectivas rápidas son totalmente compatibles. Los paneles Comparación de segmentos y Analytics for Target (A4T) no son compatibles. |

## Sin soporte, pero planificado {#planned}

| Función | Notas |
| --- | --- |
| **Fuentes de datos de ID de transacción** | Se ha planificado lanzar una versión compatible. |

## Sin compatibilidad, aún no planificada {#not-planned}

| Función | Notas |
| --- | --- |
| **Activity Map** | Aún no se ha planificado lanzar una versión compatible. |
| **Análisis de contribución** | Aún no se ha planificado lanzar una versión compatible. |

## Nunca será compatible {#never}

* Métrica de personas que utiliza la cooperación entre dispositivos
* Activadores
