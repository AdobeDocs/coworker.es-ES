---
title: Administrar créditos en Compañero de trabajo
description: Obtenga información sobre cómo ver el uso del crédito, establecer límites de crédito mensuales para los usuarios y comprender las alertas en Adobe CX Enterprise Coworker. Monitorice el consumo y controle el gasto para su organización.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Administrar créditos en Compañero de trabajo {#manage-credits}

Use la administración de crédito en Adobe CX Enterprise Coworker para ver cuántos créditos gasta su organización y cada usuario, y para establecer límites de crédito mensuales para los usuarios. Los límites de crédito le ayudan a mantener el uso de Coworker dentro de su licencia.

>[!NOTE]
>
>La gestión del crédito se está extendiendo gradualmente. Si no ves **[!UICONTROL Créditos]** en **[!UICONTROL Configuración de administración]**, tu organización aún no lo tiene.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Antes de empezar {#before-you-begin}

Debe ser administrador de Compañero de trabajo para ver el uso del crédito o establecer límites de crédito. No necesita una licencia de Adobe Experience Platform para utilizar la administración de crédito.

* Su organización debe tener una licencia de Coworker que incluya créditos.
* Debe ser **[!UICONTROL Administrador del sistema]** para su organización o **[!UICONTROL Administrador de productos]** de [!DNL Adobe Experience Platform] en [!DNL Adobe Admin Console]. Para obtener más información, consulte [Control de acceso para colaboradores](./access-control.md#add-coworker-admins).

Los usuarios que no son administradores no ven **[!UICONTROL Configuración de administración]**.

## Cómo funciona la administración de crédito {#how-credits-work}

Cada organización tiene un número total de créditos de licencia para su período contractual. El compañero utiliza los créditos a medida que la gente lo usa. Credit Management proporciona a los administradores los siguientes controles:

* **Visibilidad:** Consulte los créditos con licencia, consumidos y disponibles para su organización, el uso a lo largo del tiempo y el uso para cada usuario.
* **Límites:** Establezca un límite de crédito mensual para cada usuario.
* **Alertas:** Los usuarios y administradores reciben notificaciones a medida que el uso se acerca al límite.
* **Aplicación:** Cuando un usuario alcanza un límite, el Compañero de trabajo bloquea nuevos mensajes de ese usuario hasta que el límite se restablezca o lo eleve.

Los límites están desactivados de forma predeterminada. Hasta que establezca un límite, no cambiará nada para los usuarios. Los límites de crédito se aplican a usuarios individuales. Los límites para los grupos de usuarios aún no están disponibles.

## Abrir administración de crédito {#open-credit-management}

1. Abra la experiencia Colaborador. Para obtener instrucciones, consulta [Iniciar sesión en Compañero](/help/chat/ui-guide.md#sign-in).
1. Abra el menú del perfil y haga clic en **[!UICONTROL Configuración de administración]**.
1. Haga clic en **[!UICONTROL Créditos]**.

   La página **[!UICONTROL Créditos]** se abre con dos fichas: **[!UICONTROL Información general]** y **[!UICONTROL Uso del crédito]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## Ver uso de crédito {#view-credit-usage}

Utilice la vista de uso para monitorizar el consumo de su organización y de cada usuario. Los datos de uso se actualizan en un plazo de cuatro horas, por lo que es posible que la actividad reciente aún no aparezca.

1. [Abrir administración de crédito](#open-credit-management).

   ![Página de créditos que muestra el uso del contrato, el uso para el período seleccionado y los gráficos de uso.](./assets/credits-overview.png)

1. Haga clic en **[!UICONTROL Información general]**.
1. Select especificó un tipo de punto en el primer menú desplegable, por ejemplo, **[!UICONTROL Mes]**.
1. Select un punto mediante las flechas o el segundo menú desplegable.

   Todas las fechas están en UTC. La página muestra la fecha en la que se ejecutan los datos.

1. Revise **[!UICONTROL Uso del contrato]**, que muestra su uso durante todo el período contractual.

   * Una barra de progreso muestra los créditos utilizados del total de créditos del contrato, por ejemplo, 3.297 de los 40.000 créditos utilizados (8%) y los créditos restantes.
   * Un indicador de estado muestra si se encuentra dentro de su límite, por ejemplo, **[!UICONTROL Dentro del límite]**.
   * La fuente de datos (**[!UICONTROL Uso de la licencia]**) y la fecha y hora de la última actualización aparecen debajo de la barra de progreso.

1. Revise las tarjetas de resumen del periodo seleccionado.

   * **[!UICONTROL Créditos del contrato]** muestra los créditos incluidos en el contrato, con las fechas de inicio y finalización del período del contrato.
   * **[!UICONTROL Utilizado]** muestra los créditos utilizados en el período seleccionado, con una comparación con el período anterior.
   * **[!UICONTROL Restantes]** muestra los créditos que permanecen en su contrato, con el uso promedio diario para el período seleccionado.

   Los créditos consumidos se restablecen en el aniversario de la fecha de inicio de la licencia. Los créditos no utilizados no se transfieren.

1. Revise los gráficos de uso.

   * **[!UICONTROL Uso acumulado]** muestra el total acumulado de créditos usados en el período seleccionado.
   * **[!UICONTROL Uso diario]** muestra los créditos usados cada día en el período seleccionado. Una línea discontinua muestra el promedio diario.
   * **[!UICONTROL Totales mensuales]** muestra los créditos usados en cada mes del período contractual. Select tiene un mes para verlo. El primer mes solo puede cubrir una parte del mes si el periodo contractual comienza en parte a lo largo del mismo.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Haga clic en **[!UICONTROL Uso del crédito]**.
1. Revise la tabla de usuarios.

   La página muestra la fecha en la que se restablece el uso, así como la fecha y la hora en la que se actualizaron los límites por última vez. La tabla tiene las columnas siguientes.

   * **[!UICONTROL Usuario]** muestra el nombre y la dirección de correo electrónico de cada usuario. Haga clic en el encabezado de la columna para ordenar la tabla.
   * **[!UICONTROL Créditos de este mes]** muestra los créditos que el usuario ha usado este mes.
   * **[!UICONTROL Límite mensual]** muestra el límite del usuario o **[!UICONTROL Sin límite]** si el usuario está exento.
   * **[!UICONTROL % del límite]** muestra el porcentaje del límite que el usuario ha utilizado, con una barra de progreso.
   * **[!UICONTROL Estado]** muestra si el usuario está **[!UICONTROL Activo]**, **[!UICONTROL Inactivo]** o si ha alcanzado el límite (**[!UICONTROL Límite alcanzado]**).

   Un contador encima de la tabla muestra cuántos usuarios aparecen en la lista, por ejemplo, 50 de 126. Para encontrar un usuario, escribe un nombre o una dirección de correo electrónico en **[!UICONTROL Buscar]**.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

Para ir a la configuración del límite, haz clic en **[!UICONTROL Administrar límites]** en la ficha **[!UICONTROL Información general]**.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>Los créditos mostrados en Coworker solo cuentan los créditos de Coworker. El total de créditos de IA en [!DNL Adobe Experience Platform] uso de licencias también incluye créditos de otros agentes, como los de [!DNL Adobe Experience Manager]. Los dos números difieren por esa razón.

## Establecer límites de crédito mensuales {#set-credit-limits}

Establece un límite de crédito mensual para controlar cuántos créditos puede gastar cada usuario. Puede establecer límites para un usuario, una selección de usuarios o todos los usuarios. Los límites se restablecen al principio de cada mes natural (UTC), independientemente del periodo contractual. La pestaña **[!UICONTROL Uso del crédito]** muestra la fecha del siguiente restablecimiento.

1. [Abrir administración de crédito](#open-credit-management).
1. Haga clic en **[!UICONTROL Uso del crédito]**.

   ![Pestaña Uso de crédito que muestra la tabla de usuarios con sus límites mensuales y el botón Establecer límite para todos los usuarios.](./assets/credit-usage.png)

   La tabla enumera los usuarios y las cuentas técnicas (de servicio) que tienen acceso a Coworker. Los usuarios que están bloqueados de Coworker no son elegibles y no reciben créditos.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select pide a los usuarios que establezcan un límite para.

   * Para seleccionar un usuario, haga clic en el icono de edición en la fila correspondiente al usuario.
   * Para seleccionar varios usuarios, seleccione la casilla que hay junto a cada uno y haga clic en **[!UICONTROL Establecer límite]**. Para buscar usuarios, escribe un nombre o una dirección de correo electrónico en **[!UICONTROL Buscar]**.
   * Para seleccionar todos los usuarios, haga clic en **[!UICONTROL Establecer límite para todos los usuarios]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Elija una de las siguientes opciones.

   * **[!UICONTROL Límite sugerido]:** El compañero calcula un límite mensual para cada usuario. Para obtener más información, vea [Cómo se calcula el límite sugerido](#suggested-limit).
   * **[!UICONTROL Límite personalizado]:** Escriba el número de créditos que los usuarios seleccionados pueden gastar cada mes. Por ejemplo, escriba 100 para limitar los 50 usuarios seleccionados a 100 créditos al mes cada uno. Introduzca 0 para permitir que un usuario abra Coworker, pero bloquee el envío de peticiones de datos.
   * **[!UICONTROL Sin límite]:** Exime del límite a los usuarios seleccionados. Su uso sigue siendo objeto de seguimiento. Utilice esta opción para los usuarios que necesiten explorar lo que puede hacer el colaborador, como ejecutivos o administradores.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Revise el resumen de su selección.
1. Haga clic en **[!UICONTROL Aplicar]**.

   La lista de usuarios ahora muestra el límite mensual de cada usuario seleccionado. Los nuevos usuarios obtienen el límite predeterminado desde su primer uso, si establece uno.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### Cálculo del límite sugerido {#suggested-limit}

El límite sugerido divide los créditos que tiene disponibles cada mes por el número de usuarios elegibles y redondea el resultado a los 100 créditos más cercanos. Los créditos disponibles cada mes son los créditos restantes para el período de contrato actual divididos por los meses que quedan en el contrato. Los usuarios aptos son usuarios que tienen acceso a Compañero de trabajo y no están exentos de pago. El compañero vuelve a calcular la sugerencia cuando se renueva el contrato.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Explicación de las alertas y los límites {#alerts-and-enforcement}

El colaborador notifica a los usuarios y administradores cuando el uso se aproxima a un límite mensual e impone el límite cuando un usuario lo alcanza. Las alertas solo se inician después de establecer un límite.

| Uso | Lo que ven los usuarios | Qué reciben los administradores |
| --- | --- | --- |
| 80 % o 90 % del límite | Una advertencia sobre la barra de mensajes y una notificación, una vez por umbral cada mes. | Cuando el primer usuario de la organización alcanza el 80 %, los administradores reciben una notificación inmediata. Los usuarios posteriores aparecen en un resumen semanal. |
| 100 % del límite | Las nuevas solicitudes están bloqueadas. La barra de mensajes está desactivada y un mensaje muestra con quién ponerse en contacto. | El resumen semanal incluye a los usuarios que alcanzaron su límite. |

Tenga en cuenta lo siguiente:

* Un mensaje que ya se ha iniciado siempre finaliza, incluso si lleva al usuario más allá del límite. El compañero comprueba el límite antes de que se inicie cada solicitud.
* Un bloque puede surtir efecto hasta 20 minutos después de que un usuario sobrepase su límite.
* El resumen semanal se envía el lunes a las 09:00 UTC. Muestra el número de usuarios en el 80 % o más de su límite y el número en el 100 %, sin nombres individuales. No puedes cambiar el día o la hora.
* Las notificaciones se envían a los canales seleccionados por cada persona en sus preferencias de notificación. Los usuarios y administradores no reciben un correo electrónico dedicado.
* Las alertas a nivel de organización, por ejemplo, cuando toda la organización alcanza el 80 % de sus créditos con licencia, aún no están disponibles.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

Cuando un usuario está bloqueado, puede abrir un cuadro de diálogo que enumere los administradores de su organización con sus nombres y direcciones de correo electrónico. Para permitir que el usuario continúe, [aumente o elimine su límite mensual](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## Más ayuda sobre este tema {#more-help}

* [Control de acceso para el compañero](./access-control.md)
* [Auditar eventos de compañeros](./audit.md)
