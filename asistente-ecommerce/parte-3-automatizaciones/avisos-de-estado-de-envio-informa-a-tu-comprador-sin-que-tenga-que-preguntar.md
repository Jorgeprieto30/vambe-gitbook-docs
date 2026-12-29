---
description: >-
  Avísale a tu comprador cuando su pedido va en camino, está listo para retiro o
  fue entregado, con un workflow que se activa solo.
---

# Avisos de estado de envío: informa a tu comprador sin que tenga que preguntar

«¿Dónde está mi pedido?» es una de las preguntas más frecuentes después de una compra. Con el trigger **Estado de envío cambió**, Vambe le escribe al comprador cada vez que su pedido avanza, para que tenga la respuesta a tiempo y tu equipo reciba menos consultas repetidas.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, ve a **Construir → Workflows**, haz clic en **Crear Flow** y elige el trigger **Estado de envío cambió**. También puedes partir desde la plantilla **Actualización de Envío**.
{% endhint %}

***

## Qué necesitas

* Una tienda **Shopify** conectada con la app vigente de Vambe. Si no la tienes, sigue la guía para [conectar tu tienda de Shopify](../parte-1-obtener-credenciales/como-conectar-tu-tienda-de-shopify-con-vambe.md).
* **Envíame** conectado en Vambe, si quieres avisar también los estados intermedios del despacho. Revisa la [integración con Envíame](integracion-con-enviame-seguimiento-de-pedidos-en-tiempo-real.md).
* Una plantilla de WhatsApp aprobada, ya que muchos compradores no habrán escrito en las últimas 24 horas.

***

## Configura el trigger

<figure><img src="../.gitbook/assets/nv-envio-trigger.webp" alt="Selección del trigger Estado de envío cambió en un workflow"><figcaption></figcaption></figure>

### 1. Elige la tienda

Selecciona una tienda o deja **Cualquier tienda**. Las que no pueden activar el flujo aparecen deshabilitadas con el motivo: está desconectada, usa una app de Vambe que no lo permite o no dio permiso para leer despachos.

<figure><img src="../.gitbook/assets/en-02-tienda.webp" alt="Selector de tienda con las tiendas deshabilitadas y su motivo"><figcaption></figcaption></figure>

### 2. Elige el estado del envío

Puedes reaccionar a cualquier cambio o a uno en particular: **En preparación**, **En tránsito**, **Problema en la entrega**, **Listo para retiro**, **Entregado** o **Error**.

<figure><img src="../.gitbook/assets/en-03-estado.webp" alt="Selector del estado del envío que activa el flujo"><figcaption></figcaption></figure>

{% hint style="info" %}
Shopify no siempre sabe si un paquete va en camino. Si despachas con Envíame, Vambe revisa cada hora los envíos de los últimos 14 días y el flujo se activa también con **En tránsito**, **Listo para retiro** y **Problema en la entrega**.
{% endhint %}

### 3. Decide qué hacer con compradores que no te han escrito

Muchas personas compran en tu web sin haber conversado contigo. Con **Crear contacto para compradores que nunca te han escrito**, Vambe crea el contacto con el teléfono del pedido, en el canal que elijas.

<figure><img src="../.gitbook/assets/en-04-contacto.webp" alt="Opción para crear el contacto del comprador y canal de teléfono"><figcaption></figcaption></figure>

{% hint style="warning" %}
Si el pedido no tiene teléfono, no es posible crear el contacto y esa ejecución falla. Pide el teléfono como dato obligatorio en el checkout de tu tienda.
{% endhint %}

***

## Agrega el mensaje

Después del trigger, suma la acción **Enviar plantilla** con el aviso para ese estado. Algunas ideas:

* **En tránsito:** «Tu pedido va en camino», con el enlace de seguimiento.
* **Listo para retiro:** la dirección y el horario del punto de retiro.
* **Problema en la entrega:** qué pasó y cómo coordinar un nuevo intento.
* **Entregado:** un agradecimiento o una encuesta de satisfacción.

Crea un flujo por estado si quieres mensajes distintos, y evita avisar todos los cambios: elige los que de verdad le sirven al comprador.

***

## Cómo encuentra Vambe el envío

Vambe busca el envío en Envíame por el número de seguimiento, el nombre del pedido o los datos del comprador. Si no lo encuentra, el flujo sigue funcionando con los estados que informa Shopify. Si tu tienda opera con dos cuentas de Envíame, el flujo usa solo los estados de Shopify.

***

## En resumen

Un aviso a tiempo evita una consulta y transmite confianza. Empieza con **En tránsito** y **Entregado**, revisa cómo responden tus compradores y suma los demás estados según tu operación.
