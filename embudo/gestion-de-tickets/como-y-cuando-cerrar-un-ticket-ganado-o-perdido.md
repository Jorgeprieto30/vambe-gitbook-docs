---
cover: ../.gitbook/assets/Portada 21.png
coverY: 0
---

# Cómo y cuándo cerrar un ticket (ganado o perdido)

Cuando un cliente nos habla y ese contacto entra a nuestro embudo, automáticamente se forma un ticket. Si yo le escribo a un cliente, el ticket se crea en el embudo y etapa que yo escoja.

Una vez entendido qué es un ticket y cómo funciona dentro del embudo, el siguiente paso es comprender **cuándo** y **cómo** se cierran y se marcan como ganados o perdidos. Esta decisión es clave para mantener el embudo ordenado y para definir la lógica de cada proceso.

***

<details>

<summary>¿Cuándo un ticket se marca como ganado o perdido?</summary>

Antes de configurar cualquier cierre automático, es fundamental definir **qué evento determina el éxito o fracaso del ticket**, es decir, cuándo lo marcamos como **ganado** y cuándo como **perdido**.

Ejemplos:

* **Embudo de ventas:**
  * Ganado: cuando el cliente compra.
  * Perdido: cuando finalmente no realiza la compra.
* **Embudo de agendamiento:**
  * Ganado: cuando el cliente agenda.
  * Perdido: cuando no agenda dentro del plazo definido.

Estos hitos pueden activarse:

* Cuando el ticket entra a una etapa.
* Cuando el ticket sale de una etapa.
* Después de un periodo de tiempo sin actividad.

</details>

***

## Ganado / Perdido o Resuelto / No resuelto

«Ganado» y «Perdido» funcionan bien en ventas, pero no siempre describen una atención de soporte o postventa. Puedes elegir con qué nombres se cierran los tickets en tu cuenta: **Ganado / Perdido** o **Resuelto / No resuelto**.

Para cambiarlo, abre tu embudo en **Atender → Embudo**, haz clic en **⋯**, elige **Editar embudo**, entra a **Ticket** y abre la pestaña **Cierre**. Solo pueden cambiarlo el dueño de la cuenta o un Super Administrador.

<figure><img src="../.gitbook/assets/ch-11-resuelto.webp" alt="Selector para cerrar los tickets como Ganado / Perdido o Resuelto / No resuelto"><figcaption></figcaption></figure>

{% hint style="info" %}
Cambia el nombre del resultado en toda la cuenta, no la forma de cerrar. En esta guía usamos Ganado y Perdido; si eliges la otra opción, equivalen a Resuelto y No resuelto.
{% endhint %}

***

## Cómo cerrar un ticket

Existen cinco formas principales de cerrar un ticket en Vambe. Las automáticas se arman con **Workflows**: eliges qué las activa y agregas la acción **Cerrar ticket**.

{% stepper %}
{% step %}
#### Cierre al entrar a una etapa (ejemplo: Finalizado)

Este método se usa cuando el simple hecho de ingresar a una etapa específica **confirma que el ticket fue exitoso**, como la etapa «Finalizado» en un embudo de agendamiento.

Pasos:

1. Ve a **Construir → Workflows** y haz clic en **Crear Flow**.
2. Como disparador, elige **Ingreso a etapa** y selecciona la etapa.
3. Agrega la acción **Cerrar ticket**.
4. En **Nuevo estado del ticket**, elige **Ganado**, **Perdido** o **Decidir con IA**.
5. En **Seleccionar etapa de retorno**, define dónde queda el contacto para su próxima interacción: la primera etapa del embudo, la misma etapa u otra que elijas.
6. Guarda y activa el workflow.

<figure><img src="../.gitbook/assets/nd-workflow-cerrar-ticket.webp" alt="Acción Cerrar ticket con el nuevo estado y la etapa de retorno"><figcaption></figcaption></figure>

Un mismo workflow puede resolver ambos resultados. En este ejemplo, los tickets que entran a la etapa Ganado se cierran como ganados y los demás, como perdidos:

<figure><img src="../.gitbook/assets/nd-workflow-cierre.webp" alt="Workflow que cierra el ticket como ganado o perdido según la etapa"><figcaption></figcaption></figure>

