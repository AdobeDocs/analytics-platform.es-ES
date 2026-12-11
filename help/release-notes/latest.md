---
title: Notas de la versión actuales de Customer Journey Analytics
description: Vea las notas de la versión más recientes de Customer Journey Analytics, incluidas las nuevas funciones, los problemas solucionados y las versiones pospuestas para el periodo actual.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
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
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# Notas de la versión actuales de Customer Journey Analytics (de octubre a diciembre de 2026)

**Última actualización**: 11 de diciembre de 2026

Estas notas de la versión abarcan el período de la versión de octubre a diciembre de 2026. Las versiones de Adobe Customer Journey Analytics operan en un [modelo de entrega continua](releases.md), que permite un enfoque más escalable y gradual de la implementación de funciones. Por lo tanto, estas notas de la versión se actualizan varias veces al mes. Compruébelas regularmente.

## Funciones nuevas o actualizadas

| Función y descripción | [Inicio del despliegue](releases.md) | [Disponibilidad general](releases.md) |
| -----------|-----------|-----------|
| **Permiso de solo lectura para el servidor MCP de Customer Journey Analytics**<br/> Los administradores ahora pueden dar a los usuarios acceso de solo lectura al servidor MCP de Customer Journey Analytics. El nuevo elemento de permiso [!UICONTROL Acceso de solo lectura MCP] proporciona a los usuarios acceso a todas las herramientas de solo lectura, sin permitirles crear proyectos, segmentos o métricas calculadas.<p>Se cambió el nombre del elemento de permiso [!UICONTROL MCP Access] actual a [!UICONTROL MCP Full Access]. Los usuarios con este permiso mantienen el acceso a todas las herramientas, incluidas las que crean, cambian o eliminan componentes.</p><p>Para obtener más información, consulte [Configurar permisos](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) en la documentación del servidor MCP de Customer Journey Analytics.</p> | | 6 de octubre de 2026 |
| **Analizar las experiencias de los clientes LLM en Analysis Workspace con Conversation Insights**<br/> Customer Journey Analytics ahora incorpora datos de chat no estructurados en Analysis Workspace, lo que le permite informar sobre la navegación basada en LLM y las experiencias de compra que ocurren en sus propiedades.<p>Con esta capacidad, puede:</p><ul><li>Recopile solicitudes, respuestas y metadatos de agentes de conversational agents (los agentes personalizados de su organización o Adobe Brand Concierge) mediante Web SDK.</li><li>Analice la intención, el tono y la opinión para que pueda comprender qué preguntan los clientes, cómo responde su agente y cómo se sienten los clientes respecto a sus interacciones.</li><li>Analice a escala utilizando el esquema, los conjuntos de datos y las vistas de datos existentes y, a continuación, obtenga perspectivas en Analysis Workspace.</li><li>Conecte las conversaciones a los resultados vinculando las interacciones de los agentes con sus recorridos de cliente más amplios, de modo que pueda medir el impacto real en la conversión, la participación y mucho más.</li></ul><p>Anteriormente, las experiencias con tecnología LLM eran difíciles de medir y casi imposibles de conectar con los recorridos de clientes existentes.</p><p>Para obtener más información, consulte [Perspectivas de conversación](/help/conversation-insights/overview.md).</p> | 29 de octubre de 2026<p>(Originalmente planificado para el 22 de septiembre de 2026)</p> | Por determinar |
| **Integración de Adobe Brand Visibility**<br/> Conecte Adobe Brand Visibility con los datos de Customer Journey Analytics de su organización para que pueda medir cómo la detección impulsada por IA se traduce en participación real en el sitio web y resultados comerciales.<p>Para obtener más información, consulte [Integración de Adobe Brand Visibility](/help/integrations/bv/bv.md).</p> | | 8 de octubre de 2026 |
| **Lienzo de Recorridos: comparar porcentajes**<br/> Al comparar un recorrido con un período anterior, ahora puede habilitar la nueva opción [!UICONTROL Comparar porcentajes] para mostrar el cambio en puntos porcentuales para cada nodo, flecha y visita en orden previsto. Esto resulta útil al comparar tasas, como la retención entre nodos o las visitas en el orden previsto, porque la comparación sigue siendo precisa incluso cuando el número de personas en el recorrido difiere entre intervalos de fechas.<p>Para obtener más información, consulte &quot;Comparar porcentajes&quot; en [Configuración de una visualización de lienzo de Recorrido](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 de octubre de 2026 |
| **Etiquetas de leyenda concisas en las visualizaciones**<br/> Ahora puede acortar las etiquetas de leyenda de visualización, lo que le permitirá distinguirlas de un vistazo. La configuración [!UICONTROL Etiquetas concisas] se centra de forma inteligente en la información que diferencia una etiqueta de otra eliminando los nombres de métricas, segmentos, elementos de dimensión o intervalos de fechas que comparte cada etiqueta.<p>Sin etiquetas concisas, cada etiqueta de leyenda repite los nombres compartidos, lo que puede dar como resultado etiquetas largas cuyas diferencias solo son visibles al pasar el ratón por encima.</p><p>Las etiquetas concisas están desactivadas de forma predeterminada y están disponibles para las visualizaciones de áreas, barras, combinaciones, anillos, histogramas, barras horizontales, líneas y Venn, incluidas las versiones apiladas.</p><p>Para obtener más información, vea [Etiquetas concisas](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 de octubre de 2026 |
| **Generar automáticamente descripciones para componentes y proyectos** <br/>Ahora puede generar automáticamente descripciones para dimensiones, métricas, métricas calculadas, segmentos e intervalos de fechas. Esto permite a los usuarios de Workspace comprender qué componentes utilizar, especialmente en organizaciones con bibliotecas de componentes grandes. <p>Puede generar una descripción para un solo componente o generar descripciones para muchos componentes al mismo tiempo. Para obtener más información, vea [Generar descripciones automáticamente](/help/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>También puede generar descripciones para proyectos de Workspace al [guardar un proyecto](/help/analysis-workspace/build-workspace-project/save-projects.md) o desde [Información y configuración del proyecto](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 de octubre de 2026 | 18 de noviembre de 2026 |
| **CX Enterprise Coworker: haz preguntas sobre tu contenido** <br/>Ahora puedes usar el chat de Coworker para obtener respuestas precisas sobre tu contenido en Content Analytics. Haga una pregunta específica, como &quot;¿Qué imágenes generaron la mayor cantidad de ingresos el trimestre pasado?&quot;, o general, como &quot;¿Qué tipo de contenido debo priorizar?&quot;. Su compañero comprende cómo se estructuran los datos de Content Analytics y aplica las reglas de creación de informes que haría un analista experimentado, de modo que los especialistas en marketing y otros usuarios comerciales obtienen resultados fiables sin una profunda experiencia en Content Analytics.<p>Para obtener más información, consulta [Haz preguntas sobre tu contenido con Coworker Chat](https://experienceleague.adobe.com/es/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions).</p> | 14 de octubre de 2026 | 3 de noviembre de 2026 |
| **La experiencia del producto para el compañero**<br/> El compañero ya está disponible en un panel de chat en Analysis Workspace. Los compañeros utilizan el proyecto que ha abierto como contexto, por lo que puede hacer preguntas sobre el análisis sin explicar qué contiene el proyecto.<p>Con la experiencia del producto para el colaborador, puede:</p><ul><li>Resuma el proyecto abierto, encuentre perspectivas y ejecute el análisis de las causas básicas.</li><li>Cree y edite el proyecto con indicadores en lenguaje natural. Por ejemplo, puede agregar paneles y tablas, desglosar datos, cambiar tipos de visualización e intervalos de fechas y crear segmentos.</li></ul><p>Para obtener más información, consulte [Usar la experiencia del producto para el compañero](/help/analysis-workspace/coworker.md).</p> | 29 de octubre de 2026 | 7 de diciembre de 2026 |
| **API de Customer Journey Analytics: informes avanzados de tendencias por fecha**<br/> Una nueva guía describe las características avanzadas de los informes de tendencias por fecha, incluidas las comparaciones de intervalos de fechas y la adición de segmentos.<p>Para obtener más información, consulte [Informes avanzados de tendencias por fecha](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced) en la documentación de la API de Customer Journey Analytics.</p> | | 1 de noviembre de 2026 |



### Correcciones en Customer Journey Analytics

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN--, AN-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-, Y-Y-Y-, Y-, Y-Y-Y-, Y-Y-Y-, Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-, Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-
**Componentes**:
**Conexiones**: AN-511812, AN-510612
**Content Analytics**: AN-497715
**Análisis guiado**: AN-504083, AN-504730
**Exportaciones**: AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**Vistas de datos**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**Ingesta de datos**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239, AN-513388, AN-509825, AN-, AN-, AN-, AN-, AN-
**Implementación**:
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Informes**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854, AN-496975, AN-462471, AN-463210, AN-511755, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN-, AN--Y--Y-Y-Y--Y-Y-Y-Y-Y--Y-Y-Y-Y-Y-Y--Y-Y--Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-Y-, Y-Y-Y-Y-Y-Y-Y-, Y-, Y-Y-Y-Y-Y-Y-, Y-Y-Y-, Y-Y-Y-Y-, Y-Y-Y-Y-
**Segmentación**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**Informes programados**: AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**Métricas y dimensiones compartidas**: AN-503177, AN-496649, AN-512578
**Análisis de audiencia**: AN-503070, AN-502214, AN-498642, AN-430065
**Otro**: AN-458463

## Funciones aplazadas

| Función y descripción | [Inicio del despliegue](releases.md) | [Disponibilidad general](releases.md) |
| -----------|-----------|-----------|
| **Informes de población total**<br/> Ahora puede analizar y crear informes sobre entidades definidas en conjuntos de datos de búsqueda y perfil que existen en una conexión de Customer Journey Analytics. Que el análisis y los informes van más allá de la serie de eventos basada en el tiempo de conjuntos de datos de eventos. <p>Esta capacidad habilita nuevas clases de consultas, métricas y definiciones de audiencia que reflejan el ámbito completo de la base de clientes de una empresa.</p><p>(Vínculo a la documentación a continuación).</p> | | Por determinar<p>(Originalmente planificado para el 22 de septiembre de 2026)</p> |
| **Servicios de medios de streaming: compatibilidad con los datos programados** <br/>Ahora puede cargar datos programados de contenidos multimedia transmitidos en directo en el pasado para realizar un seguimiento más fácil y preciso del número de espectadores.<p>Los siguientes son ejemplos de contenido en directo compatible con la carga de datos programada:</p><ul><li>Plataformas RÁPIDAS (TV gratuita compatible con anuncios)</li><li>Streams locales</li><li>Deportes en directo</li></ul><p>La carga de datos de programación le permite realizar un seguimiento de los datos del número de espectadores de los programas individuales que se emitieron durante el tiempo designado en el archivo de carga. Incluso puede recopilar datos del número de espectadores de temas específicos o segmentos de programa.</p><p>Estas funciones están disponibles independientemente de cómo haya implementado la recopilación de medios de streaming.</p><p>Anteriormente, era difícil vincular con precisión una sesión determinada a programas específicos cuando se analizaba contenido en directo, y no era posible vincular una sesión determinada a temas o segmentos de programa individuales.</p><p>Para obtener más información, consulte [Cargar datos de programación para rastrear contenido en vivo](https://experienceleague.adobe.com/es/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 de octubre de 2025 | Por determinar<p>(Originalmente planificado para el 29 de octubre de 2025)</p> |

>[!MORELIKETHIS]
>
>* [Notas de la versión anteriores de Customer Journey Analytics de 2026](/help/release-notes/2026.md)
>* [Notas de la versión de Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=es)
>* [Notas de la versión de la colección de medios de streaming](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=es)
>* [Notas de la versión de CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=es)
>* [Actualizaciones de documentación de Customer Journey Analytics](/help/release-notes/doc-changes.md)
