---
description: >-
  Agenda, mueve y cancela reuniones en Google Calendar u Outlook desde un solo
  bloque de tu asistente, con confirmaciones y recordatorios incluidos.
---

# Bloque de Calendario: agenda reuniones con Google Calendar y Outlook

El bloque **Calendario** reúne en un solo lugar todo lo que tu asistente necesita para agendar reuniones: quién atiende, qué tipos de reunión ofreces, en qué horario y qué mensajes recibe el cliente. A partir de esa configuración, Vambe crea y mantiene las funciones por ti, de modo que la disponibilidad, la creación y la cancelación siempre usan los mismos calendarios y la misma duración.

{% hint style="info" %}
**Para entrar:** en **Construir → Asistentes**, abre tu asistente, ve a **Bloques**, haz clic en **+ Agregar Bloque** y elige **Calendario**.
{% endhint %}

<figure><img src="../.gitbook/assets/nd-gc-bloque-menu.webp" alt="Menú Agregar Bloque con la opción Calendario" width="300"><figcaption></figcaption></figure>

{% hint style="warning" %}
Si en tu asistente no aparecen las funciones de Google Calendar u Outlook, es porque se editan desde este bloque. Al cambiar una reunión en el bloque, sus funciones se ajustan solas.
{% endhint %}

***

## Paso 1: conecta los calendarios

El bloque trabaja con las cuentas que tengas vinculadas en Vambe. Si aún no conectas ninguna, sigue la guía de [Google Calendar](como-iniciar-sesion-y-vincular-google-calendar-en-vambe.md) o la de [Outlook](conectar-tu-calendario-de-outlook-a-vambe.md). Las cuentas se agrupan por el correo de cada ejecutivo, para que elijas personas y no direcciones sueltas.

***

## Paso 2: crea tus tipos de reunión

Una asesoría inicial y una visita presencial no duran lo mismo ni las atiende la misma persona. Por eso cada tipo de reunión tiene su propia configuración. Para cada uno defines:

* **Título de la reunión:** el nombre del evento en tu calendario y en el del cliente.
* **Duración:** un tiempo fijo, o **Decide la IA** según la conversación.
* **Dónde:** online (Google Meet o Teams) o presencial.
* **Quién atiende:** personas o un grupo de calendarios.
* **Cuándo ofrecerla:** en qué momento de la conversación el asistente debe proponerla.

<figure><img src="../.gitbook/assets/nv-cal-tipo.webp" alt="Configuración de un tipo de reunión con título, duración, lugar y quién atiende"><figcaption></figcaption></figure>

En **Para todas las reuniones** eliges si trabajas con **Google Calendar** u **Outlook**, y si el asistente puede **cancelar** y **reagendar**. Al reagendar mueve la misma reunión, con su enlace y sus invitados, en lugar de cancelarla y crear otra.

***

## Paso 3: elige quién atiende y cómo se reparten

Selecciona a las personas que atienden ese tipo de reunión.

<figure><img src="../.gitbook/assets/cal-02-personas.webp" alt="Selección de las personas que atienden la reunión"><figcaption></figcaption></figure>

Si eliges a más de una, define la **asignación de reuniones**:

* **Cualquiera que esté libre:** se reparte entre quienes tengan el horario disponible.
* **Depende del tema:** describes qué atiende cada persona y la IA elige según la conversación.
* **El ejecutivo del contacto:** se agenda en el calendario del ejecutivo responsable del contacto en Vambe.

<figure><img src="../.gitbook/assets/nv-cal-reparto.webp" alt="Opciones de asignación de reuniones"><figcaption></figcaption></figure>

Con **Depende del tema**, escribe una descripción breve por persona, como «Clientes nuevos» o «Clientes de regiones».

<figure><img src="../.gitbook/assets/nv-cal-temas.webp" alt="Asignación por tema con la descripción de lo que atiende cada persona"><figcaption></figcaption></figure>

{% hint style="info" %}
Si repartes por ejecutivo del contacto y ese ejecutivo no tiene calendario en el bloque, el asistente agenda con alguien que esté libre y le asigna el contacto a esa persona.
{% endhint %}

