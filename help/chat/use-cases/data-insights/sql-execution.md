---
title: Ejecutar Distiller SQL Query en Coworker
description: Obtenga información sobre cómo ejecutar consultas SQL de Distiller de solo lectura en Coworker, comprender los límites de ejecución y solucionar problemas y resultados de consultas.
keywords: Compañero de trabajo, Ejecutar consulta, SQL, Servicio de consulta, consultas de solo lectura
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# Ejecutar Distiller SQL Query en Coworker

>[!AVAILABILITY]
>
>Ejecutar consulta SQL de Distiller está disponible de forma limitada hasta el 1 de febrero de 2027. Si necesita acceder antes de, póngase en contacto con el equipo de la cuenta.

Para responder a una pregunta sobre los datos de Adobe Experience Platform, consúltelo en Adobe CX Enterprise Coworker. Puede revisar el SQL y utilizar Ejecutar consulta SQL de Distiller para obtener la respuesta en la misma conversación. Execute Distiller SQL Query ejecuta consultas de solo lectura en el servicio de consultas.

Por ejemplo, preguntar &quot;¿Cuántos registros hay en mi conjunto de datos `web_events`?&quot; Revise el SQL que genera el Compañero de trabajo y, a continuación, pídale que lo ejecute. La consulta devuelve una fila que contiene el número total de registros del conjunto de datos.

## Instrucciones compatibles {#read-only}

Execute Distiller SQL Query acepta una sola instrucción `SELECT` o `WITH ... SELECT` por solicitud. Rechaza instrucciones que escriben o cambian datos y solicitudes que contienen más de una instrucción.

| Declaración | Admitido |
| --- | --- |
| `SELECT` | Sí |
| `WITH` (expresión de tabla común) seguida de `SELECT` | Sí |
| `INSERT` | No |
| `CREATE TABLE AS SELECT` (CTAS) | No |
| `DROP` | No |
| Otras instrucciones que escriben o cambian datos | No |
| Varias instrucciones en una solicitud | No |

Ejecutar consulta SQL de Distiller no admite escrituras ni exportaciones grandes. Para guardar los resultados de la consulta como un conjunto de datos de Experience Platform, vea [Generar conjuntos de datos de salida a partir de los resultados de la consulta](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

## Límites {#limits}

Los límites siguientes se aplican a Execute Distiller SQL Query.

### Tiempo de ejecución {#runtime}

Su compañero espera hasta 10 minutos por un resultado de consulta. Si la consulta alcanza ese tiempo de espera, el colaborador cierra la conexión sin devolver un resultado. El tiempo de espera no confirma por sí solo si el servicio de consulta ha cancelado la consulta.

Para reducir el tiempo de ejecución, añada filtros, reduzca el intervalo de fechas o seleccione solo las columnas que necesite.

Ejecutar Distiller SQL Query se ejecuta en un clúster de servicios de consulta interactivo activo con un coste insignificante. La creación de una audiencia y la ejecución de cada actualización de audiencia programada consumen horas de cálculo de Data Distiller.

### Tamaño del resultado {#result-size}

Mientras perfecciona una consulta, la habilidad [Preparación de datos SQL](../data-management/sql-data-prep.md) puede obtener una vista previa de hasta cinco filas. Al ejecutar la consulta con Ejecutar consulta SQL de Distiller, se aplican los límites siguientes al resultado.

| Configuración | Valor |
| --- | --- |
| Límite de fila predeterminado | 1000 filas |
| Límite máximo de filas | 10 000 filas |

Si la consulta produce más filas de resultados de las que permite el límite, Coworker devuelve solo las filas que han alcanzado ese límite. Un resultado con exactamente tantas filas como el límite aún se puede completar.

Si necesita el número total de registros coincidentes, pida a su compañero que ejecute una consulta `COUNT(*)` con los mismos filtros. Para ver los totales por categoría, agregue los datos con `GROUP BY`. Para inspeccionar registros individuales, limite la consulta con un filtro. Para guardar los resultados de la consulta como un conjunto de datos, vea [Generar conjuntos de datos de salida a partir de los resultados de la consulta](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

### Concurrencia {#concurrency}

Ejecute la consulta SQL de Distiller y la interfaz de usuario del servicio de consultas comparta el grupo de sesiones interactivas para la zona protegida. Las consultas de cualquiera de las interfaces pueden utilizar todas las sesiones disponibles.

Si el grupo está lleno, el compañero espera y vuelve a intentarlo una vez automáticamente.

## Acceso a datos y permisos {#data-access}

Solo puede consultar los datos a los que ya tiene permiso para acceder en Adobe Experience Platform.

## Solucionar problemas de ejecución de SQL {#troubleshoot}

Utilice esta tabla si la consulta falla o devuelve menos filas de las esperadas.

| Problema | Causa | Qué hacer |
| --- | --- | --- |
| El compañero rechaza la instrucción SQL | La solicitud contiene varias instrucciones o una instrucción no admitida. | Vuelva a escribir la consulta como una sola instrucción `SELECT` o `WITH ... SELECT`. Consulte [Instrucciones compatibles](#read-only). |
| El compañero de trabajo agota el tiempo de espera después de 10 minutos sin devolver un resultado | El compañero ha alcanzado el límite de espera y ha cerrado la conexión. | Añada filtros, reduzca el intervalo de fechas o seleccione menos columnas antes de ejecutar la consulta revisada. |
| Recibirá menos filas de las esperadas | Es posible que la consulta haya producido más filas de las que permite el [límite de resultados](#result-size). | Para un total, pídale a su compañero que cuente los registros coincidentes con `COUNT(*)` y los mismos filtros. Para inspeccionar registros individuales, limite la consulta. |
| La consulta falla porque el grupo de sesiones está lleno | Todas las sesiones interactivas están en uso. | Vuelva a ejecutar la consulta más tarde. |

## Información relacionada {#related-information}

Para ver los flujos de trabajo de compañeros relacionados, consulte las siguientes guías:

- [Preparación y administración de datos con SQL](../data-management/sql-data-prep.md)
- [Creación de una audiencia con SQL en Coworker](../audiences/create-audience.md)
