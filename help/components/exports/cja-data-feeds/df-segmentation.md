---
title: Segmentación en fuentes de datos
description: Obtenga información sobre cómo aplicar segmentos a fuentes de datos de Customer Journey Analytics y cómo los intervalos de fechas y la ventana de procesamiento de 30 días afectan a la calificación de segmentos.
keywords: flujo de navegación;fuente de datos;fuente de datos;segmentación;segmentos;intervalo de fechas
feature: Components
hide: true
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
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# Segmentación en fuentes de datos

{{release-limited-testing}}

Las fuentes de datos en Customer Journey Analytics admiten la segmentación, lo que permite filtrar qué filas se incluyen en cada entrega de fuente. Puede aplicar segmentos en el nivel de vista de datos, de fuente o en ambos.

## Dónde se aplican los segmentos

Puede aplicar segmentos a una fuente de datos en dos lugares:

- **Vista de datos**: Un segmento configurado en la vista de datos que se aplica a todas las fuentes que usan esa vista de datos.
- **Fuente de datos**: Un segmento aplicado directamente a una fuente individual, además de cualquier segmento de vista de datos.

Cuando se configuran ambos, Customer Journey Analytics los combina; solo se incluyen en la salida de la fuente las filas que satisfacen ambos segmentos.

## Segmentos que incluyen un intervalo de fechas

Puede utilizar segmentos que incluyan intervalos de fechas dentro de una fuente de datos. Sin embargo, cada entrega siempre contiene los eventos en la ventana de frecuencia de la fuente (una sola hora o día). Si un segmento contiene un intervalo de fechas, filtra filas dentro de la ventana de frecuencia sin desplazar ni expandir la propia ventana.

En cambio, si se aplica un segmento que incluye un intervalo de fechas, la ventana de informes activa cambia para coincidir con el intervalo de fechas del segmento.

## Calificación de segmentos y la ventana de procesamiento

Para los segmentos que utilizan un contenedor de persona o sesión, la calificación viene determinada por los eventos de la ventana de procesamiento, no solo por la ventana de frecuencia. La ventana de procesamiento es un periodo móvil de 30 días que precede e incluye la ventana de frecuencia. No se puede cambiar. Los eventos anteriores a la ventana de procesamiento no se tienen en cuenta.

La configuración del contenedor determina el ámbito:

- **Contenedor de eventos**: solo se incluyen los eventos que coinciden con los criterios del segmento en la ventana de frecuencia.
- **Contenedor de sesión**: se incluyen todos los eventos de las sesiones de calificación dentro de la ventana de frecuencia, donde la calificación de la sesión se evalúa durante la ventana de procesamiento.
- **Contenedor de persona**: todos los eventos de la ventana de frecuencia se incluyen para cualquier persona que cumpla los requisitos durante la ventana de procesamiento.

Para obtener más información sobre la ventana de procesamiento y cómo afecta a la calificación de segmentos, consulte [Comprender la ventana de procesamiento](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

