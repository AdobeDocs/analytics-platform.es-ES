---
title: Informar sobre datos de Marketo Engage
description: Obtenga información sobre cómo informar sobre los datos de Marketo Engage en Customer Journey Analytics
solution: Customer Journey Analytics
feature: Use Cases
exl-id: ef8a2d08-848b-4072-b400-7b24955a085b
role: Admin
TQID: 'https://experienceleague.adobe.com/UXeVx5LF0ww0guz-62swqmGapSfjiTduYjojcZqqIYQ'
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
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: f2ef16dc-055a-4bb7-baa5-7039653f3966
    internal-label: Report Builder
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9d4f64103cb8a270fd34e2ff4b55806b83fb3215
workflow-type: tm+mt
source-wordcount: '1497'
ht-degree: 7%
---
# Informar sobre datos de Marketo Engage

Para proporcionar valiosas soluciones de análisis e informes a los especialistas en marketing B2B, aproveche los conjuntos de datos de Marketo Engage disponibles en Experience Platform. A continuación, informe sobre estos conjuntos de datos en Customer Journey Analytics.

Tenga en cuenta que:

* La creación de informes de Marketo Engage es la mejor manera de medir y optimizar los programas de marketing directamente en Marketo, y es rápida, prescriptiva y compatible con los expertos en marketing.
* Customer Journey Analytics proporciona una solución de análisis mucho más amplia y personalizable para recorridos de clientes que abarcan varios canales, productos y unidades comerciales, incluidos, entre otros, los datos de Marketo.

