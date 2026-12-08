---
title: Configuración de una visualización de matriz en Analysis Workspace
description: Obtenga información sobre cómo configurar la visualización de matrices en Customer Journey Analytics Analysis Workspace, incluidos sus componentes, opciones de visualización y configuración.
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
source-git-commit: d506cd3cb3024b970e4ef8af2fcd5be7d5ea3016
workflow-type: tm+mt
source-wordcount: '2073'
ht-degree: 9%
---

# Configuración de una visualización de matriz

La visualización de matriz es una cuadrícula de valores que muestra cómo los elementos de dimensión de dos dimensiones se superponen o se correlacionan entre sí. Cada celda muestra la intersección del elemento de dimensión de la fila con la del elemento de dimensión de la columna.

![Visualización de matriz](assets/matrix-overview.png)

## Información general de matriz

Consulte [Información general de matriz](/help/analysis-workspace/visualizations/matrix/matrix.md) para obtener más información acerca de la visualización de matriz, lo que incluye:

* Funciones principales

* Información potencial

* Diferencias entre las visualizaciones de matriz, tabla de forma libre, Venn y Dispersión

## Creación de una visualización de matriz

1. Agregue un panel en blanco al proyecto, seleccione el icono [!UICONTROL **Visualizaciones**] en el carril izquierdo y, a continuación, arrastre la visualización [!UICONTROL **Matriz**] al panel. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   O bien

   Agregue una visualización de matriz de cualquiera de las formas descritas en la sección [Agregar visualizaciones a un panel](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) de [Información general sobre visualizaciones](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md).

   <!-- add screenshot of the Matrix configuration fields -->

