---
description: >-
  Arma un asistente que ofrece horarios, crea la reunión en tu calendario y
  mueve al cliente a la etapa Agendados.
---

# Cómo crear un asistente agendador usando Google Calendar y Outlook calendar

En este artículo aprenderás a configurar un **asistente agendador con tu propio calendario**, ideal cuando quieres que las reuniones queden directamente en Google Calendar u Outlook, sin depender de un software de agendamiento.

La configuración se reparte en dos bloques: el [bloque de Calendario](bloque-de-calendario-agenda-reuniones-con-google-calendar-y-outlook.md) define quién atiende, cuánto dura la reunión y en qué horario; y el bloque **Pasos a seguir** le dice al asistente en qué momento de la conversación usar esa información.

{% hint style="info" %}
Los pasos son los mismos para **Google Calendar** y **Outlook**: solo cambia el calendario que eliges dentro del bloque.
{% endhint %}

***

### Antes de comenzar

* **Tu calendario conectado en Vambe.** Si aún no lo haces, sigue la guía de [Google Calendar](como-iniciar-sesion-y-vincular-google-calendar-en-vambe.md) o la de [Outlook](conectar-tu-calendario-de-outlook-a-vambe.md).
* **La base de tu flujo de agendamiento:**
  * Las [etapas del embudo](../parte-3-crear-plataforma-agendamiento/paso-0-crear-las-etapas.md).
  * El [asistente inicial](../parte-3-crear-plataforma-agendamiento/paso-1-como-crear-tu-primer-asistente-de-agendamiento.md), que resuelve las dudas generales.
  * El [asistente agendador](../parte-3-crear-plataforma-agendamiento/paso-2-asistente-agendador.md), donde harás los cambios de esta guía.
  * El [asistente de Agendados](../parte-3-crear-plataforma-agendamiento/paso-3-crear-el-asistente-agendados.md).

{% hint style="info" %}
La diferencia con un agendador conectado a AgendaPro, Reservo o Dentalink es que aquí usas el bloque **Calendario** en lugar de **Aplicaciones de reserva**. El resto de la estructura se mantiene igual.
{% endhint %}

***

### Configura tu asistente

En el menú de la izquierda, ve a **Construir → Asistentes** y haz clic en **Editar** en tu asistente agendador.

{% stepper %}
{% step %}
#### Agrega el bloque Calendario

En la columna **Bloques de tu asistente**, haz clic en **+ Agregar otro bloque** y elige **Calendario**, dentro de los bloques de información.

<figure><img src="../.gitbook/assets/nd-gc-bloque-menu.webp" alt="Lista de bloques del asistente con la opción Calendario" width="300"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Crea tu tipo de reunión

Elige **Google Calendar** u **Outlook** y completa los datos de la reunión: el título, la duración, si es online o presencial y quién atiende. En **Cuándo** explicas en qué momento debe ofrecerla el asistente.

<figure><img src="../.gitbook/assets/nd-gc-bloque.webp" alt="Bloque Calendario con un tipo de reunión llamado Asesoría inicial, de 30 minutos y online"><figcaption></figcaption></figure>

Al guardar, Vambe crea las funciones que tu asistente necesita para ver la disponibilidad, agendar, reagendar y cancelar. Todas comparten los mismos calendarios y la misma duración, así que los horarios que ofrece el asistente coinciden con los que puede agendar.

Para conocer cada opción, como el reparto entre varias personas, el horario de atención o los recordatorios, revisa la guía del [bloque de Calendario](bloque-de-calendario-agenda-reuniones-con-google-calendar-y-outlook.md).
{% endstep %}

{% step %}
#### Escribe los pasos de la conversación

Abre el bloque **Pasos a seguir** y ordena la conversación en estos momentos:

1. **Preguntar la preferencia:** qué días y horarios le acomodan al cliente.
2. **Buscar disponibilidad:** ofrecerle algunas opciones, por ejemplo 5 horarios, para que elija.
3. **Pedir los datos y agendar:** solicitar el nombre y el correo, y crear la reunión. Puedes sumar otros datos, como el teléfono o la dirección.
4. **Mover al cliente de etapa:** pasarlo a **Agendados** cuando la reunión ya esté creada.

