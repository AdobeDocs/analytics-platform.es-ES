---
title: 'Alternativa de actualización: envíe la capa de datos a Customer Journey Analytics'
description: Aprenda a enviar toda la capa de datos a Customer Journey Analytics en lugar de recopilar datos con el objeto XDM.
role: Admin
solution: Customer Journey Analytics
feature: Basics
exl-id: 3a0d03d1-def0-45e6-8eb2-115b88497e6d
autotag-review: '2026-05-19T08:09:26.880Z'
TQID: 'https://experienceleague.adobe.com/IsYrCVRcY1cd2xSYV7A-iJ2jx8Ku-oZ-BtHu8If-55Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: eed59de6-f140-4dd2-beca-afcbb0f6a2c5
    internal-label: Upgrade
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '744'
ht-degree: 52%
---
# Alternativa de actualización: envíe la capa de datos a Customer Journey Analytics {#data-collection-data-layer}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer"
>title="Envío de la capa de datos a Adobe"
>abstract="En lugar de enviar datos a través de un objeto XDM, puede enviar toda la capa de datos a través del objeto de datos.<br><br>Esta opción ahorra tiempo de implementación al permitirle asignar la capa de datos a XDM, en lugar de rellenar un objeto XDM desde cero. Sin embargo, esta asignación supone una gran cantidad de trabajo porque habrá una cantidad significativa de datos que Adobe no puede interpretar fácilmente. Esta opción también introduce una complejidad adicional a lo largo del tiempo, ya que cualquier campo que añada a los datos más adelante debe asignarse a XDM en la secuencia de datos."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-send-data-layer"
>title="Envío de la capa de datos a Adobe"
>abstract="Configure la implementación para enviar datos a Adobe en el momento deseado y configure la carga útil JSON para que sea la capa de datos en su totalidad."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer-map"
>title="Asignar cada elemento de capa de datos al XDM"
>abstract="Asigne cada elemento de capa de datos al campo XDM deseado. Los elementos de capa de datos que no estén asignados a un campo XDM se pierden de forma permanente, ya que Adobe no sabe dónde ni cómo almacenar esos datos."

<!-- markdownlint-enable MD034 -->

{{upgrade-note}}

Al actualizar a Customer Journey Analytics, Adobe [recomienda una nueva implementación del SDK web de Experience Platform](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md). Sin embargo, dependiendo de varios factores, como el calendario y las restricciones de recursos, los pasos de actualización recomendados podrían no ser prácticos para su organización.

Puede enviar toda la capa de datos a Customer Journey Analytics en lugar de recopilar datos con el objeto XDM. Sin embargo, esta alternativa introduce una complejidad adicional a lo largo del tiempo.

## Ventajas y desventajas

Este método se excluye mutuamente con [usando la lógica de recopilación de datos de AppMeasurement con Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-alternative-appmeasurement.md), ya que ambos métodos realizan la misma tarea.

A continuación se indican las ventajas y desventajas de utilizar esta alternativa de actualización:

| Ventajas | Desventajas |
|----------|---------|
| <ul><li>**Ofrece todas las ventajas de alojar datos en Experience Edge Network**: <p>Estas ventajas son:</p><ul><li>Informes de alto rendimiento y disponibilidad de datos porque Adobe Experience Platform se ha creado para potenciar [casos de uso de personalización en tiempo real](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=es)</li><li>Consolide la implementación para la recopilación de datos de Adobe CX Enterprise entre otros productos de CX Enterprise (AJO, RTCDP, etc.).</li><li>No depende de la nomenclatura de Adobe Analytics (prop, eVar, evento, etc.)</li></ul><li>**Utiliza la lógica actual de la capa de datos**: Este método usa la lógica actual de la capa de datos en lugar de una implementación convencional de Web SDK. Aunque este método requiere cierta configuración, no requiere una implementación completamente nueva desde cero y no requiere rellenar elementos de datos o reglas de etiquetas. Permite asignar datos de la capa de datos a XDM, en lugar de rellenar un objeto XDM desde cero.</li></ul> | <ul><li>**Requiere asignación para enviar datos a Platform**: cuando su organización esté lista para utilizar Customer Journey Analytics, debe enviar los datos a un conjunto de datos en Adobe Experience Platform. <p>Dado que esta opción le permite colocar toda la capa de datos del lado del cliente en el objeto de datos y enviarlo a Adobe, el resultado es una cantidad significativa de datos que Adobe no puede interpretar fácilmente. Para permitir que Adobe interprete los datos, debe utilizar la asignación de secuencia de datos para asignar cada campo individual al campo XDM deseado.</p></li><li>**Implementación rígida**: La implementación está restringida a lo que proporciona la capa de datos en el momento en que se envía la visita. Esto puede ser aceptable para organizaciones con necesidades de datos básicas, pero la mayoría de las organizaciones deben evitar este tipo de implementación rígida en favor de una implementación más flexible que permita rellenar los elementos de datos.</li><li>**Es más difícil implementar futuros cambios**: cualquier campo que agregue a los datos más adelante debe asignarse a XDM en la secuencia de datos.</li></ul> |

{style="table-layout:auto"}

## Pasos básicos

Los pasos básicos para enviar toda la capa de datos a Customer Journey Analytics son los siguientes:

1. Configure la implementación para enviar datos a Adobe en el momento deseado y configure la carga útil JSON para que sea la capa de datos en su totalidad.

   Si su sitio utiliza la capa de datos del cliente de Adobe, envíe su estado calculado en el objeto `data`. Ver [Enviar la capa de datos para su asignación en el conjunto de datos](https://experienceleague.adobe.com/es/docs/experience-platform/collection/acdl/web-sdk#data).

1. Asigne cada elemento de capa de datos al campo XDM deseado.

   Los elementos de capa de datos que no estén asignados a un campo XDM se pierden de forma permanente, ya que Adobe no sabe dónde ni cómo almacenar esos datos.