1. Especifique la siguiente información para configurar la visualización de matriz. Para ver configuraciones de ejemplo, consulte [Información potencial](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) en [Información general de matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

   | Campo | Función |
   |---------|----------|
   | [!UICONTROL **Tipo de matriz**] | Si la visualización de matriz muestra un recuento de superposición o una fuerza de correlación. Algunos ajustes solo están disponibles para un tipo.<ul><li>[!UICONTROL **Recuento de superposiciones**]: cada celda muestra en qué medida el elemento de dimensión de fila y el elemento de dimensión de columna se superponen, como el valor de la métrica seleccionada.</li><li>[!UICONTROL **Intensidad de correlación**]: cada celda muestra en qué medida la métrica seleccionada para el elemento de dimensión de fila y el elemento de dimensión de columna se mantiene unida a lo largo del tiempo.</li></ul><p>Para obtener más información, vea [Comprender el recuento de superposición y la intensidad de la correlación](#understand-overlap-count-and-correlation-strength).</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **Dimensión de fila**] | Dimensión cuyos elementos aparecen como filas en la matriz. |
   | [!UICONTROL **Dimensión de columna**] | Dimensión cuyos elementos aparecen como columnas en la matriz. <p>Si selecciona la misma dimensión tanto para la dimensión de fila como para la de columna, la visualización de matriz compara los elementos de dimensión entre sí. Por ejemplo, si ambas dimensiones son _Tipo de dispositivo_, cada celda muestra la superposición o correlación entre dos tipos de dispositivos, como _Teléfono móvil_ y _Tablet_. Los valores por encima y por debajo de la diagonal se reflejan entre sí.</p> |
   | [!UICONTROL **Métrica**] | La métrica que muestra cada celda para la combinación de su elemento de dimensión de fila y su elemento de dimensión de columna.<ul><li>**Recuento de superposiciones:** La métrica se calcula para las personas, sesiones o eventos (según el contenedor) que tenían el elemento de dimensión de fila y el elemento de dimensión de columna. Con el contenedor de persona o sesión, esto incluye todos los eventos de esas personas o sesiones, incluidos los eventos con otros elementos de dimensión. Para contar las personas o sesiones, elija _Personas_ o _Sesiones_.</li><li>**Intensidad de correlación:** La métrica es de tendencias en el tiempo para cada elemento de dimensión.</li></ul><p>Para obtener más información, vea [Comprender el recuento de superposición y la intensidad de la correlación](#understand-overlap-count-and-correlation-strength).</p> |
   | [!UICONTROL **Contenedor**]<p>Disponible solo para recuento de superposición</p> | El contenedor que determina el ámbito de la superposición entre los elementos de dimensión de fila y los elementos de dimensión de columna. Cada celda funciona como un segmento de las personas, sesiones o eventos que tenían ambos elementos de dimensión y muestra el valor de la métrica seleccionada para ese segmento. (Si los nombres de contenedor difieren de los nombres predeterminados que se muestran a continuación, se personalizaron en la vista de datos).<ul><li>**Persona:** (predeterminado) Un elemento de dimensión de fila y un elemento de dimensión de columna se superponen cuando la misma persona tenía ambos, en cualquier orden y en cualquier número de sesiones. Por ejemplo, productos vistos o comprados por la misma persona.</li><li>**Sesión:** Un elemento de dimensión de fila y un elemento de dimensión de columna se superponen cuando ambos se producen en la misma sesión, en cualquier orden. Por ejemplo, productos vistos en la misma sesión.</li><li>**Evento:** Un elemento de dimensión de fila y un elemento de dimensión de columna se superponen cuando ambos ocurren en el mismo evento. Por ejemplo, productos comprados en el mismo pedido.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (Opcional) Elija qué elementos de dimensión aparecen como filas o columnas. De forma predeterminada, la visualización de matriz muestra los elementos de dimensión con los valores más altos para la métrica seleccionada. Para mostrar elementos de dimensión específicos o solo elementos de dimensión que coincidan con una búsqueda:

   1. Select muestra el icono **Filter** ![Filter](/help/assets/icons/Filter.svg) junto a los campos [!UICONTROL **Row dimension**] o [!UICONTROL **Column dimension**]. El icono aparece después de seleccionar una dimensión. No está disponible para dimensiones de tiempo, como _Día_ o _Semana_.

   1. En el cuadro de diálogo [!UICONTROL **Buscar**], escriba una palabra o frase en [!UICONTROL **Buscar palabra o frase**].

      Para buscar por más de un criterio o para excluir siempre elementos de dimensión específicos, seleccione [!UICONTROL **Mostrar avanzado**]. Las opciones avanzadas son las mismas que al filtrar una tabla de forma libre. Para obtener más información, vea [Aplicar filtrado simple o avanzado a una tabla](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table).

      Para mostrar elementos de dimensión específicos, agregue un criterio [!UICONTROL **Es igual a**] para cada elemento de dimensión y, a continuación, seleccione [!UICONTROL **Si se cumple algún criterio**] para [!UICONTROL **Coincidencia**].

   1. Seleccione [!UICONTROL **Aplicar**].

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (Opcional) Cambie cualquiera de las siguientes opciones de configuración:

   | Campo | Función |
   |---------|----------|
   | [!UICONTROL **Límite de fila**] | Número máximo de filas que muestra la visualización de la matriz. El valor predeterminado es 10 y el máximo es 25. |
   | [!UICONTROL **Paleta de superposición**]<p>Disponible solo para recuento de superposición</p> | Escala de colores de las celdas que muestran [recuento superpuesto](#understand-overlap-count-and-correlation-strength). |
   | [!UICONTROL **Paleta de correlación**]<p>Disponible solo para intensidad de correlación</p> | Escala de color de las celdas que muestran [intensidad de correlación](#understand-overlap-count-and-correlation-strength). Las correlaciones negativas y positivas utilizan colores diferentes. |
   | [!UICONTROL **Granularidad de correlación**]<p>Disponible solo para intensidad de correlación</p> | La granularidad de tiempo usada para calcular [intensidad de correlación](#understand-overlap-count-and-correlation-strength). De forma predeterminada, está seleccionada la granularidad que mejor se corresponde con el intervalo de fechas del panel. Puede seleccionar una granularidad diferente. <p>Las siguientes granularidades están disponibles:</p><ul><li>[!UICONTROL **Hora**]: El valor predeterminado para intervalos de fechas de 7 días o menos</li><li>[!UICONTROL **Día**]: el valor predeterminado para los intervalos de fechas de más de 7 días y hasta 3 meses</li><li>[!UICONTROL **Semana**]: El valor predeterminado para intervalos de fechas superiores a 3 meses, hasta 1 año</li><li>[!UICONTROL **Mes**]: El valor predeterminado para intervalos de fechas superiores a 1 año</li></ul><p>Para obtener más información acerca de cómo afecta la granularidad a la correlación, vea [Comprender el recuento de superposición y la intensidad de la correlación](#understand-overlap-count-and-correlation-strength).</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **Valores diagonales de celda**] | Cómo la visualización Matriz muestra las celdas donde se encuentra un elemento de dimensión. Esta configuración solo está disponible cuando la dimensión de fila y la dimensión de columna son la misma.<ul><li>**[!UICONTROL Mostrar]:** Muestra el valor.</li><li>**[!UICONTROL Guión]:** Muestra un guión en lugar del valor.</li><li>**[!UICONTROL En blanco]:** Deja vacía la celda.</li></ul> |

1. Seleccione [!UICONTROL **Generar**].

   <!-- add screenshot -->

1. Continúe con la siguiente sección: [Comprenda el recuento de superposición y la intensidad de la correlación](#understand-overlap-count-and-correlation-strength).

## Comprender el recuento de superposición y la fuerza de correlación

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="Recuento de superposición frente a intensidad de correlación"
>abstract="<p>**Recuento de superposiciones** es el valor de la métrica seleccionada para las personas, sesiones o eventos (según el contenedor) que tenían el elemento de dimensión de fila y el elemento de dimensión de columna. Para las personas y las sesiones, esto incluye todos sus eventos, no solo los eventos con esos dos elementos de dimensión.</p><p>La **intensidad de correlación** es una correlación lineal, comprendida entre -1 y +1, que indica en qué medida la métrica de los dos elementos dimensionales evoluciona de forma paralela a lo largo del tiempo. Un valor de +1 significa que suben y bajan juntos, 0 que no hay relación y -1 que se mueven en direcciones opuestas. La intensidad de correlación se calcula independientemente de la superposición, por lo que los elementos de dimensión con poca superposición pueden seguir teniendo una correlación sólida.</p>"

<!-- markdownlint-enable MD034 -->

Cuando [crea una visualización de matriz](#build-a-matrix-visualization), elige si muestra el recuento de superposición o la fuerza de correlación en el campo [!UICONTROL **Tipo de matriz**].

* [!UICONTROL **Recuento de superposición**]: muestra cuánta superposición existe para cada elemento de dimensión de fila con cada elemento de dimensión de columna, dentro del contenedor seleccionado. Cada celda muestra el valor de la métrica seleccionada para las personas, sesiones o eventos (según el contenedor) que tenían el elemento de dimensión de fila y el elemento de dimensión de columna. Con el contenedor de persona o sesión, esto incluye todos los eventos de esas personas o sesiones, incluidos los eventos con otros elementos de dimensión. Para cambiar qué personas, sesiones o eventos se cuentan como superpuestos, cambie la configuración [!UICONTROL **Contenedor**]. Para obtener más información, vea [Generar una visualización de matriz](#build-a-matrix-visualization).

* [!UICONTROL **Intensidad de correlación**]: muestra la proximidad entre la métrica seleccionada para cada elemento de dimensión de fila y cada elemento de dimensión de columna en el intervalo de fechas del panel, como una correlación lineal entre -1 y +1. Un valor de +1 significa que los dos elementos de dimensión siempre suben y bajan juntos, 0 significa que no hay relación y -1 significa que siempre se mueven en direcciones opuestas. La intensidad de la correlación se calcula separadamente de la superposición, por lo que los elementos de dimensión con poca superposición pueden seguir teniendo una correlación sólida. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  La correlación se calcula usando la granularidad de tiempo seleccionada en la opción [!UICONTROL **Granularidad de correlación**], que puede afectar al resultado. Por ejemplo, los datos diarios suelen fluctuar más que los datos mensuales, por lo que los mismos dos elementos de dimensión podrían mostrar una correlación más débil con la granularidad de día y una correlación más sólida con la granularidad de mes. De forma predeterminada, la granularidad se basa en el intervalo de fechas del panel, por lo que al cambiar el intervalo de fechas también se puede cambiar la intensidad de la correlación. Para ver la correlación con una granularidad diferente, cambie la configuración de [!UICONTROL **Granularidad de correlación**]. Para obtener más información, consulte [Editar la configuración de la matriz](#edit-the-matrix-settings).

Una leyenda en la esquina superior derecha de la visualización Matriz muestra la escala de colores: de menor a mayor para el recuento de superposición o de negativo (-1) a positivo (+1) para la intensidad de la correlación.

Para ver configuraciones de ejemplo, consulte [Información potencial](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) en [Información general de matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

## Ver perspectivas

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Una tarjeta de insight en la parte inferior de la visualización de la matriz describe patrones notables en los datos de la matriz.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

Para ver información:

1. En una visualización de matriz, vea la tarjeta de insight en la parte inferior de la visualización.

1. Utilice las flechas de la tarjeta de insight para desplazarse por las páginas de información disponible.

## Editar la configuración de la matriz

Después de crear una visualización de matriz, puede cambiar su configuración, como el tipo de matriz, las dimensiones, la métrica o el contenedor.

Para editar la configuración de la matriz:

1. En una visualización de matriz, seleccione ![Editar](/help/assets/icons/Edit.svg) junto al subtítulo en la parte superior de la visualización. El subtítulo resume la configuración actual, como la métrica y las dimensiones.

1. Cambie cualquiera de las opciones de configuración descritas en [Generar una visualización de matriz](#build-a-matrix-visualization).

1. Seleccione [!UICONTROL **Generar**].

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## Visualización de datos de tendencias

Puede ver los datos de tendencia de una celda en una [visualización de línea](/help/analysis-workspace/visualizations/line.md). La visualización de líneas muestra cómo cambia la métrica seleccionada en el intervalo de fechas del panel. Las líneas que se muestran dependen de si la matriz muestra [recuento de superposición o intensidad de correlación](#understand-overlap-count-and-correlation-strength).

Para ver los datos de tendencias:

1. En una visualización de matriz, haga clic con el botón derecho en la celda cuyos datos de tendencia desee ver.

1. Seleccione [!UICONTROL **Tendencia**].

   Se agrega una visualización de línea al panel, encima de la visualización de matriz:

   * [!UICONTROL **Recuento de superposiciones**]: una sola línea muestra la métrica seleccionada, filtrada por el elemento de dimensión de fila y el elemento de dimensión de columna.

   * [!UICONTROL **Intensidad de correlación**]: dos líneas muestran la métrica seleccionada, una para el elemento de dimensión de fila y otra para el elemento de dimensión de columna. Compare las líneas para ver la tendencia conjunta de los dos elementos de dimensión.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## Ver la superposición en una visualización Venn

Puede ver la superposición entre el elemento de dimensión de fila y el elemento de dimensión de columna de una celda en una [visualización Venn](/help/analysis-workspace/visualizations/venn.md).

Para obtener más información sobre cuándo usar una visualización de matriz o una visualización Venn, consulte [Elegir entre visualizaciones de matriz, tabla de forma libre, Venn o de dispersión](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations) en [Información general de matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

Para ver la superposición en una visualización Venn:

1. En una visualización de matriz, haga clic con el botón derecho en la celda cuya superposición desee ver.

1. Select [!UICONTROL **Mostrar en Venn**].

   Se agrega una visualización Venn al panel. Un círculo representa el elemento de dimensión de fila y el otro círculo representa el elemento de dimensión de columna. La visualización Venn utiliza la misma métrica que la visualización Matriz. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## Aplicación de un desglose

Puede desglosar los datos de una celda en otra dimensión para ver qué elementos de dimensión contribuyen al valor de la celda.

Para aplicar un desglose:

1. En una visualización de matriz, haga clic con el botón derecho en la celda a la que desee aplicar un desglose.

1. Seleccione [!UICONTROL **Desglose**].

1. Seleccione la dimensión que desee utilizar para el desglose.

   Los elementos de dimensión principales para la dimensión de desglose se muestran en una nueva tabla de forma libre. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## Creación de segmentos

Puede crear un segmento basado en el elemento de dimensión de fila y en el elemento de dimensión de columna de una celda. Una vez creado el segmento, puede utilizarlo en cualquier lugar de Analysis Workspace.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

Para crear un segmento:

1. En una visualización de matriz, haga clic con el botón derecho en la celda que desee utilizar para crear el segmento.

1. Select [!UICONTROL **Crear segmento**].

   Aparecerá el generador de segmentos. En la sección [!UICONTROL **Definición**], la definición del segmento se crea en función del elemento de dimensión de fila y del elemento de dimensión de columna de la celda seleccionada.

1. Especifique un título para el segmento y realice cualquier otro cambio. Para obtener más información sobre cómo crear un segmento, consulte [Generador de segmentos](/help/components/segments/seg-builder.md).

1. Seleccione [!UICONTROL **Guardar**] para guardar el segmento.

## Crear un público

Puede crear una audiencia de las personas que se incluyen en una celda, en función del elemento de dimensión de fila y del elemento de dimensión de columna de la celda.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

Para crear un público:

1. En una visualización de matriz, haga clic con el botón derecho en la celda para la que desee crear una audiencia.

1. Select [!UICONTROL **Crear audiencia**].

1. Siga creando y publicando el público tal como se describe en [Creación y publicación de públicos](/help/components/audiences/publish.md).


