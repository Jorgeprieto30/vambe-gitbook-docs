---
description: >-
  Conecta tu tienda Magento con Vambe para que tu asistente de IA consulte
  productos y stock, envíe links de compra y recupere carritos abandonados.
---

# Cómo conectar tu tienda Magento con Vambe

Al conectar tu tienda **Magento** con Vambe, tu asistente de IA trabaja con la información real de tu tienda. Así puede recomendar productos, confirmar si hay stock y enviar el link de compra por WhatsApp, sin que tu equipo tenga que copiar datos a mano.

La conexión se hace con un **token de acceso** que generas en el panel de administración de Magento y pegas en Vambe. En este artículo verás qué versión necesitas, cómo obtener el token y cómo dejar tu tienda conectada.

> Para entrar: en el menú de la izquierda de Vambe, ve a **Conexiones** y luego a **Integraciones**. Si tu menú no muestra Conexiones, encontrarás Integraciones dentro de **Ajustes**.

***

## Qué puede hacer tu asistente con tu tienda

Con tu tienda conectada, tu asistente de IA puede:

* **Recomendar productos**: busca en tu catálogo y responde con la información de cada producto. Los productos nuevos y los eliminados se sincronizan todos los días.
* **Consultar el stock en tiempo real**: revisa la disponibilidad al momento de responder. Si tu tienda trabaja con varias bodegas, también puedes activar el stock por sucursal.
* **Enviar links de compra**: arma el carrito con lo conversado y comparte el link para que el cliente solo tenga que pagar. No necesitas instalar ningún módulo.
* **Traer los pedidos de tu tienda**: Vambe revisa tu tienda cada hora e importa los pedidos en estado `processing` o `complete`. Al conectar, también trae hasta 1.000 pedidos anteriores.
* **Recuperar carritos abandonados**: le escribe por WhatsApp a quienes dejaron una compra a medio camino. Tú decides el mensaje, los reintentos y si quieres usarla.

***

## Requisitos previos

Necesitas acceso de administrador a tu panel de Magento y a tu cuenta de Vambe. También conviene revisar qué versión de Magento usas, porque de ella dependen el stock por ubicación y un paso adicional de configuración:

| Versión de Magento   | Qué debes considerar                                                                                                                                            |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **2.0 o superior**   | Es la versión mínima. La integración funciona con cualquier Magento 2.x.                                                                                        |
| **2.3 o superior**   | Es la versión recomendada si quieres stock por bodega o ubicación, con Multi-Source Inventory. En versiones menores, el asistente trabaja con el stock general. |
| **2.4.4 o superior** | Además de generar el token, debes habilitar una opción en tu panel. La encontrarás en el paso 2.                                                                |

***

## Conecta tu tienda paso a paso

{% stepper %}
{% step %}
### Genera el token de acceso en Magento

El token es la llave que le permite a Vambe leer la información de tu tienda. Se obtiene creando una integración en tu panel:

1. En el panel de administración de Magento, ve a **System → Integrations** y haz clic en **Add New Integration**.
2. En **Name**, escribe `Vambe`. Si Magento te lo pide, ingresa tu contraseña de administrador para confirmar. Los campos **Callback URL** e **Identity Link URL** pueden quedar vacíos.
3. En la pestaña **API**, elige **All** en **Resource Access** y haz clic en **Save**. Es la opción recomendada; si tu equipo prefiere limitar el acceso, revisa [qué permisos marcar](como-conectar-tu-tienda-magento-con-vambe.md#limita-los-permisos-del-token-opcional).
4. En la lista de integraciones, busca **Vambe**, haz clic en **Activate** y luego en **Allow**.
5. Magento te mostrará cuatro credenciales. Copia solo el **Access Token** y haz clic en **Done**.

{% hint style="warning" %}
Trata el token como una contraseña: guárdalo en un lugar seguro y no lo compartas por chat ni por correo.
{% endhint %}
{% endstep %}

{% step %}
### Habilita el uso del token (Magento 2.4.4 o superior)

Desde la versión 2.4.4, Magento no acepta este tipo de token por sí solo hasta que lo autorizas en la configuración. Sin este paso, la conexión falla. Si tu versión es menor, continúa con el paso 3.

1. Ve a **Stores → Configuration → Services → OAuth**.
2. En **Consumer Settings**, busca la opción **Allow OAuth Access Tokens to be used as standalone Bearer tokens** y déjala en **Yes**.
3. Haz clic en **Save Config**. Si Magento te avisa que debes limpiar la caché, hazlo para que el cambio se aplique.
{% endstep %}

{% step %}
### Abre las integraciones en Vambe

En el menú de la izquierda, haz clic en **Conexiones** y luego en **Integraciones**. En la esquina superior derecha, haz clic en **Conectar nuevo**.

<figure><img src="../.gitbook/assets/magento-paso-1-conexiones-integraciones.png" alt="Pantalla Integraciones dentro de Conexiones, con el botón Conectar nuevo destacado"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Selecciona Magento

Se abrirá la ventana **Conectar integración**. En la categoría **Ecommerce**, selecciona **Magento** y haz clic en **Conectar**.

<figure><img src="../.gitbook/assets/magento-paso-2-seleccionar-magento.png" alt="Ventana Conectar integración con Magento destacado en la categoría Ecommerce"><figcaption></figcaption></figure>

Verás el detalle de la integración. Haz clic en **Conectar** para ir al formulario.

<figure><img src="../.gitbook/assets/magento-paso-3-boton-conectar.png" alt="Detalle de la integración de Magento con el botón Conectar destacado"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Completa los datos de tu tienda

Ingresa estos datos y haz clic en **Siguiente**:

* **URL Base**: la dirección de tu tienda con `https://`, por ejemplo `https://mitienda.com`.
* **Token de acceso**: el **Access Token** que copiaste en el paso 1.
* **Código de tienda (Store View)**: si tu Magento tiene un solo Store View, déjalo vacío. Si tiene varios, es obligatorio, aunque se trate de una sola tienda con dos idiomas.

<figure><img src="../.gitbook/assets/magento-paso-4-formulario.png" alt="Formulario Conectar Vambe a Magento con los campos URL Base, Token de acceso y Código de tienda" width="400"><figcaption></figcaption></figure>

{% hint style="info" %}
**¿Dónde encuentro el código de tienda?** En Magento, ve a **Stores → All Stores**, haz clic en el nombre de tu tienda en la columna **Store View** y copia el valor del campo **Code**. Los códigos de **Web Site** y de **Store** no sirven para esta conexión.
{% endhint %}

{% hint style="warning" %}
Revisa bien el código antes de continuar: una conexión no se puede cambiar a otra tienda después. Si tienes más de una, sigue los pasos de [Conecta varias tiendas del mismo Magento](como-conectar-tu-tienda-magento-con-vambe.md#conecta-varias-tiendas-del-mismo-magento).
{% endhint %}
{% endstep %}

{% step %}
### Verifica la conexión

Vuelve a **Conexiones → Integraciones** y revisa que Magento aparezca conectado. La importación del catálogo comienza automáticamente y puede tardar si tienes muchos productos.

Para confirmar que todo quedó bien, haz estas dos pruebas:

1. **Catálogo**: ve a **Ecommerce → Productos** y comprueba que aparezcan los productos de tu tienda.
2. **Link de compra**: abre en tu navegador la dirección de tu tienda seguida de `/vambe-checkout`, por ejemplo `https://mitienda.com/vambe-checkout`. Debes ver el mensaje **No se encontraron productos**.

{% hint style="info" %}
Al conectar, Vambe crea en tu tienda la página `vambe-checkout`, y los links de compra dependen de ella. Si la página no existe, revisa los permisos del token y escríbenos a **soporte@vambe.ai**.
{% endhint %}
{% endstep %}
{% endstepper %}

***

## Conecta varias tiendas del mismo Magento

Cada conexión corresponde a una tienda, que en Magento se llama **Store View**, y trae solo los productos, precios, moneda, pedidos y carritos de esa tienda. Si tienes varias, crea una conexión para cada una:

1. Repite los pasos 3 a 5 por cada tienda.
2. Usa la misma **URL Base** y el mismo **Token de acceso** en todas. Escribe la URL exactamente igual: si cambia, se pueden duplicar pedidos y mensajes.
3. Cambia solo el **Código de tienda (Store View)**, con el código de la tienda que estás conectando.

Si te equivocaste de tienda o quieres usar otra, crea una conexión nueva con el código correcto.

### Si tu tienda ya estaba conectada

Tu conexión sigue funcionando y no tienes que hacer nada. Si quieres separar la información por tienda, hazlo en este orden:

1. Crea la conexión nueva con el código de la tienda.
2. Comprueba que funcione con las pruebas del paso 6.
3. Recién entonces, elimina la conexión antigua.

***

## Limita los permisos del token (opcional)

Con **All**, todas las funciones quedan disponibles sin configurar nada más. Si tu equipo prefiere dar un acceso acotado, elige **Custom** en **Resource Access** y marca estos permisos:

| Permiso en Magento                                                   | Para qué se usa                 |
| -------------------------------------------------------------------- | ------------------------------- |
| **Catalog → Inventory → Products**                                   | Catálogo                        |
| **Sales → Operations → Orders → Actions → View**                     | Pedidos                         |
| **Carts → Manage carts**                                             | Carritos abandonados            |
| **Stores → Settings → All Stores**                                   | Tiendas y códigos de Store View |
| **Stores → Settings → Configuration → Inventory Section**            | Stock                           |
| **Stores → Inventory → Sources**                                     | Stock por sucursal              |
| **Content → Elements → Pages → Save Page**, con **Edit Page Design** | Página de los links de compra   |

{% hint style="warning" %}
Si falta algún permiso, tu tienda puede aparecer conectada y aun así no traer pedidos o carritos. Si te ocurre, revisa esta lista o cambia a **All**.
{% endhint %}

***

## Activa el stock por sucursal (opcional)

El asistente consulta el stock total de tus productos sin que tengas que configurar nada. Si usas Magento 2.3 o superior con Multi-Source Inventory y quieres que también informe en qué bodega o sucursal hay unidades, abre tu asistente, entra al bloque de productos y activa **Activar stock por sucursal**.

Si no ves esa opción, escríbenos a **soporte@vambe.ai** para habilitarla en tu cuenta.

***

## Configura la recuperación de carritos

Con la tienda conectada, te recomendamos crear el flujo que les escribe a los clientes que no terminaron su compra. Así decides qué mensaje reciben y cuántos recordatorios envías. Ve a **Ecommerce → Recuperación**, haz clic en **Configuración** y selecciona tu tienda Magento. Para que tus mensajes salgan, el flujo debe estar activo y su plantilla, aprobada por WhatsApp.

{% hint style="warning" %}
**Si nunca creaste el flujo, Vambe puede enviar igual una plantilla por defecto.** Si no quieres que tus clientes reciban estos mensajes, crea el flujo y deja apagado el interruptor **Flujo activo**.
{% endhint %}

Vambe revisa los carritos cada hora, y el primer mensaje sale normalmente entre 1 y 2 horas después del último cambio del carrito. Esa espera inicial es fija en Magento. También se incluye a quienes compran sin crear una cuenta, siempre que hayan dejado su teléfono.

Para elegir las plantillas, los reintentos y las condiciones de envío, revisa [Recuperación de carrito abandonado: configura tu flujo desde Vambe](../parte-3-automatizaciones/recuperacion-de-carrito-abandonado-configura-tu-flujo-desde-vambe.md).

***

## Consideraciones de la integración

Ten en cuenta estos puntos al planificar la atención de tus clientes:

* **Estado de pedidos**: el asistente no consulta el estado de un pedido en Magento. Te recomendamos que derive esas preguntas a un ejecutivo.
* **Cancelaciones y devoluciones**: si un pedido se cancela o se devuelve después de llegar a Vambe, ese cambio no se refleja en Vambe. Revísalo siempre en tu tienda.
* **Carritos sin teléfono**: no se pueden recuperar, porque no hay un número al cual escribir.

***

## Si la conexión no se completa

La mayoría de los problemas se resuelve revisando estos puntos:

* **La conexión falla en Magento 2.4.4 o superior**: comprueba que la opción del paso 2 esté en **Yes** y que hayas guardado el cambio.
* **Aparece «Credenciales inválidas»**: comprueba que copiaste el **Access Token** y no otra de las credenciales, y que la integración esté activa en Magento. Si el token está bien, puede que un firewall, como Cloudflare, esté frenando a Vambe. Escríbenos a **soporte@vambe.ai** y te indicaremos qué debe autorizar tu equipo técnico.
* **Falta el código de tienda o no existe**: si tu Magento tiene varios Store View, el código es obligatorio y debe ser igual al del campo **Code** del Store View, no al de Web Site ni al de Store.
* **La tienda aparece conectada, pero no llegan pedidos o carritos**: revisa los permisos del token. Lo más simple es usar **All**.

{% hint style="info" %}
¿Necesitas ayuda? Escríbenos a **soporte@vambe.ai** y lo revisamos contigo.
{% endhint %}

***

## En resumen

Conectar Magento con Vambe consiste en generar un token en tu panel, autorizar su uso si tienes la versión 2.4.4 o superior y pegarlo en el formulario de la integración. Con eso, tu asistente de IA conoce tu catálogo y tu stock, acompaña a cada cliente hasta el pago y te ayuda a retomar las ventas que quedaron pendientes.