Consulte [comparación de informes](#reporting-comparison) para obtener más información.

>[!NOTE]
>
>Piense en [Customer Journey Analytics B2B edition](/help/getting-started/cja-b2b-edition.md) para obtener mucho más valor de los datos de Marketo Engage. Puede combinar conjuntos de datos de Marketo Engage con conjuntos de datos de cuenta y búsqueda. E informe sobre la cuenta y el nivel de oportunidad en Customer Journey Analytics B2B edition.
>


Para informar sobre los datos de Marketo Engage en Customer Journey Analytics, siga estos pasos:

+++Estrategia de Select ID

Si desea introducir datos de actividad de Marketo en Customer Journey Analytics, debe seleccionar una estrategia de ID adecuada para garantizar que los datos de Marketo se puedan vincular a los datos de Customer Journey Analytics.

Los datos de Marketo no contienen un ECID de forma nativa, pero el campo ECID se puede agregar como un campo personalizado que se recopila con la biblioteca `munchkin.js`. Esta adición crea un identificador compartido entre Marketo y los datos web de Customer Journey Analytics existentes.

Para vincular datos de Marketo y Customer Journey Analytics, usa [vinculación basada en gráficos](/help/stitching/gbs.md) en los conjuntos de datos relevantes. Puede utilizar varios ID disponibles, en función de su implementación:

* ECID, proporcionado por el servicio de identidad de Experience Platform
* Correo electrónico
* Munchkin ID, proporcionado por Marketo Engage
* Identificador de revendedor
* Dunn &amp; Bradstreet Duns\#
* ID de Demandbase
* (potencialmente otros)

La vinculación basada en gráficos ayuda de las siguientes maneras:

* Mantiene un ID persistente en los eventos web.
* Utiliza el gráfico de identidad para resolver identidades conocidas (como el correo electrónico) cuando es posible.
* Si no existe ninguna coincidencia determinista, la vinculación basada en gráficos vuelve al ID persistente, en lugar de eliminar el evento.

La vinculación basada en gráficos es una solución viable para vincular datos de Marketo y Customer Journey Analytics porque:

* Los datos de evento web tienen un ID persistente en cada fila (por ejemplo, ECID).
* Los datos de Marketo tienen ID fiables en los datos con Munchkin ID, ECID y correo electrónico.
* La vinculación basada en gráficos vincula de forma determinista el ECID con el Munchkin ID, el correo electrónico o cualquier otro ID disponible en los datos de Marketo.
* La vinculación basada en gráficos utiliza las reglas de vinculación y los espacios de nombres de Identity Graph explícitamente configurados.

Para verificar esta estrategia de ID, ejecute un programa piloto de vinculación controlado basado en gráficos.

1. Agregue ECID como un campo personalizado en Marketo y agregue el campo personalizado al código JavaScript del lado del cliente munchkin.js para la recopilación de datos de Marketo Engage.
1. Configure una conexión temporal de Recorrido del cliente que incluya al menos un conjunto de datos de Marketo y un conjunto de datos de evento web.
1. Defina un rango de datos estrecho para importar una cantidad de datos limitada pero representable.
1. Compruebe la vinculación mediante la configuración de una vista de datos e informes en Workspace. Consulte los pasos siguientes para obtener más información.

Para proporcionar un comportamiento más estable en la ingesta de datos y la administración de identidades, consulte [Migrar la asignación de ECID del conjunto de datos de persona al conjunto de datos de actividad](https://experienceleague.adobe.com/en/docs/experience-platform/sources/connectors/adobe-applications/marketo/migration){target="_blank"} en la documentación de Experience Platform.

+++

+++Asignar campos de datos de origen de Marketo a sus destinos XDM

Asigne los objetos [Personas](https://experienceleague.adobe.com/en/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) y [Actividades](https://experienceleague.adobe.com/en/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) a sus respectivos campos de destino de esquema XDM.

+++

+++Ingesta de datos de Marketo en Adobe Experience Platform

Use el [conector de Marketo Engage](https://experienceleague.adobe.com/en/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo) para llevar los datos de Marketo a Experience Platform y mantenerlos actualizados mediante aplicaciones de Experience Platform.

+++

+++ Configure una conexión con este conjunto de datos en Customer Journey Analytics

Para informar sobre conjuntos de datos de Experience Platform, primero debe establecer una conexión entre conjuntos de datos en Experience Platform y Customer Journey Analytics. Consulte [Crear o editar una conexión](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-connections/create-connection).

+++


+++Creación de una o más vistas de datos

Una [vista de datos &#x200B;](/help/data-views/data-views.md)es un contenedor específico de Customer Journey Analytics que le permite determinar cómo interpretar los datos de una conexión. Especifica todas las dimensiones y métricas disponibles en Analysis Workspace, incluidas las métricas y dimensiones específicas de Marketo. También especifica de qué columnas obtienen los datos esas dimensiones y métricas. Las vistas de datos se definen a fin de prepararse para la creación de informes en Analysis Workspace.

+++ 

+++Informe en Analysis Workspace

Un caso de uso para explorar es: ¿Cuántas visitas de páginas web de posibles clientes tuvo entre abril y junio de 2020?

1. Abra [Analysis Workspace](/help/analysis-workspace/home.md) y cree un nuevo proyecto.
Los clientes con B2B/B2P CDP pueden realizar análisis de tipo B2C en Customer Journey Analytics. Los objetos B2B aún no están disponibles.

1. Cree un [segmento](/help/components/segments/seg-create.md) para vistas de páginas web como se indica a continuación: Tipo de evento = web.webpagedetails.pageViews :

   ![Ventana de definición que muestra el evento y el tipo de evento](../assets/marketo-filter.png)

1. Extraiga el segmento que ha creado en la tabla de forma libre: Vistas de página web y, a continuación, extraiga el intervalo de fechas Mes. Esta acción le proporciona visitas a la página web por posibles clientes cada mes:

   ![Tabla de forma libre que muestra los eventos por mes.](../assets/marketo-freeform.png)

1. O tire de las siguientes dimensiones: Clave de persona o Dirección de correo electrónico de trabajo. Esta acción le proporciona las visitas a la página web de cada posible cliente:

   ![Tabla de forma libre que muestra eventos y workEmail.Address y vistas de páginas web.](../assets/marketo-freeform2.png)

Los datos de Marketo Engage en Customer Journey Analytics pueden diferir de los informes en Marketo Engage.

+++


## Comparación de informes

La siguiente comparación entre los informes de Customer Journey Analytics y Marketo Engage detalla algunas diferencias importantes en las capacidades, flexibilidad, fuentes de verdad y casos de uso de los análisis.

### Customer Journey Analytics

Customer Journey Analytics es una herramienta de análisis avanzada en canales múltiples creada en Adobe Experience Platform. Customer Journey Analytics está diseñado para equipos empresariales que necesitan sistemas de informes potentes, flexibles y personalizables en fuentes de datos digitales y sin conexión.

#### Funcionalidades clave

* **Fuentes de datos**: Pueden combinar varios conjuntos de datos (web, CRM, correo electrónico, centro de llamadas, sin conexión, Marketo, etc.) para informes de recorrido del cliente de 360°.
* **Análisis de autoservicio**: arrastre y suelte el espacio de trabajo con paneles y visualizaciones altamente interactivos y personalizables.
* **Atribución avanzada**: admite modelos de atribución complejos, multitáctiles y personalizados en todos los datos conectados, no solo en los programas de marketing.
* **Análisis de audiencias y rutas**: segmentación profunda, cohorte y análisis de rutas entre recorridos de compradores.
* **Perspectivas procesables**: Habilita la orquestación basada en datos (por ejemplo, enviar perspectivas de vuelta a motores de marketing o personalización).
* **Escala empresarial**: Adecuado para organizaciones que necesitan administración empresarial, varias marcas y un gran volumen de datos.

#### Casos de uso habituales de Customer Journey Analytics

* Asignación avanzada del recorrido del cliente en varios canales y puntos de contacto.
* Segmentación y combinación complejas de datos en línea y sin conexión.
* Paneles de KPI personalizados para informes operativos y de nivel ejecutivo.
* Modelado de atribución (más allá del digital o el correo electrónico).


### Marketo Engage

Marketo Engage ofrece informes en la aplicación centrados en los KPI de automatización de marketing, la medición de programas y campañas y los análisis de impacto de marketing. Todos estos informes están directamente vinculados a la actividad dentro de Marketo.

#### Funcionalidades clave

* **Análisis de marketing nativo**: Informes estándar para correo electrónico, páginas de aterrizaje, campañas, posibles clientes, oportunidades, canalización y atribución de ingresos (primer, último, multitoque).
* **Análisis avanzados de BI Analytics (complemento)**: arrastre y suelte el Report Builder personalizado, señale y haga clic para analizar los datos de programas, cuentas o posibles clientes (consulte Información general reciente de análisis avanzados de BI Analytics).
* **Paneles creados previamente**: Para el rendimiento de la campaña, la eficacia del canal y la contribución de canalización/ingresos.
* **Análisis de programas y canales**: Atribución y ROI específicos de los recorridos administrados por Marketo.
* **Centrado en el marketing**: Se centra en los usuarios que necesitan transparencia en el funnel de marketing: estadísticas de correo electrónico, formularios, campañas inteligentes e impacto en los ingresos.


#### Casos de uso habituales de Marketo Engage

* Rastree y optimice el rendimiento del correo electrónico, el programa y la campaña.
* Atribuir posibles clientes y canalización a tácticas de marketing.
* Monitorice las tendencias de participación y puntúe los posibles clientes.
* Comparta perspectivas con equipos de ventas/marketing sin recursos de ingeniería de datos.
* Acceda a informes listos para usar y fáciles de usar para expertos en marketing.


Consulte a continuación una tabla comparativa rápida sobre las funciones de creación de informes entre Marketo Engage y Customer Journey Analytics:

| Función | Marketo Engage | Customer Journey Analytics |
|---|---|---|
| **Enfoque principal** | Informes de programas de marketing y centrados en campañas. | Informes y análisis de recorrido y comportamiento holísticos y omnicanal. |
| **Fuentes de datos** | Datos generados en y a través de Marketo Engage. | Combina datos de cualquier dato habilitado para Experience Platform, incluidos Marketo, sitio web, aplicación móvil, canales sin conexión y mucho más. |
| **Atribución** | Atribución de un solo toque y de varios toques en datos de Marketo. | Atribución personalizada en canales múltiples en cualquier dato disponible en la solución. |
| **Flexibilidad y creación de informes personalizados** | BI avanzado (complemento) para análisis profundos de programas y cuentas. | Es muy flexible en la forma de crear espacios de trabajo, tableros o informes personalizados con todos los datos disponibles. |
| **Análisis de audiencia** | Filtre y segmente listas de programas, participación y listas inteligentes. | Visualizaciones de persona y recorrido enriquecidas, rutas de audiencia y análisis de superposición de segmentos. |
| **Usuarios previstos** | Especialistas en marketing, operadores de marketing, trabajadores de generación de demanda, funcionarios de ingresos. | Analistas, científicos de datos, estrategas de marketing, profesionales de la experiencia del cliente. |
| **Anulación de duplicación métrica** | Para los informes de rendimiento de correo electrónico, las métricas se deduplican automáticamente por ID de posible cliente, ID de campaña e ID de recurso de correo electrónico. Si se crean varios correos electrónicos a partir del mismo recurso de correo electrónico y se envían al mismo posible cliente desde el mismo programa, estos correos electrónicos solo se contarán como uno. | Sin aplicar filtros y métricas adicionales, los datos de los informes de correo electrónico se presentan como un recuento total del rendimiento del correo electrónico sin [anulación de duplicación de métricas](/help/data-views/component-settings/metric-deduplication.md). |

{style="table-layout:fixed"}
