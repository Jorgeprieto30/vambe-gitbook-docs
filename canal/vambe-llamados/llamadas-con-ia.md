# Llamadas con IA

### ¿Para qué sirve esta función?

Vambe Phone te permite realizar y recibir llamadas con tus contactos directamente desde Vambe, potenciadas por un asistente de IA. En lugar de necesitar un equipo de ejecutivos para hacer seguimiento masivo, la IA puede contactar a cientos de leads de forma automática, calificar su interés, agendar citas y registrar cada interacción — todo sin intervención manual.

El asistente de voz opera igual que el asistente de chat: por defecto, su comportamiento lo define la etapa del embudo en la que se encuentra el ticket al momento de la llamada. Lo que la IA debe lograr en cada llamada, los pasos que sigue y la voz con la que habla se definen en un [**perfil de llamada**](perfiles-de-llamada-dale-a-la-ia-un-objetivo-claro-en-cada-llamada.md), donde también puedes fijar un asistente específico, sin importar la etapa.

{% hint style="info" %}
💡 **¿Cuándo usar llamadas con IA?** Es especialmente útil para campañas de reactivación, seguimientos post-formulario, confirmación de citas o cualquier flujo donde el contacto rápido y a escala marque la diferencia.
{% endhint %}

***

### ¿Qué puedes lograr?

* **Escalar el contacto inicial** sin ampliar tu equipo: llama a cientos de leads en minutos.
* **Automatizar seguimientos** usando Workflows para gatillar llamadas al instante cuando entra un lead.
* **Monitorear cada interacción** con transcripción automática, resumen de la llamada, grabación de audio y análisis de satisfacción.
* **Controlar horarios y reintentos** para proteger la reputación de tu empresa frente a llamadas fuera de horario.

***

### Requisitos previos

Antes de usar llamadas con IA, necesitas tener un número de teléfono activo en Vambe Phone y configurarlo correctamente.

#### Configurar tu teléfono

1. En el menú de la izquierda, ve a **Conexiones → Canales** y abre la pestaña **Teléfono**. Ahí están juntos todos los canales con llamadas: tus números de WhatsApp API y tus líneas telefónicas.
2. En una línea telefónica, haz clic en el lápiz del número que quieres configurar.
3. Si quieres que el número reciba llamadas, activa **Llamadas entrantes** y completa estos campos:

| Campo                                | Descripción                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| **Canal para contacto nuevo**        | El canal donde se crea el contacto cuando llama alguien que todavía no existe en Vambe.  |
| **Etapa de ticket nuevo (opcional)** | La etapa donde se abre el ticket. Si la dejas en **Automática**, Vambe la define por ti. |

Todos los números pueden hacer llamadas salientes, sin activar nada adicional.

{% hint style="info" %}
En Canales solo dejas listo el número. Quién contesta una llamada entrante (la IA o un ejecutivo), en qué horario y con qué perfil se define por embudo en **Llamadas › Ajustes › Derivación**, y quién puede usar cada número, en **Llamadas › Ajustes › Ejecutivos**. Revisa el paso a paso en [Configura tus llamadas](configura-tus-llamadas-decide-quien-contesta-y-en-que-orden.md).
{% endhint %}

#### Voz

La voz se elige en cada perfil de llamada. Reproduce el ejemplo de cada una antes de decidirte y filtra por país para encontrar el acento de tus clientes. También puedes activar **Ambiente de fondo**, que agrega un sonido sutil de oficina durante la llamada.

<figure><img src="../.gitbook/assets/nd-perfil-voz.webp" alt="Selección de la voz en un perfil de llamada, con el filtro por país y el ambiente de fondo"><figcaption></figcaption></figure>

***

### Perfiles de llamada

Un perfil de llamada le indica a la IA qué debe lograr y cómo llegar ahí. **Toda llamada saliente con IA necesita uno**, ya sea que la lances desde una campaña, un workflow o un ticket. Cada perfil reúne:

* **Categoría:** para qué es la llamada (agendar, confirmar, vender, cobrar, entre otras).
* **Asistente:** el asistente de IA que conducirá la llamada, o el de la etapa del contacto.
* **Pasos:** el recorrido que la IA sigue en orden hasta cumplir la meta.
* **Voz:** la voz y el ambiente de fondo.
* **Primer mensaje y objetivo:** el saludo con el que abre la conversación y qué debe conseguir.

Si fijas un asistente en el perfil, ese asistente se mantiene durante toda la llamada, aunque el ticket cambie de etapa. Si eliges **Asistente de la etapa del contacto**, la llamada usa el de la etapa del embudo en la que está el ticket.

{% hint style="info" %}
💡 **Un perfil, muchos usos.** Un mismo perfil puede estar asociado a varias campañas, workflows y embudos. Cuando lo editas, el cambio se aplica en todos los lugares donde se usa. Aprende a crearlos en [Perfiles de llamada](perfiles-de-llamada-dale-a-la-ia-un-objetivo-claro-en-cada-llamada.md).
{% endhint %}

