---
description: >-
  Centraliza tu gestión. Aprende a conectar HubSpot, Pipedrive, Salesforce y
  otros CRMs para sincronizar contactos, tratos y automatizar el envío de leads
  desde Vambe.
---

# Cómo conectar y configurar tu CRM

Vambe permite integrarse nativamente con los CRMs más importantes del mercado para mantener tu base de datos y tu equipo de ventas alineados.

**Integraciones disponibles:**

* HubSpot (Deals, Leads y Tickets)
* Pipedrive
* Salesforce
* Zoho (CRM y Desk)
* ActiveCampaign
* Odoo CRM

A continuación, te explicamos paso a paso cómo realizar la conexión y la configuración avanzada de sincronización.

{% hint style="info" %}
Los nombres de algunos campos cambian según tu CRM. Las capturas de esta guía son de HubSpot.
{% endhint %}

***

#### 1. Conexión Inicial

1. En el menú lateral izquierdo, haz clic en **Conexiones**.
2. Selecciona **Integraciones**.
3. Haz clic en **+ Conectar nuevo**, abre la categoría **CRM**, elige el tuyo (por ejemplo, Pipedrive o HubSpot) y haz clic en **Conectar**.

{% hint style="info" %}
¿Vas a conectar **Odoo CRM**? A diferencia de otros CRMs, Odoo requiere que generes una Llave de API manualmente antes de este paso. Revisa primero [cómo obtener las credenciales de Odoo CRM](como-obtener-las-credenciales-de-odoo-crm.md).
{% endhint %}

4. Sigue los pasos de autenticación de tu plataforma externa.
5. Una vez conectado, volverás a Vambe. Si no ves la integración activa de inmediato, **actualiza la página**.
6. En **Integraciones**, haz clic en la tarjeta de tu CRM. En la cuenta conectada, abre el menú **⋮** y elige **Ver detalles** para entrar al panel de configuración.

<figure><img src="../.gitbook/assets/nd-crm-cuentas.webp" alt="Cuentas conectadas de HubSpot con el menú de tres puntos y la opción Ver detalles"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/nd-conectar-crm.webp" alt="Ventana Conectar integración con la categoría CRM"><figcaption></figcaption></figure>

**Si tu CRM requiere reconexión**

Una integración puede desconectarse, por ejemplo, si cambian los permisos en tu CRM. Lo verás en **Integraciones**, donde la tarjeta indica cuántas cuentas **requieren reconexión**. Haz clic en la tarjeta para ver **Tus cuentas**: la que está desconectada aparece con un ícono rojo. Luego haz clic en **+ Conectar** y autoriza de nuevo con la misma cuenta de tu CRM. No necesitas crear una conexión distinta: al reconectar la misma, conservas su configuración.

<figure><img src="../.gitbook/assets/nd-crm-reconexion.webp" alt="Cuenta de Pipedrive desconectada y botón Conectar para volver a autorizarla"><figcaption></figcaption></figure>

***

#### 2. Trae los datos de tu CRM

La primera vez que abras los detalles de tu cuenta, haz clic en **Sincronizar tus datos**. Vambe lee la estructura de tu CRM y trae sus **campos de contacto**, **tipos de ticket**, **etiquetas** y **ejecutivos**, que son la base para todo lo que configurarás después.

<figure><img src="../.gitbook/assets/nd-crm-sincronizar.webp" alt="Detalle de la cuenta de HubSpot con el botón Sincronizar tus datos"><figcaption></figcaption></figure>

El panel se organiza en secciones, a la izquierda: **Contacto**, **Ticket**, **Ejecutivo**, **Origen de clientes (UTM)** y **Ajustes**. Algunos CRMs, como Pipedrive, suman la sección **Etiqueta**. Recuerda hacer clic en **Guardar cambios** al terminar cada una.

***

#### 3. Contacto: a quién se envía y cómo se reconoce