{% hint style="info" %}
Para ver qué workflows actúan sobre una etapa, haz clic en su ícono de configuración en el embudo y elige **Workflows**. Ahí mismo puedes activarlos o desactivarlos.
{% endhint %}

<figure><img src="../.gitbook/assets/nd-etapa-menu.webp" alt="Menú de configuración de una etapa con la opción Workflows"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Cierre por tiempo de inactividad (sin respuesta)

Se usa cuando un ticket debe considerarse perdido si el cliente no avanza después de cierto plazo. Por ejemplo, en la etapa inicial «Información de agendamiento», un cliente que no responde en dos días se considera no interesado.

Pasos:

1. Crea un workflow con el disparador **Inactividad del contacto**.
2. Define el tiempo de espera (ejemplo: 2 días) y las etapas que quieres monitorear.
3. Agrega la acción **Cerrar ticket**, elige **Perdido** y la etapa de retorno.
4. Guarda y activa el workflow.
{% endstep %}

{% step %}
#### Cierre periódico (por horario o día específico)

Permite cerrar tickets cada cierto día y hora, sin depender de un evento puntual del cliente. Por ejemplo, todos los lunes a las 09:00.

Pasos:

1. Crea un workflow con el disparador **Trigger Recurrente** y define el día y la hora.
2. Agrega la acción **Cerrar ticket**, elige el estado y la etapa de retorno.
3. Guarda y activa el workflow.
{% endstep %}

{% step %}
#### Cierre manual (desde el ticket)

Es la forma más directa y permite decidir caso por caso.

Pasos:

1. Haz clic sobre el ticket para abrirlo.
2. En el panel derecho, abre **Información del Ticket**.
3. Haz clic en **Marcar Ganado** o **Marcar Perdido**.

<figure><img src="../.gitbook/assets/nd-ticket-marcar.webp" alt="Información del Ticket con los botones Marcar Ganado y Marcar Perdido"><figcaption></figcaption></figure>

También puedes hacerlo sin abrirlo, con los íconos ✓ y ✗ de su tarjeta en el embudo.
{% endstep %}

{% step %}
#### Etapas ganadoras o perdidas

Este método se utiliza cuando quieres que una etapa del embudo determine por sí sola si un ticket se considera **ganado** o **perdido**, sin armar un workflow.

Pasos:

1. En el embudo, haz clic en el **ícono de configuración** de la etapa.
2. Elige **Cambiar tipo de etapa**.

<figure><img src="../.gitbook/assets/nd-etapa-menu-tipo.webp" alt="Menú de configuración de una etapa con la opción Cambiar tipo de etapa"><figcaption></figcaption></figure>

3. Selecciona **Etapa ganadora** o **Etapa perdida** y haz clic en **Guardar**.

<figure><img src="../.gitbook/assets/nd-etapa-tipo.webp" alt="Ventana Tipo de etapa con las opciones Etapa ganadora, Etapa perdida y Etapa normal"><figcaption></figcaption></figure>

La etapa cambia de color para indicar su tipo. Desde ese momento, cada ticket que entre en ella se considera **ganado** o **perdido**.
{% endstep %}
{% endstepper %}

***

<details>

<summary>¿Qué significa cerrar un ticket?</summary>

Cerrar un ticket es archivarlo para que el cliente pueda generar un nuevo ticket en su próxima interacción.

El cierre:

* Mantiene el embudo limpio.
* Permite medir correctamente la cantidad de interacciones por cliente.
* No elimina información; solo archiva ese ciclo.

</details>

***

## Resumen general

* Primero define **qué significa ganar o perder** un ticket en tu proceso.
* Puedes cerrar tickets automáticamente por:
  * entrada a una etapa,
  * tiempo de inactividad,
  * periodicidad programada,
  * o de manera manual.
* En cada cierre decides el estado del ticket y a qué etapa vuelve el contacto.
* Los cierres automáticos se configuran en **Construir → Workflows**, con la acción **Cerrar ticket**.
* El cierre archiva el ticket y deja al contacto listo para generar uno nuevo en el futuro.
