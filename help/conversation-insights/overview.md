---
title: Información general de Conversation Insights
description: Obtenga información acerca del valor y la terminología de Perspectivas de conversación y descubra cómo funciona Perspectivas de conversación.
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:02:10.598Z'
TQID: 'https://experienceleague.adobe.com/5PahkoK4v7-PemV3onXn-CWL66hqVGuNauDBDlAeoeo'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights (CJA)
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: b8df7948f34976921078790fe74b57bf4489173b
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 1%
---
# Información de conversación

{{release-limited-testing}}

Conversation Insights le permite analizar las conversaciones a partir de las experiencias de agente que ofrece a sus clientes. Estas experiencias del agente pueden basarse en modelos de lenguaje de gran tamaño (LLM) o en conversaciones humanas. Por ejemplo, un bot de chat que interactúa con un cliente o un centro de llamadas transcribe.

Conversation Insights analiza las conversaciones a escala y proporciona contexto para estas conversaciones dentro del recorrido completo del cliente. A través de Conversation Insights, puede comprender el impacto de los agentes en los resultados reales del usuario.

Conversation Insights soluciona los problemas que podría experimentar. Por ejemplo:

* No tiene insight sobre lo que sucede cuando los clientes interactúan con agentes (LLM o humanos) en el contexto del recorrido.
* No tiene la capacidad de comprender lo siguiente:
  * lo que los agentes les dicen a los clientes a escala.
  * cómo los clientes interactúan con los agentes a escala.
  * ¿Cuál es el impacto general en los KPI como resultado de estas interacciones?
* Puede crear experiencias auténticas para adaptarse a las cambiantes preferencias de usuario.

Con Perspectivas de conversación puede comprender lo siguiente:

* Lo que los agentes les dicen a los usuarios.
* Lo que los usuarios piden a los agentes.
* Cómo afectan las conversaciones a los KPI.

Puede determinar el rendimiento de sus agentes frente a las directivas, la adherencia de los agentes a las directrices de marca y si los resultados justifican el coste de funcionamiento de los agentes.

>[!IMPORTANT]
>
>Usted es responsable de garantizar que los datos de conversación que proporcione a Adobe cumplan con sus obligaciones de privacidad y protección de datos aplicables, incluida la eliminación o el envío de información de identificación personal (PII) cuando sea necesario. Adobe no analiza los datos de conversación en busca de PII u otra información confidencial y no sanea, redacta ni elimina automáticamente dicha información de los datos que proporcione.



## Conceptos

