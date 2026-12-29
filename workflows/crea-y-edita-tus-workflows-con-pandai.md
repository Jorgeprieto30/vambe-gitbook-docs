---
description: >-
  Pide en tus palabras el workflow que necesitas, revisa cada cambio antes de
  guardarlo y deja que PandAI encuentre por qué falla uno.
---

# Crea y edita tus workflows con PandAI: cuéntale qué quieres automatizar

Armar un workflow a mano exige conocer cada disparador, condición y acción, y conectarlos en el orden correcto. Con PandAI partes por lo que quieres lograr: lo describes en tus palabras y él construye el flujo completo, listo para que lo revises.

En este artículo aprenderás a crear y editar workflows conversando, a revisar los cambios antes de guardarlos y a pedirle a PandAI que te explique qué pasó cuando uno falla.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, ve a **Construir → Workflows** y haz clic en **Crear Flow**, o abre uno que ya tengas.
{% endhint %}

<figure><img src=".gitbook/assets/wp-01-pedido.webp" alt="Editor de workflows en modo PandAI, con un pedido escrito en el chat y el canvas vacío a la derecha"><figcaption></figcaption></figure>

***

## Un editor, dos formas de trabajar

Arriba a la derecha eliges cómo editar:

* **PandAI:** a la izquierda está el chat y a la derecha, el **Estado actual** del workflow. Es la forma más rápida de crear un flujo o hacer varios cambios a la vez.
* **Manual:** ves el canvas completo y editas cada paso tú mismo. Sirve para ajustes finos, como corregir un texto o mover una conexión.

Puedes cambiar de una a otra cuando quieras. PandAI siempre trabaja sobre el workflow completo, incluidos los ajustes que hiciste a mano.

{% hint style="info" %}
Si al abrir un workflow no ves el selector **PandAI / Manual**, tu cuenta todavía no tiene activo este editor.
{% endhint %}

***

## Pide el workflow que necesitas

Escribe qué debe pasar y cuándo. Mientras más concreto seas con los tiempos y las condiciones, menos tendrás que ajustar después. Por ejemplo:

> Cuando termine una llamada con un contacto, espera 1 hora y envíale un mensaje con IA para agradecerle y resumir lo conversado. Deja también una nota en su ticket.

Si falta algún dato para configurarlo bien, PandAI te lo pregunta con opciones para elegir. Si ninguna te sirve, escribe tu respuesta en **Otro**.

<figure><img src=".gitbook/assets/wp-02-preguntas.webp" alt="PandAI pregunta en qué líneas debe activarse el workflow, con opciones para elegir" width="400"><figcaption></figcaption></figure>

***

## Revisa la propuesta antes de guardar

PandAI reúne todos los cambios en una sola propuesta y te explica qué hace cada paso. En el canvas, los colores indican qué es **Nuevo**, **Modificado** o **Eliminado**, y el ícono de PandAI marca lo que hizo él.

<figure><img src=".gitbook/assets/wp-03-propuesta.webp" alt="Propuesta de PandAI con la explicación en el chat y los cinco pasos nuevos en el canvas"><figcaption></figcaption></figure>

En la pestaña **Cambios** ves lo mismo como lista. Despliega un paso para revisar su detalle.

<figure><img src=".gitbook/assets/wp-04-cambios.webp" alt="Pestaña Cambios con la lista de pasos marcados como nuevos"><figcaption></figcaption></figure>

Si algo no te convence, pídele el ajuste en el mismo chat, por ejemplo "espera 3 horas en vez de 1". Nada se aplica hasta que tú lo confirmas: con **Guardar** si el workflow es nuevo, o con **Actualizar** si ya existía.

***

## Ajusta los detalles a mano

Cambia a **Manual** y haz clic en un paso para abrir su configuración. Ahí puedes editar el texto, agregar variables o usar **Cambiar acción** para reemplazarlo. Con el botón **+** al costado de un paso agregas una acción, una condición o una secuencia.

<figure><img src=".gitbook/assets/wp-05-manual.webp" alt="Vista Manual con la configuración del paso Crear nota abierta"><figcaption></figcaption></figure>

***

## Entiende por qué falló un workflow

Cuando un workflow no hace lo que esperabas, ábrelo y pregúntale a PandAI. Él revisa las ejecuciones paso por paso, te dice dónde estuvo el problema y qué corregir. Algunos ejemplos:

* "¿Por qué falló ayer con algunos contactos?"
* "¿Qué pasó en la última ejecución?"
* "Corrige el error que encontraste."

Para saber cuáles de tus workflows necesitan atención, revisa [Salud de tus workflows](salud-de-tus-workflows-detecta-fallas-y-controla-las-ejecuciones-en-espera.md).

***

## Vuelve a una versión anterior

Cada vez que guardas un workflow queda registrada una versión. PandAI conoce ese historial, así que puedes preguntarle qué cambió y quién hizo el cambio, o pedirle que restaure una versión, por ejemplo "vuelve a la versión 7".

{% hint style="warning" %}
Al restaurar una versión, el workflow queda guardado de inmediato con ese contenido, como una versión nueva. Las demás siguen en el historial, por lo que siempre puedes volver atrás.
{% endhint %}

***

## En resumen

Con PandAI describes lo que quieres automatizar y recibes un workflow armado, con cada cambio a la vista antes de guardarlo. Usa el chat para construir y diagnosticar, y la vista Manual para los detalles: en ambos casos, la última palabra la tienes tú.