***

### Formas de activar una llamada con IA

Hay tres maneras de gatillar una llamada desde Vambe:

***

#### 1. Campaña masiva de llamadas

Úsala cuando quieras contactar a una lista grande de personas de forma simultánea.

1.  Ve a **Difundir → Campañas** y haz clic en **+ Crear campaña**.\
    <br>

    <figure><img src="../.gitbook/assets/nd-difundir-campanas.webp" alt="Campañas dentro del menú Difundir, con el botón Crear campaña"><figcaption></figcaption></figure>
2. Elige **Campaña única**.
3. En el paso **Flujo**, escribe el nombre de la campaña, elige su objetivo y haz clic en **+ Llamada IA**.
4. Configura la llamada en el panel de la derecha:

* **Canal:** el canal donde quedará la conversación del contacto.
* **Etapa al contestar:** la etapa del embudo a la que entrará el ticket cuando la persona conteste. Si el perfil no tiene un asistente fijado, esta etapa determina qué asistente maneja la llamada. Con **Mantener tickets abiertos en su etapa actual**, los contactos que ya tienen un ticket abierto no cambian de etapa.
* **Teléfono de voz:** el número desde el que se harán las llamadas.
* **Perfil de llamada:** define el objetivo, los pasos, la voz, el asistente y el primer mensaje.
* **Duración máxima de llamada:** el límite en minutos, dentro de **Configuración Avanzada**.

<figure><img src="../.gitbook/assets/nd-campana-llamada.webp" alt="Creación de una campaña con un paso de Llamada IA y su configuración"><figcaption></figcaption></figure>

5. Si quieres insistir cuando no contestan, agrega otro paso de **Llamada IA**, **Mensajería** o **Correo** y define cuánto esperar entre uno y otro.
6. En **Audiencia**, elige un segmento o carga una planilla Excel con tus contactos.
7. En **Enviar**, decide si la campaña sale de inmediato, en una fecha programada o en grupos.

{% hint style="danger" %}
⚠️ **Cuida el horario de tus llamadas.** Programa el envío para que tus clientes no reciban llamadas a horas inapropiadas. Recomendamos un rango de 9:00 a 19:00.
{% endhint %}

El detalle de cada paso está en [Campañas: contacta a tus clientes con un flujo omnicanal](../campanas/campanas-contacta-a-tus-clientes-con-un-flujo-omnicanal.md).

***

#### 2. Workflow automático

Úsala cuando quieras que la IA llame automáticamente al cumplirse una condición (por ejemplo, cuando un lead entra a una etapa específica).

1. Ve a **Construir → Workflows → Flows** y crea o edita un flow existente.
2. Agrega la acción **Activar llamada IA**.
3. Configura:
   * **Teléfono de voz:** el número desde el que se realizará la llamada.
   * **Perfil de llamada:** el perfil con el que la IA hará la llamada.
   * **Duración máxima:** límite en minutos.

**Ejemplo de reintento automático con Workflows:**

Si quieres reintentar la llamada cuando no hay respuesta, agrega una **Condición** posterior a la acción de llamada que evalúe el estado de la llamada. Si el estado es `fallida`, conecta esa rama a una nueva acción **Activar llamada IA**.

{% hint style="info" %}
💡 En Workflows tienes control total sobre los **reintentos** y la lógica de ramificación, lo que te da más flexibilidad que en campañas.
{% endhint %}

***

#### 3. Llamada manual desde el ticket

Úsala cuando un ejecutivo quiera pedirle a la IA que llame a un contacto específico, directamente desde el chat.

1. Abre el ticket del contacto en el embudo.
2. Haz clic en el ícono de llamada en la barra superior del ticket.
3. Elige en **Desde** el número y, en **Quién llama**, selecciona **IA**.
4. Elige el **perfil de llamada** que le indica a la IA qué debe lograr en esta llamada.
5. Haz clic en **Llamar** y la IA iniciará la llamada.

<figure><img src="../.gitbook/assets/nd-llamar-ia.webp" alt="Panel de llamada con la opción IA seleccionada y el perfil de llamada por elegir"><figcaption></figcaption></figure>

***

### Qué pasa después de la llamada

Cada llamada queda registrada en el ticket del contacto. Al abrirla, verás:

* **Transcripción:** el diálogo completo entre la IA y el cliente, con timestamps por turno.
* **Resumen:** un resumen automático generado por IA sobre qué ocurrió en la llamada.
* **Resultado:** si el objetivo de la llamada se logró, fue parcial o no se logró, junto con la razón.
* **Calificación de satisfacción:** evaluación automática de la experiencia del cliente (escala 1–5).
* **Grabación de audio:** reproducible directamente desde el ticket para auditoría y mejora de calidad.

***

### Métricas de la campaña

En **Difundir → Campañas**, haz clic en **Analíticas** en tu campaña para revisar sus resultados:

