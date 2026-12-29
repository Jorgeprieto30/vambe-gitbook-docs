---
cover: ../.gitbook/assets/Portada 13.png
coverY: 0
---

# Configuraciones Confirmación y Recordatorio

## Configuraciones Confirmación y Recordatorio

Desde la sección **Citas**, cuentas con un panel de administración donde configuras todo lo relacionado con tus sedes, tu equipo de profesionales, los tratamientos que ofreces y las comunicaciones automáticas hacia tus pacientes. Mantener esta información al día no solo mejora la experiencia del usuario, sino que reduce drásticamente el ausentismo a las citas.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, haz clic en **Citas**. Ahí encontrarás la [agenda completa](vista-de-citas-la-agenda-completa-de-tu-clinica-en-vambe.md), el [Resumen](resumen-de-citas-mide-el-resultado-de-tu-agenda.md) de métricas y dos grupos: **Administración** (Sucursales, Profesionales, Tratamientos) y **Ajustes** (Recordatorios, Config. bloques).
{% endhint %}

***

## Sucursales

Desde **Administración > Sucursales** ves, de un vistazo, una tarjeta por cada sede con el estado de sus recordatorios, confirmaciones y reactivaciones. Ahí mismo puedes activarlos o entrar a configurarlos, sin tener que buscar la sucursal en otra pantalla. La tarjeta también te muestra el asistente y los profesionales de esa sede, y puedes filtrar por tratamiento, profesional o sucursal.

<figure><img src="../.gitbook/assets/nd-citas-sucursales.webp" alt="Sección Sucursales con una tarjeta por sede"><figcaption></figcaption></figure>

***

## Profesionales

En **Administración > Profesionales** encuentras una grilla con todo tu equipo. La barra de búsqueda y los filtros por tratamiento y por sucursal te ayudan a ubicar rápidamente a un profesional específico, útil cuando manejas varias sedes o un equipo numeroso.

<figure><img src="../.gitbook/assets/nd-citas-profesionales.webp" alt="Sección Profesionales con las tarjetas del equipo y los filtros"><figcaption></figcaption></figure>

***

## Tratamientos

En **Administración > Tratamientos** revisas, en una sola tabla, todos los tratamientos que ofreces. El buscador te permite encontrar uno por nombre, y una pestaña por sucursal te muestra qué se ofrece en cada sede y a qué precio, para que puedas comparar tu oferta entre sucursales sin salir de la pantalla. También puedes filtrar entre los tratamientos **Ofrecidos** y los **Deshabilitados**.

<figure><img src="../.gitbook/assets/nd-citas-tratamientos.webp" alt="Tabla de tratamientos con una pestaña por sucursal"><figcaption></figcaption></figure>

***

## Recordatorios

En **Ajustes > Recordatorios** configuras el envío automático de mensajes a tus pacientes, ya sea que utilices **Medilink, Dentalink, Agenda Pro o Reservo**. Esta configuración se organiza en tres columnas: **Confirmaciones**, **Recordatorios** y **Reactivaciones**. Cada una muestra una tarjeta por sucursal, con su propio interruptor y las opciones **Editar** y **Replicar**, para copiar la configuración a otra sucursal.

<figure><img src="../.gitbook/assets/sq-01-lista.webp" alt="Confirmaciones, recordatorios y reactivaciones de una sucursal"><figcaption></figcaption></figure>

### Antes de comenzar: la importancia de las plantillas

Para que el sistema funcione, es fundamental que primero tengas creadas tus plantillas de confirmación y plantillas de recordatorio.

