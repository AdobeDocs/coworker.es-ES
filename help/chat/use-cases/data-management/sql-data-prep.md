---
title: Preparación y administración de datos con SQL
description: Obtenga información sobre cómo generar, previsualizar, optimizar, solucionar problemas y programar consultas SQL en Coworker mediante Data Distiller.
keywords: Coworker, SQL, Data Distiller, Query Service, preparación de datos SQL, programación de consultas
solution: Experience Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '1379'
ht-degree: 1%
---
# Preparación y administración de datos con SQL

Prepare y administre sus datos de Adobe Experience Platform con SQL mediante peticiones de datos en lenguaje natural en Adobe CX Enterprise Coworker. Use la habilidad Preparación de datos SQL para generar, previsualizar, optimizar, solucionar problemas y programar consultas de [Distiller de datos](https://experienceleague.adobe.com/es/docs/experience-platform/query/data-distiller/overview) en una conversación.

>[!AVAILABILITY]
>
>La preparación de datos SQL en Coworker está disponible en disponibilidad limitada.

## Requisitos previos {#prerequisites}

Antes de usar la preparación de datos SQL en Coworker, asegúrese de lo siguiente:

- Un derecho de Data Distiller.
- Acceso a Coworker.
- Acceso a los conjuntos de datos, consultas o plantillas que desee utilizar.

## Introducción {#get-started}

Para empezar, abra Compañero de Trabajo e introduzca una solicitud en lenguaje natural que describa la tarea o el resultado de SQL que desea lograr. También puede iniciar una conversación con un compañero directamente desde la [interfaz de usuario del servicio de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/ui/overview).

Puede identificar los conjuntos de datos que desea utilizar en la solicitud. Si se necesita información adicional para completar la tarea, el colaborador puede hacer preguntas de seguimiento antes de continuar.

Una vez que el Compañero de trabajo haya generado o actualizado el SQL, puede continuar la conversación para obtener una vista previa de los resultados, refinar la consulta, guardarla o programarla para su ejecución recurrente.

Para obtener instrucciones sobre el uso de la interfaz de Coworker, consulte la [guía de la interfaz de usuario de Coworker](https://experienceleague.adobe.com/es/docs/coworker/content/chat/ui-guide).

## Funciones compatibles {#supported-capabilities}

Puede utilizar la preparación de datos SQL para las siguientes tareas:

| Capacidad | Descripción |
| --- | --- |
| **Creación de SQL** | Genere SQL a partir de una descripción en lenguaje natural de la operación de datos que desea realizar. |
| **Optimización SQL** | Analice una consulta de Data Distiller existente y optimícela para obtener un rendimiento sin perder los resultados deseados. |
| **Diagnóstico y corrección de errores de SQL** | Diagnosticar errores en una consulta SQL existente, explicar la causa raíz y generar SQL corregido. |
| **Alertas y programación de consultas** | Guarde y programe consultas para su ejecución recurrente y configure alertas de consulta admitidas. |

## Preparación y administración de consultas SQL {#work-with-sql-data-preparation}

Combine las capacidades de preparación de datos SQL en la misma conversación con Coworker para refinar una consulta y programarla para su ejecución recurrente.

Por ejemplo, puede realizar lo siguiente:

1. Describa el resultado que desea y genere SQL.
2. Previsualice los resultados de la consulta.
3. Refine la consulta o haga preguntas sobre el SQL generado.
4. Guarde la consulta.
5. Programe la consulta para ejecución recurrente y configure alertas.

Los compañeros de trabajo pueden hacer preguntas de seguimiento cuando se requiera información adicional, como identificar el conjunto de datos adecuado o confirmar la zona horaria de una programación.

Una previsualización de consulta devuelve hasta cinco filas. Para ejecutar y trabajar con consultas directamente en Experience Platform, consulte la [guía de la interfaz de usuario del Editor de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/ui/user-guide).

Para ejecutar una consulta de solo lectura y recuperar resultados que superen el límite de vista previa en Coworker, vea [Ejecutar consulta SQL de Distiller](../data-insights/sql-execution.md).

![Respuesta del compañero que muestra una vista previa de cinco filas de resultados de consultas SQL y opciones para guardar la consulta como plantilla o programarla para su ejecución recurrente.](../../assets/sql-data-prep/query-preview.png)

### Generar SQL a partir de lenguaje natural {#generate-sql}

Describa el resultado de la transformación de datos que desea lograr y pida a su compañero que genere el SQL correspondiente.

Para generar SQL a partir de los datos correctos, el colaborador puede identificar y validar los conjuntos de datos implicados. Si su solicitud no proporciona información suficiente para identificar el conjunto de datos adecuado, el colaborador puede hacer preguntas de seguimiento antes de continuar.

Por ejemplo:

> ¡Hola! Con test_luma_web_events_1000, resuma la participación del cliente por tipo de evento. Muestra el tipo de evento, el total de eventos y los clientes únicos. Devuelva una fila por tipo de evento y ordene los resultados por clientes únicos de mayor a menor.

El compañero devuelve el SQL generado y puede ejecutar la consulta para obtener una vista previa de los resultados.

![Respuesta del colaborador que muestra el SQL generado para resumir la participación del cliente por tipo de evento, seguida de una vista previa de la tabla de eventos totales y clientes únicos y un análisis de los resultados.](../../assets/sql-data-prep/authoring-result.png)

#### Responder al cuestionario de generación de SQL {#sql-questionnaire}

Al iniciar la generación de SQL desde el servicio de consultas, el colaborador puede presentar un panel de **[!UICONTROL Preguntas]** para recopilar los requisitos de consulta antes de generar SQL.

Las pestañas de entrada son opcionales. Select **[!UICONTROL Siguiente]** para pasar de una pestaña a otra o para seleccionar **[!UICONTROL Omitir cuestionario]** para continuar la conversación sin completar el cuestionario.

| Tabulación | Qué se debe proporcionar |
| --- | --- |
| **[!UICONTROL Meta]** | Elija el tipo de consulta que desea generar: **[!UICONTROL Agregar/Informe]** para resumir datos; **[!UICONTROL Generar una audiencia]** para preparar SQL para una audiencia de Data Distiller; **[!UICONTROL Transformar/preparar datos]** para limpiar, unir o remodelar datos; o **[!UICONTROL Explorar/Ad Hoc]** para investigar o muestrear datos. |
| **[!UICONTROL Datos de Source]** | Introduzca uno o varios nombres de conjuntos de datos o tablas. |
| **[!UICONTROL Detalles]** | Describa la lógica, los filtros, el intervalo de tiempo o la salida necesarios en lenguaje sencillo. |

En la ficha **[!UICONTROL Revisar]**, compruebe sus respuestas antes de enviarlas. El compañero resume sus necesidades y continúa trabajando en la consulta. Puede refinar el SQL proporcionando instrucciones adicionales en la conversación.

### Optimizar SQL existente {#optimize-sql}

Para mejorar el rendimiento de una consulta de Data Distiller existente sin cambiar los resultados deseados, pida a su compañero que optimice el SQL. Las mejoras de rendimiento también pueden reducir el consumo informático de Data Distiller.

Al iniciar la optimización desde el servicio de consultas, el colaborador resuelve y valida la consulta, comprueba las políticas de protección aplicables y evalúa el SQL para detectar posibles mejoras de rendimiento.

Puede pedir al compañero que explique los cambios, compare el SQL original y optimizado, y proporcione información de validación o de plan de consulta.

Por ejemplo:

> Optimice la siguiente consulta para el rendimiento de Data Distiller conservando exactamente los mismos resultados. Explique lo que ha cambiado y por qué la consulta optimizada es lógicamente equivalente.
>
> ```sql
> SELECT
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status,
>         COUNT(o.order_id) AS total_orders,
>         SUM(CAST(o.order_total AS DOUBLE)) AS total_revenue
> FROM test_luma_profiles_1000 p
> INNER JOIN test_luma_orders_1000 o
>         ON p.customer_id = o.customer_id
> GROUP BY
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status
> ORDER BY total_revenue DESC;
> ```
>
> Enviarme la respuesta completa, especialmente el SQL original, el SQL optimizado, la explicación de equivalencia y cualquier EXPLICACIÓN/resultado de validación.

Si la consulta proporcionada ya está optimizada, el colaborador puede determinar que no se requiere ninguna modificación y explicar su evaluación.

![Respuesta del compañero analizando una consulta SQL existente para la optimización y explicando que no se requieren cambios, con conclusiones del plan de consulta y una evaluación de equivalencia.](../../assets/sql-data-prep/optimize-query.png)

SQL generado mediante la capacidad de creación de SQL ya está optimizado. No es necesario enviar por separado el SQL recién generado para la optimización.

Para ver la sintaxis SQL y los comandos admitidos, consulte la [Referencia SQL del servicio de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/sql/overview).

### Diagnóstico y corrección de errores de SQL {#diagnose-sql-errors}

Si falla una consulta existente, pídale al compañero que identifique la causa y corrija el SQL.

El compañero analiza la consulta, identifica la causa del error, explica el problema y proporciona SQL corregido.

Por ejemplo:

> ¡Hola! La siguiente consulta está fallando. Diagnostique el error, explique la causa raíz y proporcione una consulta corregida:
>
> ```sql
> SELECT
>         o.order_id,
>         o.product_id,
>         p.product_name,
>         o.order_total
> FROM test_luma_orders_1000 o
> JOIN test_luma_product_catalog_1000 p
>         ON o.productid = p.productid;
> ```
>
> La consulta corregida debe utilizar los campos de ID de producto adecuados de ambos conjuntos de datos.

Una vez que el compañero corrija la consulta, pídale que ejecute la consulta y obtenga una vista previa de los resultados.

![Respuesta del colaborador que diagnostica un error de consulta SQL causado por nombres de campo de Id. de producto incorrectos y proporciona un SQL corregido que utiliza los campos product_id.](../../assets/sql-data-prep/diagnose-error.png)

### Programar consultas y configurar alertas {#schedule-queries}

Después de generar, corregir o previsualizar una consulta, continúe con la conversación para guardar y programar la consulta para su ejecución recurrente.

Por ejemplo:

> Programe esta consulta para que se ejecute todos los días a las 6:00 a.m. Configure una alerta si la consulta falla.

Si falta información necesaria o es ambigua, el colaborador hace preguntas de seguimiento antes de crear la programación. Por ejemplo, puede pedirle que confirme la zona horaria asociada a una hora de ejecución solicitada.

Después de confirmar los detalles de programación necesarios, Coworker devuelve un resumen de la plantilla de consulta, la programación, la zona horaria, el estado y la alerta de error guardados.

![Respuesta del compañero que confirma una consulta SQL programada, incluida la plantilla, la programación, la zona horaria, la fecha de finalización, el estado de la programación y la alerta de error guardados.](../../assets/sql-data-prep/schedule-query.png)

Para obtener información detallada sobre las programaciones de consultas, la configuración de periodicidad, los conjuntos de datos de salida y las alertas, consulte [Programaciones de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/ui/query-schedules).

## Próximos pasos {#next-steps}

Para utilizar las consultas SQL en otros flujos de trabajo de Coworker, consulte las siguientes guías:

- [Ejecute Distiller SQL Query en Coworker](../data-insights/sql-execution.md) para ejecutar consultas SQL de solo lectura e inspeccionar los resultados.
- [Cree una audiencia con SQL en Coworker](../audiences/create-audience.md) para definir, crear y actualizar audiencias mediante conjuntos de datos del lago de datos.

Para obtener más información sobre las funciones subyacentes de Data Distiller y Query Service, consulte las siguientes guías:

- [Resumen de Data Distiller](https://experienceleague.adobe.com/es/docs/experience-platform/query/data-distiller/overview)
- [Guía de IU del Editor de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/ui/user-guide)
- [Programaciones de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/ui/query-schedules)
- [Referencia SQL del servicio de consultas](https://experienceleague.adobe.com/es/docs/experience-platform/query/sql/overview)