En **Contacto → Creación en el CRM** respondes dos preguntas.

<figure><img src="../.gitbook/assets/nd-crm-contacto.webp" alt="Sección Contacto con los embudos conectados, las condiciones para crear el contacto y los campos de búsqueda"><figcaption></figcaption></figure>

**1. ¿Qué embudos se conectan con tu CRM?**

Elige un embudo y haz clic en **+ Agregar embudo**. Solo se vinculan las conversaciones de los embudos que agregues aquí. Al desplegar cada uno, defines dos cosas:

* **Condiciones para crear el contacto:** los datos que Vambe debe tener antes de crear a la persona en tu CRM, por ejemplo el Email. Mientras falte alguno, el contacto no se crea, y así evitas llenar tu base de datos con registros incompletos. Suma más requisitos con **Agregar condición**.
* **No crear nuevos contactos:** márcala si solo quieres vincular a personas que ya existen en tu CRM. Si Vambe no encuentra el contacto, no crea un registro nuevo.

**2. ¿Con qué dato lo reconocemos?**

Los **campos de búsqueda** evitan duplicados: Vambe los revisa en orden y, con que uno coincida, sabe que es la misma persona. Puedes usar hasta tres, como Email y Teléfono, y arrastrarlos para cambiar su prioridad.

**Los datos que ves en la ficha**

En la pestaña **Campos del contacto** eliges qué campos de tu CRM se muestran en la ficha del contacto en Vambe, como el nombre, el email o el RUT. Suma otros con **+ Agregar campo**, ocúltalos o déjalos visibles, y arrástralos para cambiar el orden en que aparecen. El cambio de orden se guarda al instante.

<figure><img src="../.gitbook/assets/nd-crm-campos.webp" alt="Pestaña Campos del contacto con los campos del CRM visibles en Vambe"><figcaption></figcaption></figure>

***

#### 4. Ticket: los datos de cada negocio

En **Ticket → Tipos de ticket**, elige un tipo a la izquierda y verás a la derecha sus **datos sincronizados**, es decir, las propiedades del negocio que Vambe trae desde tu CRM, como el monto, el producto de interés o la dirección de despacho. Con **+ Agregar dato a sincronizar** sumas otra propiedad, y con **Sincronizar** actualizas la lista si hiciste cambios en tu CRM.

<figure><img src="../.gitbook/assets/nd-crm-tipos-ticket.webp" alt="Sección Ticket con los tipos de ticket y los datos sincronizados del tipo Venta"><figcaption></figcaption></figure>

***

#### 5. Ejecutivo: vincula a tu equipo

En **Ejecutivo** se vinculan los usuarios de tu CRM con los ejecutivos de Vambe, para que cada contacto y negocio quede a nombre de la persona correcta. En **Ejecutivos vinculados** ves quiénes ya están conectados y, en **Sincronizaciones anteriores**, el resultado de cada sincronización: a quiénes se invitó, a quiénes se creó y a quiénes se omitió. Si se sumó alguien a tu CRM, haz clic en **Volver a sincronizar**.

<figure><img src="../.gitbook/assets/nd-crm-ejecutivos.webp" alt="Sección Ejecutivo con el historial de sincronizaciones y el botón Volver a sincronizar"><figcaption></figcaption></figure>

***

#### 6. Origen de clientes (UTM)

Si haces publicidad digital, aquí conectas tus parámetros UTM con el CRM para saber de qué anuncio o campaña llegó cada cliente y medir el retorno de tu inversión. Haz clic en **+ Agregar mapeo**, elige la categoría UTM (por ejemplo, **Medio** o **Campaña**) y asóciala al campo de tu CRM donde quieres guardarla.

<figure><img src="../.gitbook/assets/nd-crm-utm.webp" alt="Sección Origen de clientes con los mapeos de UTM configurados y el botón Agregar mapeo"><figcaption></figcaption></figure>

***

#### 7. Mapeo de etapas (el disparador)