<figure><img src="../.gitbook/assets/nd-gc-pasos.webp" alt="Pasos a seguir de un asistente agendador con las funciones de disponibilidad, agendar y cambiar etapa"><figcaption></figcaption></figure>

{% hint style="warning" %}
El correo del cliente es indispensable: con él se envía la invitación de la reunión.
{% endhint %}
{% endstep %}

{% step %}
#### Asocia las funciones a cada paso

En el paso donde corresponda, haz clic en **+ Agregar función** y baja hasta **Google Calendar**, en la sección **Agendamiento**. Ahí encontrarás las funciones que creó tu bloque: llevan el nombre de la reunión, terminan en **Calendario** y muestran un ícono verde de calendario.

<figure><img src="../.gitbook/assets/nd-gc-funciones.webp" alt="Panel Funciones con las funciones Disponibilidad y Agendar creadas por el bloque Calendario" width="460"><figcaption></figcaption></figure>

* En el paso 2, agrega la función de **Disponibilidad**.
* En el paso 3, agrega la función **Agendar**.
* En el paso 4, agrega una función de **Cambio de Etapa** hacia **Agendados**.

El último paso es el que activa lo que ocurre después: en la etapa Agendados, el cliente puede consultar su cita, reagendarla o cancelarla con el asistente correspondiente.
{% endstep %}

{% step %}
#### Guarda y prueba

Haz clic en **Guardar** y conversa con tu asistente en **Construir → Probar** antes de usarlo con tus clientes. Confirma que los horarios que ofrece están realmente libres y que la reunión aparece en el calendario correcto.
{% endstep %}
{% endstepper %}

***

### Si tu asistente usa funciones sueltas

Algunos asistentes trabajan con funciones de Google Calendar que no pertenecen a un bloque. Puedes seguir usándolas y ajustarlas desde el ícono de configuración (⚙️) que aparece junto a cada una. La columna izquierda te muestra qué hace la función: **Obtener disponibilidad**, **Crear evento**, **Cancelar evento**, **Reagendar evento** o **Buscar reunión**.

**Calendarios.** En **Método de selección** defines cómo se elige a quién le toca: **Selección aleatoria de opciones disponibles**, **IA aplica criterio personalizado** o **Asignación según ejecutivo**. Más abajo agregas las cuentas y los calendarios que participan.

<figure><img src="../.gitbook/assets/nd-gc-disponibilidad.webp" alt="Función Obtener disponibilidad con el método de selección y los calendarios que participan"><figcaption></figcaption></figure>

**Duración y horario.** Define cuántos minutos dura la cita, el margen después de cada reunión y los días en que se puede agendar.

<figure><img src="../.gitbook/assets/nd-gc-duracion.webp" alt="Configuración de la duración del evento, el margen y el horario de atención"><figcaption></figcaption></figure>

**Datos del evento.** En **Crear evento** completas el nombre, la ubicación y la descripción, que la IA puede redactar por ti. También puedes sumar invitados fijos y el enlace de Google Meet.

<figure><img src="../.gitbook/assets/nd-gc-evento.webp" alt="Función Crear evento con el nombre, la ubicación, la descripción y los invitados fijos"><figcaption></figcaption></figure>

**Mensajes y momento de ejecución.** Elige el canal, activa los avisos y la confirmación, y explica cuándo debe ejecutarse la función, por ejemplo: «Cuando el cliente ya acordó un horario y entregó su correo».

<figure><img src="../.gitbook/assets/nd-gc-mensajes.webp" alt="Mensajes al cliente, condición para ejecutar la función y duración del evento"><figcaption></figcaption></figure>

{% hint style="warning" %}
Con funciones sueltas, la disponibilidad y la creación del evento deben tener **exactamente la misma configuración**: calendarios, método de selección y duración. Si no coinciden, el asistente podría ofrecer horarios que luego no puede agendar. Al usar el bloque Calendario, esto se mantiene igual por ti.
{% endhint %}

***

### En resumen

El bloque **Calendario** se encarga de los horarios y las reuniones, y **Pasos a seguir** guía la conversación: preguntar la preferencia, ofrecer opciones, pedir los datos, agendar y mover al cliente a Agendados. Cuando tu agendador funcione como esperas, continúa con el [asistente de Agendados](../parte-3-crear-plataforma-agendamiento/paso-3-crear-el-asistente-agendados.md).
