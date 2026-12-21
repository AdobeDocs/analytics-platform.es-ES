---
title: Información general sobre la visualización de matrices en Analysis Workspace
description: Obtenga información sobre la visualización de matrices en Customer Journey Analytics Analysis Workspace, incluido lo que muestra, cuándo utilizarla y cómo se compara con otras visualizaciones.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 2%
---

# Información general de la matriz {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="Matriz"
>abstract="Muestra cómo se superponen o correlacionan los elementos de dimensión de dos dimensiones, en función de la métrica que elija."

<!-- markdownlint-enable MD034 -->

La visualización de matriz en Analysis Workspace permite ver cómo los elementos de dimensión de dos dimensiones se superponen o se correlacionan entre sí.

Los elementos de Dimension para una dimensión se muestran como filas (a lo largo del eje Y), mientras que los elementos de dimensión para la otra dimensión se muestran como columnas (a lo largo del eje X). Cada celda de intersección muestra datos de superposición o datos de correlación, según la métrica que elija.

Por ejemplo, la siguiente visualización de matriz muestra el recuento de eventos superpuestos para nombres de dispositivos por código de país.

* Dimension 1 (dimensión de fila): Nombre del dispositivo

* Dimension 2 (dimensión de columna): Código de país

* Métrica: Eventos

![Resumen de matriz](assets/matrix-overview.png)

## Funciones principales

* **Comparar dos dimensiones diferentes**: Vea cómo los elementos de dimensión de una dimensión se relacionan con los elementos de dimensión de otra dimensión.

* **Comparar una dimensión consigo misma**: vea cómo se relacionan entre sí los elementos de dimensión de la misma dimensión.

* **Elija los elementos de dimensión que desea comparar**: De forma predeterminada, los elementos de dimensión con los valores de métrica más altos se incluyen en la matriz. También puede buscar los elementos de dimensión específicos que desea comparar. Para obtener más información, vea [Generar una visualización de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization).

