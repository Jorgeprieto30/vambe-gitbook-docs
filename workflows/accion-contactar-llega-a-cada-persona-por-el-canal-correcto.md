---
description: >-
  Usa la acción Contactar para enviar mensajes, correos o llamadas desde un
  workflow y elegir por qué canal llegan a cada persona.
---

# Acción Contactar: llega a cada persona por el canal correcto

Tus clientes no siempre hablan contigo por el mismo lugar: alguien puede escribir primero por Instagram, seguir por WhatsApp y pedir la cotización por correo. Con la acción **Contactar** defines en un solo paso de tu workflow qué enviar y por dónde, sin armar un camino distinto para cada canal.

En este artículo aprenderás a elegir el canal, configurar el contenido y decidir qué pasa si la persona responde, no responde o no se le puede enviar.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, ve a **Construir → Workflows**, abre un workflow en la vista **Manual**, agrega una acción y elige **Contactar**, en el grupo **Conversacional**.
{% endhint %}

<figure><img src=".gitbook/assets/ct-01-accion.webp" alt="Lista de acciones de un workflow con Contactar destacada en el grupo Conversacional" width="380"><figcaption></figcaption></figure>

{% hint style="info" %}
Si no ves **Contactar** en la lista, tu cuenta todavía no la tiene activa. En ese caso, usa las acciones de cada tipo de envío, como **Enviar mensaje**, **Enviar plantilla** o **Activar llamada IA**.
{% endhint %}

***

## Un ticket, varios canales

Cuando el workflow contacta a una persona por un canal distinto, ese canal se suma a su ticket abierto. Así, el equipo y la IA ven la conversación completa en un solo lugar, sin importar por dónde llegó cada mensaje.

***

## Elige por dónde sale

### Canal fijo

Tú decides el canal exacto. Úsalo cuando el mensaje debe salir siempre por el mismo lugar, como una confirmación por WhatsApp o un documento por correo.

En **¿Qué envías?** eliges el tipo de contacto:

* **Mensaje:** un texto escrito por ti, al que puedes sumar variables, un archivo o una nota de voz.
* **Mensaje con IA:** la IA lo redacta según tus instrucciones.
* **Plantilla:** una plantilla de WhatsApp aprobada, ideal si pasaron más de 24 horas desde el último mensaje del cliente.
* **SMS**, **Correo** o **Llamada:** para llegar por fuera del chat.

Luego, en **A qué canal**, selecciona la línea o cuenta desde la que se envía. En Instagram, Messenger y webchat solo puedes contactar a quien ya tiene una conversación contigo en esa cuenta.

<figure><img src=".gitbook/assets/ct-02-fijo.webp" alt="Configuración de Contactar con Canal fijo, los tipos de envío y el contenido" width="380"><figcaption></figcaption></figure>

### Automático

El mensaje sale por donde la persona ya habló contigo. En **¿Qué canal usa?** tienes dos opciones:

* **El más reciente del ticket:** el canal donde la persona escribió por última vez.
* **El que inició el workflow:** el mismo canal que activó el flujo.

En **Canales** configuras qué enviar por **Chat** y, con **Agregar correo**, qué enviar si la persona habla por email. Si no tiene ninguno de los canales que configuraste, el workflow sigue por **No se pudo enviar**.

<figure><img src=".gitbook/assets/ct-03-automatico.webp" alt="Configuración de Contactar en Automático, con el canal más reciente del ticket" width="380"><figcaption></figcaption></figure>

{% hint style="info" %}
Los SMS y las llamadas solo están disponibles con **Canal fijo**.
{% endhint %}

***

## Asegura que el mensaje llegue

* **Plantilla de respaldo:** WhatsApp solo permite mensajes libres dentro de las 24 horas siguientes al último mensaje del cliente. Si esa ventana está cerrada, Vambe envía la plantilla que elijas.
* **Pedir su teléfono:** agrega un botón para que la persona comparta su número. Funciona solo en WhatsApp.

***

## Decide qué pasa después

Sin configurar nada más, el paso tiene dos salidas: una cuando el mensaje se envió y otra cuando no se pudo enviar.

Si activas **Esperar respuesta**, el workflow se detiene hasta que la persona conteste o se cumpla el plazo que definas en **Esperar hasta**. Cuenta una respuesta por cualquier canal del ticket, no solo por el que usaste. Desde ahí, el flujo sigue por uno de estos caminos:

* **Respondió:** por ejemplo, asigna un ejecutivo.
* **No respondió:** por ejemplo, intenta con una llamada o un correo.
* **No se pudo enviar:** por ejemplo, crea una tarea para revisar los datos del contacto.

<figure><img src=".gitbook/assets/ct-04-esperar.webp" alt="Paso Contactar en el canvas con sus tres salidas" width="600"><figcaption></figcaption></figure>

***

## Un ejemplo: retomar una cotización

1. **Contactar**, en Automático con **El más reciente del ticket**, pregunta si la persona pudo revisar la cotización y espera 1 día.
2. Si **respondió**, el workflow asigna un ejecutivo de ventas.
3. Si **no respondió**, otro **Contactar** con **Canal fijo** le envía un correo con el resumen.

También puedes pedirle a PandAI que lo arme por ti. Revisa [Crea y edita tus workflows con PandAI](crea-y-edita-tus-workflows-con-pandai.md).

***

## En resumen

Contactar reúne en un solo paso todas las formas de llegar a una persona. Usa **Canal fijo** cuando el medio importa, **Automático** cuando lo importante es seguir la conversación donde la persona ya está, y **Esperar respuesta** para que el workflow actúe según lo que ocurra.
