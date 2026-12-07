---
title: Introducción al análisis de datos con el chat de compañeros
description: Configure Adobe CX Enterprise Coworker Chat para analizar los datos de Customer Journey Analytics o Adobe Analytics y, a continuación, siga un ejemplo que encuentre la entrega de clientes.
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: ecab23a3f926ad159a9f02e65e37b3cdcf8dcb23
workflow-type: tm+mt
source-wordcount: '2208'
ht-degree: 4%
---
# Introducción al análisis de datos con Coworker Chat

Configure Adobe CX Enterprise Coworker Chat para analizar las vistas de datos de Customer Journey Analytics o los grupos de informes de Adobe Analytics y, a continuación, siga un ejemplo práctico. Para obtener una descripción general de lo que puede hacer con el chat con compañeros, incluidos casos de uso, habilidades y prácticas recomendadas, consulte [Analizar datos con el chat con compañeros](/help/chat/use-cases/data-insights/analytics-overview.md). Para usar Colaborador en un panel de chat en Customer Journey Analytics Analysis Workspace, consulta [Usar la experiencia del producto para Colaborador](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/coworker) en la guía de Customer Journey Analytics.

Antes de empezar, conozca la interfaz de Chat del compañero y las opciones de personalización y, a continuación, asegúrese de que el compañero esté conectado a Customer Journey Analytics o Adobe Analytics y a las vistas de datos o grupos de informes relevantes.

## Antes de empezar

### Acceso a datos y permisos

El chat de compañeros hereda los permisos de Customer Journey Analytics o Adobe Analytics. Solo puede acceder a las vistas de datos, los grupos de informes, las dimensiones, las métricas y los segmentos disponibles en Analysis Workspace.

### Opciones de interfaz y configuración

Antes de usar el chat de Coworker con los datos de Customer Journey Analytics o Adobe Analytics, aprenda a iniciar sesión y administrar las opciones de configuración de las siguientes funciones:

* Entradas de chat
* Conversaciones
* Marketplaces
* Servidores de integración
* Memoria
* Complementos
* Habilidades
* Y más

Para obtener más información, consulte la [Guía de la interfaz de usuario de Coworker Chat](/help/chat/ui-guide.md).

## Verifique sus integraciones de Analytics

Coworker Chat se conecta a Customer Journey Analytics y Adobe Analytics a través de integraciones. Antes de empezar, asegúrese de que la integración de su producto esté conectada.

1. En Compañero de trabajo, seleccione [!UICONTROL **Personalizaciones**] en el carril izquierdo.

1. Select usa la ficha [!UICONTROL **Integraciones**] y, a continuación, asegúrate de que [!UICONTROL **cja-mcp**] y [!UICONTROL **aa-mcp**] estén disponibles en tu lista de servidores conectados.

   Utilice el campo de búsqueda para filtrar rápidamente la lista de integraciones disponibles.

   ![La ficha Integraciones de la página Personalizaciones, filtrada para mostrar aa-mcp](assets/coworker-mcp-aa.png)

