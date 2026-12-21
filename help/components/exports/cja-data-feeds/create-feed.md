---
title: Crear un feed de datos
description: Aprenda a crear una fuente de datos y conozca la información del archivo que debe proporcionar a Adobe.
hide: true
feature: Components
autotag-review: '2026-05-19T08:45:44.870Z'
TQID: 'https://experienceleague.adobe.com/QgBD7vCkw4YA568XOLlwTnw8eZVZybXr3DFbM1ZKYDw'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '4403'
ht-degree: 14%
---
# Creación de un feed de datos

{{release-limited-testing}}

Al crear un feed de datos, debe proporcionar a Adobe lo siguiente:

* La información sobre el destino al que desea enviar los archivos de datos sin procesar

* Los datos que desea incluir en cada archivo

* La frecuencia con la que se envían los datos (incluido el retraso de procesamiento para capturar los eventos que llegan tarde)

Antes de crear un feed de datos, es importante tener una comprensión básica de las fuentes de datos y asegurarse de que cumple todos los requisitos previos. Para obtener más información, consulte [Información general sobre feeds de datos](data-feed-overview.md).

>[!VIDEO](https://video.tv.adobe.com/v/3510455/?captions=spa&quality=12&learn=on)

## Crear o configurar una fuente de datos {#create-and-configure-data-feed}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_export_file"
>title="Manifiesto"
>abstract="Elija si desea incluir un archivo de manifiesto con cada entrega de feed de datos. Los archivos de manifiesto contienen información para cada archivo incluido en el feed de datos. Al enviar datos del feed de datos en un solo paquete, también puede optar por incluir un archivo de finalización, pero se recomiendan los archivos de manifiesto. "

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_notify"
>title="Notificar los problemas, cuando se completen y vayan a caducar los datos"
>abstract="Especifique una o varias direcciones de correo electrónico a las que se debe enviar una notificación cuando se haya completado la fuente de datos, cuando esté a punto de caducar o detecten problemas. Separe varias direcciones de correo electrónico con una coma."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_frequency_granularity"
>title="Frecuencia"
>abstract="**Frecuencia de envío** (fuentes activas): la frecuencia con la que se envía la fuente de datos. Los envíos por hora contienen los datos correspondientes a una hora, mientras que los envíos diarios contienen los datos correspondientes a un día.<p>Cada envío también revisa una ventana móvil de procesamiento de treinta días para calificar los segmentos, calcular las sesiones y conservar los valores de dimensión. Tanto la ventana de procesamiento como el retraso en el procesamiento pueden influir en los eventos que se incluyen."

<!-- markdownlint-enable MD034 -->

1. Inicie sesión en [experiencecloud.adobe.com](https://experiencecloud.adobe.com) con sus credenciales de Adobe ID.

1. Selecciona [!UICONTROL **Customer Journey Analytics**] del conmutador de aplicaciones ![Aplicación](/help/assets/icons/Apps.svg) en la parte superior derecha de la interfaz.

1. En la barra de navegación superior, vaya a [!UICONTROL **Componentes**] > [!UICONTROL **Exportaciones**].

1. Select usa la ficha [!UICONTROL **Fuentes de datos**].

1. Select [!UICONTROL **Crear**] en la esquina superior derecha de la pantalla.

   O bien, si no se han creado fuentes de datos anteriormente, seleccione [!UICONTROL **Crear fuente de datos**] en la tabla vacía.

   Aparece una página con las siguientes fichas: [!UICONTROL **Detalles**], [!UICONTROL **Estructura de datos**] y [!UICONTROL **Envío**].

   ![Nueva página de fuente de datos](assets/data-feed-new.png)

1. En la ficha [!UICONTROL **Detalles**], rellene los campos siguientes:

   | Campo | Función |
   |---------|----------|
   | [!UICONTROL **Nombre**] | El nombre de la fuente de datos. Los nombres deben ser únicos en la vista de datos seleccionada y pueden tener hasta 255 caracteres de longitud. <!--[Learn more](/help/export/analytics-data-feed/df-faq.md#must-feed-names-be-unique)--> |
   | [!UICONTROL **Etiquetas**] | Aplique cualquier etiqueta a la fuente de datos para facilitar la categorización. También puede agregar etiquetas más adelante, tal como se describe en [Etiquetar una fuente de datos](/help/components/exports/cja-data-feeds/df-manage-feeds.md#tag-a-data-feed). |
   | [!UICONTROL **Descripción**] | Especifique una descripción para la fuente de datos (máximo 500 caracteres). La descripción que agregue será visible al [ver los detalles de la fuente de datos](/help/components/exports/cja-data-feeds/df-manage-feeds.md#view-data-feed-details) o al [editar la fuente de datos](/help/components/exports/cja-data-feeds/df-manage-feeds.md#edit-a-data-feed). |
   | [!UICONTROL **Vista de datos**] | Select muestra la vista de datos que contiene los datos que desea exportar.<p>Tenga en cuenta lo siguiente al seleccionar una vista de datos:</p> <ul><li>Si se crean varias fuentes de datos para la misma vista de datos, cada fuente de datos debe tener definiciones de columnas diferentes.</li><li>La lista de columnas disponibles depende de la empresa de inicio de sesión a la que pertenezca la vista de datos seleccionada. Si cambia la vista de datos, puede cambiar la lista de columnas disponibles. </li></ul> |

1. Seleccione [!UICONTROL **Siguiente**].

1. En la ficha [!UICONTROL **Estructura de datos**], asegúrese de que la vista de datos correcta esté seleccionada en el campo **[!UICONTROL Vista de datos]**.

   <!--add screenshot-->

1. En el menú desplegable [!UICONTROL **Segmentos**], busque y seleccione cualquier segmento para filtrar los datos incluidos en la fuente.

   Cuando se aplican varios segmentos, se unen con un operador AND. Para unir segmentos con un operador OR, primero debe crear un nuevo segmento en el generador de segmentos y, a continuación, aplicar el nuevo segmento a la fuente de datos.

   Los segmentos que aplique aquí se añaden a los que ya se puedan aplicar en la vista de datos.

1. (Opcional) En el carril izquierdo, utilice el campo **search** para localizar componentes específicos. O bien, seleccione el icono **Ordenar** ![Icono de ordenar componentes](/help/assets/icons/SortOrderDown.svg) para aplicar cualquiera de las siguientes opciones de ordenación:

   | Opción | Función |
   | --------- | ---------- |
   | [!UICONTROL **Recomendado**] | Ordena los componentes con los recomendados en la parte superior de la lista. Los componentes que usted u otras personas de su organización utilizan con más frecuencia y más recientemente aparecen en la parte superior de la lista. |
   | [!UICONTROL **Alfabético**] | Ordena los componentes alfabéticamente. |
   | [!UICONTROL **Categórica**] | Ordena componentes similares a [!UICONTROL **Recomendado**], excepto que los componentes se agrupan por separado en lugar de mezclarse. |

1. Agregue componentes a la configuración de la fuente de datos. El carril izquierdo muestra solo los componentes válidos para las fuentes de datos.

   * **Arrastrar y soltar**: arrastre los componentes desde el carril izquierdo al lienzo. Mantenga presionado **[!UICONTROL Mayús]** o **[!UICONTROL Comando]** (macOS) o **[!UICONTROL Ctrl]** (Windows) para seleccionar y arrastrar varios componentes a la vez.
   * **Botón Más**: Select el icono Más ![Agregar](/help/assets/icons/Add.svg) junto a cualquier componente del carril izquierdo para agregarlo al lienzo.
   * **[!UICONTROL Mostrar todo]**: Select **[!UICONTROL Mostrar todo]** en la parte inferior de la lista de componentes para abrir un cuadro de diálogo que muestre todos los componentes disponibles. Select marca la casilla de verificación que hay junto a cada componente que desea agregar y, a continuación, selecciona **[!UICONTROL Agregar selección]**. Cuando hay una etiqueta de filtro o término de búsqueda activa en el carril izquierdo, también aparece el botón **[!UICONTROL Agregar todo]**, que le permite agregar todos los resultados filtrados a la vez.

   Tenga en cuenta lo siguiente al agregar campos:

   * Algunos componentes son obligatorios, no son compatibles o tienen restricciones en las fuentes de datos. Para obtener más información, consulte [Disponibilidad de componentes en fuentes de datos](/help/components/exports/cja-data-feeds/df-components.md).

   * Cuando se añade un componente que pertenece a un campo de matriz XDM (por ejemplo, un campo de propuesta Adobe Journey Optimizer) o un campo de asignación, un cuadro de diálogo le solicita que añada cualquier otro componente del mismo subevento. En la salida de la fuente de datos, todos estos componentes aparecen en una sola columna. Para obtener más información, consulte [Componentes de subevento en las fuentes de datos](/help/components/exports/cja-data-feeds/df-sub-event.md)

1. (Opcional) Reordene los componentes del lienzo arrastrándolos. El orden definido se conserva como el orden de las columnas en el archivo de fuente de datos exportado.

1. (Opcional) Cambie el tamaño de las columnas del lienzo arrastrando el borde de la columna.

   Los anchos de columna se guardan en una cookie y se conservan la próxima vez que vuelva a esta fuente de datos en el mismo explorador.

1. (Opcional) Cambie el ID de salida de un componente. El ID de salida es el nombre de columna en la salida de la fuente de datos.

   De forma predeterminada, el ID de salida es el ID del componente en snake_case. Cambiar el ID de salida solo afecta a esta fuente de datos. No cambia el ID del componente en la vista de datos. En la vista previa del esquema, el valor `id` es el identificador de salida.

   Los ID de salida deben:

   * Ser único dentro de la fuente de datos.
   * Contener solo letras, números y guiones bajos (`_`). No se permiten espacios, puntos (`.`), guiones (`-`), barras diagonales (`/`) y otros caracteres especiales.
   * Comience con una letra o un guion bajo.
   * Debe tener 255 caracteres o menos.

   Los identificadores de salida no pueden comenzar por `_cja`, que está reservado para el uso de Adobe.

   Puede cambiar los ID de salida de uno en uno o de forma masiva:

   +++ Para cambiar el ID de salida de un solo componente

   1. Pase el ratón sobre un componente del lienzo y seleccione el icono de información ![Información](/help/assets/icons/InfoOutline.svg).

   1. Select usa el icono de edición ![Editar](/help/assets/icons/Edit.svg) junto al identificador y, a continuación, especifica un nuevo identificador de salida.

      <!--add screenshot-->

   +++

   +++ Para cambiar varios ID de salida a la vez

   1. Debajo del panel **[!UICONTROL Vista previa del esquema]**, seleccione **[!UICONTROL Editar masivamente los ID de salida]**.

   1. Select **[!UICONTROL Copie]** y luego pegue el JSON en un editor de texto u otra herramienta.

   1. Actualice los valores `id`, que son los identificadores de salida. No puede cambiar los nombres de los componentes (`name`) ni los tipos (`type` y `dataType`).

   1. Pegue el JSON editado de nuevo en el cuadro de diálogo, reemplazando el JSON existente y luego seleccione **[!UICONTROL Validar]**.

   1. Revise el número de ID cambiados, ID sin modificar y errores. Si hay errores, seleccione **[!UICONTROL Atrás]** para corregirlos.

   1. Select **[!UICONTROL Aplicar cambios]**.

   <!--SME CHECK: How are JSON entries matched to components (order or name)? What happens if entries are reordered, removed, or added? Where are error details shown?-->

   +++

1. (Opcional) Use los paneles **[!UICONTROL Resumen de fuente]** y **[!UICONTROL Vista previa de esquema]** en la parte derecha de la página para revisar la estructura de datos antes de continuar:

   * **[!UICONTROL Resumen de fuente]** muestra un recuento activo del total de componentes, columnas, dimensiones y métricas que agregó.
   * La **[!UICONTROL Vista previa del esquema]** muestra una representación JSON del esquema de la fuente de datos que se actualiza a medida que se agregan o reordenan componentes.
   * El botón **[!UICONTROL Filas de ejemplo]** abre un cuadro de diálogo que muestra filas de salida de ejemplo para que pueda comprobar que la estructura tiene el aspecto correcto. Este cuadro de diálogo solo muestra datos de ejemplo y no refleja los datos reales.

   <!--add screenshot-->

1. En la ficha [!UICONTROL **Delivery**], en la sección [!UICONTROL **Schedule**], elija el tipo de fuente que desea crear (activa o de relleno) y, a continuación, especifique la frecuencia, el retraso de procesamiento y otras opciones de configuración:

   <!--add screenshot-->

   | Campo | Función |
   |---------|----------|
   | [!UICONTROL **Tipo de fuente**] | Select el tipo de fuente que desea crear:<ul><li>[!UICONTROL **Fuente activa**]: Exporta los datos actuales y futuros cada hora para la fuente por hora o cada día para las fuentes diarias, en función de la ventana de frecuencia.</li><li>[!UICONTROL **Fuente de relleno**]: Exporta datos históricos. Al utilizar una fuente de relleno, los datos históricos se dividen en fragmentos, y cada fragmento contiene datos de un día completo, de medianoche a medianoche en el huso horario de la vista de datos. Los datos se agrupan por día, no se entregan una vez al día. Los datos de relleno se entregan lo más rápido posible.</p></li></ul> |
   | [!UICONTROL **Fecha de inicio**] | La fecha en la que comienza la fuente de datos. Para las fuentes en directo, debe ser hoy o una fecha futura. Para las fuentes de relleno, debe ser una fecha pasada dentro del período de retención de datos de la vista de datos. La fecha de inicio se basa en la zona horaria de la vista de datos. |
   | [!UICONTROL **Fecha de caducidad**] <br/>Disponible solo para las fuentes en directo | La fecha en la que caduca la fuente de datos y ya no se ejecuta. La fecha se basa en la zona horaria de la vista de datos. |
   | [!UICONTROL **Fecha de finalización**]<br/> Disponible solo para fuentes de relleno | La fecha en la que finaliza la fuente de datos. La fecha de finalización no puede ser futura. La fecha se basa en la zona horaria de la vista de datos. |
   | [!UICONTROL **Frecuencia**]<br/> Disponible solo para las fuentes en directo | Select indica con qué frecuencia se debe enviar la fuente de datos. Los eventos con marcas de tiempo incluidas en la ventana de frecuencia se incluyen en la entrega de fuentes de datos. <p>Select para incluir datos de una hora o de un día de duración.</p><ul><li>**Diario**: las fuentes contienen datos de un día completo, de medianoche a medianoche en el huso horario de la vista de datos.</li><li>**Por hora**: las fuentes contienen datos de una sola hora.</li></ul> <p>Cada entrega también utiliza un período de procesamiento móvil de 30 días, que precede e incluye la ventana de frecuencia, para calificar segmentos, calcular sesiones y mantener valores de dimensión. Tanto la ventana de procesamiento como la configuración [!UICONTROL **Demora del procesamiento**] pueden afectar a los eventos que se incluyen. Para obtener más información, consulte [Comprender la ventana de procesamiento](#data-feed-processing-window) y [Comprender el retraso del procesamiento](#data-feed-processing-delay).</p> |
   | [!UICONTROL **Retraso de procesamiento**] | La cantidad de tiempo que Customer Journey Analytics espera antes de procesar un archivo de fuente de datos. Los eventos que llegan tarde y que se producen durante el período de tiempo de retraso del procesamiento se incluyen en la fuente de datos. <p>Elija un retraso que sea lo suficientemente largo como para que los datos más lentos de su conexión terminen de procesarse. Si el retraso es demasiado corto, los datos que aún se están procesando no se incluirán en el archivo de la fuente de datos.</p><p>El retraso mínimo del procesamiento es de dos horas. El valor predeterminado depende de si la conexión incluye conjuntos de datos del conector de origen de Analytics y si la vinculación está habilitada. Algunos tipos de datos requieren un retraso más largo. El retraso que elija dependerá de los tipos de datos de la conexión, como datos de flujo continuo, por lotes, vinculados, búsqueda o de perfil.</p><p>Antes de configurar esta opción, vea los detalles y ejemplos descritos en la sección siguiente, [Comprenda el retraso de procesamiento](#data-feed-processing-delay).</p> |
   | [!UICONTROL **Formato de compresión**] | Select usa el formato de compresión para los archivos de salida de Parquet que se envían a su destino de nube. Elija entre los siguientes formatos:<ul><li>[!UICONTROL **Rápido**]: Compresión y descompresión rápidas con tamaños de archivo moderados. Ampliamente compatible con plataformas de datos modernas como BigQuery, Snowflake y Apache Spark.</li><li>[!UICONTROL **GZip**]: Ampliamente compatible, incluso con herramientas que no admiten Snappy de forma nativa. Se recomienda si la canalización descendente requiere un estándar de compresión ampliamente reconocido.</li><li>[!UICONTROL **Z Standard (Zstd)**]: Alta eficiencia de compresión con descompresión rápida. Adecuado si minimizar el tamaño del archivo es una prioridad y sus herramientas admiten Zstd.</li></ul><p>Todos los formatos comprimen los datos dentro de cada archivo de Parquet, una columna a la vez, de modo que el almacén de datos aún puede leer solo las columnas que necesita una consulta.</p><p>Para obtener información sobre las ventajas de Parquet y cómo consultar o cargar los archivos después de enviarlos, vea [Trabajar con archivos de Parquet en las fuentes de datos](/help/components/exports/cja-data-feeds/df-parquet.md).</p> |

1. En la ficha [!UICONTROL **Delivery**], en la sección [!UICONTROL **Destination**], configure el destino al que desea enviar los datos.

   >[!NOTE]
   >
   >Al configurar el destino de un informe, tenga en cuenta lo siguiente:
   >
   ><!--* Adobe recommends using a cloud account for your report destination. [Legacy FTP and SFTP accounts](/help/components/locations/configure-import-accounts.md) are available, but are not recommended.-->
   >* Todas las cuentas de nube que haya configurado anteriormente están disponibles para su uso en fuentes de datos. Puede configurar cuentas en la nube desde el administrador Ubicaciones, en [Componentes > Exportaciones > Cuentas de ubicación](/help/components/exports/cloud-export-accounts.md).
   >
   >* Las cuentas de nube de están asociadas a su cuenta de usuario de Customer Journey Analytics. Otros usuarios no pueden usar ni ver las cuentas de nube que configure a menos que las ponga a disposición de todos los usuarios de su organización.
   >
   >* Puede editar cualquier ubicación que cree desde el administrador Ubicaciones en [Componentes > Exportaciones > Ubicaciones](/help/components/exports/cloud-export-locations.md).

   Complete los campos siguientes:

   | Campo | Función |
   |---------|----------|
   | [!UICONTROL **Ver destinos para todos los usuarios**] | Si es administrador del sistema, puede activar esta opción para ver los destinos creados por todos los usuarios de su organización. Cuando esta opción está desactivada, solo se muestran los destinos que ha creado. |
   | [!UICONTROL **Cuenta**] | Realice cualquiera de los siguientes pasos:<ul><li>**Use una cuenta existente:** Select en el menú desplegable situado junto al campo **[!UICONTROL Cuenta]**. O bien, empiece a escribir el nombre de la cuenta y, a continuación, selecciónela en el menú desplegable. <p>Las cuentas solo están disponibles si las ha configurado o si se comparten con una organización de la que forma parte.</p></li><li>**Crear una nueva cuenta:** Select **[!UICONTROL Agregar cuenta]** dentro del menú desplegable **[!UICONTROL Cuenta]**. Para obtener información sobre cómo configurar la cuenta, consulte [Configurar cuentas de exportación en la nube](/help/components/exports/cloud-export-accounts.md).</li></ul> |
   | [!UICONTROL **Ubicación**] | Realice cualquiera de los siguientes pasos:<ul><li>**Use una ubicación existente:** Select en el menú desplegable situado junto al campo **[!UICONTROL Ubicación]**. O bien, empiece a escribir el nombre de la ubicación y, a continuación, selecciónela en el menú desplegable.</li><li>**Crear una nueva ubicación:** Select **[!UICONTROL Agregar ubicación]** dentro del menú desplegable **[!UICONTROL Ubicación]**. Para obtener información sobre cómo configurar la ubicación, consulte [Configurar ubicaciones de exportación de la nube](/help/components/exports/cloud-export-locations.md).</li></ul> |
   | [!UICONTROL **Anular ruta de acceso o nombre de archivo predeterminado**] | Active esta opción para anular la ruta predeterminada o el nombre de archivo definido para la ubicación seleccionada. La anulación solo se aplica a este feed de datos y determina a qué lugar se envían los archivos del feed de datos.<p>Cuando esta opción está habilitada, se muestra el campo [!UICONTROL **Ruta de acceso o nombre de archivo**].</p> |
   | [!UICONTROL **Ruta de acceso o nombre de archivo**]<br/> Disponible únicamente cuando está habilitada la opción [!UICONTROL **Anular ruta de acceso o nombre de archivo predeterminado**] | Especifique una ruta de acceso o un nombre de archivo (o ambos) para determinar dónde se enviarán los archivos en la ubicación seleccionada. Para guardar archivos en la carpeta de nivel superior de la ubicación, especifique `/`.<p>En el caso de las fuentes activas, puede utilizar cualquiera de las siguientes variables para hacer dinámica la ruta de acceso o el nombre de archivo:</p><ul><li>**{yyyy}**: año natural de 4 dígitos (distingue mayúsculas de minúsculas)</li><li>**{yy}**: año natural de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{MM}**: mes de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{dd}**: día de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{HH}**: hora de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{mm}**: minutos de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{ss}**: segundos de 2 dígitos (distingue mayúsculas de minúsculas)</li><li>**{fff}**: nanosegundos de 3 dígitos (distingue mayúsculas de minúsculas)</li><li>**{instance_id}**: UUID de solicitud (instancia)</li><li>**{export_id}**: UUID de exportación (programación)</li><li>**{idx}**: inicio del índice desde 0 (incrementado para cada archivo)</li><li>**{total}**: número total de archivos para todo el trabajo de transferencia</li><li>**{completion_millis}**: tiempo de transferencia en milisegundos</li></ul><p>Por ejemplo, si especifica `${yyyy}/${MM}/${dd}/my-feed-${instance_id}-${idx}`, una fuente activa que se entregue el 15 de enero de 2027 tendría la siguiente ruta de acceso y nombre de archivo: `[prefix_folder_name]/2027/01/15/my-feed-[UUID]-1.parquet`</p> |
   | [!UICONTROL **Notificar problemas, cuando se complete y cuando caduque**] | Especifique una o varias direcciones de correo electrónico a las que se debe enviar una notificación cuando se haya completado la fuente de datos, cuando esté a punto de caducar o detecten problemas. Separe varias direcciones de correo electrónico con una coma. |
   | [!UICONTROL **Habilitar manifiesto**] | Elija si desea incluir un archivo de manifiesto con cada entrega de feed de datos. El archivo de manifiesto contiene información para cada archivo incluido en la fuente de datos. |

1. Seleccione **[!UICONTROL Guardar]**.

   La fuente de datos se ha agregado a la pestaña [!UICONTROL Fuentes de datos] de la página [!UICONTROL Exportaciones]. Para obtener información sobre cómo editar, detener, pausar, activar, etiquetar y archivar fuentes de datos, así como ver su historial de trabajos, consulte [Administrar fuentes de datos](/help/components/exports/cja-data-feeds/df-manage-feeds.md).

## Comprender la ventana de procesamiento {#data-feed-processing-window}

La **ventana de procesamiento** es un período móvil de 30 días que precede e incluye la ventana de frecuencia (hora o día) seleccionada. Customer Journey Analytics utiliza los datos de la ventana de procesamiento para procesar cada entrega de fuente de datos. La ventana de procesamiento siempre es de 30 días y no se puede cambiar.

La ventana de frecuencia determina qué eventos se incluyen en el envío. La ventana de procesamiento proporciona el contexto histórico necesario para clasificar correctamente esos eventos, como para qué segmentos cumplen los requisitos, a qué sesión pertenecen y qué valores de dimensión persisten.

La ventana de procesamiento, junto con la ventana de frecuencia, funciona de manera similar a la ventana de informes de Analysis Workspace. Sin embargo, existen [diferencias clave](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window). Estas diferencias pueden provocar discrepancias de datos entre los informes de Workspace y las entregas de fuentes de datos.

La calificación de segmentos, el cálculo de sesiones, la persistencia de dimensiones y las transformaciones de campos derivados se tienen en cuenta al procesar datos dentro de la ventana de procesamiento:

### Calificación de segmentos

Cuando se aplica un segmento a la definición de la fuente de datos, los datos de la ventana de procesamiento determinan qué eventos, sesiones o personas cumplen los requisitos para el segmento. La configuración del contenedor del segmento determina el ámbito. (Los contenedores posibles son: Persona, Sesión o Evento. B2B incluye los siguientes contenedores adicionales: Cuenta global, Cuenta, Oportunidad, Grupo de compra).

>[!BEGINSHADEBOX]

**Ejemplo:**

Supongamos que desea crear una fuente de datos para comprender el comportamiento de los usuarios que forman parte de una campaña de marketing específica, la Campaña B.

Para ello, aplica un segmento a la fuente de datos llamado _Usuarios en la campaña B_, lo que indica que solo los eventos vinculados a los usuarios de este segmento deben incluirse en la fuente de datos.

En este caso, los usuarios se incluyen en la fuente de datos solamente si cumplen **ambas** de las siguientes condiciones:

* El usuario tenía un evento con una marca de tiempo dentro de la ventana de frecuencia de fuente de datos (la hora o el día dados de la fuente de datos).
* El usuario se calificó para el segmento _Campaign B_ **en algún momento dentro de la ventana de procesamiento**.

  Por ejemplo, un usuario que calificó para el segmento hace **9 días está incluido** en la fuente de datos. No se incluye a un usuario que se calificó por última vez hace **45 días**, ya que ese evento queda fuera de la ventana de procesamiento de 30 días.

>[!ENDSHADEBOX]

### Cálculo de sesión

Los límites de la sesión se calculan utilizando todos los eventos de la ventana de procesamiento, no solo los eventos de la ventana de frecuencia. Una sesión que se inició antes de la ventana de frecuencia se sigue reconociendo como la misma sesión.

El ID de sesión se basa en la persona, la hora de inicio de la sesión y la configuración de sesión de la vista de datos. Una sesión mantiene el mismo ID de sesión en todas las entregas, para que pueda unirse a los eventos de una sesión que incluya varias entregas por hora o por día.

Tenga en cuenta lo siguiente al trabajar con sesiones en fuentes de datos:

* Si una sesión se inicia antes de la ventana de procesamiento, sus eventos anteriores no están disponibles, por lo que los valores de la sesión pueden diferir de los de Analysis Workspace. Para obtener más información, consulte [Comprender las discrepancias de datos entre las fuentes de datos y Analysis Workspace](/help/components/exports/cja-data-feeds/df-comparison-workspace.md).
* Al cambiar la configuración de sesión en la vista de datos, se cambian los ID de sesión. Los ID de sesión de entregas posteriores no coinciden con los ID de sesión de entregas anteriores.

### Persistencia de Dimension

Al establecer la persistencia en una dimensión, también se establece una caducidad que determina cuánto tiempo persiste el elemento de dimensión más allá del evento en el que está establecido.

La ventana de procesamiento limita la persistencia para cada configuración de caducidad. No se tienen en cuenta los valores establecidos antes de la ventana de procesamiento, excepto con caducidad de [!UICONTROL **Custom Time**]:

* [!UICONTROL **Sesión**]: los valores persisten hasta el final de la sesión. Si se inicia una sesión antes de la ventana de procesamiento, no se tienen en cuenta los valores establecidos antes de la ventana de procesamiento.
* [!UICONTROL **Ventana de informes de personas**]: se usa la ventana de procesamiento de 30 días como caducidad. Solo persisten los valores configurados dentro de la ventana de procesamiento.
* [!UICONTROL **Tiempo personalizado**]: los valores persisten para el tiempo personalizado establecido en la dimensión. Si el tiempo personalizado supera la ventana de procesamiento de 30 días, la fuente de datos retrocede antes del inicio de la ventana de procesamiento (hasta 90 días o hasta 13 meses en B2B edition) para que los valores de dimensión establecidos antes de la ventana de procesamiento puedan persistir en eventos en la entrega.

  <!--FOLLOW-UP: Remove this note when the persistence back-end change (AN-495620) ships. Also remove the matching sentence in df-comparison-workspace.md (Dimension persistence bullet).-->

  >[!NOTE]
  >
  >Actualmente, las caducidades de Tiempo personalizado están limitadas a la ventana de procesamiento de 30 días. Si el tiempo personalizado supera los 30 días, se utiliza la ventana de procesamiento como caducidad y no se tienen en cuenta los valores establecidos antes de la ventana de procesamiento. La compatibilidad con tiempos personalizados que se extienden más allá de la ventana de procesamiento estará disponible próximamente.

* [!UICONTROL **Métrica**]: los valores persisten hasta que se produce la métrica seleccionada. No se tienen en cuenta los valores establecidos antes de la ventana de procesamiento.

Para obtener más información acerca de cómo establecer la persistencia en dimensiones dentro de la vista de datos, vea [Configuración del componente de persistencia](/help/data-views/component-settings/persistence.md). Para obtener información sobre las diferencias entre la persistencia de las fuentes de datos y Analysis Workspace, consulte [Comprender las discrepancias de datos entre las fuentes de datos y Analysis Workspace](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window).

>[!BEGINSHADEBOX]

**Ejemplo:**

Imagine que en la fuente de datos desea saber qué usuarios de campañas de marketing vieron originalmente antes de llegar al sitio.

Para ello, establezca la persistencia en la dimensión Campañas con Original como modelo de asignación y [!UICONTROL **Ventana de informes de personas**] como caducidad.

En este caso, la campaña original solo se mostrará en la salida de la fuente de datos si los usuarios cumplen **ambas** de las siguientes condiciones:

* El usuario tenía un evento con una marca de tiempo dentro de la ventana de frecuencia de fuente de datos (la hora o el día dados de la fuente de datos).

* El usuario calificó para la campaña original **en algún momento dentro de la ventana de procesamiento**.

  Si el usuario calificó para la campaña original hace 9 días, la campaña original **se incluye** en la fuente de datos. Si el usuario se calificó hace 45 días, la campaña original **no se incluye** porque queda fuera de la ventana de procesamiento de 30 días.

>[!ENDSHADEBOX]

### Transformaciones de campo derivadas

Cualquier función de campo derivada que haga referencia a contenedores utiliza la ventana de procesamiento en las exportaciones de fuentes de datos. ¿Qué capacidades de fecha existen en los campos derivados? <!--Not sure how this applies.-->

## Comprensión del retraso del procesamiento {#data-feed-processing-delay}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_processing_delay"
>title="Retraso en el procesamiento"
>abstract="La cantidad de tiempo que el sistema espera antes de procesar un archivo de feed de datos. Cualquier evento tardío que se produzca durante el período de tiempo de retraso se incluye en el feed.<p>El retraso mínimo del procesamiento es de dos horas, pero algunos tipos de datos requieren más. Elija un retraso que sea lo suficientemente largo como para que los datos sean los más lentos de su conexión. Si el retraso del procesamiento es demasiado corto, es posible que algunos datos no se incluyan en el feed.</p>"

<!-- markdownlint-enable MD034 -->

### Funcionamiento del retraso del procesamiento

El retraso del procesamiento es la cantidad de tiempo que Customer Journey Analytics espera antes de procesar un archivo de fuente de datos. Los eventos que llegan tarde y que se producen durante el período de tiempo de retraso del procesamiento se incluyen en la fuente de datos.

Los retrasos de procesamiento son necesarios por varios motivos, como tener en cuenta la latencia de la canalización, dar a las implementaciones móviles la oportunidad de que los dispositivos sin conexión se conecten y envíen datos o adaptarse a los procesos del lado del servidor de la organización en la administración de archivos procesados anteriormente.

El retraso mínimo del procesamiento es de dos horas, pero algunos tipos de datos requieren un retraso mayor.

>[!BEGINSHADEBOX]

**Ejemplo:**

Supongamos que una fuente de datos por hora incluye datos de 1:00 p. m. a 2:00 p. m. y que el retraso de procesamiento es de 2 horas. El procesamiento de ese archivo de fuente de datos comienza a las 4:00 p.m. e incluye cualquier dato que haya llegado antes de que comience el procesamiento.

>[!ENDSHADEBOX]

### Elija un retraso de procesamiento basado en los datos

Los distintos tipos de datos tardan distintos tiempos en estar disponibles en Customer Journey Analytics. Los datos pasan por dos fases de procesamiento, y el tiempo de cada fase se suma al total.

Elija un retraso de procesamiento lo suficientemente largo como para que los datos más lentos de la conexión completen ambas fases. Si el retraso es demasiado corto, los datos que aún se están procesando no se incluirán en el archivo de la fuente de datos.

Cuando se crea una fuente de datos, el retraso de procesamiento toma de forma predeterminada un valor recomendado en función de los conjuntos de datos de la conexión. El retraso básico es de 2 horas. Incluir un conjunto de datos del conector de origen de Analytics agrega 2 horas y habilitar la vinculación para cualquier conjunto de datos agrega 4 horas:

| Conjuntos de datos de la conexión | Retraso de procesamiento predeterminado |
|---|---|
| Al menos un conjunto de datos de conector de origen de Analytics y al menos un conjunto de datos vinculado | 8 horas |
| Al menos un conjunto de datos vinculado y ningún conjunto de datos del conector de origen de Analytics | 6 horas |
| Al menos un conjunto de datos de conector de origen de Analytics y ningún conjunto de datos vinculado | 4 horas |
| No hay conjuntos de datos enlazados ni conjuntos de datos del conector de origen de Analytics | 2 horas |

Puede elegir un retraso más corto, hasta el mínimo de 2 horas, pero aparece una advertencia porque es posible que algunos datos no se incluyan en la fuente de datos.

#### Fase 1: Los datos llegan al lago de datos de Experience Platform

Las horas de llegada varían según el tipo de datos que esté recopilando. Elija un retraso que se adapte al tipo de datos que está recopilando.

* **Conjuntos de datos de eventos de Edge Network o de la transmisión por secuencias**: Los datos suelen llegar al lago de datos en un plazo de 60 minutos (consulte [Latencias](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de datos del conector de origen de Analytics**: Los datos suelen llegar al lago de datos en un plazo de 2,25 horas (consulte [Latencias](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de datos de otros conectores de origen**: la latencia varía según el conector de origen y según el momento en que se envían los lotes. El procesamiento ascendente en Experience Platform, como la preparación de datos, puede añadir más tiempo.

* **Conjuntos de datos de búsqueda**: El tiempo para que los datos lleguen al lago de datos depende de la frecuencia con la que se carguen. Los datos de búsqueda suelen cargarse como una copia completa de una base de datos, en la que solo ha cambiado un pequeño porcentaje de registros. Cargar datos de búsqueda en lotes más pequeños para acortar el tiempo de procesamiento.

  Las cargas pequeñas suelen procesarse dentro del plazo mínimo.

  Las cargas grandes (por ejemplo, una carga semanal de millones de registros) se procesan con una prioridad inferior y pueden tardar entre 3 y 4 horas más. En el caso de cargas grandes, los datos de evento no se retrasan, pero los valores de búsqueda podrían no reflejar las actualizaciones más recientes.

* **Conjuntos de datos de perfil**: El tiempo para que los datos lleguen al lago de datos depende de la frecuencia con la que se carguen. Los datos de perfil generalmente se incorporan en lotes grandes, como una instantánea diaria de la tabla de perfiles completa. Cargar datos de perfil en lotes más pequeños para acortar el tiempo de procesamiento.

  Las cargas pequeñas suelen procesarse dentro del plazo mínimo.

  Las cargas grandes (por ejemplo, una carga semanal de millones de registros) se procesan con una prioridad inferior y pueden tardar entre 3 y 4 horas más. En el caso de cargas grandes, los datos de evento no se retrasan, pero los valores de perfil pueden no reflejar las actualizaciones más recientes.

#### Fase 2: Los datos se incorporan del lago de datos a Customer Journey Analytics

Los tiempos de ingesta de datos varían en función de si el conjunto de datos tiene la vinculación habilitada.

* **Conjuntos de datos no enlazados**: Esto puede tardar hasta 90 minutos (vea [Latencias](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de datos enlazados**: la vinculación puede llevar hasta cuatro horas además de los 90 minutos que tardan los conjuntos de datos no enlazados (consulte [Latencias](/help/technotes/guardrails.md#latencies)). Los datos que se actualizan mediante una reproducción de vinculación generalmente no se incluyen en los archivos de fuente de datos que ya se procesaron.

>[!BEGINSHADEBOX]

**Ejemplo:**

Si la conexión incluye varios tipos de datos, elija un retraso que se adapte a los datos más lentos. En el siguiente ejemplo, son aproximadamente 8 horas.

La configuración puede añadir hasta 4 horas a la ingesta en Customer Journey Analytics. Para tener en cuenta esto, añada cuatro horas al retraso de cualquier dato vinculado.

| Fuente de datos | Fase 1: Llegada al lago de datos | Fase 2: Ingesta en Customer Journey Analytics | Total |
| --- | --- | --- | --- |
| Ingesta de Edge Network o streaming | 60 minutos | 90 minutos <p>Sin costura</p> | 2,5 horas |
| Conector de origen de Analytics | 2,25 horas | 90 minutos + 4 horas para la vinculación <p>Con vinculación</p> | 7,75 horas |

>[!ENDSHADEBOX]


