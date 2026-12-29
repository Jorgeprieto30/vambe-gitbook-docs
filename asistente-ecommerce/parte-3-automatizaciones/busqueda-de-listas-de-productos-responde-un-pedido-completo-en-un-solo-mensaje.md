---
description: >-
  Responde de una vez cuando un cliente manda su pedido completo: stock de cada
  producto, alternativas si algo falta y el total de lo disponible.
---

# Búsqueda de listas de productos: responde un pedido completo en un solo mensaje

Quien compra al por mayor no pregunta por un producto: manda la lista entera en un mensaje. Con **Buscar listas de productos**, tu asistente busca todos los productos a la vez y responde con el detalle completo, en lugar de ir uno por uno.

Es especialmente útil para ferreterías, distribuidoras, insumos y foodservice, donde un pedido suele traer varias líneas con cantidades.

{% hint style="info" %}
**Para entrar:** en **Construir → Asistentes**, abre tu asistente, ve a **Bloques** y entra al bloque de productos. Ahí encontrarás la opción **Buscar listas de productos**.
{% endhint %}

<figure><img src="../.gitbook/assets/li-02-toggle.webp" alt="Opción Buscar listas de productos en el bloque de productos"><figcaption></figcaption></figure>

***

## Cómo funciona

La búsqueda se activa cuando el cliente envía una lista de **3 o más productos**. Tu asistente reconoce cada línea con su cantidad, la busca en tu catálogo y responde con el estado de todas:

* **Disponible:** hay stock para la cantidad pedida, con su subtotal.
* **Sin stock suficiente:** el producto existe, pero no alcanza la cantidad.
* **Agotado:** no queda stock.
* **Alternativa:** un producto similar cuando el que pidió no está.

<figure><img src="../.gitbook/assets/li-01-tabla.webp" alt="Resultado de una lista de productos con el estado de cada línea y el total de lo disponible"><figcaption></figcaption></figure>

Al final, el cliente ve el **total de lo disponible** y puede avanzar con la compra. Si pide fotos, el asistente usa el mismo resultado para mostrarlas.

***

## Actívala y pruébala

1. Enciende **Buscar listas de productos** y guarda el bloque.
2. En **Probar**, envía una lista real de un cliente, con cantidades y nombres tal como los escribe.
3. Revisa que cada línea corresponda al producto correcto de tu catálogo.

{% hint style="info" %}
La precisión depende de tu catálogo: mientras más claros sean los nombres y las variantes de tus productos, más fácil será reconocer cada línea del pedido.
{% endhint %}

***

## En resumen

Con esta opción, un pedido de muchas líneas recibe una sola respuesta ordenada: qué hay, qué falta y cuánto suma. Actívala si tus clientes suelen enviarte listas y ahorrarás varias idas y vueltas en cada venta.