1. (Condicional) Si la integración no aparece en la lista, seleccione [!UICONTROL **Agregar servidor**] para agregarla.

   Para obtener más información, consulte [Conectar un servidor](/help/chat/ui-guide.md#server) en la guía de introducción.

## Conéctese a la vista de datos o al grupo de informes adecuados

Una vista de datos es un contenedor de Customer Journey Analytics que determina cómo se interpretan los datos. Un grupo de informes es un contenedor de Adobe Analytics que contiene los datos recopilados de sus sitios y aplicaciones.

Puede tener acceso a varias vistas de datos en Customer Journey Analytics o a grupos de informes en Adobe Analytics. Cada una de ellas puede contener diferentes dimensiones y métricas que el Compañero de trabajo puede utilizar al analizar los datos.

### Decida qué vistas de datos o grupos de informes desea utilizar

Indique a los compañeros los tipos de preguntas que desea responder y pregúntele a qué vistas de datos o grupos de informes tiene acceso que proporcionen esa información. También puede [guardar valores predeterminados de informes en la memoria](#add-a-data-view-or-report-suite-preference-in-memory).

**Usted:**

>[!BEGINSHADEBOX]

Me interesa saber dónde caen los clientes en el recorrido de clientes. ¿A qué vistas de datos de Customer Journey Analytics tengo acceso que puedan responder a esta pregunta?

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

>[!BEGINSHADEBOX]

Tiene acceso a tres vistas de datos. La vista de datos `Customer lifecycle` contiene las siguientes dimensiones y métricas, que serían las mejores para responder a su pregunta.

>[!ENDSHADEBOX]

**Usted:**

>[!BEGINSHADEBOX]

Genial, vamos a usar esa vista de datos.

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

>[!BEGINSHADEBOX]

De acuerdo, usaré la vista de datos de `Customer lifecycle` para responder preguntas futuras en esta sesión de chat.

>[!ENDSHADEBOX]

### Guardar valores predeterminados de informes {#add-a-data-view-or-report-suite-preference-in-memory}

Pida explícitamente a Chat del compañero que recuerde su vista de datos predeterminada o grupo de informes. Por ejemplo, pídale que recuerde que la vista de datos predeterminada es `Customer lifecycle`.

También puede solicitar preferencias para conjuntos de datos, dimensiones y filtros. El compañero evalúa si cada preferencia solicitada es válida.

Revise la tarjeta de confirmación o la notificación en el chat cuando el Compañero guarde la preferencia. El compañero aplica el valor predeterminado guardado cuando es relevante en conversaciones posteriores.

Una preferencia guardada no concede acceso a los datos ni define las métricas. Para ver las exclusiones y preferencias admitidas, consulte [Memoria en el compañero](/help/customizations/memory/what-is-memory.md).

## Ejemplo: Encuentre el lugar de entrega de los clientes

Puede pedirle a Coworker Chat que use sus datos para analizar cualquier pregunta comercial.

Por ejemplo, como administrador de marketing, comerciante o líder de crecimiento, es posible que desee comprender dónde abandonan los clientes la ruta de compra, por qué lo hicieron y qué se puede hacer para aumentar las tasas de conversión.

>[!NOTE]
>
>Las figuras siguientes son datos de ejemplo ilustrativos de un retailer ficticio, [!DNL TechPulse Electronics], que se usa para mostrar la forma de la conversación.

### Los tipos de preguntas que puede hacer

No necesita saber qué es una &quot;visualización de abandonos&quot; o qué métrica se incluye en qué ranura. En su lugar, describa el resultado que le interesa en lenguaje sencillo:

* &quot;¿Dónde estamos perdiendo gente en el camino a comprar?&quot;
* &quot;¿Cuál es mi funnel de conversión completo, de vista de producto a cierre de compra?&quot;
* &quot;¿Qué canales de marketing pierden más entre el carro de compras y la compra?&quot;
* &quot;¿El abandono del carro de compras es peor en móviles o equipos de escritorio?&quot;
* &quot;¿La gente de las redes sociales pagadas se convierte de forma diferente que la gente del correo electrónico?&quot;

### La conversación

#### &#x200B;1. Comience con la pregunta empresarial

**Usted:**

>[!BEGINSHADEBOX]

¿Dónde estamos perdiendo gente en el camino a comprar?

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

Tenga en cuenta que Coworker Chat elige la visualización correcta, secuencia los puntos de contacto e incluso añade los pasos siguientes recomendados.

>[!BEGINSHADEBOX]

![Tabla de Funnel que muestra los recuentos de sesiones, las tasas de conversión y la caída en cada paso desde las sesiones hasta la compra](../../assets/coworker-funnel-response.png)

Esta es una pregunta de funnel. Permítanme ejecutar funnel de conversión para ver dónde se producen los descensos en la ruta de compra.

Aquí es donde estás perdiendo gente:

| Paso de funnel | Count | Conversión a siguiente | Entrega |
| --- | --- | --- | --- |
| Sessions | 137,476 | 45,0% ve un producto | El 55% se va sin explorar los productos |
| Vistas del producto | 61,845 | 55,0 % añadir al carrito | 45% de exploración, pero no agregar |
| El carro agrega | 34,045 | 16,4% de compra | 83,6 % abandonan el carro |
| Compras | 5,582 | — | — |

**El gran hallazgo: el carro de compras es tu mayor fuga**

28.463 personas agregan artículos al carro de compras, pero nunca completan la compra. Esto representa una tasa de entrega del 83,6% del carro de compras, que es, con mucho, el mayor punto de fallo.

**Lo que esto le dice sobre las prioridades:**

| Prioridad | Problema | Escala de oportunidad |
| --- | --- | --- |
| #1 | Abandono del carro de compras (caída del 83,6 %) | 28.463 compradores perdidos |
| #2 | Sesión a vista de producto (55 % no examinar nunca) | 75.631 sesiones sin participación del producto |
| #3 | Vista del producto al carro de compras (el 45 % no agrega) | 27.800 interesados pero no comprometidos |

**Pasos siguientes recomendados:**

1. Desglose el abandono del carro de compras por canal de marketing: ¿ciertos canales aportan tráfico de baja intención que se añade al carro de compras, pero nunca se compra?
1. Observen el abandono del carro de compras por tipo de dispositivo: ¿la fricción del cierre de compra móvil mata las conversiones?
1. Identificar qué productos se abandonan más: ¿problema de precios? ¿Sorpresa de envío?

**¿Cuál de ellos desea que investigue a continuación?** El desglose de canal le indicaría directamente qué acciones de marketing le están trayendo &quot;casi compradores&quot; en comparación con los compradores reales.

>[!ENDSHADEBOX]

#### &#x200B;2. Profundizar en la fuga

**Usted:**

>[!BEGINSHADEBOX]

Vale, vamos a desglosar por canal de marketing

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

>[!BEGINSHADEBOX]

![Tabla de Funnel que muestra las tasas de conversión y la lista desplegable desglosada por canal de marketing](../../assets/coworker-funnel-response2.png)

Hay una dimensión **Canal de mercadotecnia** personalizada. Permítanme extraer el funnel y, a continuación, calcular las tasas de conversión por canal e identificar dónde se filtra cada canal.

**El veredicto: la filtración no es específica del canal**

Este es un hallazgo realmente revelador. Este es el desglose de funnel por canal:

| Canal | Sessions | A la vista de producto | Añadir al carro de compras | Para comprar | Conversión general | Ingresos/sesión |
| --- | --- | --- | --- | --- | --- | --- |
| Búsqueda de pago | 43,958 | 45.1% | 54.6% | 16.6% | 4.09% | $499.58 |
| Búsqueda orgánica | 31,492 | 44.9% | 54.9% | 16.9% | 4.17% | $494.76 |
| Directo | 25,245 | 43.6% | 55.4% | 15.8% | 3.82% | $497.29 |
| Correo electrónico | 17,586 | 45.3% | 55.4% | 16.2% | 4.07% | $501.13 |
| Social de pago | 12,684 | 45.4% | 55.7% | 16.0% | 4.03% | $512.17 |
| Mostrar | 6,511 | 45.3% | 55.7% | 16.2% | 4.09% | $501.45 |

**Extras de claves:**

1. La lista desplegable del carro de compras es errónea de forma uniforme en todos los canales (83-84 %). Esto significa que el problema no se trata de la calidad del tráfico, sino de que cada canal está convirtiendo a las personas en el carro de compras a tasas similares. La fuga está en su propia experiencia de pago, no en su marketing.
1. Ningún canal es significativamente mejor o peor en la conversión. Las tasas de conversión generales se agrupan estrechamente entre el 3,8 % y el 4,2 %, y los ingresos por sesión son casi idénticos (de 495 a 512 dólares).
1. Donde más importa el impacto del volumen: la búsqueda de pago pierde más personas en términos absolutos (9.015 abandonos del carro de compras), seguida de la búsqueda orgánica (6.449 perdidos). Estas son las mayores oportunidades de valor en dólares porque son las que generan la mayor cantidad de tráfico.

**Lo que esto le dice estratégicamente**

Los canales de mercadotecnia están haciendo su trabajo. Todos están interesando a la gente y agregando al carro de compras a tasas similares. El problema es el flujo descendente del marketing: su pago y flujo de pago es donde el dinero se está filtrando.

**Próximas investigaciones recomendadas:**

1. Desglose el abandono del carro de compras móvil por categoría de producto: ¿es peor para los artículos de alto precio (lo que sugiere problemas de fideicomiso de pagos móviles)?
1. Observe qué canales de marketing generan la mayor cantidad de tráfico móvil: ¿está gastando dinero de los medios de comunicación para enviar a la gente a un funnel móvil dañado?
1. Compruebe si hay una señal de página o de sección del sitio. ¿Podemos ver qué páginas de cierre de compra visitaron los usuarios móviles los últimos antes de abandonarlas?

**¿Qué ángulo desea explorar a continuación?**

>[!ENDSHADEBOX]

#### &#x200B;3. Sigue investigando

**Usted:**

>[!BEGINSHADEBOX]

Interesante. Intentemos desglosar por tipo de dispositivo.

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

>[!BEGINSHADEBOX]

![Tabla de Funnel que muestra las tasas de conversión y la lista desplegable desglosada por tipo de dispositivo](../../assets/coworker-funnel-response3.png)

**Lo encontró: el cierre de compra móvil está roto**

El funnel es idéntico en todos los dispositivos hasta el cierre de compra, luego el móvil se cae por un precipicio:

| Device | Sessions | A la vista de producto | Añadir al carro de compras | Para comprar | Conversión general |
| --- | --- | --- | --- | --- | --- |
| Escritorio | 70,172 | 44.9% | 54.8% | 23.2% | 5.70% |
| Tableta | 13,855 | 44.7% | 55.6% | 14.3% | 3.56% |
| Móvil | 53,449 | 44.9% | 55.3% | 8.1% | 2.02% |

**La pistola humeante**

| Métrica | Escritorio | Móvil | Espacio |
| --- | --- | --- | --- |
| Tasa de carro de compras | 23.2% | 8.1% | 15 puntos porcentuales |
| El móvil es | — | 2,8x peor | — |
| Carros abandonados | 13,274 | 12,178 | Casi el mismo volumen absoluto |

La experiencia de navegación y complementos al carro de compras está bien en dispositivos móviles (idéntica tasa de navegación de ~45%, ~55% tasa de adición al carro de compras). La gente está igualmente interesada y comprometida. Pero algo en el flujo de pago móvil está matando las conversiones.

**La oportunidad de ingresos**

Si el cierre de compra móvil se convirtiera a la misma velocidad que el equipo de escritorio, obtendría ~1.991 compras adicionales, un aumento del 35% en el volumen total de compras al corregir una experiencia.

**Qué es lo más probable**

El patrón de datos (participación igual, caída catastrófica de cierre de compra) es una señal clásica para:

* Fricción del formulario de pago en pantallas pequeñas (problemas de relleno automático, diseño del formulario)
* Costes inesperados revelados en el cierre de compra (envío, impuestos) que causan un shock por pegatinas
* Cierre de compra de invitado no disponible o un muro de inicio de sesión en dispositivos móviles
* Problemas de carga de página o tiempo de espera durante el procesamiento de pagos en dispositivos móviles

**Pasos siguientes recomendados:**

1. Desglose el abandono del carro de compras móvil por categoría de producto: ¿es peor para los artículos de alto precio (lo que sugiere problemas de fideicomiso de pagos móviles)?
1. Observe qué canales de marketing generan la mayor cantidad de tráfico móvil: ¿está gastando dinero de los medios de comunicación para enviar a la gente a un funnel móvil dañado?
1. Compruebe si la campaña &quot;holiday_flash_sale&quot; tuvo una mejor conversión de cierre de compra; las campañas impulsadas por la urgencia podrían superar la fricción de cierre de compra

**¿Cuál desea explorar o es evidencia suficiente para llevar a su equipo de UX y de pago?**

>[!ENDSHADEBOX]

#### &#x200B;4. Conviértalo en una decisión

**Usted:**

>[!BEGINSHADEBOX]

Entonces, ¿qué debo hacer?

>[!ENDSHADEBOX]

**Respuesta de chat de compañero:**

>[!BEGINSHADEBOX]

Basándome en lo que muestran los datos, aquí es donde me enfocaría:

* **Corrija el cierre de compra móvil; no es un problema de canal.** Cada canal está convirtiendo a las personas en el carro de compras a una tasa similar y saludable, por lo que el gasto en publicidad está funcionando en todos los ámbitos. Los ingresos se pierden específicamente en el flujo de cierre de compra móvil, que es donde pertenece la corrección.
* **Empiece con el pago y la fricción del formulario.** Estas son las razones más comunes por las que los compradores móviles de alta intención abandonan un carro de compras. Ofrecer opciones de billetera móvil y acortar el formulario suelen ser las ganancias más rápidas.
* **Vuelva a comprobar después de la corrección.** Una vez que se envían los cambios de cierre de compra, observe si la tasa de compra del carro de compras del móvil se desplaza hacia la tasa de escritorio del 23,2 %.

¿Quiere que guarde esto como un proyecto para que pueda rastrearlo o que establezca una alerta si el carro de compras móvil cae por debajo de un umbral?

>[!ENDSHADEBOX]

### Qué pasó

En cuatro preguntas en lenguaje simple, Coworker nos ayudó:

* Cree un funnel de conversión de varios pasos y marque el carro de compras como la mayor fuga
* Descartar el canal de marketing como causa: todos los canales se filtraron casi al mismo ritmo
* Aísle el problema real del cierre de compra móvil y cuantifique la corrección en un alza del 35 % en las compras
* Salga con una solución específica para priorizar: pago móvil y fricción de formularios. Esto se compara con la tasa de conversión del 23,2% de los equipos de sobremesa

## Abra una visualización en Analysis Workspace

Una vez que su compañero haya creado una visualización, puede abrirla en Analysis Workspace para realizar un análisis más profundo y un control granular. La visualización se abre en un nuevo proyecto de Analysis Workspace en Customer Journey Analytics o Adobe Analytics, según el origen de los datos.

Para abrir una visualización en un nuevo proyecto de Analysis Workspace:

1. Junto a cualquier visualización que se cree en Coworker, seleccione una de las siguientes opciones:

   * [!UICONTROL **Analizar en CJA**] para una visualización basada en una vista de datos de Customer Journey Analytics
   * [!UICONTROL **Analizar en Analysis Workspace**] para una visualización basada en un grupo de informes de Adobe Analytics

1. Con la visualización abierta en Analysis Workspace, puede utilizar la interfaz del explorador de arrastrar y soltar para realizar modificaciones, desarrollar aún más el análisis y mucho más. En Customer Journey Analytics, también puede crear una audiencia.

1. (Opcional) Comparta su proyecto de Workspace con quien desee.

   Para obtener más información sobre Analysis Workspace, consulte [Información general de Analysis Workspace](https://experienceleague.adobe.com/es/docs/analytics-platform/using/cja-workspace/home) en la documentación de Customer Journey Analytics o [Información general de Analysis Workspace](https://experienceleague.adobe.com/es/docs/analytics/analyze/analysis-workspace/home) en la documentación de Adobe Analytics.

## Próximos pasos

Para ver más casos de uso, las habilidades que usa Chat del compañero para analizar los datos y las prácticas recomendadas para escribir avisos, consulte [Analizar datos con Chat del compañero](/help/chat/use-cases/data-insights/analytics-overview.md).