En un nivel superior en Perspectivas de conversación, una [conversación](#conversation) es una secuencia de [turnos](#turn) correlacionados. Cada turno puede haber enviado de forma independiente [prompt](#prompt), [response](#response) y [feedback](#feedback) eventos. Las [señales](#signal) son observaciones estructuradas que se derivan de la conversación, mientras que el conjunto de datos combinado reúne los eventos y señales de origen para la generación de informes.

Conversation Insights analiza las interacciones del agente en dos niveles:

* Nivel de [conversación](#conversation): la interacción completa entre un usuario y un agente, que contiene varias vueltas.
* [Activar](#turn) nivel: un ciclo de interacción dentro de esa conversación, que consiste en un mensaje de usuario y una respuesta del agente.

La aplicación o el servicio del agente emite eventos de experiencia relacionados con la conversación en Experience Platform. Los datos de evento de preguntas, respuestas y comentarios pueden llegar de forma independiente. Los servicios de Platform correlacionan y fusionan esos eventos en un registro de nivel de giro, enriquecen opcionalmente los datos con señales extraídas y hacen que los datos resultantes estén disponibles para los informes de Customer Journey Analytics.

### Conversación

Una conversación es la interacción completa entre un usuario y un agente. Puede contener una o varias vueltas.

Una conversación es el nivel de contenedor o agrupación. Ese contenedor es útil para preguntas como las siguientes:

* ¿Cuántas conversaciones ocurrieron?
* ¿Cuál fue el tema general de una conversación?
* ¿Cómo cambió la opinión a lo largo de una conversación?
* ¿Qué conversaciones finalmente llevaron a una conversión?

Para obtener detalles de implementación, consulte el objeto [conversación](./implement.md#conversation) en la documentación de [Implementar perspectivas de conversación](./implement.md).

### Turno

Un giro es un ciclo de interacción dentro de una conversación.

Un giro típico consiste en

* Mensaje de usuario
* Respuesta del agente
* (opcional) Comentarios del usuario

El turno es el objeto analítico principal para fines de elaboración de informes. El servicio de licuadora de conversación combina la información disponible de aviso, respuesta, comentarios y señales en registros de nivel de giro.

Para obtener detalles de implementación, consulte el objeto [turn](./implement.md#turn) en la documentación de [Implementar perspectivas de conversación](./implement.md).

### Preguntar

Una solicitud es la entrada enviada al agente. En la mayoría de los casos de clientes, esta entrada es la pregunta, la solicitud, la instrucción o el mensaje del usuario.

Una solicitud puede contener varios segmentos sin procesar. Por ejemplo, un usuario introduce texto e incluye una dirección URL.

* `Prompt`
  * `"What is the capital of France"`
  * `"https://example.com/france"`

El mensaje es la entrada principal de la que Conversation Insights puede derivar información analítica como la siguiente:

* La intención del usuario
* El asunto o tema
* El tono del usuario
* La opinión del usuario
* Otras señales admitidas

Para obtener detalles de implementación, consulte el objeto [prompt](./implement.md#prompt) en la documentación de [Implementar perspectivas de conversación](./implement.md).

### Respuesta

Una respuesta es el contenido devuelto por el agente u otra parte encuestada.

Una respuesta suele contener diferentes tipos de contenido. Por ejemplo:

* Respuesta principal
* Cita o referencia
* Vínculo
* Imagen
* Contenido promocional

Esta distinción es útil porque el análisis debe separar la respuesta principal de los vínculos de soporte, las citas, los anuncios u otros componentes de respuesta.

Para obtener detalles de implementación, consulte el objeto [response](./implement.md#response) en la documentación de [Implementar Perspectivas de conversación](./implement.md).

### Comentarios

Los comentarios son la evaluación explícita o la reacción del usuario a la interacción.

Los comentarios pueden contener:

* Texto de comentarios de forma libre
* Una clasificación numérica.
* Una clasificación de clasificación
* Uno o más motivos para la clasificación

Los comentarios no están necesariamente disponibles al mismo tiempo que el mensaje o la respuesta. Puede enviar los comentarios más adelante desde la aplicación o el servicio del agente, una vez que el usuario haya evaluado la respuesta.

Para obtener más información sobre la implementación, consulte el objeto [feedback](./implement.md#feedback) en la documentación de [Implementar perspectivas de conversación](./implement.md).

### Señal

Una señal es una observación analítica estructurada acerca del contenido de una conversación. El servicio de extracción de señales extrae señales.

Para obtener detalles de implementación, consulte el objeto [signal](./implement.md#signal) en la documentación de [Implementar perspectivas de conversación](./implement.md).


### Agente

Para identificar la aplicación o el servicio del agente, se requiere la información del agente para cada evento de Conversation Insights (solicitud, respuesta, comentarios, señal).

#### Invocaciones de aptitudes

Si la aplicación de experiencia del agente admite la invocación de habilidades que representan capacidades invocadas durante el procesamiento, puede agregar estas invocaciones de habilidades como parte del grupo de campos de información del agente.

Para obtener detalles de implementación, consulte el grupo de campos [información auténtica](./implement.md#agentic-information-field-group) en la documentación de [Implementar perspectivas de conversación](./implement.md).


## Funcionamiento

Conversation Insights se basa en tres funcionalidades principales:

* **Recopilación de datos**: permite a los usuarios comprender cómo realizan sus tareas LLM y los agentes. Se requiere la recopilación de datos para recopilar todos los puntos de datos necesarios.
* **Extracción de señales y fusión de conversaciones**: transforma las respuestas y mensajes no estructurados (también conocidos como giros) en puntos de datos que se pueden registrar, como intención y opinión. Para que los usuarios puedan informar sobre esos puntos de datos a escala.
* **Creación de informes**: para determinar la eficacia y el retorno de la inversión de un agente, analice las conversaciones a escala en el contexto del recorrido del cliente.

El proceso general de recopilación de datos, extracción de señales y fusión de conversaciones se describe en la siguiente sección.

![Ilustración de cómo funciona Conversation Insights](assets/conversation-insights.png){zoomable="yes"}

| | Descripción |
|---|---|
| 1 | Instrumenta la aplicación o el servicio del agente para crear eventos que contengan los conjuntos de datos ![CommentText](/help/assets/icons2/CommentText.svg), respuestas ![CommentReply](/help/assets/icons2/CommentReply.svg) y comentarios ![Feedback](/help/assets/icons2/Feedback.svg).<br/>Para obtener más información sobre cómo instrumentar su aplicación o servicio de agente, consulte la [documentación de implementación](./implement.md). |
| 2 | El servicio de extracción de señales extrae señales de los mensajes ![CommentText](/help/assets/icons2/CommentText.svg), las respuestas ![CommentReply](/help/assets/icons2/CommentReply.svg) y los conjuntos de datos de comentarios ![Feedback](/help/assets/icons2/Feedback.svg) como eventos de señal ![OnAir](/help/assets/icons/OnAir.svg) y almacena estos eventos de señal en un nuevo conjunto de datos.<br>Este paso se implementa como parte de la definición de una [configuración de Perspectivas de conversación](./configure.md). |
| 3 | El servicio de mezcla de conversación combina los eventos de los mensajes ![CommentText](/help/assets/icons2/CommentText.svg), las respuestas ![CommentReply](/help/assets/icons2/CommentReply.svg), los comentarios ![Feedback](/help/assets/icons2/Feedback.svg) y las señales ![OnAir](/help/assets/icons/OnAir.svg) conjuntos de datos de eventos y genera los eventos ![Merge](/help/assets/icons/Merge.svg)combinados en un nuevo conjunto de datos.<br>Este paso se implementa como parte de la definición de una [configuración de Perspectivas de conversación](./configure.md). |
| 4 | El conjunto de datos ![Merge](/help/assets/icons/Merge.svg) combinado pasa a formar parte de la conexión y los componentes definidos en el esquema utilizado para el conjunto de datos combinado pasan a formar parte de la vista de datos.<br>Este paso se implementa como parte de la definición de una [configuración de Perspectivas de conversación](./configure.md). |