{% hint style="warning" %}
**¿Aún no tienes tus plantillas?** [\[Haz clic aquí para ir a crear la plantilla\]](https://academy.vambe.ai/canal/plantillas/como-crear-plantillas) y vuelve a este artículo cuando estés listo.
{% endhint %}

Al diseñar tus mensajes, asegúrate de incluir variables que Vambe pueda completar automáticamente. Esto permitirá que cada mensaje sea único y contenga la información precisa de la cita.

Variables recomendadas:

* **Nombre del paciente**: Para un trato cercano.
* **Nombre del profesional / doctor**: Para que el paciente sepa quién lo atenderá.
* **Fecha de la cita:** Día exacto del compromiso.
* **Hora de la cita**: El bloque horario agendado.
* **Sede o sucursal:** Fundamental si manejas más de un punto de atención.

<figure><img src="../.gitbook/assets/nd-plantilla.webp" alt="Formulario Crear plantilla con un recordatorio de cita y sus variables"><figcaption></figcaption></figure>

👉 _Puedes revisar el artículo específico de_ [_\[cómo crear plantillas\]_](https://academy.vambe.ai/canal/plantillas/como-crear-plantillas) _para más detalle sobre variables y buenas prácticas._

***

### Cómo se edita una secuencia

Al hacer clic en **Editar** se abre la **secuencia**: el recorrido completo de esa comunicación, de arriba hacia abajo. Ves cuándo empieza, cada mensaje que se envía y el tiempo de espera entre uno y otro. Haz clic en cualquier paso para editarlo en el panel de la derecha.

En la parte superior eliges la **sucursal**, el **canal** por el que se envían los mensajes y los **días de envío**; por ejemplo, para no enviar los domingos.

### Confirmaciones

<figure><img src="../.gitbook/assets/sq-03-confirmacion.webp" alt="Secuencia de confirmación con el momento de inicio, tres mensajes y sus esperas"><figcaption></figcaption></figure>

* **Cuándo empieza:** elige una opción frecuente, como «1 día antes · 09:00», o personaliza el horario. Con **Horario fijo** defines día y hora; con **Horario relativo**, cuántas horas antes de la cita.
* **Enviar plantilla:** la plantilla que creaste para confirmar citas y la etapa del embudo a la que pasa el contacto cuando se envía.
* **Si no confirma en…:** el tiempo de espera antes del siguiente mensaje. Agrega tantos mensajes de seguimiento como necesites.
* **Pedir confirmación solo a citas hechas por Vambe:** si lo activas, se envía únicamente a las citas creadas por la IA; si no, a todos los pacientes, incluidos los agendados directo en tu software.

### Recordatorios

{% hint style="warning" %}
**Nota importante:** el recordatorio solo se envía si el cliente ya está marcado como Confirmado en el sistema.
{% endhint %}

* **Enviar plantilla:** usualmente una más breve, recordándole que falta poco para su cita.
* **Cuándo se envía:** puedes combinar varios horarios, fijos (por ejemplo, el día anterior a las 20:00) o relativos (por ejemplo, 1 hora antes de la cita).

### Reactivaciones

Recupera a los pacientes que perdieron su cita. La reactivación se divide en dos caminos, cada uno con su plantilla, su espera y su propio interruptor:

* **Si canceló:** se activa después de que el paciente cancela.
* **Si no asistió:** se activa cuando el paciente no llega a su cita.

Así puedes, por ejemplo, reactivar solo a quienes no asistieron. El mensaje no se envía si el paciente ya volvió a agendar.

<figure><img src="../.gitbook/assets/sq-02-reactivacion.webp" alt="Secuencia de reactivación con los caminos Si canceló y Si no asistió"><figcaption></figcaption></figure>

{% hint style="info" %}
Con **Variante por tratamiento** puedes enviar mensajes distintos según el tratamiento de la cita.
{% endhint %}

### Ajustes finales

En la configuración de recordatorio encontrarás dos opciones adicionales:

* **Enviar recordatorio solo a citas realizadas en Vambe**
* **Eliminar contacto del pipeline cuando la cita es cancelada**: > ⚠️ Recomendación: sugerimos mantener esta opción apagada para no perder el historial del contacto en tu CRM.

Una vez configurado todo, haz clic en Guardar y ¡listo! Tu sistema de seguimiento ya está trabajando por ti.

***

## En resumen

El panel de **Citas** reúne en un mismo lugar la administración de tus sedes, tu equipo de profesionales, tu oferta de tratamientos y las comunicaciones automáticas hacia tus pacientes. Cada vista está pensada para que resuelvas rápido: una tarjeta por sucursal en Sucursales, una grilla filtrable en Profesionales, una tabla comparable en Tratamientos, y secuencias que muestran de principio a fin qué recibe cada paciente en Recordatorios.