* **Superposición**: vea el valor de la métrica elegida para las personas, sesiones o eventos que incluyen un elemento de dimensión de fila y un elemento de dimensión de columna. Para obtener más información, vea [Comprender el recuento de superposición y la intensidad de la correlación](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Correlación**: vea la tendencia de los elementos de dimensión juntos, en una escala de -1 (siempre se mueven en direcciones opuestas) a +1 (siempre se mueven juntos). Para obtener más información, vea [Comprender el recuento de superposición y la intensidad de la correlación](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Colores de mapa de calor**: El color de celda muestra si la superposición es alta o baja, o si la correlación es positiva o negativa y su intensidad. La superposición y la correlación tienen paletas de color independientes. Para obtener más información, vea [Comprender el recuento de superposición y la intensidad de la correlación](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

## Información potencial

### Superposición

Elija [!UICONTROL **Recuento de superposiciones**] al generar la visualización de matriz para encontrar dónde se producen juntos los elementos de dimensión dentro del contenedor seleccionado.

| Perspectiva | Ejemplos | Configuración de matriz |
|---------|----------|---------|
| Analice qué productos se compran o ven juntos. | <ul><li>¿Qué productos se compran juntos en el mismo pedido?</li><li>¿Qué pares de productos ven las mismas personas, añaden a su carro de compras o compran, en cualquier combinación?</li></ul> | Por ejemplo, al [configurar la visualización de la matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puede usar los siguientes componentes y valores para ver qué productos se compran juntos en el mismo orden:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Recuento de superposiciones**]</li><li>[!UICONTROL **Dimensión de fila**]: _Nombre del producto_</li><li>[!UICONTROL **Dimensión de columna**]: _Nombre del producto_</li><li>[!UICONTROL **Métrica**]: _Pedidos_</li><li>[!UICONTROL **Contenedor**]: [!UICONTROL **Evento**]</li></ul><p>Cada celda muestra el número de pedidos que incluyeron ambos productos.</p><p>Para ver con qué pares de productos interactúan las mismas personas, usa _Personas_ como métrica y [!UICONTROL **Persona**] como contenedor. Cada celda muestra el número de personas que tuvieron ambos productos en cualquiera de sus eventos, como al ver un producto y comprar el otro.</p> |
| Analizar el comportamiento en canales múltiples. | <ul><li>¿Cuántas personas han venido de cada combinación de canales de marketing?</li><li>¿Cuántas personas usan cada combinación de dispositivos o fuentes de datos (como un teléfono móvil y una tableta) dentro de la misma sesión?</li></ul> | Por ejemplo, al [configurar la visualización de la matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puede usar los siguientes componentes y valores para ver cuántas personas provienen de cada combinación de canales de marketing:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Recuento de superposiciones**]</li><li>[!UICONTROL **Dimensión de fila**]: _Canal de mercadotecnia_</li><li>[!UICONTROL **Dimensión de columna**]: _Canal de mercadotecnia_</li><li>[!UICONTROL **Métrica**]: _Personas_</li><li>[!UICONTROL **Contenedor**]: [!UICONTROL **Persona**]</li></ul><p>Cada celda muestra el número de personas que vinieron de ambos canales de marketing.</p><p>Puede utilizar los siguientes componentes y valores para ver cuántas personas usan cada combinación de dispositivos o fuentes de datos (como un teléfono móvil y una tableta) dentro de la misma sesión:</p> <ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Recuento de superposiciones**]</li><li>[!UICONTROL **Dimensión de fila**]: _Dispositivo_</li><li>[!UICONTROL **Dimensión de columna**]: _Dispositivo_</li><li>[!UICONTROL **Métrica**]: _Personas_</li><li>[!UICONTROL **Contenedor**]: [!UICONTROL **Sesión**]</li></ul> <p>Cada celda muestra el número de personas que utilizaron ambos dispositivos en la misma sesión.</p> |
| Encuentre patrones y huecos en dos dimensiones. | <ul><li>¿Qué campañas funcionan bien en algunas regiones pero no en otras?</li><li>¿Qué tipos de contenido funcionan mejor en cada tipo de dispositivo?</li></ul> | Por ejemplo, al [configurar la visualización de la matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puede usar los siguientes componentes y valores para ver qué campañas funcionan bien en algunas regiones pero no en otras:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Recuento de superposiciones**]</li><li>[!UICONTROL **Dimensión de fila**]: _Campaign_</li><li>[!UICONTROL **Dimensión de columna**]: _Región_</li><li>[!UICONTROL **Métrica**]: _Pedidos_</li><li>[!UICONTROL **Contenedor**]: [!UICONTROL **Sesión**]</li></ul><p>Cada celda muestra los pedidos de las sesiones que incluyeron la campaña y la región. Compare las celdas de la fila de una campaña para ver las regiones en las que la campaña tiene un rendimiento bueno o malo.</p> |

{style="table-layout:auto"}

### Correlación

Elija [!UICONTROL **Intensidad de correlación**] al generar la visualización de matriz para encontrar elementos de dimensión cuyas líneas de tendencia se muevan juntas o en direcciones opuestas. Puede hacer clic con el botón derecho en cualquier celda de la visualización para [ver los datos de tendencia](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data).

| Perspectiva | Ejemplos | Configuración de matriz |
|---------|----------|---------|
| Compara los gastos de marketing por canal, como los datos de gastos que usas en [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/es/docs/marketing-campaign-analytics/using/overview). | <ul><li>¿Qué canales de marketing han gastado cantidades que tienden juntos? Esto podría ayudarle a comprender preguntas como: ¿aumentan los gastos sociales pagados y de televisión durante una campaña de vacaciones?</li><li>¿Qué canales han gastado que se mueven independientemente de otros canales o en la dirección opuesta? Esto podría ayudarle a entender preguntas como, cuando se cambia el presupuesto de la televisión a las redes sociales de pago, ¿disminuye el gasto en televisión a medida que aumenta el gasto social de pago?</li></ul> | Por ejemplo, al [configurar la visualización de la matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puede usar los siguientes componentes y valores para ver qué canales de marketing han gastado cantidades que tienden a ser juntas:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Intensidad de correlación**]</li><li>[!UICONTROL **Dimensión de fila**]: _Canal de mercadotecnia_</li><li>[!UICONTROL **Dimensión de columna**]: _Canal de mercadotecnia_</li><li>[!UICONTROL **Métrica**]: _Gasto_</li></ul><p>Cada celda muestra la proximidad del gasto para los dos canales de marketing y las tendencias juntas, de -1 a +1.</p> |
| Compare la tendencia de las páginas o los productos. | <ul><li>¿Qué páginas tienen vistas de página que siguen la tendencia juntas? Esto podría ayudarle a comprender preguntas como: ¿cuándo aumentan las vistas de página de una nueva página de producto después de un lanzamiento, también aumentan las vistas de página de la página de preguntas más frecuentes del producto?</li><li>¿Qué productos tienen ventas que cambian de tendencia juntos y cuáles en direcciones opuestas? Esto podría ayudarle a comprender preguntas como, cuando las ventas de un nuevo modelo de teléfono aumentan, ¿caen las ventas del modelo anterior?</li></ul> | Por ejemplo, al [configurar la visualización de la matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), puede usar los siguientes componentes y valores para ver qué páginas tienen vistas de páginas que muestran tendencias juntas:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Intensidad de correlación**]</li><li>[!UICONTROL **Dimensión de fila**]: _Página_</li><li>[!UICONTROL **Dimensión de columna**]: _Página_</li><li>[!UICONTROL **Métrica**]: _Vistas de página_</li></ul><p>Cada celda muestra la proximidad a la tendencia de las vistas de página de las dos páginas, de -1 a +1.</p> |
| Encuentre una influencia externa compartida, como la estacionalidad o una campaña. Los elementos de Dimension pueden seguir la tendencia juntos incluso cuando rara vez se producen juntos. | <ul><li>¿Qué productos tienen ventas que suben y bajan juntos, aunque rara vez se compran juntos? Esto podría ayudarle a comprender preguntas como: ¿las ventas de protector solar y trajes de baño aumentan en el verano?</li></ul> | Por ejemplo, al [configurar la visualización de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), podría usar los siguientes componentes y valores para ver qué productos tienen ventas que aumentan y disminuyen juntos:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Intensidad de correlación**]</li><li>[!UICONTROL **Dimensión de fila**]: _Nombre del producto_</li><li>[!UICONTROL **Dimensión de columna**]: _Nombre del producto_</li><li>[!UICONTROL **Métrica**]: _Ingresos_</li></ul><p>Cada celda muestra la proximidad a la tendencia de los ingresos de los dos productos juntos, de -1 a +1. Una fuerte correlación entre productos que rara vez se compran juntos puede señalar una influencia externa compartida, como la estacionalidad.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## Elija entre visualizaciones de matriz, tabla de forma libre, Venn o Dispersión

