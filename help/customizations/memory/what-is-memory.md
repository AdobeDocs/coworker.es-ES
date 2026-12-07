---
title: Memoria de compañeros
description: Obtenga información acerca de las preferencias admitidas en la memoria de compañeros y su uso en conversaciones. Explore los valores predeterminados de trabajo, los estilos de respuesta y los límites del ámbito de memoria.
role: User, Developer
level: Beginner, Intermediate
last-substantial-update: 2026-09-22
jira: KT-22451
source-git-commit: 9efe06fee621cfb7c86ba6c05a12ba40803671b7
workflow-type: tm+mt
source-wordcount: '677'
ht-degree: 0%
---

# Memoria en compañero de trabajo

Use Memoria en Adobe CX Enterprise Coworker para guardar las preferencias profesionales admitidas y los valores predeterminados de trabajo en las conversaciones. Pida explícitamente a su compañero que recuerde una preferencia para que no tenga que repetirla.

El compañero aplica automáticamente las preferencias guardadas cuando son relevantes para una conversación posterior. No crea automáticamente recuerdos a partir de hábitos inferidos o de una conversación ordinaria.

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

## Preferencias admitidas {#understanding-memory}

Guarde las preferencias en estos cuatro grupos. Cada ejemplo solicita explícitamente una preferencia para uso futuro.

| Grupo de preferencias | Contenido compatible | Solicitud de ejemplo |
| --- | --- | --- |
| Función e identidad | Función profesional, cargo, equipo o nombre preferido. | Recuerda que soy estratega de marketing. |
| Contexto de trabajo / Valores predeterminados | Espacio de trabajo, zona protegida, conjunto de datos, vista de datos, grupo de informes, entorno o zona horaria predeterminados, además de las preferencias de creación de informes. | Recuerde que mi zona horaria predeterminada es América/Denver. |
| Estilo de respuesta/interacción | Tono, brevedad, detalle de explicación o estructura de respuesta. | Siempre dame una breve descripción antes de la explicación detallada. |
| Formato de salida y artefactos | Formato de envío preferido, como una tabla, un gráfico o un archivo. | Recuerde que prefiero resultados en una tabla. |

Función e identidad cubre el contexto profesional, no la información personal sin restricciones.

## Guardar una preferencia {#storing-preferences-in-memory}

Indique la preferencia que desea que el Compañero de trabajo conserve, en lugar de suponer que aprenderá de un comentario pasajero.

1. Pida a sus compañeros que recuerden una preferencia admitida, como su zona protegida predeterminada o el formato de salida preferido.
1. Revisa la tarjeta de confirmación o la notificación en el chat cuando Coworker guarde, actualice o elimine una memoria.

El compañero evalúa si una preferencia solicitada es válida antes de guardarla.

## Contenido de memoria no compatible {#unsupported-memory-content}

Una solicitud explícita no expande lo que admite Memory. El siguiente contenido queda fuera del ámbito de memoria de esta versión:

| Contenido | Ejemplo |
| --- | --- |
| Lógica o reglas empresariales | Definición comercial de pérdida como 90 días de inactividad. |
| Asignaciones de glosarios o terminología | Asignación de pedidos en línea a una métrica de análisis concreta. |
| Flujos de trabajo o procedimientos reutilizables | Un procedimiento permanente para preparar y publicar un informe de campaña. |

Mantenga los valores predeterminados de trabajo separados del significado empresarial. Una vista de datos predeterminada identifica dónde suele trabajar. No define una asignación de métrica, cálculo o terminología.

## Preferencias guardadas en conversaciones {#saved-preferences-in-conversations}

El compañero aplica las preferencias guardadas cuando son relevantes. No todas las preferencias afectan a cada respuesta.

Por ejemplo, guarde la vista de datos predeterminada y sus preferencias para las tablas. En una conversación posterior de Analytics, el compañero puede utilizar esas preferencias al seleccionar el contexto de trabajo y presentar los resultados.

Este ejemplo abarca la vista de datos, el formato predeterminado y de presentación, no un cálculo empresarial guardado ni una definición de métrica.

También puede solicitar preferencias de creación de informes para conjuntos de datos, grupos de informes, dimensiones y filtros. El compañero evalúa si cada preferencia solicitada es válida. Estas preferencias no amplían el ámbito de la memoria a reglas empresariales o asignaciones terminológicas.

## Gestionar sus recuerdos {#managing-memory}

Administrar memorias en el nivel de usuario. Vaya a **[!UICONTROL Personalizaciones]** > **[!UICONTROL Memoria]** para ver las memorias guardadas, eliminarlas o deshabilitar la Memoria.

Para editar una preferencia guardada, pídale a su compañero que la actualice en el chat. Por ejemplo, pídale que recuerde que ahora prefiere tablas en lugar de gráficos.

Revise la tarjeta de confirmación o la notificación en el chat cuando el Compañero actualice o elimine una memoria.

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## Memoria e historial de conversación {#memory-vs-conversation-history}

Use el historial de conversaciones para volver a una conversación anterior y revisar lo que ha sucedido. Utilice Memoria para llevar las preferencias seleccionadas a conversaciones posteriores.

La memoria no es un registro de cada conversación. Al guardar una preferencia, no se conserva todo un flujo de trabajo de informe, análisis o campaña para su posterior ejecución.

## Memoria y contexto empresarial {#memory-vs-business-context}

Utilice la memoria para sus preferencias admitidas y sus valores predeterminados de trabajo. El contexto empresarial se refiere al significado organizativo compartido en lugar de las preferencias de respuesta individuales.

La memoria no reemplaza las fuentes de datos de organización, los permisos ni los controles de gobernanza. No lo utilice como base de conocimientos organizativos.

## Límites de memoria {#important-considerations}

Trate la memoria como una personalización, no como un sistema de registro. No confíe en él como fuente autorizada para datos de clientes, rendimiento de campañas, requisitos legales o decisiones de seguridad.

Los recuerdos guardados no caducan de forma predeterminada.

Un valor predeterminado guardado no concede acceso a productos o datos de Adobe, proporciona permisos adicionales ni anula los controles de control. Siga las políticas de su organización y las directrices de administración.