Esta es la configuración más importante para la automatización, porque decide **cuándo y dónde** aparece cada lead en tu CRM. La encuentras en **Ticket → Mapeo de etapas**. Cada fila es una regla: cuando un lead llega a esa etapa en Vambe, su negocio se mueve a la etapa elegida en tu CRM.

<figure><img src="../.gitbook/assets/nd-crm-etapas.webp" alt="Mapeo de etapas entre los embudos de Vambe y los pipelines del CRM, con el interruptor Crear Trato"><figcaption></figcaption></figure>

Haz clic en **Agregar mapeo** para crear una regla. En cada fila completas:

1. **Embudo Vambe** y **Etapa Vambe**: la etapa que activa la regla, por ejemplo cuando el ticket entra a «Cotización enviada».
2. **Pipeline CRM** y **Etapa CRM**: dónde quedará el negocio en tu CRM.
3. **Crear Trato**:
   * **Activado**: crea el contacto y también el negocio (deal u oportunidad), si aún no existe.
   * **Desactivado**: solo crea o actualiza el contacto, sin crear una oportunidad de venta.

**Salesforce: flujo de leads con conversión a contacto y oportunidad**

En Salesforce, un contacto puede entrar como **Lead** y, cuando está listo para venderse, convertirse en un **Contacto con su Oportunidad (Opportunity)**. Vambe acompaña ese recorrido con el **Flujo de leads**: tus contactos viajan como leads, como siempre, y tú defines en qué momento del embudo se convierten.

Cuando la conversión ocurre, Vambe marca el lead en un estado terminal de Salesforce y crea el contacto con su oportunidad. Así tu equipo comercial recibe la oportunidad en el momento exacto en que el prospecto avanzó lo suficiente en tu embudo.

{% hint style="info" %}
**Para entrar:** en el menú lateral izquierdo, ve a **Conexiones → Integraciones**, abre los detalles de tu cuenta de Salesforce (**⋮ → Ver detalles**) y ve a **Ajustes → Conexión**. Ahí encontrarás **Configuración de flujo**.
{% endhint %}

**Paso 1: elige el flujo y el estado de conversión**

En **Configuración de flujo** selecciona **Flujo de leads** y elige el estado que recibirá el lead cuando una etapa con **Crear Trato** lo convierta en Contacto con su Oportunidad. Por ejemplo, **Closed - Converted**. Luego haz clic en **Guardar cambios**.

**Paso 2: mapea tus etapas**

Ve a **Ticket → Mapeo de etapas** y asocia cada etapa de tu embudo en Vambe con una etapa de Salesforce. Las etapas que mantienes como lead se asocian al pipeline **Lead (estado)**, y la etapa donde quieres que ocurra la conversión se asocia a una etapa que no sea de lead, con **Crear Trato** activado.

Por ejemplo:

* **Inicial**: Lead (estado) / Open - Not Contacted
* **Envío de cotización**: Lead (estado) / Working - Contacted
* **Agendador**: Proceso de Ventas 2 / Qualification, con **Crear Trato** activado

{% hint style="warning" %}
Para que la conversión se realice, el contacto debe llegar a una etapa de Vambe que tenga mapeada una etapa de Salesforce que no sea de lead y que tenga activada la opción **Crear Trato**.
{% endhint %}

**HubSpot: flujo de leads con creación de deal**

En HubSpot, los **Leads** son un objeto pensado para Marketing y para prospectos que todavía están en las primeras etapas del embudo, antes de convertirse en un negocio concreto. Con el **Flujo de leads**, Vambe crea y mueve leads en HubSpot mientras el prospecto se califica, y crea el **deal** solo cuando la oportunidad se vuelve un negocio real. Así tu equipo de Marketing sigue el avance de cada prospecto y tu equipo comercial recibe en su pipeline de deals únicamente las oportunidades que ya están listas.

