---
description: >-
  Identifica qué workflows están fallando, por qué y cómo corregirlos, y decide
  qué hacer con las ejecuciones en espera al desactivar uno.
---

# Salud de tus workflows: detecta fallas y controla las ejecuciones en espera

Un workflow puede trabajar sobre cientos de contactos sin que nadie lo mire, por lo que una mala configuración puede pasar inadvertida. Los **estados de salud** te muestran de un vistazo cuáles funcionan bien, cuáles tienen problemas y qué hacer para corregirlos.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, ve a **Construir → Workflows** y luego a **Flows**. El estado de salud aparece en la tarjeta de cada workflow.
{% endhint %}

<figure><img src=".gitbook/assets/nv-wf-salud.webp" alt="Tarjeta de un workflow con su estado de salud y sus ejecuciones" width="460"><figcaption></figcaption></figure>

***

## Qué significa cada estado

El estado se calcula con las ejecuciones de los últimos 7 días:

| Estado                 | Qué significa                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------- |
| **Sano**               | Menos del 5% de las ejecuciones terminó con error.                                 |
| **Con problemas**      | Entre un 5% y un 20% de errores, o errores repetidos cuando hay pocas ejecuciones. |
| **Roto**               | Más del 20% de errores, o se detectó un ciclo de ejecuciones que se repite.        |
| **Dejó de ejecutarse** | No tuvo ejecuciones en los últimos 7 días, pero sí en los 7 anteriores.            |
| **Bajo volumen**       | Menos de 20 ejecuciones.                                                           |
| **Sin actividad**      | Ninguna ejecución.                                                                 |

Haz clic en **Filtrar** y usa la opción **Salud** para encontrar rápido los que necesitas revisar.

<figure><img src=".gitbook/assets/nv-wf-filtro.webp" alt="Filtro Salud con los estados Roto, Con problemas, Dejó de ejecutarse, Bajo volumen, Sin actividad y Sano" width="360"><figcaption></figcaption></figure>

***

## Flujos que requieren atención

Esta sección reúne los workflows rotos, con problemas o que dejaron de ejecutarse. Para cada uno muestra los errores principales, cuántas ejecuciones afectó cada uno y una acción recomendada, como vincular el contacto al CRM antes de un paso o revisar la configuración de una función.

Haz clic en **Revisar** para ir directo al workflow. Prioriza los que están rotos y, dentro de ellos, los que acumulan más ejecuciones con error.

{% hint style="info" %}
«Dejó de ejecutarse» no siempre es una falla. Puede deberse a que terminó una campaña o a que cambió la etapa que lo activaba. Revísalo y desactívalo si ya no lo necesitas.
{% endhint %}

***

## Desactivar un workflow con ejecuciones en espera

Cuando un workflow tiene un nodo de **Espera**, puede haber contactos a mitad de camino. Al desactivarlo no entran ejecuciones nuevas, pero las que están esperando pueden continuar. Por eso Vambe te pregunta qué hacer con ellas:

* **Dejar que terminen:** siguen con sus próximos pasos hasta el final, incluidos los mensajes o cambios que queden por hacer.
* **Cancelarlas:** se detienen de inmediato y no ejecutan más pasos.

<figure><img src=".gitbook/assets/wf-03-desactivar.webp" alt="Ventana para desactivar un workflow y decidir qué hacer con las ejecuciones en espera"><figcaption></figcaption></figure>

Si el workflow ya está inactivo, puedes cancelar las ejecuciones pendientes desde su vista general.

{% hint style="warning" %}
Cancelar no se puede deshacer, y solo aplica a workflows inactivos con ejecuciones detenidas en un nodo de espera. Si hay un proceso importante en curso, como la confirmación de una compra, suele ser mejor dejar que terminen.
{% endhint %}

***

## En resumen

Dale una mirada a la salud de tus workflows una vez por semana. Corrige primero los que están rotos, revisa los que dejaron de ejecutarse y, cuando desactives uno, decide de forma consciente qué pasa con los contactos que quedaron en espera.
