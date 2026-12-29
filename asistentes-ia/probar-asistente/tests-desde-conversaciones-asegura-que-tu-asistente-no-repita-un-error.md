---
description: >-
  Convierte cualquier mensaje de una conversación en un test y comprueba que tu
  asistente siga respondiendo bien cada vez que lo modificas.
---

# Tests desde conversaciones: asegura que tu asistente no repita un error

Cuando corriges a tu asistente, quieres tener la certeza de que el problema no volverá a aparecer con el próximo ajuste. Un **test** guarda un momento exacto de una conversación (el mensaje del cliente y todo su historial) y vuelve a ponerlo frente al asistente para revisar que responda como corresponde.

Puedes crear tests a partir de conversaciones reales o de tus propias pruebas, y Vambe también crea algunos por ti cuando detecta un error grave.

{% hint style="info" %}
**Para entrar:** los tests se crean desde el **Chat** o desde **Probar**. Para verlos, ve a **Construir → Evaluaciones** y abre a la pestaña **Categorías**, donde están agrupados por asistente.
{% endhint %}

***

## Crea un test desde un mensaje

1. Abre una conversación en **Atender → Chat** o una prueba en **Construir → Probar**.
2. Junto al mensaje del asistente que quieres evaluar, haz clic en el ícono de la huella de **PandAI** para abrir **Soporte con IA**.
3. Elige **Evitar que vuelva a cometer este error**.
4. Si quieres, escribe qué debió responder o hacer, y haz clic en **Pedir a PandAI**.

<figure><img src="../.gitbook/assets/nd-soporte-test.webp" alt="Ventana Soporte con IA con la opción Evitar que vuelva a cometer este error" width="340"><figcaption></figcaption></figure>

PandAI arma el test con ese momento exacto y se abre junto a un panel con tu asistente. Ahí puedes revisar sus escenarios, bloques y funciones, y encontrar el test recién creado en la pestaña **Tests**, sin salir de la vista donde estabas.

<figure><img src="../.gitbook/assets/ev-04-panel.webp" alt="Panel del asistente junto a PandAI, con las pestañas Bloques, Funciones y Tests"><figcaption></figcaption></figure>

{% hint style="info" %}
No esperes a que algo falle. Una respuesta especialmente buena también merece un test: así te aseguras de que se mantenga cuando hagas cambios.
{% endhint %}

***

## Tests creados desde una alucinación

Una alucinación ocurre cuando el asistente afirma algo que no corresponde a su configuración. Si Vambe detecta una grave sobre un dato que sí estaba configurado, crea automáticamente un test con ese momento.

Lo reconocerás por la etiqueta naranja **Alucinación** en la pestaña **Categorías**, dentro de la categoría de tu asistente.

<figure><img src="../.gitbook/assets/ev-01-alucinacion.webp" alt="Lista de tests de un asistente con uno marcado con la etiqueta Alucinación"><figcaption></figcaption></figure>

Al abrirlo verás qué dijo el asistente, qué dice su configuración y un botón para ir a la conversación original. Por ejemplo: si el asistente informó un valor distinto del que tiene configurado para una consulta, el test le repite la misma pregunta y falla si vuelve a entregar el valor equivocado.

***

## Cómo se evalúa un test

Cada test tiene un **Juez IA**, que lee la respuesta y decide si pasa o falla según una **rúbrica**: una descripción de lo que debe ocurrir para considerarla correcta. Puedes editarla y agregar más criterios con **Agregar criterio**.

<figure><img src="../.gitbook/assets/ev-02-rubrica.webp" alt="Juez IA con la rúbrica que define cuándo el test pasa o falla"><figcaption></figcaption></figure>

Una buena rúbrica describe ambos casos: qué debe hacer el asistente para pasar y qué lo haría fallar. Mientras más concreta sea, más confiable será el resultado.

***

## Cuándo ejecutarlos

Ejecuta tus tests cada vez que cambies algo importante: un bloque, una ruta, una lista de productos o una función. Si alguno falla, sabrás qué se afectó antes de que lo note un cliente.

***

## En resumen

Los tests convierten cada error corregido en una garantía. Crea uno cada vez que ajustes una respuesta importante y ejecútalos antes de dar por cerrado un cambio: con el tiempo tendrás un conjunto de casos reales que cuida la calidad de tu asistente.
