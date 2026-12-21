---
title: Actualizaciones de la documentación de Customer Journey Analytics
description: Enumera las actualizaciones de contenido para la documentación de Customer Journey Analytics establecida desde diciembre de 2019.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '7634'
ht-degree: 90%
---

# Actualizaciones de la documentación de Customer Journey Analytics

Se han realizado las siguientes actualizaciones en la documentación de Customer Journey Analytics desde su creación.

## 2026

| Función | Descripción |
|---|---|
| **Diciembre de 2026** | |
| Transformación y filtrado de datos | Se agregó [Transformar y filtrar datos](/help/getting-started/transform-filter-data.md), que compara las opciones para transformar y filtrar datos en Experience Platform y Customer Journey Analytics. Para cada opción, el artículo explica dónde se aplica en el flujo de datos, si afecta a los datos históricos y otras aplicaciones de Experience Platform, y sus ventajas y limitaciones. |
| Protecciones para la vinculación de cuentas entre personas B2B | Se agregaron [protecciones](/help/technotes/guardrails.md) para filas notificables por cuenta y para que la persona B2B vincule la ventana retrospectiva y la frecuencia de reproducción. También se eliminaron las filas duplicadas y se aclararon los nombres de las protecciones de la vista de datos. |
| Protecciones para filas por conexión por año | Se ha actualizado la [protección para filas por conexión por año](/help/technotes/guardrails.md#data-transfer-limits) con límites más altos para algunos centros de datos. |
| **Noviembre de 2026** | |
| Use el colaborador al actualizar a Customer Journey Analytics | Se ha actualizado [Actualizar de Adobe Analytics a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md) con vínculos a nuevas funciones de Adobe CX Enterprise Coworker, como la generación de pasos de actualización y la validación de datos. |
| Ámbito de deduplicación de métricas | Se eliminó la precaución que se aplicaba cuando el ámbito de deduplicación de una métrica [se establecía en Persona](/help/data-views/component-settings/metric-deduplication.md), que indicaba que la métrica se había evaluado en meses de calendario completos. Para una métrica con un ámbito de anulación de duplicación establecido en Persona, la anulación de duplicación ahora se aplica solo dentro de la ventana de informes seleccionada. |
| **Octubre de 2026** | |
| Protecciones para vistas de datos | Se ha actualizado [guadrail](/help/technotes/guardrails.md) para la cantidad máxima de vistas de datos de una organización (de 2000 a 5000). |
| Unir datos de medios de pago con datos web | [Guía de caso de uso](/help/use-cases/cross-channel/paid-media-web.md): cómo unir datos de medios de pago con datos web. |
| Bloquear selección para visualizaciones | Se ha reestructurado [Administrar fuentes de datos](/help/analysis-workspace/visualizations/t-sync-visualization.md) para separar la configuración del origen de datos del bloqueo de la selección. También aclaró cómo funciona [bloquear selección](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection) cuando una visualización está bloqueada a filas en una tabla de forma libre, lo que incluye lo que sucede cuando las filas de desglose bloqueadas ya no están en la tabla. |
| Distinción de mayúsculas y minúsculas para operadores de segmentos | Se ha aclarado que cuando se usan [operadores estándar](/help/components/segments/seg-operators.md#standard-operators), los resultados no distinguen entre mayúsculas y minúsculas, excepto **[!UICONTROL coincidencias]** y **[!UICONTROL no coincide]**. |
| Navegación por teclado para columnas de tabla | Se ha documentado cómo [cambiar el tamaño](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) y [reorganizar](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns) columnas de tabla en Analysis Workspace mediante el teclado, incluidos los comentarios de los lectores de pantalla. También se agregó una sección [Acciones de columna de tabla](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) a las teclas de acceso directo. |
| El asistente de IA y Data Insights Agent se han sustituido por Coworker | Se han eliminado los artículos Asistente de IA y Data Insights Agent. Adobe CX Enterprise Coworker reemplaza ambas funciones. Para obtener más información, consulte [Analizar datos con el chat de compañeros](https://experienceleague.adobe.com/es/docs/coworker/content/chat/use-cases/data-insights/analytics-overview). También se ha actualizado [compatibilidad con funciones de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa) para reflejar el cambio. |
| Canal de medios de pago de Content Analytics | Documentación [completa](/help/content-analytics/config/paid-media.md) sobre la configuración automática de conjuntos de datos y componentes de vista de datos resultante de usar un conector de origen de medios de pago (como Google Ads o Meta Ads) y de configurar y habilitar el canal de medios de pago de Content Analytics. |
| Información de conversación | [Documentación](/help/conversation-insights/overview.md) para Perspectivas de conversación. |
| Visibilidad de la marca | Se ha actualizado la documentación de la [integración entrante de Visibilidad de la marca](/help/integrations/bv/bv.md#inbound-integration) con más detalles. |
| **Septiembre de 2026** | |
| Comparación de lienzo de recorrido en flechas y visitas en orden previsto | Se ha actualizado la opción &#39;[!UICONTROL Comparar con]&#39; en [Configurar una visualización de lienzo de Recorrido](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings) para mostrar que el cambio porcentual entre intervalos de fechas ahora se muestra en cada nodo, flecha y visita en orden previsto del recorrido. |
| Publicaciones de blog incorporadas | Incorporó las siguientes entradas de blog:<ul><li>[El manual de implementación completo para gestionar &quot;Sin valor&quot; en Adobe CJA](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=es#M598)</li><li>[Casos de uso de salida de datos de Adobe Experience Platform y Customer Journey Analytics en profundidad](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=es)</li></ul>en nuestros casos de uso de [exportación de datos](/help/use-cases/data-export/overview.md) y un nuevo artículo de caso de uso de [Sin valor](/help/use-cases/data-views/no-value.md). |
| Nuevas acciones de acceso directo de redimensionado | Los nuevos métodos abreviados de teclado en Analysis Workspace ahora le permiten [cambiar el tamaño de un panel o una visualización](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization) más ancha, más estrecha, más alta o más corta. |
| **Agosto de 2026** | |
| Se ha aclarado la información sobre la actualización de audiencias | Cuando [publicaron audiencias](/help/components/audiences/publish.md#audience-builder), aclaró que el número de audiencias que se pueden programar para actualizarse depende de sus derechos de Customer Journey Analytics y está entre 75 y 150. |
| **Julio de 2026** | |
| Visibilidad de la marca | Documentación para la [integración entrante de Visibilidad de la marca](/help/integrations/bv/bv.md#inbound-integration). |
| Interfaz de uso | Actualizaciones de la documentación de [Interfaz de uso](/help/connections/manage-connections.md#usage) para Conexiones. |
| Análisis de subeventos | Documentación para [análisis de subeventos](/help/components/segments/sub-event.md) y [contenedores personalizados](/help/data-views/create-dataview.md#custom-containers). |
| Clasificaciones en línea | Documentación para [clasificaciones en línea](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications). |
| **Junio de 2026** | |
| Nueva guía de GA4 | Se ha agregado [transición de Google Analytics 4 a Customer Journey Analytics](https://experienceleague.adobe.com/es/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home). |
| **Mayo de 2026** | |
| Biblioteca JavaScript para Content Analytics | Documentación sobre cómo implementar Content Analytics para el canal web mediante la [biblioteca JavaScript de Content Analytics](/help/content-analytics/config/tags-agnostic.md) sin requerir etiquetas de recopilación de datos de Experience Platform. |
| Consideraciones de Data Mirror | [Documentación](/help/data-mirror/considerations.md) que describe los factores que deben tenerse en cuenta al configurar [conjuntos de datos de Data Mirror](/help/data-mirror/data-mirror.md). |
| Canal móvil de Content Analytics | Actualizaciones a [documentación de Content Analytics](/help/content-analytics/content-analytics.md) para describir las capacidades y la configuración del canal móvil de Content Analytics. |
| **Abril de 2026** | |
| Directrices de campos derivados | Se ha agregado un artículo con [directrices](/help/use-cases/data-views/derived-fields/guidelines.md) (prácticas recomendadas, mecanismos de protección y escollos comunes) para trabajar con campos derivados. |
| Se ha añadido la documentación que falta para dos conjuntos de datos que se pueden incluir al integrar Journey Optimizer | [Dos conjuntos de datos adicionales generados por el sistema que no son de perfil](/help/integrations/ajo.md#high-throughput-add-on-datasets) se incluyen en la conexión cuando el complemento de mensajería transaccional de alto rendimiento está habilitado para su organización de IMS. |
| Casos de uso de análisis de cohorte actualizados | En función de los comentarios, se han añadido ejemplos de Analysis Workspace a los casos de uso del análisis de cohorte. |
| **Marzo de 2026** | |
| Desglose de un panel | Se ha reestructurado la documentación en torno a la [zona de colocación para un panel](/help/analysis-workspace/c-panels/panels.md#drop-zone) a fin de admitir la nueva funcionalidad de [desglose](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel). |
| Nota técnica sobre ID incorrectos (BAVID) | Nueva [nota técnica sobre ID incorrectos](/help/technotes/badids.md). La nota técnica explica la definición de un ID incorrecto, dónde se utilizan los ID incorrectos en la interfaz de Customer Journey Analytics y cómo investigar los datos de la conexión en busca de ID incorrectos. |
| Vista previa del rediseño de conjuntos de datos en Conexiones | Se ha actualizado la documentación para mejorar la experiencia de vista previa de datos al [agregar](/help/connections/create-connection.md#add-datasets) o [editar](/help/connections/create-connection.md#edit-a-dataset) conjuntos de datos en conexiones basadas en personas, incluida la documentación sobre [vinculación de información de vista previa](/help/stitching/use-stitching-ui.md#datasets-preview) adicional para conjuntos de datos habilitados para la vinculación. |
| Miniaturas y vistas previas de Content Analytics | Documentación sobre [miniaturas](/help/content-analytics/report/report.md#thumbnails) y [vistas previas](/help/content-analytics/report/report.md#previews) para visualizaciones adicionales en Content Analytics. |
| **Febrero de 2026** | |
| Anulaciones de encabezado | La documentación del [encabezado adicional anula la configuración](/help/content-analytics/config/guided.md#header-overrides) de Content Analytics. |
| Mecanismo de protección de métricas calculadas | Se ha actualizado el [mecanismo de protección para el número máximo de métricas calculadas de una organización](/help/technotes/guardrails.md#segments-and-calculated-metrics). El máximo ahora es de 50 000. |
| Content Analytics independiente | Se ha agregado documentación para una [configuración independiente de Content Analytics](/help/content-analytics/config/standalone.md). |
| **Enero de 2026** | |
| Diseñar un esquema | Se ha añadido contexto e información importante a [Diseñe su esquema para usarlo con Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md). |


## 2025

| Función | Descripción |
| --- | --- |
| **Diciembre de 2025** | |
| Implicaciones de cambios en la zona protegida | Se han agregado las implicaciones de eliminar o restablecer una zona protegida al artículo [Implicaciones de eliminación y restablecimiento](/help/technotes/deletion.md). |
| **Noviembre de 2025** | |
| Protección para filas por día en una conexión | Se ha agregado [información de protección para los límites de transferencia de datos](/help/technotes/guardrails.md) acerca del número promedio máximo de filas por día en una conexión. |
| **Octubre de 2025** | |
| Administrar el acceso a Data Insights Agent | Se han actualizado los [requisitos del permiso y el proceso para habilitar vistas de datos](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai). |
| Configuración de la atribución | Actualizaciones adicionales para reflejar las nuevas opciones de configuración de atribución del modelo, el contenedor y la ventana de retrospección. |
| Ingesta y uso de públicos de Experience Platform | Se ha actualizado el artículo de caso de uso sobre cómo [ingerir y usar audiencias de Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| Prepare su organización para actualizar a Customer Journey Analytics | Se agregó información sobre cómo [preparar una organización para actualizar a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md). |
| Informe sobre el tráfico generado por LLM e IA | Se agregó [artículo de caso de uso](/help/use-cases/data-views/derived-fields/ai-traffic.md) sobre cómo informar sobre tráfico generado por LLM e IA partiendo de campos derivados. El artículo está basado en el artículo de blog [Seguimiento y análisis del tráfico generado por LLM e IA en Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=es). |
| **Septiembre de 2025** | |
| Fechas anteriores a 1900 | Se añadió una [nota](/help/connections/create-connection.md#datasets) sobre cómo Customer Journey Analytics administra las fechas anteriores a 1900. |
| Creación de informes en tiempo real | Se ha agregado documentación sobre la [creación de informes en tiempo real](/help/components/real-time/real-time.md) en Customer Journey Analytics. |
| Interfaz de uso | Se ha añadido documentación para la [interfaz de uso](/help/connections/manage-connections.md#usage) actualizada en Conexiones. |
| Vinculación de conjuntos de datos de Journey Optimizer | Se ha documentado [lista de conjuntos de datos de Journey Optimizer generados automáticamente](/help/stitching/overview.md#journey-optimizer-datasets) que se pueden usar en la vinculación. |
| Etiquetas de contexto | Se ha agregado más información básica sobre el uso y el propósito de las [etiquetas de contexto](/help/data-views/component-settings/overview.md#context-labels) en los componentes de vista de datos. |
| **Agosto de 2025** | |
| Nueva integración con Adobe Advertising | Se agregó información sobre la integración de [con Adobe Advertising](/help/integrations/advertising.md). |
| Nuevas funciones de campo derivado | Documentación para las nuevas funciones de campo derivadas: [Aritmética de fechas](/help/data-views/derived-fields/derived-fields.md#date-math), [Profundidad](/help/data-views/derived-fields/derived-fields.md#depth) y [Conversión de tipos](/help/data-views/derived-fields/derived-fields.md#typecast). |
| **Julio de 2025** | |
| Depurador | Nuevo artículo sobre cómo habilitar, utilizar y deshabilitar el depurador de proyectos en Analysis Workspace. |
| Recomendación de rendimiento de visualización de flujo | Se ha añadido información para indicar que dejar más de 10 nodos expandidos en una sola visualización de flujo puede afectar al tiempo de creación de informes. |
| Método alternativo para conceder acceso a la aplicación de Adobe Azure a su clave | Se agregó información sobre la concesión de permisos mediante el consentimiento de autorización al [configurar claves administradas por el cliente](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure) para Customer Journey Analytics en Azure. |
| **Junio de 2025** | |
| Nuevas acciones de método abreviado | Los nuevos métodos abreviados de teclado en Analysis Workspace ahora le permiten [mover paneles de Workspace](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) hacia arriba y hacia abajo en un proyecto. |
| **Mayo de 2025** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | Borrador de la documentación sobre la próxima edición Customer Journey Analytics B2B Edition, que incluye lo siguiente: <ul><li>nuevos artículos de [información general](/help/getting-started/cja-b2b-edition.md), [conceptos y características](/help/getting-started/cja-b2b-concepts-features.md), [guía de inicio rápido](/help/getting-started/cja-b2b-quick-start-guide.md), [guía de transición](/help/getting-started/cja-b2b-transition.md), [casos de uso](/help/use-cases/b2b/b2b-edition/use-cases-overview.md) y</li><li>numerosas actualizaciones de la documentación existente.</li></ul>La documentación, los artículos y las características de Customer Journey B2B Edition están etiquetados con el distintivo [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| Validar vinculación | Se añadió documentación para [validar](/help/stitching/validate.md) cómo la identificación de la vinculación afecta las tasas de éxito de autenticación y el rendimiento general de identificación de personas. |
| Dimensión de profundidad del evento | Documentación para la nueva Dimensión de profundidad del evento, como parte de las [dimensiones estándar](/help/components/dimensions/overview.md#standard-dimensions) para una vista de datos. |
| **Abril de 2025** | |
| Límites de exportación de tabla completa aumentados | Se ha cambiado el [número de columnas](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics) que los clientes pueden usar con la exportación de tabla completa de 5 dimensiones y 5 métricas a 10 dimensiones y 10 métricas. |
| Conexiones | Se ha modificado y actualizado la documentación de conexiones de Recorrido del cliente para el próximo Customer Journey B2B Edition. |
| Caso de uso de lanzamiento de producto | Se añadió [Análisis de producto en Customer Journey Analytics](/help/use-cases/product-analysis.md). |
| Métricas y dimensiones compartidas | Se ha añadido documentación para la función [Métricas y dimensiones compartidas](/help/data-views/shared-metrics-dimensions/smd-overview.md). |
| Report Builder | Revisó y actualizó la documentación de [Report Builder](/help/report-builder/rb-overview.md). |
| Ver y administrar el uso | Se ha modificado la documentación sobre cómo [ver](/help/connections/manage-connections.md#usage) y [administrar](/help/technotes/estimate-usage.md) el uso de Customer Journey Analytics |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md) le permite investigar rápida y fácilmente grandes volúmenes de datos de contenido para descubrir tendencias, detectar anomalías, identificar la saturación de contenidos y obtener información de la exposición de contenidos. |
| Campos de XDM actualizados para la recopilación de datos de medios de streaming en Adobe Experience Platform | Al recopilar datos de medios de streaming en Adobe Experience Platform, ya no se deben utilizar las rutas de campo XDM que se muestran en el encabezado de &quot;Ruta de campo XDM&quot; de la documentación de parámetros de medios de streaming. Estas rutas de campo se encuentran en las páginas siguientes y están marcadas como &quot;Obsoletas&quot;: [Parámetros de audio y vídeo](https://experienceleague.adobe.com/es/docs/media-analytics/using/implementation/variables/audio-video-parameters), [Parámetros de publicidad](https://experienceleague.adobe.com/es/docs/media-analytics/using/implementation/variables/ad-parameters), [Parámetros de capítulo](https://experienceleague.adobe.com/es/docs/media-analytics/using/implementation/variables/chapter-parameters), [Parámetros de estado del reproductor](https://experienceleague.adobe.com/es/docs/media-analytics/using/implementation/variables/player-state-parameters) y [Parámetros de calidad](https://experienceleague.adobe.com/es/docs/media-analytics/using/implementation/variables/quality-parameters). |
| Recopilación de medios: actualizaciones del conector de origen de Adobe para el nuevo XDM de creación de informes de medios | El conector de origen de Analytics asigna automáticamente los datos de medios de streaming en Adobe Analytics a los mismos campos utilizados por el SDK web. Actualmente, los datos se asignan a las ubicaciones antigua y nueva, pero en el futuro solo se utilizará la nueva ubicación. [Más información](https://experienceleague.adobe.com/es/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| Cambio de terminología: &quot;Filtros&quot; a &quot;Segmentos&quot; | Anteriormente, Adobe Customer Journey Analytics se refería a los segmentos como &quot;filtros&quot;. Esta terminología se ha adaptado a Adobe Analytics. Los &quot;filtros&quot; ahora se denominan &quot;segmentos&quot;. (Obviamente, los filtros de búsqueda se siguen llamando &quot;filtros&quot;). Se han actualizado la IU y la documentación. |
| **Marzo de 2025** | |
| Casos de uso de métrica cuántica | Se han añadido casos de uso para recopilar datos de [la métrica cuántica](/help/use-cases/third-party/quantum-metric/qm-overview.md). |
| Plantilla de uso del producto | Una nueva plantilla de Workspace le permite ver cómo se utiliza el producto de Customer Journey Analytics en su organización. [Más información](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/use-templates). |
| Guía de actualización de Customer Journey Analytics | Le permite generar una guía paso a paso para actualizar de Adobe Analytics a Customer Journey Analytics. Para empezar a generar su guía personalizada, inicie sesión en [!DNL Customer Journey Analytics] y, a continuación, seleccione **[!UICONTROL Actualizar a Customer Journey Analytics]** en la pestaña **[!UICONTROL Workspace]**. [Más información](https://experienceleague.adobe.com/es/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| Actualizaciones del elemento de línea &quot;Sin valor&quot; en dimensiones numéricas | En el caso de las dimensiones numéricas, esta actualización le permite utilizar el elemento de dimensión “Sin valor” en un segmento y realizar un desglose en un informe sobre el elemento de línea “Sin valor”. [Más información](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| Recopilación de medios: actualizaciones del conector de origen de Adobe para el nuevo XDM de creación de informes de medios | El conector de origen de Analytics asigna automáticamente los datos de medios de streaming en Adobe Analytics a los mismos campos utilizados por el SDK web. Actualmente, los datos se asignan a las ubicaciones antigua y nueva, pero en el futuro solo se utilizará la nueva ubicación. [Más información](https://experienceleague.adobe.com/es/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **Febrero de 2025** |  |
| Recopilación de medios: actualizaciones del conector de origen de Adobe para el nuevo XDM de creación de informes de medios | El conector de origen de Analytics [asigna automáticamente los datos de medios de streaming de Adobe Analytics](https://experienceleague.adobe.com/es/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en) a los mismos campos utilizados por el SDK web. Actualmente, los datos se asignan a las ubicaciones antigua y nueva, pero en el futuro solo se utilizará la nueva ubicación. |
| Extensión de BI: compatibilidad ampliada | La extensión de BI de Customer Journey Analytics ahora admite [Looker, Jupyter Notebook y R Studio](/help/use-cases/data-views/bi-extension-usecases.md). |
| **Enero de 2025** |  |
| Experiencia de uso de conexiones actualizadas | La pestaña [Uso](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) de Connection ahora proporciona visualizaciones mejoradas para estos tipos de filas de informes: datos principales, ingeridos e históricos. También puede ver y desglosar los datos de uso por conexión, conjunto de datos, zona protegida o etiqueta. |
| Métricas de uso | Se ha actualizado la documentación sobre la interfaz de [métricas de uso](/help/connections/manage-connections.md#usage) mejorada. |
| Uso del producto | [Uso del producto](https://experienceleague.adobe.com/es/docs/analytics-platform/using/tools/product-usage/usage-overview) le muestra cómo su organización utiliza Customer Journey Analytics. |
| Análisis guiado | Se ha actualizado la documentación con la disponibilidad de [Análisis guiado](/help/guided-analysis/overview.md) desde el Análisis guiado. |
| Documentación sobre el uso de plantillas personalizadas de Customer Journey Analytics en la página Informes de Journey Optimizer | Ahora puede personalizar la nueva interfaz de creación de informes en Adobe Journey Optimizer [creando o editando una plantilla en Customer Journey Analytics](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=en) y guardando a continuación la plantilla que desea utilizar en la página Informes de Journey Optimizer. Anteriormente, la nueva interfaz de informes de Adobe Journey Optimizer no se podía personalizar. |
| Plantillas de Analysis Workspace | Las [plantillas creadas previamente](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/use-templates) y las [plantillas de la compañía](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/templates/create-templates) ya están disponibles en Customer Journey Analytics. |
| Subtítulos inteligentes v2 | Los [Subtítulos inteligentes](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en) ahora son compatibles con las siguientes visualizaciones: Multilínea, Barra, Barra horizontal, Anillo, Área, Flujo y Visita en orden previsto. Puede seleccionar que se muestren todos los subtítulos inteligentes a la vez en una vista expandida o puede mostrar subtítulos inteligentes individuales en una vista uno por uno. |

## 2024

| Función | Descripción |
| --- | --- |
| **Noviembre de 2024** | |
| Casos de uso de extensión de BI | Documentación de varios [casos de uso de extensión de BI](/help/use-cases/data-views/bi-extension-usecases.md) para herramientas de BI como Power BI Desktop y Tableau Desktop. |
| Vinculación y solicitudes de privacidad | Se ha añadido un aviso sobre [próximos cambios en el proceso de desvinculación](/help/stitching/faq.md#frequently-asked-questions) que son el resultado de solicitudes de privacidad. |
| **Octubre de 2024** | |
| Visualización del lienzo del recorrido | El [Lienzo del recorrido](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=en) es una visualización en Analysis Workspace que le permite analizar cómo las personas pasan o salen de un recorrido definido. |
| Transferencia de recursos | Le permite [transferir la propiedad](https://experienceleague.adobe.com/es/docs/analytics-platform/using/tools/asset-transfer/transfer-assets) de componentes como proyectos, segmentos y métricas calculadas a otros usuarios para garantizar la continuidad y el acceso adecuado. |
| Interfaz de uso mejorada | Se ha actualizado el artículo sobre la interfaz mejorada para mostrar su [uso de filas ingeridas y notificables en todas las conexiones](/help/connections/manage-connections.md#usage) |
| Dispositivos compartidos | Se ha añadido un [artículo de caso de uso](/help/use-cases/stitching/shared-devices.md) que proporciona contexto en dispositivos compartidos, cómo manejar y mitigar datos de dispositivos compartidos mediante la identificación y comprender la exposición de dispositivos compartidos en sus datos mediante el Servicio de consultas. |
| Nueva información sobre Factores de solicitud en el rendimiento de Analysis Workspace | Una nueva sección [Factores de solicitud](/help/technotes/optimizing-performance.md#request-factors) del artículo [Optimizar rendimiento de Analysis Workspace](/help/technotes/optimizing-performance.md) explica cómo se procesan las solicitudes y los diversos factores que influyen en los tiempos de procesamiento. |
| Workspace y componentes | Se ha actualizado la documentación sobre proyectos de Analysis Workspace (proyectos, visualizaciones y paneles) y componentes (anotaciones, dimensiones, métricas (calculadas), segmentos, intervalos de fechas, alertas, proyectos programados y públicos). |
| Análisis guiado | Se ha actualizado la documentación con la disponibilidad de [Análisis guiado](/help/guided-analysis/overview.md) desde Analysis Workspace. |
| Documentación del público actualizado | Al [crear un público](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-components/audiences/publish?lang=en) a partir de una visualización en Analysis Workspace, los segmentos de panel y los segmentos de columna ahora se incluyen como criterios adicionales. |
| **Septiembre de 2024** | |
| Actualización de datos de resumen | Se han actualizado los artículos de datos de resumen con información sobre cómo usar correctamente [datos de búsqueda](/help/data-views/summary-data.md#lookup-data) al informar sobre datos de resumen. |
| Actualización de extensión de BI | Se ha añadido la sección [valores predeterminados y limitaciones](/help/data-views/bi-extension.md#defaults-and-limitations) a la documentación de la extensión de BI. |
| Alertas | Se ha añadido documentación para la funcionalidad [Alertas](/help/components/c-intelligent-alerts/intelligent-alerts.md) que ahora está disponible en Customer Journey Analytics. |
| Información adicional en la columna “Utilizado en” del administrador de métricas calculadas y del administrador de segmentos | La columna “Utilizado en” del [administrador de métricas calculadas](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=en) y del [administrador de segmentos](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=en) contiene las siguientes áreas nuevas de creación de informes: Report Builder y componentes ad hoc |
| **Agosto de 2024** | |
| Ejemplo de proyecto B2B | Se ha añadido un [caso de uso](/help/use-cases/b2b/example.md) que documenta cómo configurar y generar informes sobre datos B2B basados en el nivel de perfil (persona) en Customer Journey Analytics, usando la nueva funcionalidad [transformar conjuntos de datos para búsquedas B2B](/help/connections/transform-datasets-b2b-lookups.md). |
| Casos de uso de exportación de datos actualizados | Se han añadido ejemplos de consultas más detallados a [Servicio de consultas (Data Distiller) y exportar conjuntos de datos](/help/use-cases/data-export/queryservice-export-datasets.md) para ilustrar cómo aplicar correctamente la atribución entre sesiones mediante una ventana retrospectiva. |
| Datos de resumen | Se ha añadido documentación sobre [datos de resumen](/help/data-views/summary-data.md), [configuración del componente de grupo de datos de resumen](/help/data-views/component-settings/summary-data-group.md) y un [caso de uso de datos de resumen](/help/use-cases/data-views/summary-data.md). |
| **Julio de 2024** | |
| Se ha añadido información sobre las métricas calculadas rápidas | Se ha actualizado la información de [Métricas](/help/components/apply-create-metrics.md) para aclarar la diferencia entre las [métricas calculadas que se crean en el creador de métricas calculadas](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects) y las [que se crean como métricas calculadas rápidas dentro de un solo proyecto](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project). También se han añadido más detalles acerca de cómo se crean las métricas calculadas rápidas.<p>Las métricas calculadas que se crean en el creador de métricas calculadas están disponibles en la lista de componentes y se pueden aplicar a proyectos de toda la organización, mientras que las métricas calculadas que se crean como métricas calculadas rápidas solo están disponibles dentro del proyecto en el que se crearon.</p><p>También se ha actualizado la información de [Generar métricas](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md) para hacer aclaraciones similares.</p> |
| Función de deduplicación de campos derivados | Se ha añadido documentación sobre la función [deduplicar](/help/data-views/derived-fields/derived-fields.md#deduplicate) del campo derivado. |
| Mensajes de error comunes actualizados | Se han realizado actualizaciones menores de los [mensajes de error comunes](/help/analysis-workspace/workspace-faq/error-messages.md). |
| **Junio de 2024** | |
| Se ha actualizado el nombre del producto que hace referencia a las funciones de medios de streaming | Se han reemplazado las instancias de “Media Analytics” y “Medios de streaming” por el nombre “Complemento de la colección de medios de streaming&quot; al hacer referencia al conjunto de funciones de medios de streaming que recopilan datos de medios de streaming y los exponen en Analysis Workspace. <p>Estas actualizaciones están disponibles en toda la documentación de Customer Journey Analytics, así como en la [Documentación de la colección de medios de streaming](https://experienceleague.adobe.com/es/docs/media-analytics/using/media-overview).</p> |
| Vinculación basada en gráficos | Se ha actualizado y reestructurado la [documentación de vinculación](/help/stitching/overview.md) con la introducción de la vinculación basada en gráficos. |
| Asistente de IA | Se agregó [documentación](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant) en el Asistente de IA para Customer Journey Analytics. |
| Transformar el conjunto de datos para búsquedas B2B | Se ha añadido documentación sobre cómo admitir [búsquedas basadas en personas en datos B2B](/help/connections//transform-datasets-b2b-lookups.md) (incluidas cuentas, oportunidades, listas de marketing y campañas) mediante la transformación de conjuntos de datos de búsqueda B2B. |
| Funciones de campo derivadas y plantillas de función | Se ha añadido documentación sobre las funciones de campo derivadas adicionales ([Matemáticas](/help/data-views/derived-fields/derived-fields.md#math), [Siguiente o Anterior](/help/data-views/derived-fields/derived-fields.md#next-or-previous), y [Resumir](/help/data-views/derived-fields/derived-fields.md#summarize)) y [plantillas de función](/help/data-views/derived-fields/derived-fields.md#function-templates). |
| **Mayo de 2024** | |
| Integración de Target | Se ha añadido un [artículo a la sección de integración de Adobe](/help/integrations/at.md) sobre cómo integrar Target con Customer Journey Analytics. |
| Información necesaria al exportar informes de Customer Journey Analytics a Google Cloud Platform mientras se utilizan restricciones de directivas de la organización | Se ha añadido el identificador de organización de Google Cloud Platform propiedad de Adobe a la documentación de [Configuración de ubicaciones de exportación en la nube](/help/components/exports/cloud-export-locations.md) para exportar informes de Customer Journey Analytics a Google Cloud Platform. <p>Esta información solo es necesaria para las organizaciones que utilizan [Restricciones de política de organización](https://cloud.google.com/storage/docs/org-policy-constraints) en Google Cloud Platform.</p> |
| Documentación sobre la adición de componentes a proyectos | Se ha añadido información general sobre cómo [añadir distintos tipos de componentes a los proyectos en Analysis Workspace](/help/components/use-components-in-workspace.md). |
| Casos de uso de exportación de datos | Conjunto de nuevos artículos que describen [casos de uso de exportación de datos](/help/use-cases/data-export/overview.md) y cómo usar las funcionalidades de Experience Platform y Customer Journey Analytics para implementar estos casos de uso |
| Nueva documentación para actualizar de Adobe Analytics a Customer Journey Analytics | Para las organizaciones que actualizan de Adobe Analytics a Customer Journey Analytics, existen varias opciones de actualización y muchas consideraciones que se deben tener en cuenta según la implementación de Adobe Analytics actual y los objetivos a largo plazo de una organización.<p>Ya hay disponibles nuevos recursos de documentación para ayudarle a comprender mejor:</p><ul><li>Las distintas rutas de actualización existentes</li><li>Qué rutas de actualización están disponibles según la implementación de Adobe Analytics actual de una organización</li><li>Las ventajas y desventajas de cada ruta de actualización</li><li>Guía paso a paso para cada ruta de actualización</li><li>Consideraciones para administrar datos históricos</li><li>¡Y mucho más!</li></ul><p>[Introducción a la actualización a Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md).</p> |
| Se ha actualizado la documentación sobre intervalos de fechas personalizados | Capturas de pantalla y procedimientos actualizados relacionados con [intervalos de fechas de ejemplo](/help/components/date-ranges/custom-date-ranges.md) para que coincida con las características y el diseño actuales del producto. |
| Información general sobre Dimensions | Se ha añadido información sobre [dimensiones](/help/components/dimensions/overview.md). |
| Ejemplos de conectores de origen | Se han añadido ejemplos de conectores de origen que están disponibles al describir cómo [usar un conector de origen](/help/data-ingestion/sources.md#use-a-source-connector) para la ingesta de datos. |
| **Abril de 2024** | |
| Técnicas estadísticas de pronóstico | Se ha añadido un artículo que describe las [técnicas estadísticas utilizadas en el servicio de pronóstico](../analysis-workspace/c-forecast/statistics-forecasting.md). |
| Se ha añadido información que recomienda la exportación de tabla completa para dimensiones de alta cardinalidad | Se ha añadido una viñeta en [Prácticas recomendadas para dimensiones de alta cardinalidad](/help/components/dimensions/high-cardinality.md) para recomendar el uso de la exportación de tabla completa para dimensiones de alta cardinalidad. |
| Se ha añadido documentación sobre Subtítulos inteligentes en cuadros de resultados móviles | Los [subtítulos inteligentes](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions) pueden ayudar a los que no son analistas a dar un mayor sentido a sus datos sin la ayuda de analistas. |
| Nueva documentación sobre las funciones de Adobe Product Analytics | <ul><li>[Matriz de características](/help/guided-analysis/types/funnel.md)</li><li>[Retención](/help/guided-analysis/types/retention.md) mejorada</li><li>[Perspectivas mejoradas en el embudo](/help/guided-analysis/types/funnel.md)</li><li>Comparación de eventos dentro de un solo paso de embudo</li></ul> |
| **Marzo de 2024** | |
| La información de uso relativa a la columna “Utilizado en” solo está disponible a partir de septiembre de 2023. | Se ha aclarado que la información de uso relativa a la columna **Utilizado en** en la [página de destino de proyectos](/help/getting-started/landing.md) solo se remonta hasta septiembre de 2023. |
| Se ha añadido documentación sobre la mejora de los permisos para componentes de Workspace solo de proyecto | Si comparte un proyecto con otros usuarios, esos usuarios pueden editar [segmentos rápidos](/help/components/segments/seg-quick.md) y otros componentes solo de proyecto incrustados en el proyecto compartido. |
| **Febrero de 2024** | |
| Actualizaciones de la documentación sobre proyectos compartidos | Se ha añadido información sobre cómo [ver proyectos que se han compartido con usted](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you).<p>También se ha simplificado la información sobre [uso compartido de proyectos individuales o múltiples](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role).</p> |
| Se han añadido requisitos de permisos para cargar archivos en Azure SAS y Azure RBAC al configurar las ubicaciones de exportación a la nube | Se han añadido requisitos exactos de permisos para subir archivos a Azure SAS y Azure RBAC al [configurar cuentas de exportación a la nube](/help/components/exports/cloud-export-accounts.md) y [configurar ubicaciones de exportación a la nube](/help/components/exports/cloud-export-locations.md). |
| Se han añadido requisitos de permiso para cargar archivos en los bloques de ARN de la función Amazon S3 y GCP al configurar ubicaciones de exportación en la nube | Se han añadido requisitos de permiso exactos para cargar archivos en los bloques de ARN de la función Amazon S3 y Google Cloud Platform al [configurar ubicaciones de exportación en la nube](/help/components/exports/cloud-export-locations.md). |
| Se ha aclarado que los administradores de productos siempre tienen acceso para exportar tablas completas | Se han realizado los siguientes cambios para aclarar que los usuarios asignados a la función Administrador de productos tienen acceso para exportar tablas completas desde Analysis Workspace de forma predeterminada: <ul><li>Se ha añadido una nueva viñeta a [Permisos predeterminados del administrador de productos](/help/technotes/access-control.md#product-admin-default-permissions).</li><li>Se ha añadido una nota bajo los [requisitos mínimos para exportar tablas completas a la nube](/help/analysis-workspace/export/export-cloud.md#minimum-requirements).</li></ul> |
| Se ha aclarado que los segmentos se vuelven a crear durante la migración de componentes desde Adobe Analytics | En la [Guía del usuario para usuarios de Adobe Analytics](/help/getting-started/aa-to-cja-user.md), se aclaró que los segmentos se vuelven a crear automáticamente en Adobe Analytics como parte del proceso de migración de componentes y no es necesario volver a crearlos manualmente. |
| Detalles de registros omitidos | Se ha añadido documentación sobre la funcionalidad de detalles de registros omitidos en Conexiones. Consulte [Detalles de conexión](../connections/manage-connections.md#connection-details) para obtener más información. |
| **Enero de 2024** | |
| Previsión | Se ha añadido documentación sobre [previsión](../analysis-workspace/c-forecast/forecasting.md), la nueva funcionalidad de Analysis Workspace que permite prever una métrica estándar o calculada con cualquier granularidad de tiempo admitida (por hora, diario, semanal, mensual y anual) para tablas de forma libre y gráficos de líneas. |
| Se ha actualizado la documentación para añadir cuentas y ubicaciones al exportar tablas completas | Se ha actualizado la documentación para reflejar actualizaciones menores de la interfaz al configurar una nueva cuenta o ubicación al [exportar tablas completas desde Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace).<p>Ahora hay disponible una nueva opción [!UICONTROL **Añadir cuenta**] en el menú desplegable [!UICONTROL **Cuenta**]. La opción [!UICONTROL **Añadir ubicación**] que antes estaba disponible como un botón junto al menú desplegable [!UICONTROL **Nombre de ubicación**] ya está disponible en el propio menú. |
| Nueva información de migración de componentes al migrar desde Adobe Analytics | Se ha añadido información a [Evolución desde Adobe Analytics](/help/getting-started/aa-to-cja.md) que hace referencia a las nuevas capacidades de [migración de componentes](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html?lang=es) que se documentan en la Guía de administración de Adobe Analytics. |
| Se ha aclarado que cierta información solo está disponible para administradores | Se ha añadido información para indicar que las columnas “Último uso” y “Utilizado en” que se describen en [Administrador de métricas calculadas](/help/components/calc-metrics/cm-workflow/cm-manager.md) y [Administrador de segmentos](/help/components/segments/seg-manage.md) solo están disponibles para los administradores del sistema. |
| Permisos necesarios para exportar conjuntos de datos | Se ha añadido información que explica los [permisos necesarios](/help/technotes/access-control.md) para exportar conjuntos de datos a destinos de nube. |
| Administrar conexiones | Se ha actualizado el artículo [Administrar conexiones](../connections/manage-connections.md), basado en los comentarios de los clientes. |
| Campos derivados | Se ha añadido un resumen de la función [limitaciones](/help/data-views/derived-fields/derived-fields.md#limitations) y una explicación sobre cómo determinar el número de [operadores](/help/data-views/derived-fields/derived-fields.md#operators) utilizados en una función. |

{style="table-layout:auto"}


## 2023

| Función | Descripción |
| --- | --- |
| **Diciembre de 2023** | |
| Centros de datos | Se añadió un artículo sobre [ubicaciones de alojamiento](../technotes/data-centers.md) de Customer Journey Analytics. |
| Mecanismos de protección | Se ha añadido el artículo en el que se recogen las [protecciones](../technotes/guardrails.md) de Customer Journey Analytics. |
| Actualizaciones de conversión de moneda | Se ha aclarado la documentación sobre cómo [configurar la conversión de moneda](/help/data-views/component-settings/format.md). |
| Actualizaciones en la documentación de Detección de anomalías | Anteriormente, la documentación de Detección de anomalías se encontraba en una sección sobre Analista virtual. Se han realizado los siguientes cambios: <ul><li>El término Analista virtual se ha eliminado de la documentación.</li><li>La sección sobre [Detección de anomalías](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md) se ha movido directamente debajo de la sección Analysis Workspace.</li></ul> |
| **Octubre de 2023** | |
| Usar un campo derivado para establecer metas/objetivos | Se ha añadido un artículo de [caso de uso](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) que ilustra cómo usar campos derivados para establecer metas/objetivos e informar sobre estos. |
| Exportar tablas completas a la nube | Se ha añadido documentación sobre la exportación de tablas completas con millones de filas de Workspace a destinos de nube. <p>La exportación de tablas completas ofrece un envío único o programado de tablas de datos diseñadas en Workspace con soporte para hasta cinco desgloses, cinco métricas, segmentos y métricas calculadas, todo en una tabla concatenada. Es la evolución de los informes de Data Warehouse en Adobe Analytics, con muchas funciones nuevas y a menudo solicitadas que no están disponibles en Data Warehouse en la actualidad.</p><p>Para obtener más información, consulte [Exportar informes de Customer Journey Analytics a la nube](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=es). |
| Administrador de actividades de creación de informes | Se ha añadido documentación para el Administrador de actividades de creación de informes. <p>El Administrador de actividades de creación de informes permite ver la capacidad de creación de informes de cada grupo de informes de su organización. Proporciona a los administradores una visibilidad detallada del consumo de creación de informes para diagnosticar y corregir fácilmente los problemas de capacidad durante las horas de mayor actividad de creación de informes.</p> <p>Se han añadido los siguientes artículos nuevos:<ul><li>[Información general sobre el administrador de actividades de creación de informes](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[Ver actividad de creación de informes en el Administrador de actividades de creación de informes](/help/reporting-activity-manager/reporting-activity.md)</li><li>[Cancelar solicitudes en el Administrador de actividades de creación de informes](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| Nuevas columnas en páginas de administración | Se han documentado nuevas columnas que ahora están disponibles en el [Administrador de métricas calculadas](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=es) y en el [Administrador de filtros](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=es). |
| Comparación con Adobe Analytics | Se ha agregado una [página de información general](../getting-started/aa-vs-cja/overview.md) como introducción para comparar y comprender las diferencias entre Customer Journey Analytics y Adobe Analytics. |
| Funcionalidad adicional de campos derivados | Documentación actualizada para la nueva función de [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup). |
| **Septiembre de 2023** | |
| Estructura actualizada de los artículos del panel Tiempo empleado en la reproducción de medios | Se ha eliminado la carpeta denominada Tiempo empleado en la reproducción de medios y se ha combinado el contenido de la carpeta en un solo artículo: [Panel Tiempo empleado en la reproducción de medios](/help/analysis-workspace/c-panels/media-playback-time-spent.md). <p>Este cambio está más en línea con la documentación de otros paneles.</p> |
| Funcionalidad adicional de campos derivados | Documentación actualizada para las nuevas funciones [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) y [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) y para las funcionalidades CSV adicionales agregadas a la función [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify). |
| Recopilación de datos regionales | Actualizado [FAQ](../getting-started/cja-faq.md#12-regional-data-collection) con información sobre la recopilación de datos regionales al utilizar Customer Journey Analytics. |
| **Agosto de 2023** | |
| Panel Tiempo invertido en la reproducción de medios | Contenido actualizado del [Panel Tiempo invertido en la reproducción de medios](/help/analysis-workspace/c-panels/media-playback-time-spent.md) para mejorar la legibilidad. |
| Mejoras de Report Builder | Contenido actualizado de [Programación de libros](/help/report-builder/schedule-reportbuilder.md) para proporcionar información para descargar tareas programadas. Contenido actualizado de [Creación de un bloque de datos](/help/report-builder/create-a-data-block.md) para proporcionar información sobre el uso de Fecha de inicio como dimensión. |
| Se ha movido contenido sobre la gestión de proyectos programados | Se ha creado un nuevo artículo en la Guía de componentes de Analytics llamado [Proyectos programados](/help/components/scheduled-projects-manager.md). Este contenido se encontraba anteriormente en [Programar proyectos](/help/analysis-workspace/export/t-schedule-report.md) en la Guía de herramientas de Analytics. |
| Compatibilidad con las funciones de Adobe Customer Journey Analytics | Se ha añadido más información en la tabla *Compatible de una nueva forma* sobre las funcionalidades de la definición de sesiones en Customer Journey Analytics en comparación con Adobe Analytics. [Más información](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Evolución desde Adobe Analytics | Se ha actualizado la sección *reconfiguración de canales de marketing* con una referencia a la plantilla de función de canales de marketing de Campos derivados. [Más información](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| Guías de inicio rápido de ingesta de datos para aplicaciones móviles y otras plataformas | Se han añadido guías de inicio rápido de ingesta de datos adicionales que describen cómo ingerir y utilizar datos de aplicaciones móviles u otras plataformas (como aplicaciones de escritorio, juegos en consolas, aplicaciones en decodificadores y dispositivos de IoT) en Customer Journey Analytics. [Más información](../data-ingestion/data-ingestion.md) |
| **Julio de 2023** | |
| Configuración de sesión | Se ha añadido un tema a esta configuración de vista de datos. [Más información](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics es una nueva forma de interactuar con los datos y las perspectivas en canales múltiples en Customer Journey Analytics. Estas nuevas funcionalidades permiten a los equipos de productos autogestionar datos y perspectivas sobre su experiencia con el producto mediante flujos de trabajo de [análisis guiados.](/help/guided-analysis/overview.md) |
| Campos derivados | Un [campo derivado](/help/data-views/derived-fields/derived-fields.md) permite definir manipulaciones de datos (a menudo complejas) sobre la marcha, mediante un generador de reglas personalizable. |
| Compatibilidad de búsqueda ampliada para datos de perfil y búsqueda | Proporciona la posibilidad de añadir conjuntos de datos como búsquedas de campos dentro de conjuntos de datos de perfil o de búsqueda. Anteriormente, solo se admitían conjuntos de datos de eventos. [Más información](/help/connections/create-connection.md) |
| Mejoras de Report Builder | <ul><li>[Filtre desde la celda para varios bloques de datos](/help/report-builder/select-data-view.md)</li><li>[Muestre y oculte encabezados de fila y columna](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=es#build-the-data-block)</li></ul> |
| Búsquedas geográficas de Edge Network | [Configuración de secuencia de datos](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=es) muestra un servicio de búsqueda geográfica que proporciona datos geográficos unificados. |
| **Junio de 2023** | |
| Vinculación y análisis en canales múltiples | En previsión de los próximos cambios para habilitar la vinculación y aclarar mejor cómo se puede elevar el análisis entre canales mediante la vinculación, la documentación relacionada con la funcionalidad de Análisis entre canales se edita para hacer referencia a [análisis en canales múltiples](../use-cases/cross-channel/cross-channel.md) como la capacidad de Customer Journey Analytics y el caso de uso, y [Vinculación](../stitching/overview.md) como una funcionalidad importante para lograrlo. |
| Acceso de Power BI y Tableau a vistas de datos de Customer Journey Analytics | La extensión BI de Customer Journey Analytics habilita el acceso SQL a las vistas de datos que ha definido en Customer Journey Analytics. [Más información](/help/data-views/bi-extension.md) |
| Vistas de datos de Adobe Journey Optimizer | Las personas administradoras de Customer Journey Analytics tienen acceso a algunas vistas de datos adicionales en Customer Journey Analytics, tituladas &quot;Vista de datos de AJO (nombre de zona protegida)&quot;. [Más información](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration). |
| Conversión de moneda | Documentación actualizada para compatibilidad de [conversión de moneda](../data-views/component-settings/format.md#currency). |
| Actualizaciones de métricas calculadas | Se han introducido las siguientes actualizaciones en la documentación de las métricas calculadas para alinearla con la funcionalidad actual de Customer Journey Analytics: <ul><li>Se ha actualizado la lista de [métricas calculadas predeterminadas](/help/components/calc-metrics/default-calcmetrics.md) disponible en Customer Journey Analytics</li><li>Capturas de pantalla y procedimientos actualizados en varios artículos de métricas calculadas </li></ul> |
| **Mayo de 2023** | |
| Documentación sobre vinculación profunda (aplicación móvil) | Permite a los usuarios enviar vínculos a cuadros de resultados que los llevarán directamente al cuadro de resultados de la aplicación. [Más información](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=es#share-scorecards-using-a-shareable-link) |
| Documento sobre “Selección de vista de datos de la celda” en Report Builder | Esta función permite a los usuarios seleccionar la vista de datos para un bloque de datos de una celda. [Más información](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=es) |
| Documentación sobre la actualización de la pantalla de inicio de la aplicación de paneles de Analytics (aplicación móvil) | La nueva pantalla de inicio actualizada le permite ver todos los cuadros de resultados en una lista consolidada de cuadros de resultados. [Más información](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=es#use-dashboards) |
| Actualización de optimización | Artículo actualizado sobre [Optimización del rendimiento de Customer Journey Analytics](/help/technotes/optimizing-performance.md) |
| Información general de Analysis Workspace | Se ha actualizado la [información general de Analysis Workspace](/help/analysis-workspace/home.md) para incluir información más general y vínculos a contenido relevante. |
| Crear proyectos | Se ha creado un nuevo artículo que explica en detalle cómo [Crear proyectos](/help/analysis-workspace/build-workspace-project/create-projects.md) en Analysis Workspace. |
| Ordenar componentes en el carril izquierdo | Se ha añadido información acerca de la ordenación de la lista de componentes en el carril izquierdo.Consulte Búsqueda, Filtrar y ordene la sección &quot;lista de componentes&quot; en [Información general sobre componentes](/help/components/overview.md). |
| Eliminación de filas que contienen dimensiones dinámicas de una tabla de forma libre | Se ha añadido información acerca de cómo eliminar rápidamente filas específicas que contienen dimensiones dinámicas mediante el icono x. Consulte la sección &quot;Excluir rápidamente filas específicas de una tabla&quot; en [Filtrado y ordenación de tablas](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). |
| Botón para añadir una visualización dentro de un panel | Se ha agregado información sobre un nuevo botón en la parte inferior de cada panel en Analysis Workspace que le permite agregar rápidamente una visualización. Consulte la sección “Adición de visualizaciones a un panel” en [Información general sobre visualizaciones](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md). |
| Documentación sobre pies de ilustración inteligentes | Enriquezca las historias para los usuarios con resúmenes en lenguaje natural de una visualización de [Línea](/help/analysis-workspace/visualizations/intelligent-captions.md). |
| Campos derivados | Documentación añadida para la funcionalidad de [campos derivados](../data-views/derived-fields/derived-fields.md). |
| **Abril de 2023** |  |
| Vídeo sobre el uso de segmentos como dimensiones | Se ha actualizado el vídeo sobre el uso de segmentos como dimensión. <p>Este vídeo está vinculado desde la página [Crear segmentos](/help/components/segments/seg-create.md).</p> <p>A continuación se muestra un vínculo directo al vídeo: [Usar segmentos como dimensiones en Analysis Workspace](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=es).</p> |
| Documentación del segmento | Se ha añadido un artículo sobre el uso del [Generador de segmentos](/help/components/segments/seg-builder.md). <p>Documentación optimizada en [Crear segmentos](/help/components/segments/seg-create.md) e [Información general sobre segmentación](/help/components/segments/seg-overview.md).</p> |
| Actualización de la documentación del panel Experimentación | Se ha añadido una sección en [interpretación de dimensiones no aleatorias](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=es#non-randomized). |
| Segmentos de proyecto (segmentos ad hoc y rápidos) | Se ha optimizado la documentación acerca de los segmentos del proyecto y se ha eliminado la información duplicada. Los pasos para crear segmentos ad hoc ahora se combinan con los pasos para [crear segmentos rápidos](/help/components/segments/seg-quick.md). |
| **Marzo de 2023** | |
| Integración de datos de gestión de decisiones | Se ha añadido contenido que explica cómo [integrar datos de administración de decisiones de Adobe Journey Optimizer en Customer Journey Analytics](/help/integrations/ajo-od.md). |
| Creación de historias de datos en cuadros de resultados móviles | Una [historia de datos](/help/mobile-app/create-scorecard.md#create-data-stories) es una colección de puntos de datos de apoyo, contexto empresarial y métricas relacionadas creada en torno a un tema o métrica central. |
| Compatibilidad de funciones actualizadas | [Compatibilidad con funciones de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) actualizada con una tabla de funciones disponibles en Customer Journey Analytics, pero no disponibles ni admitidas en AA. |
| Métricas calculadas predeterminadas | Se ha añadido contenido que explica las [métricas calculadas predeterminadas que proporciona Adobe](/help/components/calc-metrics/default-calcmetrics.md). |
| Diccionario de datos | <p>Se agregó nueva documentación para el diccionario de datos, incluida [Información general](/help/components/data-dictionary/data-dictionary-overview.md), [Visualización](/help/components/data-dictionary/view-data-dictionary.md), [Edición](/help/components/data-dictionary/edit-entries-data-dictionary.md) y [Monitorización](/help/components/data-dictionary/monitor-data-dictionary-health.md) del diccionario de datos.</p><p>La información de [Adición de descripciones de componentes](/help/components/add-component-descriptions.md) se ha actualizado para tener en cuenta la funcionalidad del diccionario de datos.</p> |
| Uso compartido de vínculos para proyectos (no se requiere inicio de sesión) | <p>Se ha actualizado la documentación existente para explicar cómo compartir un vínculo de solo lectura de un proyecto con personas que no tienen acceso a Analysis Workspace.</p> <p>La documentación de usuario actualizada incluye el [Uso compartido de proyectos](/help/analysis-workspace/curate-share/share-projects.md) y la [Creación de vínculos que se pueden compartir](/help/analysis-workspace/curate-share/shareable-links.md).</p> <p>Se han añadido opciones para administradores a [Preferencias](/help/analysis-workspace/user-preferences.md).</p> |
| **Febrero de 2023** | |
| Comparar soluciones de Customer Journey Analytics con las soluciones de BI | Nuevo documento sobre una [comparación](../getting-started/cja-vs-bi.md) de Customer Journey Analytics con las soluciones típicas de BI. |
| Actualización de la documentación de Audiences | Nueva sección sobre [consideraciones de latencia](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=es#latency). |
| Actualización de la documentación de Audiences | Después de crear un público, Adobe crea un segmento de streaming de Experience Platform [&#x200B; para cada nuevo público de Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=es#after-audience-created). |
| Calendarios e intervalos de fechas del Espacio de trabajo | Se ha actualizado el contenido para describir intervalos de fechas relativos, actualizaciones de cálculo de fórmula y cambios en la IU del calendario. Consulte [Acerca de los intervalos de fechas relativos del panel](/help/components/date-ranges/overview.md#custom-date-ranges). |
| Cuadros de resultados móviles | Nueva sección de documentación para describir cómo mostrar y ocultar intervalos de fechas de comparación. Consulte [Mostrar intervalos de fechas de comparación](/help/mobile-app/create-scorecard.md#show-comparison-dates) en Customer Journey Analytics. |
| **Enero de 2023** | |
| Filtrado y ordenación de tablas | Se ha actualizado el contenido (incluyendo procedimientos y explicaciones de las opciones disponibles) en el artículo [Filtrado y ordenación de tablas](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). Se ha cambiado el nombre de este artículo de “Paginación, filtrado y ordenación de tablas”. |
| Guías de inicio rápido sobre la ingesta de datos | Nueva sección de documentación sobre la [ingesta y uso de datos](/help/data-ingestion/data-ingestion.md) en Customer Journey Analytics. |
| Carpetas de Workspace | Páginas específicas para la [administración de carpetas](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md). |
| Preferencias de usuario de Workspace | Muchas preferencias de usuario adicionales están ahora disponibles en [Preferencias](/help/analysis-workspace/user-preferences.md). |
| Guardado automático para proyectos de Workspace | Contenido actualizado para incluir la funcionalidad de guardado automático en [Guardar proyectos](/help/analysis-workspace/build-workspace-project/save-projects.md). |
| Página de destino | Nuevas actualizaciones de la página de destino [página de destino](/help/getting-started/landing.md). |
| Programar libros de trabajo | Página dedicada para describir cómo [Programar Workbooks](/help/report-builder/schedule-reportbuilder.md) en Report Builder. |
| Soporte para matrices de objetos de conjuntos de datos de perfil y búsqueda | [Usar matrices de objetos](/help/use-cases/object-arrays.md) e [Ingesta de públicos de Adobe Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md) actualizados para reflejar la compatibilidad de matrices de objetos para conjuntos de datos de perfil y búsqueda. |

{style="table-layout:auto"}

## 2022

| Fecha | Actualizar descripción |
| --- | --- |
| **Diciembre de 2022** |  |
| 16 de diciembre de 2022 | Nuevo tema sobre la [administración del uso de los datos de Customer Journey Analytics](/help/technotes/estimate-usage.md). |
| **Octubre de 2022** | |
| Octubre de 2022 | Tema nuevo en [protección de contraseña de proyectos programados](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=es#password). Esta función es compatible con [Preparación para HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html?lang?=es). |
| Octubre de 2022 | Tema nuevo en [Claves administradas por el cliente](/help/privacy/cmk.md). Esta función es compatible con [Preparación para HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html?lang?=es). |
| Octubre de 2022 | Tema nuevo sobre [Registro de auditoría de Customer Journey Analytics](/help/privacy/audit-log.md). |
| Octubre de 2022 | Tema nuevo sobre la visualización [Resumen de métricas clave](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=es). |
| Octubre de 2022 | Nueva sección sobre [funcionalidad de fecha y hora en las vistas de datos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=es#date) |
| Octubre de 2022 | Aplicación móvil: Tema nuevo sobre [vistas de detalles personalizadas](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=es#view-detail-slides). |
| Octubre de 2022 | Actualizaciones del tema [Soporte de funciones de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| **Septiembre de 2022** | |
| Septiembre de 2022 | Nuevo caso de uso en [Migración de datos de Google Analytics a Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md). |
| Septiembre de 2022 | Tema nuevo acerca de los [Gráficos combinados](/help/analysis-workspace/visualizations/combo-charts.md) en Workspace. |
| Septiembre de 2022 | Tema nuevo acerca del [Panel de experimentación](/help/analysis-workspace/c-panels/experimentation.md) en Workspace. |
| **Agosto de 2022** | |
| Agosto de 2022 | Artículo de Adobe Experience Platform sobre [compatibilidad entre regiones para el conector de origen de Analytics](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=es). |
| Agosto de 2022 | Artículo actualizado de forma significativa sobre [control de acceso de Customer Journey Analytics](/help/technotes/access-control.md). |
| Agosto de 2022 | Nuevo artículo sobre [Compatibilidad con Customer Journey Analytics para etiquetas y políticas de gobernanza de datos](/help/data-views/data-governance.md). |
| Agosto de 2022 | Nuevo artículo sobre [comparación de la terminología de los datos de Analytics obtenidos a través del conector de origen de Analytics](/help/getting-started/aa-vs-cja/terminology.md). |
| Agosto de 2022 | Nueva documentación sobre [publicación de públicos en el Perfil del cliente en tiempo real](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=es). |
| **Julio de 2022** | |
| Julio de 2022 | Documentación del [Panel Tiempo invertido en la reproducción de medios](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=es). |
| Julio de 2022 | Documentación del [Panel de visualizadores simultáneos de medios.](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=es) |
| Julio de 2022 | Documentación de creación de informes de [Primera sesión](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=es#new-repeat). |
| **Junio de 2022** | |
| Junio de 2022 | Nuevo artículo sobre [AAID, ECID, AACUSTOMID y el conector de origen de Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=es) |
| Junio de 2022 | Nuevo artículo sobre las [reglas de procesamiento de Adobe Analytics, VISTA y clasificaciones frente a la preparación de datos para el conector de origen de Analytics](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md). |
| Junio de 2022 | Nuevo artículo sobre [entornos de creación de informes virtuales y entornos de zona protegida](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md). |
| Junio de 2022 | Nuevo artículo sobre [comparación del procesamiento de datos entre las funciones de creación de informes de Adobe Analytics y Customer Journey Analytics](/help/getting-started/aa-vs-cja/data-processing-comparisons.md). |
| Junio de 2022 | Nuevo artículo sobre [combinación de grupos de informes con distintos esquemas](/help/use-cases/aa-data/combine-report-suites.md). |
| Junio de 2022 | Nuevo artículo sobre [compartir anotaciones en cuadros de resultados móviles](/help/components/annotations/mobile-annotations.md). |
| Junio de 2022 | Nuevo artículo sobre [Analytics Labs en Customer Journey Analytics](/help/labs/labs.md). |
| Junio de 2022 | Nueva sección sobre [compatibilidad con campos numéricos como claves de búsqueda y valores de búsqueda](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=es#numeric). |
| Junio de 2022 | Actualizaciones de [Flujo de trabajo de visualización de flujo](/help/analysis-workspace/visualizations/c-flow/create-flow.md). |
| **Mayo de 2022** | |
| Mayo de 2022 | Artículo actualizado de forma significativa sobre [creación de conexiones](/help/connections/create-connection.md) en Customer Journey Analytics. |
| Mayo de 2022 | Nuevo artículo sobre cómo [administrar bloques de datos en Report Builder de Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=es). |
| Mayo de 2022 | Nuevo artículo sobre la [ingesta de públicos de Adobe Experience Platform en Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| **Abril de 2022** | |
| Abril de 2022 | Documentación sobre [subcadenas de dimensión](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=es). |
| Abril de 2022 | Nueva [Guía del usuario de Customer Journey Analytics para usuarios de Adobe Analytics](/help/getting-started/aa-to-cja-user.md). |
| **Marzo de 2022** | |
| Marzo de 2022 | Nueva [Documentación de API de anotaciones de Customer Journey Analytics](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| Marzo de 2022 | Nueva documentación sobre [anotaciones en Workspace](/help/components/annotations/overview.md). |
| Marzo de 2022 | Contenido actualizado de forma significativa en el [cálculo del tamaño de la conexión](/help/getting-started/cja-faq.md). |
| **Febrero de 2022** | |
| Febrero de 2022 | Una nueva guía para administradores que se trasladan de Adobe Analytics a Customer Journey Analytics: [Evolución de Adobe Analytics a Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=es) |
| **Enero de 2022** | |
| Enero de 2022 | Nuevo caso de uso para [Uso de dimensiones y métricas de enlace en Customer Journey Analytics](/help/use-cases/data-views/binding-dimensions-metrics.md) |
| Enero de 2022 | Se ha añadido nueva documentación de funciones en [enlace de dimensiones y métricas](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=es#binding-dimension) y en configuración de asignación [[!UICONTROL Conocido por primera vez] y [!UICONTROL Último conocido]](/help/data-views/component-settings/persistence.md#allocation-settings) |
| Enero de 2022 | Nuevo artículo sobre la [comparación de los datos de Adobe Analytics con los datos de Analytics en Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=es) |

{style="table-layout:auto"}

## 2021

| Fecha | Actualizar descripción |
| --- | --- |
| **Noviembre de 2021** | |
| Noviembre de 2021 | Documentación actualizada para [[!UICONTROL Registros omitidos]](/help/connections/manage-connections.md) en la página Detalles de conexiones. |
| **Octubre de 2021** | |
| Octubre de 2021 | Documentación para [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=es#) en Customer Journey Analytics. |
| Octubre de 2021 | Documentación de API de [Registro de auditoría](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) de Customer Journey Analytics |
| Octubre de 2021 | [Visualizaciones para paneles de Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=es#apply-visualizations) documentadas |
| Octubre de 2021 | Doc para la ventana móvil para la [retención de datos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=es#set-rolling-window-for-connection-data-retention) [!UICONTROL de Conexión]. |
| **Septiembre de 2021** | |
| Septiembre de 2021 | Doc de [Anulación de duplicación de métricas](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=es) |
| Septiembre de 2021 | [Compatibilidad con el horario de verano para la creación de informes](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=es#calendar) |
| Septiembre de 2021 | Documentación de [Calendarios de clientes](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=es#calendar) |
| Septiembre de 2021 | Documentación de [Campos booleanos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=es) |
| Septiembre de 2021 | Se ha desglosado la configuración de componentes en vistas de datos en archivos individuales:<ul><li>Información general sobre la configuración de [[!UICONTROL componentes]](/help/data-views/component-settings/overview.md)</li><li>Configuración de componentes de [[!UICONTROL atribución]](/help/data-views/component-settings/attribution.md)</li><li>Configuración de los componentes de [[!UICONTROL comportamiento]](/help/data-views/component-settings/behavior.md)</li><li>Configuración de componentes de [[!UICONTROL formato]](/help/data-views/component-settings/format.md)</li><li>Configuración de componentes de [[!UICONTROL Incluir/excluir]](/help/data-views/component-settings/include-exclude-values.md)</li><li>Configuración de componentes de [[!UICONTROL anulación de deduplicación de métricas]](/help/data-views/component-settings/metric-deduplication.md)</li><li>Sin configuración de componentes de [[!UICONTROL valor]](/help/data-views/component-settings/no-value-options.md)</li><li>Configuración de componentes de [[!UICONTROL persistencia]](/help/data-views/component-settings/persistence.md)</li><li>Configuración de componentes de [[!UICONTROL bloque de valores]](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| Septiembre de 2021 | Nueva sección sobre las [implicaciones de la combinación de grupos de informes](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html?lang=es#6.-considerations-when-merging-report-suites-in-cja) en Customer Journey Analytics. |
| **Agosto de 2021** | |
| Agosto de 2021 | Nueva sección sobre la experiencia de [Conexiones](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=es) mejorada en Customer Journey Analytics. |
| Agosto de 2021 | Nueva sección sobre la [distinción entre mayúsculas y minúsculas en las dimensiones de vista de datos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=es#configure-behavior-settings). |
| **Junio de 2021** | |
| Junio de 2021 | Nueva documentación sobre [versiones anteriores del proyecto](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=es#previous-version) en Workspace. |
| **Abril de 2021** | |
| Abril de 2021 | Nuevo tema sobre [persistencia](/help/data-views/component-settings/persistence.md). |
| Abril de 2021 | Nueva documentación sobre la compatibilidad con proyectos programados en Workspace. |
| Abril de 2021 | Temas nuevos sobre la experiencia [Vistas de datos mejorada](/help/data-views/data-views.md). |
| Abril de 2021 | Temas nuevos sobre [ingesta de datos de Google Analytics](/help/use-cases/third-party/ga/overview.md) y [análisis de esos datos](/help/use-cases/third-party/ga/report.md). |
| Abril de 2021 | Se ha añadido un tema sobre [informes programados](/help/analysis-workspace/export/t-schedule-report.md) en Workspace. |
| Abril de 2021 | Tema nuevo sobre [dimensiones de alta cardinalidad en Customer Journey Analytics](/help/components/dimensions/high-cardinality.md). |
| **Marzo de 2021** | |
| Marzo de 2021 | Se ha añadido un tema sobre la compatibilidad con [Paneles de Analytics](/help/mobile-app/home.md) (aplicación móvil). |
| Marzo de 2021 | Nuevo tema sobre [preferencias de usuario](/help/analysis-workspace/user-preferences.md) en Workspace. |
| **Febrero de 2021** | |
| Febrero de 2021 | Nuevo tema sobre el uso de [dimensiones del canal de marketing en Adobe Experience Platform](/help/use-cases/aa-data/marketing-channels.md). |
| Febrero de 2021 | Publicada la nueva documentación de la [API de Customer Journey Analytics](https://www.adobe.io/cja-apis/docs/). |
| **Enero de 2021** | |
| Enero de 2021 | Nuevo tema sobre [agregar búsquedas estándar al conjunto de datos](/help/connections/standard-lookups.md). |

{style="table-layout:auto"}

## 2020

| Fecha | Actualizar descripción |
| --- | --- |
| 13 de noviembre de 2020 | Nuevos temas sobre [Análisis en canales múltiples](/help/stitching/overview.md), que le permite volver a escribir el ID de persona de un conjunto de datos y permite una combinación perfecta de varios conjuntos de datos. |
| 13 de noviembre de 2020 | Se ha añadido un nuevo caso de uso en [importación de centro de llamadas y datos web](/help/use-cases/cross-channel/call-center.md). |
| 10 de noviembre de 2020 | Se ha añadido una sección sobre las implicaciones de eliminar componentes de datos en las [preguntas frecuentes](/help/getting-started/cja-faq.md). |
| 2 de noviembre de 2020 | Actualizaciones a la página [compatibilidad con funciones de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| Noviembre de 2020 | Se ha agregado contenido en [eliminando las limitaciones de relleno](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=es#backfill-historical-data) para las conexiones. |
| 7 de octubre de 2020 | Se ha añadido un tema sobre [conjuntos de datos de evento combinados](/help/connections/combined-dataset.md). |
| 15 de septiembre de 2020 | Se ha añadido un tema sobre [ingesta de datos](/help/data-ingestion/data-ingestion.md). |
| 2 de septiembre de 2020 | Se ha actualizado la sección sobre [permisos de usuario](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=es). |
| Julio de 2020 | Se ha añadido información sobre la [opción de mapa de identidad para ID de persona](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=es). |
| Julio de 2020 | Se ha añadido un nuevo tema sobre [matrices de objetos](/help/use-cases/object-arrays.md) o jerarquías de datos. |
| 14 de abril de 2020 | Actualizaciones de la IU más reciente en el tema [Crear conexiones](/help/connections/create-connection.md). |
| 27 de febrero de 2020 | Actualizaciones a la [compatibilidad con funciones de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) |
| Diciembre de 2019 | Primer borrador de la documentación de Customer Journey Analytics |

{style="table-layout:auto"}
