---
title: Creación de una audiencia con SQL en Coworker
description: Obtenga información sobre cómo definir y cambiar el tamaño de una audiencia SQL en Coworker, confirmar una compilación de Data Distiller y programar actualizaciones de audiencias.
keywords: Colaborador, Crear audiencia, SQL, Data Distiller, actualización de audiencia
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '1688'
ht-degree: 1%
---
# Creación de una audiencia con SQL en Coworker

>[!AVAILABILITY]
>
>Crear audiencia está disponible con capacidad limitada hasta el 1 de febrero de 2027. Si necesita acceder antes de, póngase en contacto con el equipo de la cuenta.

Convierta los datos del cliente en su lago de datos en una audiencia de Adobe Experience Platform para una campaña. En Adobe CX Enterprise Coworker, describa quién debe calificar o proporcionar su propio SQL. Puede comprobar los criterios de pertenencia y el tamaño estimado de la audiencia sin consumir Data Distiller calcular las horas antes de [crear la audiencia](#create-an-audience).

Para mantener el abono actualizado cuando los clientes califiquen o abandonen, [programe actualizaciones recurrentes](#keep-updated).

## Requisitos previos {#prerequisites}

Antes de crear una audiencia, confirme lo siguiente:

- Su organización debe tener derechos de Data Distiller y acceso a la creación de audiencias SQL en Coworker.
- Los campos que utilice para definir el abono a audiencias deben estar presentes en uno o varios conjuntos de datos del lago de datos que pueda consultar con el servicio de consultas. Un campo disponible solo en el Perfil del cliente en tiempo real no se puede utilizar en la consulta.
- La salida `SELECT` debe incluir la identidad como columna de cadena de nivel raíz. Un campo de origen anidado puede servir como identidad si la consulta lo proyecta en un alias de cadena de nivel raíz. El compañero de trabajo convierte los ID numéricos en cadena automáticamente.

## Cuándo usar Crear audiencia {#when-to-use}

Utilice Crear audiencia para las siguientes tareas.

### Generar lógica compleja

Utilice SQL para definir la pertenencia en conjuntos de datos y cálculos. Por ejemplo:

- Busque clientes cuyo valor de pedido promedio en los últimos seis meses esté en el 10% superior de su región (funciones de ventana y percentiles).
- Encuentre clientes que compraron en la categoría A pero nunca en la categoría B, en dos conjuntos de datos de transacción separados (unión de varios conjuntos de datos con un antiunión).
- Encuentre hogares en los que dos o más miembros hayan realizado una compra (agregación en una clave que no sea el perfil).

### Crear audiencias a partir de datos sin procesar en el lago de datos

Los datos de transacciones importados desde sistemas de planificación de recursos empresariales (ERP) o puntos de venta (POS) pueden ayudarle a identificar compradores caducados. Para identificar a los visitantes de la tienda, combine los datos de visitas de la tienda con los registros de clientes de su sistema de administración de la relación con los clientes (CRM). También puede generar audiencias basadas en próximas fechas, como propietarios de vehículos con cita de servicio o propietarios de mascotas cuyas mascotas deben recibir tratamiento dentro de un intervalo de fechas determinado.

### Mantener actualizada una audiencia recurrente

Elija la frecuencia con la que desea actualizar la pertenencia a audiencias. Por ejemplo, actualice cada día para identificar a los clientes que cumplan años en los próximos siete días o a los compradores que hayan abandonado un carro de compras por un valor superior a 100 dólares en las últimas 48 horas. Actualice mensualmente para identificar los miembros socio que perdieron un nivel ese mes.

## Cuándo no utilizar Crear audiencia {#not-a-fit}

Utilice la tabla para ver qué tareas requieren un flujo de trabajo diferente y cuáles puede abordar ajustando la consulta o la programación de actualización.

| Necesidad | Por qué no cabe | Alternativa |
| --- | --- | --- |
| Audiencias en tiempo real o de streaming | Las compilaciones son por lotes y tardan minutos, no segundos. | Utilice la segmentación por secuencias o de borde en el Generador de segmentos. |
| Editar la definición de una audiencia existente desde el chat | El compañero no puede cambiar una definición existente. | Vuelva a crear la audiencia con un nombre nuevo. |
| Eliminar una audiencia del chat | La eliminación de audiencias no está disponible en Compañero de trabajo. | Elimine la audiencia en la interfaz de usuario de **[!UICONTROL Audiences]**. |
| Agregar miembros de forma incremental | Cada actualización sustituye el abono de audiencia completo por el resultado de la consulta. | Escriba la consulta para devolver todos los usuarios que deban pertenecer a la audiencia después de la actualización. |
| Identidad que permanece anidada en la salida `SELECT` | La plataforma requiere una columna de cadena de nivel raíz en la salida. | Proyecte el campo de origen anidado en un alias de cadena de nivel raíz. El compañero de trabajo convierte los ID numéricos en cadena automáticamente. |
| Actualizar más de una vez por hora | No se admiten actualizaciones por debajo de hora. | Elija una cadencia compatible, como diaria, semanal o mensual. |
| Audiencias basadas en reglas en atributos de perfil | Se crean con una aptitud independiente. | Utilice la habilidad de creación de audiencias basada en reglas, que funciona a través del Generador de segmentos. |

## Crear un público {#create-an-audience}

Puede revisar los criterios de audiencia antes de confirmar las horas calculadas de Data Distiller. Los compañeros de trabajo solo crean la audiencia una vez que usted lo confirma.

1. En Compañero de trabajo, describa la audiencia que desea crear. Por ejemplo:

   > Cree una audiencia de clientes que compraron un producto en la categoría Comida para perros en los últimos 90 días, pero que no han realizado compras en los últimos 30 días. Usar correo electrónico como identidad.

   El compañero identifica los conjuntos de datos relevantes y le pide que confirme a cuál se refiere si el nombre de un conjunto de datos es ambiguo. Comprueba qué columnas contienen datos antes de utilizarlas en la consulta.

   Si ya tiene una instrucción `SELECT` que define la pertenencia a audiencias, péguela en la conversación.

1. Revise el filtro de pertenencia y el recuento estimado.

   Compruebe que el filtro coincida con su solicitud. Si una columna utilizada por el filtro está escasamente poblada, Coworker informa de cuántas filas contienen un valor. Esto puede ayudar a explicar un recuento menor de lo que esperaba. Si el filtro no coincide con su solicitud, pida a su compañero que lo revise antes de continuar.

   El compañero valida la sintaxis SQL con el servicio de consultas y usa `DISTINCT` o `GROUP BY` para devolver una fila por identidad. Aplica el filtro final y utiliza `COUNT(DISTINCT identity)` para estimar cuántas identidades distintas cumplen los requisitos. Esta estimación no consume horas de cálculo de Data Distiller.

1. Proporcione los detalles de la audiencia.

   El compañero le pide cualquier detalle necesario en la tabla siguiente que aún no haya proporcionado. También puede especificar un esquema existente.

   | Detalles | Descripción |
   | --- | --- |
   | Nombre del público | Comience con una letra o guion bajo. Utilice únicamente letras, dígitos y guiones bajos después del primer carácter. Los nombres de las audiencias son únicos y no distinguen entre mayúsculas y minúsculas en toda la zona protegida. |
   | Columna de identidad principal | Columna de cadena de nivel raíz en la salida `SELECT` que identifica a una persona, como correo electrónico, ID de CRM, ECID, teléfono o ID de cliente. Para un campo de origen anidado, utilice su alias de salida. |
   | Espacio de nombres de identidad | Confirme el área de nombres que coincida con la columna de identidad, como correo electrónico, ECID, CRMID, teléfono o un área de nombres personalizada que haya definido su organización. |
   | Esquema (opcional) | Título de un esquema XDM existente al que adjuntar la audiencia. Si lo deja en blanco, la plataforma genera automáticamente un esquema ad hoc. |

1. Confirme que quiere que su compañero cree la audiencia.

   Revise el nombre de la audiencia, la configuración de identidad, el filtro de pertenencia y el recuento estimado. Si el colaborador informa de que el SQL reduce los criterios, revise la diferencia y pida cualquier cambio antes de confirmar.

   La creación de la audiencia consume horas calculadas de Data Distiller y comienza solo después de confirmarlas. Las actualizaciones recurrentes requieren una aprobación independiente.

   El compañero devuelve un ID de consulta y ejecuta la solicitud en segundo plano en un clúster específico de Data Distiller. La solicitud suele tardar entre 5 y 15 minutos, pero puede tardar unos 30 minutos. Puede comprobar el progreso en la conversación, regresar más tarde para una actualización o enviar otras solicitudes de audiencia en paralelo.

1. Revise el resultado en Compañero de trabajo.

   Si el compañero crea la audiencia correctamente, informa del nombre de la audiencia y el ID del conjunto de datos que ha creado. Para encontrar la audiencia en Adobe Experience Platform, abra **[!UICONTROL Audiences]**, filtre por el origen de **[!UICONTROL Data Distiller]** y busque el nombre de audiencia del que informó el colaborador.

   Si la solicitud falla, el compañero muestra el mensaje de error original, explica qué cambiar y ofrece reintentar. Corrija el problema antes de volver a intentarlo. Para obtener ayuda con errores comunes, consulte [Solucionar problemas](#troubleshoot).

## Mantener una audiencia actualizada {#keep-updated}

Si las actualizaciones programadas están habilitadas para su organización, puede pedir a su compañero que actualice la audiencia después de la compilación inicial. Por ejemplo, &quot;Actualice esta audiencia diariamente a las 06:00 UTC&quot;. El compañero guarda la instrucción de actualización como una plantilla del servicio de consultas.

Revise la frecuencia de actualización (por ejemplo, diaria, semanal o mensual) y la hora programada en UTC. Cada ejecución consume horas calculadas de Data Distiller y reemplaza el abono de audiencia completo con el resultado de la consulta actual. Se agregan nuevos miembros que cumplen los requisitos y se eliminan los miembros que ya no cumplen los requisitos.

El compañero solicita una aprobación por separado antes de programar las actualizaciones. Si elige una programación sin fecha de finalización, confirme que desea que se ejecute hasta que la detenga.

Puede pedir a su Compañero de Trabajo que enumere sus programaciones, que ponga en pausa una programación, que cambie su frecuencia, que la elimine o que se suscriba a alertas de fallo. Al eliminar una programación, se detienen futuras actualizaciones. La propia audiencia permanece disponible.

## Resolución de problemas {#troubleshoot}

Utilice esta tabla para identificar y resolver problemas comunes con las audiencias SQL en Coworker.

| Problema | Causa | Qué hacer |
| --- | --- | --- |
| El recuento estimado es inferior a lo esperado | Es posible que algunos registros no tengan ningún valor en una columna utilizada por el filtro. | Compruebe si hay alguna advertencia sobre los valores que faltan. Si el filtro excluye los registros que esperaba incluir, pida a su compañero que lo revise. |
| La compilación falla con &quot;columna no encontrada&quot; | La consulta hace referencia a una columna que no está en el conjunto de datos. | Actualice la solicitud o SQL para utilizar una columna Coworker confirmada en los datos. |
| La compilación falla con un nombre de audiencia duplicado | Otra audiencia de la zona protegida ya utiliza el nombre. Los nombres no distinguen entre mayúsculas y minúsculas. | Utilice un nombre de audiencia diferente. |
| La compilación falla debido a la columna de identidad | La columna de identidad no es una columna de cadena de nivel raíz en la salida `SELECT`. | Proyecte la identidad en un alias de cadena de nivel raíz en la salida, incluso si el campo de origen está anidado. El compañero de trabajo convierte los ID numéricos en cadena automáticamente. |
| Debe cambiar una definición de audiencia | Su compañero no puede editar una definición existente. | Vuelva a crear la audiencia con un nombre nuevo. |
| Debe eliminar una audiencia | El compañero de trabajo no elimina audiencias. | Elimine la audiencia en la interfaz de usuario de **[!UICONTROL Audiences]**. |
| No se puede iniciar la creación o actualización de audiencias | Es posible que su organización no tenga los derechos requeridos de Data Distiller. | Revise el error en Compañero de trabajo. Si no está seguro de si su organización tiene derechos de, pídale al administrador de Adobe que los verifique. |
| No puede crear audiencias SQL en Coworker | Es posible que su organización tenga derechos de Data Distiller, pero siga necesitando acceso a la creación de audiencias SQL en Coworker. | Durante la versión limitada, póngase en contacto con el equipo de su cuenta de Adobe para solicitar acceso. |

## Información relacionada {#related-information}

Utilice estas guías para preparar y comprobar la consulta que define la audiencia:

- [Preparar y administrar datos con SQL](../data-management/sql-data-prep.md) muestra cómo escribir, previsualizar y refinar su SQL.
- [Ejecutar consulta SQL de Distiller en Coworker](../data-insights/sql-execution.md) muestra cómo ejecutar una consulta de solo lectura e inspeccionar los resultados antes de crear la audiencia.