{% hint style="info" %}
**Para entrar:** en el menú lateral izquierdo, ve a **Conexiones → Integraciones**, abre los detalles de tu cuenta de HubSpot (**⋮ → Ver detalles**) y ve a **Ajustes → Conexión**. Ahí encontrarás **Configuración de flujo**.
{% endhint %}

**Cómo viaja un contacto en el Flujo de leads**

{% stepper %}
{% step %}
**Se crea el contacto**

Cuando un contacto nuevo entra a Vambe, Vambe lo crea en HubSpot como un contacto normal, con su nombre, teléfono y email. En esta etapa, HubSpot todavía no lo trata como lead.
{% endstep %}

{% step %}
**Se crea el lead**

Cuando el ticket entra a la primera etapa de Vambe mapeada a Leads, Vambe crea un **Lead** en HubSpot asociado a ese contacto, en el pipeline y la etapa de Leads que configuraste. Desde ese momento ambos conviven: el contacto guarda quién es la persona y el lead representa esta oportunidad concreta de venta en curso.
{% endstep %}

{% step %}
**El lead avanza en la calificación**

Cada vez que el ticket cambia de etapa en Vambe, el lead se mueve a la etapa correspondiente de tu pipeline de Leads. Mientras no exista un deal, las notas, tareas y el owner se registran en el contacto.
{% endstep %}

{% step %}
**Se crea el deal**

Cuando el ticket llega a una etapa de Vambe mapeada a un pipeline de deals con **Crear Trato** activado, la oportunidad pasa a ser un negocio real. Antes de crear el deal, Vambe revisa si un vendedor ya calificó ese lead manualmente en HubSpot: si ya existe un deal creado desde ese lead, Vambe lo utiliza en lugar de crear otro. Si no existe, Vambe crea el deal en el pipeline y la etapa configurados para esa etapa de Vambe.
{% endstep %}

{% step %}
**El lead queda asociado al deal**

Vambe asocia el lead al deal como su deal principal. Así, en HubSpot puedes ver de qué lead nació cada negocio.
{% endstep %}
{% endstepper %}

Si el mismo contacto vuelve a comprar más adelante, Vambe crea un nuevo lead. El contacto es uno solo, pero cada ciclo de venta tiene su propio lead.

{% hint style="warning" %}
El deal solo se crea cuando el ticket entra a una etapa de Vambe mapeada a un pipeline de deals que tenga activada la opción **Crear Trato**. Mientras el ticket avance por etapas de Leads, en HubSpot solo existirán el contacto y su lead.
{% endhint %}

**Paso 1: elige el Flujo de leads**

En **Configuración de flujo** encontrarás dos opciones: **Flujo de leads** y **Flujo de deals**. Selecciona **Flujo de leads** y haz clic en **Guardar cambios**.

<figure><img src="../.gitbook/assets/nd-crm-ajustes.webp" alt="Ajustes de la conexión con las opciones Flujo de leads y Flujo de deals"><figcaption></figcaption></figure>

{% hint style="info" %}
El flujo que elijas aplica a los contactos que se vinculen desde ese momento. Los contactos que ya están vinculados siguen sincronizando contra el objeto con el que fueron creados.
{% endhint %}

**Paso 2: indica qué etapas van a Leads y cuáles a deals**

Ve a **Ticket → Mapeo de etapas**. Junto a cada etapa de Vambe encontrarás un selector con dos íconos: el ícono de persona asocia la etapa al pipeline de **Leads** y el otro ícono la asocia a un pipeline de **deals**. Las etapas asociadas a Leads se muestran en color morado, y las asociadas a deals mantienen el color normal.

**Paso 3: elige el pipeline y la etapa en HubSpot**

Para las etapas asociadas a Leads, selecciona el pipeline de Leads y la etapa que tendrá el lead en HubSpot (por ejemplo, **Attempting**). Para la etapa donde quieres que nazca el negocio, selecciona tu pipeline de deals con su etapa y activa **Crear Trato**.