***

## Paso 4: define el horario

Marca los días y el rango de horas en que se puede agendar. El asistente solo ofrece horarios donde cabe la reunión completa: si atiendes hasta las 18:00, una reunión de una hora se ofrece hasta las 17:00.

<figure><img src="../.gitbook/assets/nv-cal-horario.webp" alt="Horario de atención para agendar, por día y rango de horas"><figcaption></figcaption></figure>

Si tus clientes están en otro país, elige la **Zona horaria de tus clientes**. El asistente les ofrece las horas en su zona, entiende la hora que piden y los mensajes salen con esa misma hora.

<figure><img src="../.gitbook/assets/nv-cal-zona.webp" alt="Selector de la zona horaria de los clientes"><figcaption></figcaption></figure>

***

## Paso 5: configura los mensajes

En **Mensajes** activas la confirmación y los recordatorios. Para cada uno eliges cuándo se envía y por qué canal: **WhatsApp**, **Correo** o **Ambos**. Si no tienes plantillas propias, Vambe crea las suyas al guardar el bloque.

<figure><img src="../.gitbook/assets/nv-cal-mensajes.webp" alt="Configuración del mensaje para pedir confirmación por WhatsApp, correo o ambos"><figcaption></figcaption></figure>

También puedes mover el contacto a una etapa del embudo cuando se envía el mensaje por WhatsApp, lo que ayuda a distinguir a quienes ya fueron contactados.

Los mensajes siguen a la reunión: si alguien la cambia de hora desde Google Calendar, la confirmación y los recordatorios se reprograman a la hora correcta.

***

## Más opciones

Cada tipo de reunión tiene ajustes finos en **Más opciones**:

* **Margen entre reuniones:** tiempo libre después de cada una.
* **Anticipación mínima:** en **Horas**, evita ofrecer horarios demasiado próximos (por ejemplo, dentro de las siguientes 4 horas); con **Día siguiente**, no se agenda el mismo día.
* **Invitados fijos:** correos que se suman siempre a la reunión.
* **Los invitados pueden mover o editar la reunión:** disponible en Google Calendar.
* **Avisar al ejecutivo por correo:** le llegan los datos de la reunión cuando agenda la IA o alguien del equipo desde el contacto. No se envía si la reunión se crea directo en Google Calendar u Outlook.

<figure><img src="../.gitbook/assets/nv-cal-opciones.webp" alt="Más opciones: margen, anticipación mínima, invitados y aviso al ejecutivo por correo"><figcaption></figcaption></figure>

{% hint style="info" %}
Si varios tipos de reunión comparten personas, horario o mensajes, configúralos una vez y cópialos a todas las reuniones con un clic.
{% endhint %}

***

## Automatiza lo que pasa después

En **Workflows** puedes reaccionar a lo que ocurre con tus reuniones. En el trigger **Evento capturado** encontrarás **Reunión agendada**, **Reunión reagendada**, **Reunión confirmada** y **Reunión cancelada**. Se considera confirmada cuando el contacto acepta la invitación en su calendario, y cancelada también cuando la rechaza.

<figure><img src="../.gitbook/assets/nv-cal-eventos.webp" alt="Eventos de reuniones disponibles en el trigger Evento capturado"><figcaption></figcaption></figure>

***

## Pídeselo a PandAI

PandAI puede crear, revisar o editar el bloque por ti. Por ejemplo: _«Agrega al bloque de Calendario una reunión "Visita presencial" de 45 minutos con recordatorio 1 día antes»_. Te pedirá aprobación antes de guardar cualquier cambio.

<figure><img src="../.gitbook/assets/cal-11-pandai.webp" alt="PandAI agrega un tipo de reunión al bloque de Calendario después de recibir aprobación"><figcaption></figcaption></figure>

***

## En resumen

Con el bloque Calendario configuras una vez y tu asistente agenda, mueve, cancela y recuerda reuniones de forma coherente. Parte con un solo tipo de reunión, pruébalo en una conversación y luego suma los demás.
