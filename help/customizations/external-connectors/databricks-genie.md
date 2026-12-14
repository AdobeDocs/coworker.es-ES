---
title: Conector externo de Databricks Genie One
description: Obtenga información sobre cómo configurar el conector externo Databricks Genie One en CX Enterprise Coworker con el inicio de sesión OAuth por persona y los ámbitos necesarios para el acceso a los datos.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="Este conector está en versión beta."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Conector externo Databricks Genie One {#databricks-genie}

Utilice el conector externo [!DNL Databricks Genie One] para hacer preguntas acerca de sus datos de [!DNL Databricks] en lenguaje sencillo en Adobe CX Enterprise Coworker. [!DNL Genie One] escribe el SQL y devuelve las respuestas en el chat. El conector vincula a Coworker con el servidor de Protocolo de contexto de modelo (MCP) [!DNL Genie One] en el área de trabajo [!DNL Databricks].

>[!AVAILABILITY]
>
>El conector externo [!DNL Databricks Genie One] está en versión beta. La documentación y las funcionalidades están sujetas a cambios.

## Configuración del conector {#connector-configuration}

El proceso de configuración del conector tiene dos partes independientes:

* **Configuración de la organización:** Un administrador conecta a un colaborador con un área de trabajo de [!DNL Databricks] y configura la conexión de la aplicación OAuth.
* **Acceso de miembros:** Cada miembro inicia sesión con su propia identidad [!DNL Databricks]. Access sigue los permisos de esa persona.

Cada persona inicia sesión con su propia cuenta. El conector utiliza la autorización de usuario a equipo (U2M) de OAuth. No se admite el inicio de sesión principal del servicio de organización.

El compañero no concede permisos adicionales para [!DNL Databricks]. [!DNL Databricks] aplica permisos de [!DNL Unity Catalog] en cada solicitud que use la identidad de la persona que inició sesión.

## Requisitos previos {#prerequisites}

Este conector funciona con [!DNL Databricks Genie One]. No admite direcciones URL de MCP de espacio [!DNL Genie] heredadas. Para conectar otro servidor MCP [!DNL Databricks], como un servidor [!DNL Databricks SQL], agréguelo por separado como una integración.

Antes de empezar, asegúrese de que dispone de lo siguiente:

* **Para la configuración de la organización:** Cuenta con permiso para administrar conectores de organización en Coworker.
* **Para el área de trabajo [!DNL Databricks]:** El nombre de host de un área de trabajo donde [!DNL Genie One] está disponible. También necesita el ID de Workspace al conectarse a través de una URL regional personalizada o heredada.
* **Para inicio de sesión por persona:** Una conexión de aplicación OAuth [!DNL Databricks] y su ID de cliente. También necesita un administrador de [!DNL Databricks] que pueda registrar la URL de redireccionamiento de Coworker.
* **Para ámbitos de OAuth:** El ámbito `ai-gateway` para el acceso de [!DNL Genie One] y `offline_access` para tokens de actualización.
* **Para el acceso de [!DNL Databricks]:** Workspace, [!DNL Genie] y permisos de datos para cada miembro. El compañero no concede estos permisos.

>[!IMPORTANT]
>
>Nunca comparta secretos de clientes, tokens de acceso u otras credenciales en capturas de pantalla, chats ni tickets de asistencia.

Para obtener instrucciones, consulte la siguiente documentación de [!DNL Databricks]:

* [MCP de Genie One](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Habilitar o deshabilitar aplicaciones de OAuth de socio](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Autorizar el acceso de los usuarios a Databricks con OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Configure el conector para su organización {#configure-organization}

Los administradores ponen el conector [!DNL Databricks Genie One] a disposición de todos los miembros de la organización. Los cambios en la página de organización se aplican a todos los usuarios de la organización. Solo un administrador de organización puede agregar esta conexión. Los miembros no pueden configurarlo desde la vista **[!UICONTROL Usuario]**.

1. Abra **[!UICONTROL Personalizaciones]**, seleccione **[!UICONTROL Organización]** y luego seleccione **[!UICONTROL Conectores externos]**. En la tarjeta **[!UICONTROL Databricks Genie One]**, seleccione **[!UICONTROL Configurar]**.

1. En el cuadro de diálogo **[!UICONTROL Configurar Databricks Genie One]**, complete la **[!UICONTROL configuración de conexión]**:

   | Configuración | Descripción |
   | --- | --- |
   | **[!UICONTROL nombre de host Workspace]** | Requerido. El nombre de host de área de trabajo, como `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` o `<workspace>.azuredatabricks.net`. |
   | **[!UICONTROL ID. DE Workspace]** | Opcional para URL por espacio de trabajo. Requerido al conectarse a través de una URL regional personalizada o heredada de [!DNL Databricks]. |

   El compañero rellena **[!UICONTROL URL del servidor]** automáticamente desde la configuración del área de trabajo. No ingrese una URL de MCP de espacio [!DNL Genie] heredada.

1. En **[!UICONTROL Autenticación]**, escriba las credenciales de la aplicación OAuth de Workspace. Cada miembro autoriza la aplicación con su propia identidad [!DNL Databricks].

   | Configuración | Descripción |
   | --- | --- |
   | **[!UICONTROL ID de cliente]** | Requerido. Identificador de cliente que [!DNL Databricks] muestra después de crear la conexión de aplicación. El compañero lo usa para enviar a cada persona a la página de inicio de sesión de [!DNL Databricks]. |
   | **[!UICONTROL Secreto de cliente]** | Opcional. Introduzca el secreto solo si ha creado la conexión de la aplicación como cliente confidencial. Sin un secreto de cliente, la aplicación utiliza una configuración de cliente pública. |

   El conector solicita el ámbito `ai-gateway` para el acceso de [!DNL Genie One] y `offline_access` para los tokens de actualización. Un token con el ámbito `genie` devuelve HTTP 403 de [!DNL Genie One]. No use `genie` en lugar de `ai-gateway`.

   Para obtener instrucciones de registro, seleccione **[!UICONTROL Configuración de la aplicación OAuth de Workspace]**. Siga el proceso de aprobación de su organización para la aplicación OAuth y el acceso que solicita.

   ![Configure el cuadro de diálogo Databricks Genie One con una URL de servidor generada automáticamente, campos de nombre de host e ID de área de trabajo, credenciales de cliente de OAuth por persona, protocolo MCP y un tiempo de espera de lectura de 300 segundos.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. Revise **[!UICONTROL Detalles de conexión]** y, a continuación, seleccione **[!UICONTROL Guardar conexión]**. El protocolo es MCP y el tiempo de espera de lectura es de 300 segundos.

1. Abra la configuración de conexión guardada para iniciar sesión y probar sus herramientas.

El conector proporciona las siguientes herramientas:

| Herramienta | Descripción |
| --- | --- |
| `genie_ask` | Hacer una pregunta a [!DNL Genie]. |
| `genie_poll_response` | Comprobar el estado de una respuesta que aún está en curso. |
| `genie_get_query_result` | Recupere resultados de consultas. |
| `genie_cancel_response` | Cancelar una respuesta. |

Una prueba correcta no confirma que cada miembro tenga los permisos necesarios de [!DNL Databricks].

## Uso del conector como miembro {#use-as-member}

Cuando un administrador haya configurado el conector, ábralo desde su propia vista de **[!UICONTROL personalizaciones]**. Los miembros pueden ver y probar la conexión, pero no pueden cambiarla ni quitarla.

1. Abra **[!UICONTROL Personalizaciones]**, seleccione **[!UICONTROL Usuario]** y, a continuación, seleccione **[!UICONTROL Conectores externos]**.

1. Encuentra la tarjeta **[!UICONTROL Databricks Genie One]**. Si su organización no ha configurado el conector, la tarjeta muestra **[!UICONTROL No configurado]** y **[!UICONTROL No disponible aún. El administrador debe configurar esto.]** No hay ningún botón **[!UICONTROL Configurar]** para los miembros, así que pídale al administrador que [configure el conector](#configure-organization).

1. Cuando la tarjeta muestre **[!UICONTROL Se requiere inicio de sesión]**, abra el conector, inicie el inicio de sesión e inicie sesión en [!DNL Databricks] con la cuenta deseada. Complete los pasos necesarios de inicio de sesión único (SSO) o autenticación multifactor (MFA).

1. Después de volver a Compañero de trabajo, confirme que el conector muestra **[!UICONTROL Conectado]**. Revise las herramientas que habilitó el administrador y seleccione **[!UICONTROL Probar conexión]** si es necesario.

   Una prueba que se realizó correctamente muestra **[!UICONTROL Conexión correcta]** y la cantidad de herramientas disponibles.

La vista de miembros es de sólo lectura. Muestra el estado de la conexión y las herramientas que habilitó el administrador. No introduzca el secreto de cliente de OAuth de la organización ni cambie la selección de la herramienta. Si la conexión falla, los detalles del conector muestran un error y detalles técnicos. Copie los detalles técnicos y compártalos con el administrador.

Un estado de conexión no garantiza el acceso a datos específicos. [!DNL Databricks] permisos de área de trabajo, [!DNL Genie] y datos siguen aplicándose.

## Solucionar problemas de acceso {#troubleshoot-access}

Si se produce un error en la configuración, el inicio de sesión o el acceso, consulte lo siguiente con el administrador:

| Problema | Qué comprobar |
| --- | --- |
| La URL del servidor no se resuelve | Introduzca el nombre de host correcto de Workspace. Incluya el ID del espacio de trabajo al utilizar una URL regional personalizada o heredada. El compañero genera la URL del servidor a partir de esta configuración. |
| El inicio de sesión en OAuth falla o la URL de redireccionamiento no coincide | La conexión de la aplicación OAuth [!DNL Databricks] tiene la dirección URL de redireccionamiento registrada para el entorno de Coworker deseado. El ID de cliente y, si se utiliza, el secreto de cliente son correctos. |
| [!DNL Genie One] devuelve HTTP 403 | El token de OAuth tiene el ámbito `ai-gateway`, no el ámbito `genie`. El conector también solicita `offline_access` tokens de actualización. |
| Inicio de sesión correcto, pero [!DNL Genie] solicitudes fallan | El miembro que ha iniciado sesión tiene los permisos de área de trabajo, [!DNL Genie] y datos necesarios. El administrador puede revisar los detalles técnicos y las herramientas habilitadas. |
| Un miembro no puede ver ni configurar el conector | Un administrador debe configurar primero [!DNL Databricks Genie One] en la vista **[!UICONTROL Org]**. Los miembros no pueden crear esta conexión. |