Por ejemplo:

* **Nuevo contacto**: Lead pipeline / New
* **Propuesta Comercial**: Lead pipeline / Attempting
* **Reunión agendada**: Prospección SDR / Reunión agendada, con **Crear Trato** activado

***

#### 8. Automatización Inversa: Trigger de Workflow por Cambio de Etapa CRM

Además de enviar información desde Vambe a tu CRM, puedes configurar **Workflows en Vambe** que se activen automáticamente cuando un contacto **cambia de etapa directamente en tu CRM**. Esta funcionalidad simplifica significativamente la automatización y te permite reaccionar a eventos clave sin la necesidad de complejos flujos en tu sistema CRM.

**Beneficios clave:**

* **Automatización Directa:** Ejecuta acciones en Vambe (ej. enviar mensajes, asignar ejecutivos) tan pronto como una etapa cambia en HubSpot, Pipedrive o Salesforce.
* **Optimización de Costos:** Permite a usuarios de planes básicos de CRM (como HubSpot Starter) automatizar acciones que antes requerían planes más avanzados y costosos.
* **Flexibilidad:** El trigger ofrece dos opciones para gestionar los contactos:
  * **Buscar solo contactos existentes en Vambe:** Activa el workflow solo si el contacto ya está registrado en Vambe.
  * **Buscar o crear el contacto si no existe:** Si el contacto no está en Vambe, se creará automáticamente para poder ejecutar el workflow.

Para configurar este trigger, dirígete a la sección de Workflows en Vambe y selecciona la opción **"Cambio de Etapa CRM"** como gatillante.

***

#### 9. Qué se importa y qué se mantiene al día

En **Ajustes** decides cómo se mueve la información entre Vambe y tu CRM.

En **Importación** activas los datos que quieres traer desde tu CRM:

* **Asignación de ejecutivos:** actualiza el ejecutivo del contacto cuando cambia en el CRM.
* **Etiquetas:** sincroniza etiquetas y segmentos.
* **Campos de contacto:** trae datos adicionales del contacto.
* **Último negocio:** trae la referencia al negocio más reciente, para que tengas a la vista el contexto de ventas anteriores. Aquí mismo eliges en qué embudos de tu CRM se busca.
* **Objetos personalizados:** habilita una pestaña para vincularlos con tus clientes y tickets.

<figure><img src="../.gitbook/assets/nd-crm-importacion.webp" alt="Pestaña Importación con los datos que se traen desde el CRM"><figcaption></figcaption></figure>

En **Sincronizaciones** defines la dirección de las actualizaciones en tiempo real. Para cada tipo de dato puedes activar **Traer de CRM a Vambe**, **Enviar de Vambe a CRM** o ambas. Por ejemplo, si activas las dos en **Etapas de negocios y tickets**, cuando un vendedor mueve un negocio en el CRM, el ticket también avanza en Vambe, y viceversa. También puedes enviar a tu CRM, como actividades, las **tareas** que agendas en Vambe.

<figure><img src="../.gitbook/assets/nd-crm-sincronizaciones.webp" alt="Pestaña Sincronizaciones con la dirección de cada tipo de dato entre Vambe y el CRM"><figcaption></figcaption></figure>

***

#### 10. Ajustes de la conexión

En **Ajustes → Conexión** ves el estado de tu integración y la fecha de la última sincronización de campos y ejecutivos. Desde aquí también puedes:

* **Restablecer configuración:** borra los mapeos, etapas, etiquetas y ejecutivos configurados, pero mantiene la conexión para que la configures de nuevo.
* **Eliminar conexión:** borra la conexión y toda su configuración.

En ambos casos, los datos que ya están guardados en tu CRM no se tocan.

{% hint style="danger" %}
**Advertencia:** si restableces o eliminas la conexión, perderás los mapeos realizados y tendrás que volver a configurarlos.
{% endhint %}