* **Resumen:** cuántas personas cumplieron el objetivo, cuántas respondieron y a cuántas se pudo contactar.
* **Progreso por paso:** qué pasó con cada llamada o mensaje del flujo, y por qué falló u omitió algún envío.
* **Destinatarios:** el detalle por persona.

Para entender en qué momento de la conversación se pierden las llamadas y qué ajustar en el perfil, revisa [Insights de llamadas IA](insights-de-llamadas-ia-entiende-donde-se-pierden-tus-llamadas.md).

***

### Configuración del asistente de voz

Por defecto, el asistente que maneja la llamada es el mismo que está asignado a la etapa del embudo donde entra el ticket. La lógica de configuración es idéntica a la del asistente de chat:

* Define el **objetivo** de la llamada con claridad (ej: "agendar una demo", "confirmar interés", "inscribir en lista de espera").
* Usa un **formato breve** en las instrucciones: en voz, respuestas largas generan fricción.
* Puedes usar **funciones** (como cambiar etapa, crear tarea, etc.) igual que en chat.

Si en cambio fijas un asistente en el perfil de llamada, ese asistente reemplaza al de la etapa para toda la llamada: aunque el ticket cambie de etapa durante la conversación, la IA sigue usando el asistente fijado en el perfil hasta que la llamada termina.

PandAI puede crear un asistente escrito para voz a partir de tu asistente de chat, o adaptar uno que ya tengas, desde el primer paso del perfil.

> 💡 Para llamadas, se recomienda indicar explícitamente en el asistente que se trata de un canal de voz y que las respuestas deben ser concisas y naturales.

***

### Enviar y recibir mensajes por el canal del contacto durante la llamada

Mientras una llamada está en curso, el asistente puede enviar mensajes al contacto por su canal habitual (por ejemplo, WhatsApp) en tiempo real. Esto sirve para hacerle llegar cualquier información que conviene tener por escrito mientras se habla: un link de pago, una confirmación, una dirección o cualquier mensaje informativo.

<figure><img src="../.gitbook/assets/nd-llamada-chat.webp" alt="Mensaje de WhatsApp enviado por la IA durante una llamada y nota que avisa que el contacto respondió por chat"><figcaption></figcaption></figure>

Tú decides cuándo se dispara ese envío: se indica directamente en los **escenarios o bloques** del asistente, especificando en qué caso de la llamada quieres que se mande el mensaje.

La comunicación funciona en ambos sentidos. Si el contacto responde por ese mismo canal mientras la llamada sigue activa, ese mensaje se incorpora a la conversación en curso y la IA puede tomarlo en cuenta para seguir la llamada. Esto abre la puerta a pedirle al contacto que envíe una imagen, un correo u otro dato que se maneja mejor por escrito —como una foto de un documento— sin necesidad de que la IA lo transcriba en voz.

<figure><img src="../.gitbook/assets/nd-llamada-transcripcion.webp" alt="Transcripción de una llamada donde el contacto envía una imagen por chat y la IA envía un mensaje por WhatsApp"><figcaption></figcaption></figure>

{% hint style="warning" %}
⚠️ **Requiere una conversación abierta en el canal.** El envío de mensajes durante la llamada funciona sobre una conversación ya abierta con el contacto en ese canal. Si la conversación está cerrada, usa la función de enviar plantilla para poder reabrirla.
{% endhint %}

***

### Preguntas frecuentes

**¿La IA puede recibir llamadas entrantes?** Sí. Activa **Llamadas entrantes** en el teléfono y el paso **Contesta la IA** en las [reglas del embudo](configura-tus-llamadas-decide-quien-contesta-y-en-que-orden.md). La IA contesta los tickets que están en etapas con asistente de IA; en las etapas humanas, la llamada le suena a un ejecutivo.

**¿Qué pasa si el contacto no existe en Vambe al recibir una llamada entrante?** Se crea automáticamente en el canal que definiste en **Canal para contacto nuevo**, dentro de la configuración del teléfono.

**¿Puedo usar variables personalizadas en el primer mensaje?** Sí, en el perfil de llamada puedes agregar variables dinámicas desde el botón **Agregar variable**.

**¿Las llamadas desde workflows tienen las mismas métricas que las campañas?** Las transcripciones, resúmenes y grabaciones están disponibles a nivel de ticket. Los resultados frente a un objetivo se miden en las campañas, y los de todas tus llamadas, en **Llamadas → Métricas**.

**¿Qué pasa si edito un perfil de llamada que ya está en uso?** El cambio se aplica de inmediato en todas las campañas, workflows y embudos que lo usan; no es necesario volver a configurarlos uno por uno.

**¿El envío de mensajes durante la llamada funciona para cualquier conversación?** Funciona para conversaciones que ya están abiertas en el canal. Para conversaciones cerradas, la función fallaría; en esos casos usa el envío de plantilla, que sí puede reabrir la conversación.