La visualización de matriz tiene similitudes con [el uso de varias columnas de dimensión en una tabla de forma libre](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), la [visualización Venn](/help/analysis-workspace/visualizations/venn.md) y la [visualización de dispersión](/help/analysis-workspace/visualizations/scatterplot.md). Todas estas visualizaciones muestran cómo se relacionan los componentes entre sí, pero difieren en los componentes que utilizan y en cómo muestran los resultados.

### Cuándo utilizar cada visualización

Elija la visualización que mejor se adapte a su análisis:

| Visualización | Uso |
| --- | --- |
| **Matriz** | Para una métrica determinada, consulte cómo se relaciona cada elemento de dimensión de una dimensión con cada elemento de dimensión de otra, incluidas las brechas y los elementos de dimensión que cambian de tendencia juntos.<p>![Visualización de matriz que muestra una cuadrícula de elementos de dimensión de 2 dimensiones](assets/matrix-overview.png){width="600"}</p> |
| **Tabla de forma libre con varias columnas de dimensión** | Puede agregar hasta 5 dimensiones como columnas independientes a una tabla de forma libre. Los elementos de Dimension que aparecen en la misma fila de la tabla están concatenados. Agregue cualquier número de métricas a la tabla para ver los datos de métricas de cada elemento de dimensión concatenado. Filtre, ordene y agregue desgloses a elementos de dimensión concatenados.<p>![Tabla de forma libre con varias columnas de dimensión, donde cada fila combina un elemento de dimensión de cada dimensión](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **Venn** | Para una sola métrica, vea la superposición de hasta 3 segmentos.<p>![Visualización Venn que muestra la superposición de 3 segmentos](../assets/venn.png){width="600"}</p> |
| **Dispersión** | Compare elementos de dimensión en dos o tres métricas para encontrar patrones y periféricos.<p>![Visualización de dispersión que representa los elementos de dimensión según 2 métricas](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### Conocer las diferencias

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| Función | Matriz | Varias columnas de dimensión en una tabla de forma libre | Venn | Disperso |
| --- | --- | --- | --- | --- |
| **Componentes utilizados** | 2 dimensiones; 1 métrica<p>Compara elementos de dimensión de 2 dimensiones o de 1 dimensión consigo mismo.</p> | Hasta 5 dimensiones; cualquier número de métricas<p>Los elementos de Dimension que aparecen en la misma fila están concatenados y se comportan como un solo elemento de dimensión. Las filas concatenadas se comparan por sus valores de métrica.</p> | Hasta 3 segmentos; 1 métrica<p>Compara la superposición entre segmentos.</p> | 1 dimensión; hasta 3 métricas<p>Compara elementos de dimensión entre métricas.</p> |
| **Contenedor** | Se establece en la visualización: Persona (predeterminado), Sesión o Evento<p>Los elementos de Dimension solo se superponen cuando ambos están presentes para la misma persona, en la misma sesión o en el mismo evento. Para la persona y la sesión, los elementos de dimensión pueden producirse en cualquier secuencia. Cada celda funciona como un segmento que incluye ambos elementos de dimensión dentro del contenedor.</p><p>Disponible solo para recuento de superposición.</p> | Sin configuración de contenedor<p>Cada fila combina los elementos de dimensión que se aplican al mismo evento. La métrica que elija, como Personas o Sesiones, determina qué se cuenta.</p> | Establecido en cada segmento<p>Cada segmento usa su propio [contenedor](/help/components/segments/seg-overview.md#containers) (persona, sesión o evento). La métrica determina qué se cuenta en cada superposición.</p> | Sin configuración de contenedor<p>Las métricas que elija determinan lo que se cuenta.</p> |
| **Diseño** | Cuadrícula, similar a una tabla dinámica<p>Los elementos de Dimension de una dimensión son filas y los elementos de dimensión de la otra dimensión son columnas.</p> | Lista<p>Cada fila combina un elemento de dimensión de cada columna de dimensión.</p> | Círculos superpuestos | Puntos en el eje X y en el eje Y |
| **Muestra superposición** | Sí<p>Muestra la superposición entre cada elemento de dimensión en las filas y cada elemento de dimensión en las columnas.</p><p>Elija **[!UICONTROL Recuento de superposiciones]** al generar la matriz.</p> | Sí<p>Muestra la métrica para cada combinación de elementos de dimensión, una combinación por fila.</p> | Sí<p>Muestra la superposición entre segmentos.</p> | No |
| **Muestra correlación** | Sí, entre elementos de dimensión<p>Muestra la tendencia de los elementos de dimensión juntos a lo largo del tiempo, en una escala de -1 (direcciones opuestas) a +1 (juntos).</p><p>Elija **[!UICONTROL Intensidad de correlación]** al generar la matriz.</p> | No | No | Sí, entre métricas<p>Muestra cómo se relacionan las métricas entre sí. Cada punto es un elemento de dimensión representado por un máximo de 3 métricas.</p> |

{style="table-layout:auto"}

